# WebCraft — Technical Feasibility Assessment

- **Document ID:** WC-TFA-001
- **Version:** 0.1
- **Status:** Approved
- **Date:** 2026-12-16
- **Requirements baseline:** WC-PRD-001, WebCraft PRD v0.1 (approved)
- **Repository:** markcanal/webcraft

## 1. Executive Summary

### 1.1 Overall assessment

**Conclusion: Technically feasible for a deliberately constrained React + TypeScript MVP, subject to prototype validation.**

VS Code provides the required extension APIs for commands, editor integration, Webview panels, workspace lifecycle, and process execution. React can render a selected component into a browser DOM root. Vite exposes a programmatic development-server API and supports loading project configuration. These capabilities provide a credible path to an IDE-hosted component preview.

The difficult part is not displaying HTML in a VS Code panel. It is reliably constructing a temporary application entry that imports the selected component while preserving the host project's dependency resolution, aliases, CSS, assets, transforms, plugins, environment, and relevant runtime setup. This is feasible for a defined compatibility matrix, but **not realistically universal across arbitrary React projects and build systems**.

The recommended MVP is therefore:

- React + TypeScript.
- Vite-first compatibility, with a small, explicit set of supported configurations.
- A dedicated preview entry generated virtually or in extension-managed temporary storage; do not edit application source files.
- A project-local Vite dev server launched and owned by a managed child process.
- A VS Code Webview as the preview surface, connected to the preview server through VS Code's URI/port-forwarding mechanisms.
- AST-assisted component discovery, with explicit user selection and a clear fallback for unsupported patterns.
- Explicit preview setup for props, providers, and external data rather than automatic inference.
- Workspace Trust required before executing project configuration or component code.

Webpack and other toolchains should be treated as later compatibility work, not silently included in the initial support promise.

### 1.2 Feasibility by capability

| Capability | Assessment | Confidence | Main qualification |
|---|---|---:|---|
| VS Code commands and editor integration | Feasible | High | Standard extension APIs |
| In-editor preview surface | Feasible | High | Webview is suitable, but must be used sparingly and securely |
| React component rendering | Feasible | High | Requires a browser runtime and a valid mount entry |
| Component discovery | Feasible with limits | Medium-high | Static syntax patterns are discoverable; arbitrary runtime exports are not |
| Reuse of host project dependencies | Feasible within a matrix | Medium | Resolution and package-manager/monorepo edge cases need testing |
| Reuse of Vite configuration | Feasible | Medium-high | Config execution, plugins, environment, and server assumptions need validation |
| Reuse of arbitrary Webpack configuration | Possible, higher complexity | Medium-low | Configuration may be programmatic, environment-specific, or coupled to app entry points |
| Live refresh | Feasible | Medium-high | File watching and HMR integration need lifecycle and remote-workspace testing |
| Props/provider setup | Feasible with explicit configuration | High | Automatic inference is not a realistic MVP requirement |
| Actionable diagnostics | Feasible | Medium-high | Mapping bundler/runtime errors back to source needs implementation |
| Secure preview execution | Feasible with safeguards | Medium | Workspace Trust is necessary but not a sandbox for malicious code |
| Universal framework/toolchain support | Not feasible as an MVP promise | High | Must be bounded by tested adapters and compatibility suites |

## 2. Scope and Method

This assessment evaluates the approved PRD's technical assumptions and identifies an implementable direction. It is a documentation and source-research assessment, **not a completed code prototype or empirical benchmark**. No claims are made that the proposed integration has already been demonstrated end to end.

The assessment focuses on the React + TypeScript MVP and the PRD's open questions:

1. Reusing project build configuration.
2. Choosing a preview entry strategy.
3. Supplying props, providers, styles, and external data.
4. Separating extension-host, child-process, and Webview responsibilities.
5. Workspace Trust, execution boundaries, and remote development.
6. Defining a minimal framework adapter contract.
7. Integrating with Storybook without duplicating its capabilities.

## 3. Technical Findings

### 3.1 VS Code extension platform

**Finding: The VS Code platform supports the required interaction model.**

The extension can register commands, inspect the active editor/workspace, watch files, launch and supervise child processes, and create a Webview panel. Webview panels are distinct editor surfaces and communicate with the extension through message passing.

The Webview is an appropriate place to display the actual rendered component because it provides a browser DOM and JavaScript runtime. The extension host should coordinate the preview rather than attempt to render React itself.

Relevant constraints:

- Webviews are separate, resource-constrained contexts; avoid creating one for every small operation.
- Local resources must be exposed through VS Code-supported URIs, not arbitrary filesystem paths.
- Webview HTML needs a restrictive Content Security Policy (CSP), limited resource roots, sanitized data, and validated messages.
- The VS Code API object should remain private inside the Webview.
- Webview lifecycle and visibility changes mean preview state must be restorable; do not assume the Webview's JavaScript context remains alive indefinitely.

**Assessment:** No platform blocker identified.

References:
- [VS Code Webview API](https://code.visualstudio.com/api/extension-guides/webview)
- [VS Code Webview UX guidelines](https://code.visualstudio.com/api/ux-guidelines/webviews)

### 3.2 React rendering model

**Finding: React provides a straightforward browser-side mount mechanism.**

React's `createRoot` API can mount a React node into a DOM element, update it, and unmount it. This is sufficient for the basic preview renderer once the selected component has been bundled and made available to the browser runtime.

A minimal conceptual entry is:

```tsx
import { createRoot } from 'react-dom/client';
import { SelectedComponent } from './resolved-component';

const root = createRoot(document.getElementById('root')!);
root.render(<SelectedComponent />);
```

This is illustrative only. Production previewing must handle default/named exports, props, wrappers, error reporting, CSS, assets, module invalidation, and cleanup.

Important limitations:

- A component may depend on a provider, router, theme, localization context, global store, or application bootstrap.
- Components may assume browser APIs, route state, environment variables, or backend data.
- A component with server-rendering assumptions cannot be treated as a generic client-only component without checking its requirements.
- React rendering success does not prove that the isolated result faithfully represents the full application.

**Assessment:** Rendering itself is low risk; supplying the right runtime environment is the larger challenge.

Reference:
- [React createRoot API](https://react.dev/reference/react-dom/client/createRoot)

### 3.3 Project build configuration and dependency reuse

**Finding: Vite offers the strongest initial integration path among the toolchains considered.**

Vite exposes a JavaScript API through `createServer`, accepts inline configuration including a config-file path, and supports middleware mode. Its documentation also warns about interactions between `createServer` and `build` in the same process, including `NODE_ENV` considerations. This supports using a dedicated process for preview work rather than mixing arbitrary project builds into the extension host.

Vite's Storybook builder documentation also demonstrates that an established component-isolation tool can reuse an existing Vite configuration for Vite applications. It notes that using a different builder for a Webpack application can change the component execution environment. This reinforces the need to distinguish reuse from approximate compatibility.

Recommended initial policy:

1. Detect the selected package root, package manager, React version, and Vite configuration.
2. Launch the preview runtime from the selected package context so normal dependency resolution and project configuration are available.
3. Load the existing Vite config where supported; do not silently replace aliases, plugins, CSS processing, or asset rules.
4. Add WebCraft-specific preview entry behavior through a narrowly scoped integration mechanism.
5. Surface config-loading and plugin failures as diagnostics.
6. Maintain a tested matrix of supported Vite versions and project layouts.

Risks and edge cases to validate:

- Vite config files may execute arbitrary user code and import workspace packages.
- Monorepos may have multiple package roots, config files, lockfiles, and React installations.
- Configs may depend on environment variables, custom modes, server hooks, or assumptions about the normal application entry.
- Some plugins may assume a full application route or server.
- Aliases and TypeScript path mappings may not be equivalent unless the actual build config is loaded.
- Dependency resolution can fail if the preview entry is generated outside the package's resolution context.
- Existing project dev servers may occupy ports or conflict with assumptions about singleton services.

**Webpack:** Its Node API permits programmatic compilation from configuration, but supporting arbitrary Webpack projects is a separate integration effort. Configuration functions, multi-compiler setups, loaders, plugins, environment variables, and custom dev-server behavior create a larger compatibility surface. Do not promise Webpack support until a dedicated adapter/prototype passes representative projects.

**Assessment:** Vite-first is a defensible MVP choice. React + TypeScript alone is not a sufficiently precise compatibility statement; the PRD's supported matrix must also specify the build tool and project shapes.

References:
- [Vite JavaScript API](https://vite.dev/guide/api-javascript.html)
- [Vite server options](https://vite.dev/config/server-options)
- [Storybook Vite builder](https://storybook.js.org/docs/builders/vite)
- [Webpack Node API](https://docs.webpack.js.org/api/node)

### 3.4 Preview entry strategy

Three options were considered.

| Strategy | Advantages | Disadvantages | Assessment |
|---|---|---|---|
| Modify the application's source/configuration | Simple to understand; build tool sees a normal entry | Violates the no-unexpected-source-modification requirement; creates cleanup and merge risks | Reject |
| Generate a temporary entry file inside the workspace | Familiar to bundlers; easy to inspect | Writes into user workspace; may trigger watchers, linting, git noise, or security tools | Avoid as default |
| Use a virtual module/plugin or extension-managed generated files | Can avoid editing application source; can be session-scoped | Requires bundler integration and correct module resolution; plugin lifecycle complexity | Preferred direction, validate in spike |

**Recommendation:** Prototype a Vite integration that introduces a virtual preview entry while preserving the host package's resolution context. If a virtual entry proves impractical for a supported configuration, evaluate generated files under extension-managed storage with an explicit resolver strategy. Do not write temporary files into the application source tree without an explicit, documented opt-in.

The exact implementation remains an ADR decision after the prototype.

### 3.5 Component discovery

**Finding: Static discovery is feasible, but discovery cannot reliably identify every renderable React component.**

The extension can inspect TypeScript/TSX syntax using the TypeScript compiler API or another parser. AST-based discovery is preferable to regular expressions because it can identify export declarations and function/variable declarations with structural context.

Initial supported patterns should be intentionally small and documented, for example:

- Named function component exports.
- Named variable exports with recognizable function/arrow component initializers.
- Default function component exports.
- Default identifier exports when the identifier can be resolved in the same module.

Potential complications:

- Re-exported components and barrel files.
- Higher-order components and wrappers.
- Components whose names or exports are generated dynamically.
- Namespaces, aliases, conditional exports, and unusual TypeScript syntax.
- Files with multiple exports that are not components.
- Components that are not exported.
- React component detection is not equivalent to proving that a function is safe or valid to render.

**Recommendation:** AST discovery should propose candidates, not assert certainty. Require explicit selection when there is more than one candidate. Provide a documented manual selection/configuration path for unsupported patterns. Keep discovery separate from runtime rendering.

Reference:
- [TypeScript Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API)

### 3.6 Props, providers, styles, and external data

**Finding: Explicit preview setup is essential; automatic inference is not feasible as a general solution.**

A component's TypeScript prop type can sometimes provide useful metadata, but it cannot determine the correct runtime values, authentication state, API responses, context providers, or application-specific service dependencies.

Recommended MVP approach:

- Support a deterministic default render only when a component has no required external setup and can be rendered safely with no props or documented defaults.
- Provide an explicit per-component or per-project preview setup mechanism for props and wrappers.
- Allow the setup to import the same provider/theme/router modules the application uses.
- Make missing required setup visible instead of silently fabricating values.
- Do not require WebCraft to implement a general props playground in the MVP.
- Treat network access and real backend calls as user-project behavior; do not intercept or mock them invisibly.

The setup mechanism should be versioned and documented before broad implementation. Its exact file format and resolution rules are open for an ADR.

### 3.7 Live updates and diagnostics

**Finding: Feasible with a managed preview server, but must be tested under real project conditions.**

A Vite development server can provide module transformation and HMR. WebCraft can monitor source changes and coordinate refresh/invalidation. The preview process should be long-lived for a session rather than restarting on every keystroke.

Required safeguards:

- Debounce bursty file events.
- Avoid reacting to generated output, dependency folders, and irrelevant files.
- Distinguish source changes from configuration changes that require a server restart.
- Correlate errors with the active preview session and selected component.
- Forward compilation/runtime diagnostics to the extension and map them to VS Code diagnostics or actionable UI.
- Handle port conflicts, server startup timeouts, crashed child processes, and repeated refresh failures.
- Dispose watchers, processes, ports, and Webview subscriptions when a session closes.

State preservation should be best-effort. HMR cannot guarantee state preservation for every module change or component structure.

### 3.8 Execution boundaries and security

**Finding: Security is a first-class design constraint, not an optional hardening phase.**

Previewing a component requires executing project code. Loading a workspace's Vite config, plugins, imported component modules, and dependencies can execute arbitrary code with the permissions of the process running them.

VS Code Workspace Trust exists specifically to gate features that execute workspace content. The extension should declare its Workspace Trust capability accurately and require a trusted workspace before starting the preview runtime. Restricted Mode should not run project configuration or component code.

Workspace Trust is not a sandbox. It records the user's trust decision; it does not make trusted project code harmless or constrain every action it can perform.

Recommended boundaries:

- **Extension host:** command handling, workspace detection, trust checks, session orchestration, process supervision, and validated message routing.
- **Preview child process:** project-specific config loading, bundler execution, transformation, and local preview server.
- **Webview:** browser-side component rendering and preview controls; no direct filesystem access.
- **Protocol:** typed, versioned, allow-listed messages with session identifiers and payload validation.
- **Webview policy:** restrictive CSP, minimal local resource roots, no unnecessary remote origins, sanitized dynamic content, and no leaked VS Code API object.
- **Network:** bind preview server to loopback where supported; use VS Code-supported URI forwarding for Webview access; do not expose an unauthenticated server on all network interfaces.
- **Lifecycle:** explicit process termination and cleanup on close, deactivation, workspace switch, and failure.
- **Privacy:** no external telemetry or source upload by default; any future telemetry must be separately disclosed and controlled.

The extension host has broad machine permissions, so it must not be treated as a security sandbox. The Webview is also not a sandbox for code running in the preview server.

References:
- [VS Code Workspace Trust](https://code.visualstudio.com/api/extension-guides/workspace-trust)
- [VS Code extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security)
- [VS Code Webview security guidance](https://code.visualstudio.com/api/extension-guides/webview)

### 3.9 Remote development

Remote workspaces add deployment and port-forwarding concerns. VS Code documents that Webviews run on the user's local machine/browser even when a workspace extension runs remotely, and recommends `asWebviewUri` for resource access. Localhost access and forwarded ports can behave differently in Codespaces and browser-based VS Code.

**Recommendation:** Do not make VS Code Web or Codespaces a hard MVP requirement. Keep process and URI abstractions compatible with remote extension hosts, but validate desktop local development first. Add a separate remote-development test before declaring support.

Reference:
- [VS Code remote extension guidance](https://code.visualstudio.com/api/advanced-topics/remote-extensions)
- [VS Code web extensions](https://code.visualstudio.com/api/extension-guides/web-extensions)

### 3.10 Storybook relationship

Storybook already provides isolated component development for React and Vite, including stories, documentation, and testing. Reimplementing stories, controls, documentation, and visual testing would create unnecessary scope and put WebCraft in direct competition with a mature ecosystem.

**Recommendation:** WebCraft's differentiator should remain the low-ceremony, source-adjacent VS Code workflow. In the MVP, WebCraft can preview a selected component without requiring a Storybook project. Later, it should investigate reading existing stories or delegating rendering to Storybook where this is more reliable than inventing a parallel story format.

Reference:
- [Storybook React + Vite](https://storybook.js.org/docs/get-started/frameworks/react-vite)

### 3.11 Comparative Study: Android Studio Jetpack Compose Preview

Jetpack Compose Preview is the primary product-experience reference for WebCraft. It demonstrates how an IDE can make isolated UI rendering part of the source-editing workflow. This section examines the relevant concepts and distinguishes transferable principles from Android-specific implementation details.

This is a comparative study based on public Android documentation and Android Studio source documentation. It is not evidence that WebCraft has implemented or benchmarked equivalent capabilities.

#### 3.11.1 Compose Preview model

In Jetpack Compose, a developer marks a composable preview entry point with the `@Preview` annotation. Android Studio tooling discovers eligible preview declarations and presents rendered results in its design/preview workflow. The annotated preview function is executable Kotlin code that invokes the composable under inspection; the preview is not merely a static design description.

Preview annotations can carry configuration such as display name, dimensions, background, and UI mode. Parameterized previews can use preview parameter providers to supply representative values. Multipreview annotations allow multiple preview configurations to be declared and rendered from a shared annotation.

**Relevant lesson:** WebCraft needs a discoverable preview entry point and a structured representation of preview configuration. It does not follow that WebCraft must require a source annotation. A VS Code command, CodeLens, context action, or optional project-side preview declaration may be more appropriate; that choice remains open.

#### 3.11.2 Rendering architecture and runtime boundary

Android Studio's Compose Preview architecture uses Android tooling and Layoutlib to render Android UI without requiring a normal emulator/device deployment for the design-time preview workflow. Compose-specific tooling bridges the preview environment to the Compose runtime and invokes the selected preview composable.

This is an Android-specific solution to rendering Android framework UI in an IDE. WebCraft should not attempt to reproduce Layoutlib. React components already target browser DOM APIs, so a browser-based rendering surface is the natural equivalent to investigate. A VS Code Webview can provide the visible surface, while a controlled preview process can prepare and serve the component bundle.

**Relevant lesson:** Keep the preview surface separate from the project-aware compilation and execution process. Do not assume that the Webview itself should own project compilation or arbitrary project execution.

#### 3.11.3 Interactive preview and preview limitations

Compose tooling offers an interactive preview mode in addition to the design-time rendering workflow. This makes it possible to exercise supported UI interactions and observe state changes in the preview environment. Preview execution is nevertheless not identical to running the complete application on a device: some platform services, application-level dependencies, and runtime behaviors are unavailable or constrained.

WebCraft should similarly distinguish an isolated component preview from the complete host application. A React preview should support browser interactions and component-local state, but it cannot automatically recreate unavailable application services, authentication, routing context, network state, or provider configuration. Such dependencies need explicit setup or must be reported as unsupported.

**Relevant lesson:** Interactive rendering is a core value of the preview experience, but isolation boundaries and unsupported dependencies must be visible to developers.

#### 3.11.4 Incremental updates and fast feedback

Android Studio's Compose tooling documentation describes optimized preview update mechanisms, including Fast Preview capabilities in supported environments. These mechanisms aim to shorten the feedback loop by avoiding a full application deployment for every eligible code change. The exact implementation and availability are dependent on Android Studio, Kotlin, and Compose tooling versions.

WebCraft should pursue the same outcome, not copy the same mechanism. For a web project, the relevant investigation is whether the selected project toolchain can provide incremental rebuilds or hot module replacement while preserving the preview session safely. A full reload remains an acceptable fallback for the initial MVP if its behavior and latency are measured.

**Relevant lesson:** Fast feedback is a product goal; specialized in-memory compilation or classloader techniques are not MVP requirements.

#### 3.11.5 Concept mapping: Compose Preview to WebCraft

| Compose Preview concept | Potential WebCraft equivalent | Feasibility assessment | Validation needed |
|---|---|---|---|
| `@Composable` function | React component | Direct conceptual equivalent | Define eligible component/export patterns |
| `@Preview` declaration | Preview command, CodeLens, or explicit preview configuration | Feasible; exact interaction is a product/UX decision | Test discoverability and ambiguity handling |
| Kotlin/IDE preview discovery | TypeScript/JavaScript AST-assisted discovery | Feasible within documented syntax limits | Test named/default exports, wrappers, generics, and false positives |
| Preview configuration and metadata | Framework-independent Preview Descriptor | Feasible | Define stable descriptor fields and lifecycle |
| Layoutlib and Compose rendering bridge | Browser runtime plus React mounting adapter | Feasible in principle; project integration is the main complexity | Prototype React mounting in a Webview using host dependencies |
| Compose interactive preview | Interactive browser-based Webview | Strong platform fit | Validate input, event handling, state, and session behavior |
| Preview parameters/providers | Explicit props, sample data, and provider setup | Feasible with developer-supplied setup | Validate configuration model and error reporting |
| Multipreview | Multiple named preview configurations or viewport variants | Feasible, but not required for MVP | Defer until single-preview lifecycle is stable |
| Fast Preview | Project-toolchain incremental rebuild/HMR | Depends on supported bundler and project configuration | Measure update latency and state preservation |
| Run/deploy preview on device | Open or run the host application through its normal runtime | Outside the isolated-preview MVP | Consider only if a later product requirement justifies it |

#### 3.11.6 Transferable principles versus Android-specific mechanisms

**Transferable principles**
- Keep preview invocation close to the source being edited.
- Discover previewable UI through language-aware project analysis.
- Represent preview identity and configuration as explicit metadata.
- Separate component discovery, preview preparation, rendering, and display.
- Support real interaction rather than producing screenshots only.
- Make preview limitations and missing dependencies understandable.
- Optimize the feedback loop without compromising correctness or resource cleanup.

**Android-specific mechanisms**
- Kotlin and Android Studio's language/project analysis.
- The `@Composable` and `@Preview` annotation model.
- Layoutlib and Android framework rendering.
- Compose-specific runtime adapters and Android build tooling.
- Android Studio's preview-specific compilation and classloading mechanisms.

These Android-specific mechanisms are useful reference material, not proposed WebCraft dependencies or implementation requirements.

#### 3.11.7 Implications for the WebCraft feasibility work

The Compose comparison supports the existing direction of investigating a layered preview system:

1. **IDE integration:** VS Code commands and editor affordances initiate preview requests.
2. **Component discovery:** TypeScript/JavaScript analysis identifies candidate components and reports ambiguity.
3. **Preview metadata:** A framework-independent descriptor represents the selected component and its explicit setup.
4. **Preview preparation and runtime:** A project-aware process uses the supported host toolchain and mounts the component through a React adapter.
5. **Preview surface and lifecycle:** A Webview displays the interactive result and communicates through a validated message contract.

This is a conceptual mapping, not an approved architecture. The current prototype plan must establish whether the proposed process, entry strategy, Webview boundary, dependency reuse, and update behavior work together in representative projects.

**Recommended proof points to retain in the prototype plan**
- Discover and preview named and default React component exports without modifying application source files.
- Resolve project dependencies, aliases, CSS, and assets through the supported project toolchain.
- Render and interact with a component in the VS Code preview surface.
- Supply required props and providers through explicit preview setup.
- Refresh after source changes, measure update latency, and document whether state is preserved or reset.
- Handle missing dependencies and unsupported runtime assumptions with actionable diagnostics.
- Confirm that preview sessions and child processes are cleaned up when closed.
- Confirm that preview execution is blocked in Restricted Mode / untrusted workspaces as required by the security model.

**Assessment:** Compose Preview demonstrates that an IDE-native isolated UI preview is a proven developer workflow. Its implementation cannot be transferred directly to the web. WebCraft's feasibility depends on validating the browser-based runtime and host-project toolchain integration, not on recreating Android's rendering infrastructure.

**References for this comparison:**
- Android Developers, [Compose previews](https://developer.android.com/develop/ui/compose/tooling/previews).
- Android Developers, [Compose tooling](https://developer.android.com/develop/ui/compose/tooling).
- Android Open Source Project, [Compose Preview architecture documentation in the Android Studio source tree](https://android.googlesource.com/platform/tools/adt/idea/%2Bshow/8b0e33a0edcd638883ca1da00a6bc4cb3bdb3fb4/compose-designer/docs/architecture.md).

## 4. Recommended MVP Technical Direction

### 4.1 Proposed high-level flow

1. Developer invokes the preview command from a supported TSX source file.
2. Extension checks Workspace Trust and identifies the active workspace/package.
3. React adapter discovers eligible export candidates and asks for selection if ambiguous.
4. Session manager creates a unique preview session.
5. Preview process starts in the selected package context and loads the supported Vite config.
6. WebCraft's Vite integration supplies a virtual preview entry importing the selected component and optional explicit setup.
7. Vite serves the transformed preview bundle.
8. Extension creates or updates the Webview and connects it to the preview endpoint using supported VS Code URI handling.
9. HMR/source changes update the rendered component; errors are sent to the session diagnostics channel.
10. Closing the preview disposes the Webview, watchers, server, and child process.

This is a candidate architecture, not an approved architecture decision.

### 4.2 Responsibility boundaries

| Area | Responsibility |
|---|---|
| Core extension | Commands, workspace lifecycle, session orchestration, diagnostics model, adapter coordination |
| React adapter | React project detection, TSX component candidate discovery, React entry generation, React-specific runtime wrapper |
| Bundler integration | Vite config loading, virtual entry resolution, transforms, HMR, asset/CSS handling |
| Preview process manager | Child process startup, readiness, port management, logs, termination |
| Webview shell | Preview viewport, loading/error states, user controls, validated message bridge |
| Preview setup | Explicit props, providers, and project-specific wrappers |

### 4.3 Initial compatibility matrix proposal

This is a proposed test target, not a claim of existing support.

| Dimension | Initial target | Out of initial scope until tested |
|---|---|---|
| IDE | VS Code desktop, current stable at implementation baseline | VS Code Web |
| Framework | React | Vue, Svelte, Angular, Solid, Preact |
| Language | TypeScript + TSX | JavaScript-only patterns until included in tests |
| Bundler | Vite | Webpack, custom esbuild, Rspack, Parcel |
| Project shape | Single React package | Complex monorepos, multiple app roots |
| Module system | Standard Vite-supported ESM project | Unusual mixed module/runtime setups |
| Styling/assets | Styles and assets handled by the supported Vite config | Every CSS-in-JS/runtime-specific setup |
| Runtime setup | Explicit WebCraft preview setup | Automatic app bootstrap/provider inference |
| Execution | Trusted local workspace | Untrusted workspace execution |

Exact minimum/maximum versions must be chosen from the prototype and CI matrix, not guessed in this document.

## 5. Minimal Adapter Contract — Proposed

The framework adapter should expose capabilities rather than force every framework into React's component model.

Proposed conceptual operations:

- `detectProject(workspace): DetectionResult`
- `discoverCandidates(document): ComponentCandidate[]`
- `createPreviewEntry(selection, setup): PreviewEntryDescriptor`
- `getCapabilities(project): AdapterCapabilities`
- `mapDiagnostics(diagnostics): PreviewDiagnostic[]`

The core should own session lifecycle, panel management, process orchestration, message protocol, and generic diagnostics. The adapter should own framework-specific detection, candidate semantics, entry generation, and framework runtime integration.

Do not freeze this interface before a second-framework design review. The React prototype should first reveal which abstractions are genuinely common.

## 6. Prototype Plan and Proof Gates

The next engineering activity should be a time-boxed technical spike, not full MVP implementation.

| Spike | Question to prove | Representative test |
|---|---|---|
| P1: VS Code shell | Can a command open a secure preview Webview and manage its lifecycle? | Minimal extension command, panel, CSP, cleanup |
| P2: Vite host-project reuse | Can WebCraft load a host project's Vite config and resolve its dependencies? | Plain React + TS + Vite project with alias, CSS, and asset |
| P3: Virtual entry | Can a selected component be imported without editing project source? | Named/default export and two-component source file |
| P4: React runtime | Can the selected component render and interact? | State, event handler, CSS, image/font asset |
| P5: Preview setup | Can a component with a provider be rendered through explicit setup? | Theme/context provider and required props |
| P6: Live updates | Can HMR update the preview and surface errors? | Component edit, CSS edit, syntax error, recovery |
| P7: Lifecycle/security | Are processes and resources cleaned up, and is execution gated by trust? | Close/reopen, workspace switch, Restricted Mode |
| P8: Compatibility edges | What fails in monorepo and package-manager variants? | pnpm workspace and npm/yarn sample projects |

### 6.1 Required prototype exit criteria

The spike is successful only if it demonstrates:

1. Previewing a named and a default exported React component.
2. Resolving project-local dependencies and at least one configured alias.
3. Applying project CSS and loading a local asset.
4. Supporting a basic interactive component.
5. Rendering a component through explicit provider/setup code.
6. Updating after a source edit without modifying application source files.
7. Reporting a build error and recovering after the error is fixed.
8. Releasing the child process and file watchers on preview close.
9. Refusing to execute project code in Restricted Mode.
10. Running against at least one representative Vite React TypeScript project from a clean checkout.

Performance measurements should be recorded for startup, first render, and update latency. Numeric product targets should be set only after collecting baseline results.

### 6.2 Failure criteria

Revisit the recommended approach if the prototype cannot reliably load the host Vite config, resolve imports from the host package, or provide a preview entry without workspace source modifications. If those fail, assess a Storybook-based integration or a narrower explicit preview configuration before building a custom bundler pipeline.

## 7. Key Risks and Mitigations

| Risk | Severity | Mitigation / decision |
|---|---|---|
| Arbitrary Vite config/plugin execution | High | Workspace Trust gate; child process; explicit trust UX |
| Incomplete host-project fidelity | High | Vite-first matrix; test aliases, CSS, assets, env, plugins |
| Preview setup complexity | High | Explicit setup contract; no automatic inference promise |
| Port/URI forwarding issues | Medium-high | Process manager and VS Code URI abstraction; desktop-first |
| HMR/Webview lifecycle mismatch | Medium | Session protocol, readiness handshake, restore state |
| Component discovery false positives | Medium | AST candidates, explicit selection, documented patterns |
| Monorepo dependency resolution | Medium-high | Detect package root; defer unsupported layouts |
| Adapter over-abstraction | Medium | Keep React implementation concrete until second adapter is validated |
| Storybook feature duplication | Medium | Focus on editor workflow; investigate reuse/integration |

## 8. Decisions Recommended for Architecture Review

These are recommendations for the future Technical Architecture Document and ADRs; **they are not approved architecture decisions**.

1. **Vite-first MVP:** Limit the first compatibility matrix to React + TypeScript projects using Vite.
2. **Separate preview process:** Run host-project build tooling in a managed child process rather than the extension host.
3. **Virtual preview entry:** Prefer a Vite virtual module/plugin approach that does not modify application source.
4. **Webview rendering:** Use a VS Code Webview for the rendered component and a typed message protocol for control/diagnostics.
5. **Trust-gated execution:** Require Workspace Trust before loading project config or component code.
6. **Explicit setup:** Define a documented setup mechanism for props and providers; do not attempt universal inference.
7. **AST-assisted discovery:** Use structural parsing for candidate discovery and preserve explicit selection.
8. **Desktop-first validation:** Do not claim VS Code Web/Codespaces compatibility until remote execution and URI forwarding are tested.
9. **Storybook complement:** Avoid rebuilding stories/documentation/controls in the MVP; consider integration later.

## 9. Open Questions

1. Should the preview server be one per workspace, one per package, or one per preview session? The prototype should compare startup cost against isolation and cleanup complexity.
2. Should WebCraft use a dedicated Vite plugin injected at runtime, a generated config wrapper, or another integration approach?
3. What is the exact preview setup file format and how is it discovered?
4. Which export patterns are in the MVP discovery contract?
5. How should environment variables be handled without leaking secrets into Webview content or logs?
6. What localhost/forwarded URI strategy works consistently across desktop, SSH, WSL, and Codespaces?
7. Should existing Storybook stories be discoverable in a later milestone?
8. What minimum supported versions should be published after CI compatibility tests?

## 10. PRD Alignment and Editorial Note

The assessment is aligned with WC-PRD-001's React + TypeScript MVP, no-source-modification constraint, explicit setup principle, adapter boundary, security requirements, and open technical questions.

**Editorial inconsistency found in the approved PRD:** the document metadata says `Status: Approved`, but the closing paragraph in Section 16 still says `Draft v0.1` and describes the document as not approved. This assessment treats the PRD as approved based on the user's explicit approval and the metadata. The PRD should receive a small editorial correction so its status is consistent; no product requirement change is implied.

## 11. Assessment Conclusion and Approval Boundary

This technical-feasibility assessment, WC-TFA-001 v0.1, is **Approved**. The approved assessment concludes that WebCraft is technically feasible for a deliberately constrained React + TypeScript MVP and supports proceeding to a focused Vite + React prototype.

Approval confirms the feasibility findings, risks, proposed direction, and prototype proof gates documented here as the current technical-feasibility baseline. It does **not** mean that the prototype has been completed, that the proposed architecture has been validated in implementation, or that individual architecture and technology decisions are approved.

In particular, this approval does not commit WebCraft to broad project compatibility, Webpack support, remote development, automatic provider inference, or a fully generalized multi-framework runtime. The compatibility matrix and implementation approach remain subject to prototype evidence and subsequent architecture review.

**Next step:** use the approved assessment to plan and execute the focused prototype. Record resulting evidence and decisions in the Technical Architecture Document and relevant ADRs. Do not treat proposed implementation details as settled architecture decisions without that review.

---

## References

1. Microsoft, [VS Code Webview API](https://code.visualstudio.com/api/extension-guides/webview).
2. Microsoft, [VS Code Workspace Trust](https://code.visualstudio.com/api/extension-guides/workspace-trust).
3. Microsoft, [VS Code extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security).
4. Microsoft, [VS Code remote extension guidance](https://code.visualstudio.com/api/advanced-topics/remote-extensions).
5. Microsoft, [VS Code web extensions](https://code.visualstudio.com/api/extension-guides/web-extensions).
6. React, [createRoot API](https://react.dev/reference/react-dom/client/createRoot).
7. Vite, [JavaScript API](https://vite.dev/guide/api-javascript.html).
8. Vite, [Server options](https://vite.dev/config/server-options).
9. Storybook, [Vite builder](https://storybook.js.org/docs/builders/vite).
10. Storybook, [React + Vite framework](https://storybook.js.org/docs/get-started/frameworks/react-vite).
11. Webpack, [Node.js API](https://docs.webpack.js.org/api/node).
12. Microsoft TypeScript, [Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API).
13. Android Developers, [Compose previews](https://developer.android.com/develop/ui/compose/tooling/previews).
14. Android Developers, [Compose tooling](https://developer.android.com/develop/ui/compose/tooling).
15. Android Open Source Project, [Compose Preview architecture documentation](https://android.googlesource.com/platform/tools/adt/idea/%2Bshow/8b0e33a0edcd638883ca1da00a6bc4cb3bdb3fb4/compose-designer/docs/architecture.md).
