# WebCraft — Technical Architecture Document

- **Document ID:** WC-TAD-001
- **Version:** 0.1
- **Status:** Draft — for review
- **Owner:** WebCraft project
- **Date:** 2026-12-16
- **Related baselines:** WC-PRD-001 v0.1 (Approved); WC-TFA-001 v0.1 (Approved)

> WebCraft — See your components come to life.

## 1. Purpose and status

This document proposes a technical architecture for WebCraft, a Visual Studio Code extension for isolated UI component previewing. It translates the approved product requirements and feasibility findings into a candidate system structure, runtime model, component boundaries, security controls, and validation plan.

This is an architecture proposal, not an implementation record. Its architecture and technology choices remain unapproved until reviewed and, where appropriate, recorded in Architecture Decision Records (ADRs). Prototype evidence may require changes.

## 2. Architecture drivers

The architecture must support the following approved product requirements and feasibility findings:

- React + TypeScript is the initial product target.
- Previewing takes place in a dedicated VS Code surface.
- The host project's relevant dependencies, styles, assets, aliases, and supported build configuration should be reused.
- Previewing must not modify application source files.
- Component selection must be explicit when discovery is ambiguous.
- Props, providers, data, and application-specific setup must be supplied explicitly rather than guessed.
- Project-code execution must respect VS Code Workspace Trust.
- Build and runtime work must not block the extension host.
- Preview sessions, processes, watchers, and Webview resources must be cleaned up.
- The core should be separable from framework-specific behavior without prematurely freezing a generalized adapter API.

## 3. Scope and constraints

### 3.1 In scope

- VS Code desktop extension architecture.
- React + TypeScript as the first adapter target.
- Workspace/package detection and supported-project validation.
- Candidate component discovery and explicit selection.
- Preview session creation, rendering, refresh, diagnostics, and cleanup.
- Explicit preview setup for props and provider wrappers.
- Secure communication between the extension host and preview Webview.
- A constrained compatibility matrix validated through representative sample projects.

### 3.2 Out of scope

- Production hosting or deployment.
- Replacing Storybook or recreating its full ecosystem.
- Automatic inference of arbitrary props, providers, backend responses, or application state.
- Figma integration and visual-difference analysis.
- Commitment to Vue, Svelte, Angular, SolidJS, Preact, Webpack, or VS Code Web support.
- A finalized public extension API or third-party adapter SDK.
- Final minimum/maximum supported tool versions.

### 3.3 Constraints

Host-project configuration, plugins, component modules, and preview setup are executable project code. They must not be loaded before the workspace is trusted. WebCraft must not assume every React project has the same package layout, bundler, module system, or application bootstrap.

## 4. System context

WebCraft runs inside VS Code and works against a developer-selected workspace. It coordinates project analysis and preview execution, while the rendered component runs in a browser-based Webview.

External systems and dependencies:
- **VS Code extension host:** commands, workspace/editor APIs, Workspace Trust, Webview lifecycle, and URI handling.
- **Host project:** source files, package metadata, installed dependencies, build configuration, styles, assets, and optional WebCraft preview setup.
- **Host toolchain:** the supported project bundler and its plugins/configuration.
- **Operating system:** child process execution, filesystem access, ports, and process termination.

The initial architecture assumes local execution within supported VS Code desktop environments. Remote development behavior remains unvalidated. The MVP should not transmit project source code or preview data to an external service.

## 5. Proposed logical architecture

These are responsibility boundaries, not a finalized package layout or process topology.

| Component | Responsibilities |
|---|---|
| Extension entry and command layer | Activation, command registration, editor/workspace context, user-facing invocation |
| Workspace and project resolver | Identify workspace/package roots; inspect manifests and supported project configuration |
| Trust and capability gate | Check Workspace Trust and reject unsupported execution contexts |
| Framework adapter | Detect React projects, discover candidate exports, describe selected component and setup |
| Preview session manager | Create, identify, track, update, and dispose preview sessions |
| Preview process manager | Start, monitor, and stop preview tooling; collect readiness and process diagnostics |
| Bundler integration | Prepare preview entry, resolve host dependencies/configuration, serve assets and updates |
| Webview controller and shell | Present preview state, loading/error UI, viewport surface, and controls |
| Diagnostics service | Normalize discovery, process, build, and runtime failures |
| Preview setup resolver | Locate and validate explicit developer-authored setup inputs |

### 5.1 Separation principles

- Keep extension-host orchestration separate from project-code execution.
- Keep generic preview lifecycle separate from React-specific discovery and mounting.
- Keep Webview presentation separate from build/process management.
- Treat adapter boundaries as provisional until validated by a second framework or concrete extension requirement.
- Prefer explicit contracts and observable failure states over hidden inference.

## 6. Runtime and process model — proposed

The feasibility assessment recommends keeping VS Code extension-host responsibilities lightweight and running host-project build tooling in a managed child process. The Webview displays the rendered component using the browser runtime.

Candidate responsibilities:

1. **VS Code extension host:** command handling, trust checks, project resolution, session orchestration, Webview creation, and diagnostics coordination.
2. **Managed preview process:** host-project toolchain execution, preview-entry resolution, asset serving, and incremental updates.
3. **VS Code Webview:** browser execution of the selected component, user interaction, and presentation of preview state.

This process split is a proposal. Whether one process should serve a workspace, package, or individual preview session must be decided using prototype measurements and isolation requirements.

### 6.1 Session identity and lifecycle

Each preview session should have an opaque identifier generated by WebCraft. Session metadata should minimally identify the workspace/package context, source document, selected component/export, adapter, optional setup reference, process/Webview state, and diagnostic correlation context. Do not place secrets or unnecessary source contents in session metadata or logs.

Provisional lifecycle states:

- created
- preparing
- starting
- ready
- updating
- failed
- disposing
- disposed

The session manager should reject or normalize invalid transitions. Disposal must be idempotent and should release all resources owned by the session.

## 7. Proposed preview workflow

1. The developer invokes the preview command from a supported source file.
2. The extension verifies that a workspace is open and trusted.
3. The project resolver identifies the applicable package root and checks the supported project/toolchain matrix.
4. The React adapter analyzes the active document and returns eligible component candidates.
5. If multiple candidates exist, WebCraft asks the developer to select one; it must not silently guess.
6. The developer supplies or selects explicit preview setup when required.
7. The session manager creates a session and asks the process manager to prepare the runtime.
8. The bundler integration resolves the selected component through a generated or virtual preview entry without editing application source files.
9. The Webview loads the preview surface and establishes a validated communication channel.
10. The preview reports readiness or a stage-specific diagnostic.
11. Relevant source/configuration changes trigger a controlled update or reload.
12. Closing the preview disposes the Webview, watchers, server, and child process owned by that session.

The exact invocation affordance (command, context menu, CodeLens, or combination) remains open.

## 8. Component discovery and preview setup

### 8.1 Discovery

The initial React adapter is expected to use TypeScript/JavaScript structural analysis to identify candidate component exports in the active file. Discovery finds candidates; it does not prove that an export can render successfully.

The MVP must document supported patterns, including named and default exports. Wrapped components, generic components, re-exports, higher-order components, and unusual module patterns require tests before support is claimed.

### 8.2 Preview descriptor — conceptual

The core may need a framework-neutral description of a selected preview. Candidate fields include schema version, adapter identifier, source URI and package context, component/export identifier, optional setup reference, and display label.

This is conceptual only. Do not freeze a public descriptor schema until the React prototype demonstrates which fields are needed.

### 8.3 Explicit setup

Components requiring props, context providers, theme setup, routing context, or data dependencies must use a developer-authored setup mechanism. The setup format, discovery rules, and execution semantics remain open.

WebCraft must explain missing setup requirements and must not fabricate values or silently bypass application dependencies.

## 9. Bundler and host-project integration — proposed

The feasibility assessment recommends a Vite-first React + TypeScript prototype. This is not an approved permanent compatibility policy.

The prototype should establish whether WebCraft can:
- load the host project's Vite configuration in the correct package context;
- reuse installed dependencies and project aliases;
- apply relevant CSS and asset handling;
- provide a preview entry without editing application source files;
- surface build errors and recover after source corrections;
- support incremental updates without leaking session resources.

A virtual module or plugin-provided entry is a candidate approach. The implementation must not overwrite or generate files inside application source directories as a side effect of preview invocation. Temporary artifacts and their cleanup location require explicit design.

If host configuration loading or dependency resolution proves unreliable, revisit the integration strategy before expanding scope.

## 10. Webview and communication boundary

The Webview is a security boundary, not a trusted extension-host UI document.

Proposed controls:
- restrictive Content Security Policy using VS Code-recommended mechanisms;
- minimal local resource roots;
- no unnecessary remote scripts or external resource dependencies;
- validation of message type, schema, size, and session identity on both sides;
- allowlisting of supported message operations;
- rejection of messages for unknown or disposed sessions;
- no process control, arbitrary filesystem access, or secrets exposed through Webview messages;
- VS Code-supported URI handling rather than assumptions about fixed localhost URLs.

The initial message protocol should be small and versioned. Candidate categories include readiness, preview status, diagnostics, reload/update notification, and user-requested preview controls. Exact schemas belong in implementation design after prototype work.

## 11. Security and privacy

### 11.1 Workspace Trust

Project configuration, plugins, component modules, and preview setup may execute arbitrary code. WebCraft must check Workspace Trust before such execution and clearly explain why trust is required. In Restricted Mode, preview execution must be blocked.

### 11.2 Process isolation

A child process improves responsiveness and provides a lifecycle boundary, but it is not a complete operating-system security sandbox. The implementation must document inherited permissions/environment, avoid unnecessary privileges, and ensure termination on disposal.

### 11.3 Secrets and environment

Do not copy the entire host environment into Webview content or diagnostics. Determine which variables the supported build process needs, keep them process-local where possible, redact sensitive values from logs, and prevent secrets from crossing the extension/Webview bridge.

### 11.4 Privacy

The MVP should operate locally and must not transmit source code, component contents, or preview data to an external service.

## 12. Diagnostics and failure handling

Diagnostics should identify the failing stage and provide a useful next action where possible:

- workspace/trust validation;
- project and package detection;
- component discovery/selection;
- preview setup resolution;
- process startup/readiness;
- bundler configuration and compilation;
- module/dependency resolution;
- Webview connection/runtime;
- update/reload;
- cleanup.

A blank Webview must not be the only indication of failure. Preserve useful logs while redacting secrets and avoid exposing raw environment values.

## 13. Resource lifecycle and reliability

The session manager should own cleanup of all resources created for a preview:
- Webview panel and message subscriptions;
- child process and process event handlers;
- local server and allocated port;
- file watchers;
- temporary files or generated artifacts;
- timers and readiness timeouts;
- session-specific diagnostics subscriptions.

Cleanup should be idempotent and triggered by preview close, workspace-folder removal, workspace change, extension deactivation, process failure, and startup timeout. The prototype must test close/reopen and failure-recovery paths.

## 14. Testing and validation strategy

| Layer | Focus | Evidence expected |
|---|---|---|
| Unit | Project detection, candidate selection, descriptor validation, session transitions, message validation | Deterministic tests for supported and rejected inputs |
| Adapter | React export discovery and preview-entry behavior | Fixtures for named/default exports and ambiguous files |
| Process integration | Startup, readiness, logs, termination, failure recovery | Child-process lifecycle tests |
| Webview integration | CSP, resource loading, message validation, status/diagnostics | Webview tests and manual security review |
| Sample-project integration | Dependencies, aliases, CSS, assets, interaction, provider setup | Clean-checkout sample-project results |
| End-to-end | Invoke preview, render, edit, recover from error, close | Reproducible VS Code test workflow |
| Security | Restricted Mode, untrusted workspace, message abuse, cleanup | Explicit negative tests and documented review |

The prototype exit criteria in WC-TFA-001 remain the minimum technical proof gates. Performance targets should be set only after startup, first-render, and update latency are measured on representative environments.

## 15. Compatibility strategy

The initial candidate target is VS Code desktop with React + TypeScript and a Vite-based project. This is a prototype scope recommendation, not a claim of current compatibility or an approved long-term limitation.

A compatibility claim must identify tested versions and project patterns. Unsupported configurations should fail with an understandable explanation rather than attempting an unbounded fallback.

Remote development, complex monorepos, alternate bundlers, and additional frameworks require separate validation before support is announced.

## 16. Open architecture questions

1. Should the preview process be scoped per workspace, package, or preview session?
2. Should Vite integration use a runtime plugin, generated configuration wrapper, or another mechanism?
3. How should WebCraft resolve the correct package root in multi-package workspaces?
4. What exact source/export patterns are supported by the first React adapter?
5. What is the preview setup file format and discovery convention?
6. How should required environment variables be selected and redacted?
7. Which URI/port strategy works for supported VS Code desktop environments?
8. Which changes should trigger HMR, full reload, or preview restart?
9. What minimum supported VS Code, Node.js, React, TypeScript, and Vite versions should be tested?
10. Which adapter abstractions are genuinely framework-independent, and which should remain React-specific?

Resolve these questions through prototype evidence, focused design review, and ADRs rather than assumption.

## 17. Proposed ADR register

These are candidate ADRs for review. Listing them does not mean their decisions are approved.

| Candidate | Decision topic | State |
|---|---|---|
| WC-ADR-001 | Preview execution process boundary and lifecycle scope | Open |
| WC-ADR-002 | Initial bundler integration strategy | Open |
| WC-ADR-003 | Webview preview surface and communication security | Open |
| WC-ADR-004 | Workspace Trust and project-code execution policy | Open |
| WC-ADR-005 | React component discovery and supported export patterns | Open |
| WC-ADR-006 | Explicit preview setup/configuration contract | Open |
| WC-ADR-007 | Preview session lifecycle and resource ownership | Open |

The final ADR list and numbering should be confirmed during architecture planning.

## 18. Approval boundary and next steps

WC-TAD-001 v0.1 is **Draft — for review**. It proposes a system structure and identifies unresolved decisions; it does not authorize implementation or establish approved architecture.

Review should focus on:
1. whether the logical component boundaries are appropriate;
2. whether the extension-host / child-process / Webview model is sufficiently justified;
3. whether security and lifecycle controls are complete;
4. which questions must be answered by prototype experiments;
5. which decisions should be separated into ADRs.

After review, revise this document and obtain explicit approval before treating it as the architecture baseline. Only then should architecture work be translated into implementation issues, keeping prototype proof tasks distinct from unvalidated assumptions.

---

## References

1. WebCraft, [Product Requirements Document (WC-PRD-001)](../product/PRD.md).
2. WebCraft, [Technical Feasibility Assessment (WC-TFA-001)](./technical-feasibility-assessment.md).
3. Microsoft, [VS Code Webview API](https://code.visualstudio.com/api/extension-guides/webview).
4. Microsoft, [VS Code Workspace Trust](https://code.visualstudio.com/api/extension-guides/workspace-trust).
5. Microsoft, [VS Code extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security).
6. React, [createRoot API](https://react.dev/reference/react-dom/client/createRoot).
7. Vite, [JavaScript API](https://vite.dev/guide/api-javascript.html).
8. TypeScript, [Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API).
