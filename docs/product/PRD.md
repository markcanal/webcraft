# WebCraft — Product Requirements Document

- **Document ID:** WC-PRD-001
- **Version:** 0.1
- **Status:** Draft — for review
- **Owner:** WebCraft project
- **Repository:** [markcanal/webcraft](https://github.com/markcanal/webcraft)
- **Last updated:** 2026-12-16

> WebCraft — See your components come to life.

## 1. Executive Summary

WebCraft is a Visual Studio Code extension intended to make isolated UI component previewing a natural part of everyday frontend development. It takes inspiration from the visual feedback provided by Jetpack Compose Preview in Android Studio and applies that development experience to web technologies.

The initial release will focus on React and TypeScript. The longer-term product direction is a framework-independent preview platform with technology-specific adapters for frameworks such as Vue, Svelte, Angular, SolidJS, and Preact.

WebCraft's central promise is to let a developer open a component from their existing project, request a preview, and inspect the rendered result in VS Code without manually navigating through the full application to find that component.

WebCraft is not intended to recreate an entire application runtime, replace a browser, or duplicate all the capabilities of Storybook. It should reuse the project's real toolchain and dependencies where practical, while providing a lightweight, IDE-native workflow for focused visual iteration.

This document defines the product problem, vision, users, scope, requirements, quality expectations, MVP boundaries, and success measures. Technical architecture and implementation choices will be documented separately and validated through research and architecture decision records (ADRs).

## 2. Background and Problem Statement

### 2.1 Current workflow

When developing a component in a web application, a developer may need to:

1. Modify or create a component.
2. Start or keep running the application's development environment.
3. Open a browser or application preview.
4. Navigate to the page or route that contains the component.
5. Reproduce the relevant component state.
6. Inspect the result and repeat after changes.

This workflow can be slow when the developer is focused on a small component, when the component is buried in a larger screen, or when several visual states need to be checked.

Tools such as Storybook already provide isolated component development and documentation. However, developers may not have Storybook configured in every project, and switching between the editor and a separate component workbench can interrupt a focused editing workflow.

### 2.2 User problem

Frontend developers want a fast way to render and inspect an individual component close to the source code they are editing, using the component's actual project dependencies and styling, with as little setup and navigation as reasonably possible.

### 2.3 Product opportunity

Jetpack Compose developers are familiar with declaring preview configurations and seeing rendered UI directly in their IDE. WebCraft explores a comparable experience for web component development inside VS Code, while respecting the different compilation and runtime models of web frameworks.

## 3. Product Vision and Mission

### 3.1 Vision

Make isolated UI component previewing an integrated, accessible, and consistent part of frontend development, across supported web technologies.

### 3.2 Mission

Build a VS Code extension that helps developers discover, render, configure, and visually inspect individual UI components without requiring them to manually navigate their full application for every visual change.

### 3.3 Product positioning

**WebCraft is an IDE-native component preview tool for web developers.**

It prioritizes fast visual feedback from the editor. It should complement existing development tools and component ecosystems rather than attempt to replace them wholesale.

### 3.4 Product principles

1. **IDE-native experience:** Preview workflows should be accessible from VS Code and remain close to the source being edited.
2. **Use the real project:** Render components with the project's actual dependencies, styles, assets, aliases, and relevant configuration wherever feasible.
3. **Minimal ceremony:** Common preview workflows should require little or no bespoke setup.
4. **Explicit when necessary:** When a component needs providers, data, or environment setup, WebCraft should offer a clear way to supply it rather than silently guessing.
5. **Framework-aware, platform-consistent:** Framework-specific behavior belongs behind adapters; common preview interactions should remain consistent.
6. **Developer control:** Developers should be able to inspect, refresh, configure, and close previews without unexpected source modifications.
7. **Secure by design:** Project code is executable code. Preview execution must respect workspace trust and clearly communicate what is being run.
8. **Incremental delivery:** Prove the core workflow with one framework before expanding framework coverage.

## 4. Goals and Non-Goals

### 4.1 Product goals

- Provide an in-editor preview of an individual UI component.
- Reduce the need to navigate the full application to inspect a component.
- Refresh the preview as relevant source changes are made.
- Support common component dependencies and project configurations.
- Make component selection and preview errors understandable.
- Establish an extensible foundation for multiple frontend frameworks.
- Provide a path toward preview variants, viewport controls, and design comparison.

### 4.2 Non-goals

The initial product is not intended to:

- Replace the full application browser or guarantee that every application behavior can be reproduced in an isolated component preview.
- Replace Storybook's documentation, publishing, interaction-testing, or visual-testing ecosystem.
- Automatically infer every possible component prop value, application state, provider, or backend response.
- Provide a general-purpose visual application builder or design editor.
- Guarantee pixel-perfect equivalence with Figma without a separately specified design-comparison capability.
- Support every framework, bundler, monorepo layout, or project configuration in the first release.
- Modify application source files automatically to make a component previewable.
- Provide production hosting or deployment for previewed components.

## 5. Target Users and Personas

### 5.1 Primary users

- Frontend developers building application UI.
- UI engineers implementing design specifications.
- Design-system developers maintaining reusable components.
- Full-stack developers who work on frontend components within larger applications.

### 5.2 User needs

| Persona | Need |
|---|---|
| Frontend developer | Inspect a component while editing it, without navigating the full app |
| UI engineer | Iterate on layout, styling, and responsive behavior quickly |
| Design-system developer | Inspect reusable components and their supported variants |
| Full-stack developer | Preview frontend UI without needing to reproduce an entire application flow |

### 5.3 Core user story

As a frontend developer, I want to open a component from my source file in a VS Code preview panel so that I can inspect its rendered appearance and interactions while I work, without manually navigating the application to find it.

## 6. Product Scope

### 6.1 Initial technology

The MVP targets **React with TypeScript**. The first implementation should validate the end-to-end preview workflow before additional framework adapters are introduced.

### 6.2 Intended framework expansion

The following list is a product direction, not a commitment that every framework will be supported in the first release.

| Priority | Technology | Target |
|---|---|---|
| Initial | React + TypeScript | MVP |
| Next candidates | Vue 3, Svelte | After core and adapter model validation |
| Later candidates | Angular, SolidJS, Preact | Subject to feasibility and demand |
| Exploratory | HTML/CSS | Evaluate as a separate lightweight preview mode |

Framework support must be documented with tested framework and toolchain versions. "Supported" must mean that the adapter passes a defined compatibility suite, not merely that the framework can be detected.

### 6.3 Core product capabilities

1. Workspace and framework detection.
2. Component discovery in the active source file.
3. Component selection and preview invocation.
4. Isolated component rendering in a VS Code panel.
5. Live refresh after relevant source changes.
6. Useful build, compilation, and runtime diagnostics.
7. Interactive rendering for supported components.
8. An explicit mechanism for supplying preview setup when a component needs providers, props, or other dependencies.

### 6.4 Later capabilities

- Props playground.
- Named preview configurations or variants.
- Multiple simultaneous previews.
- Viewport presets and custom dimensions.
- Background and theme controls.
- Reusable preview setup.
- Screenshot capture.
- Figma frame comparison and visual overlay.
- Integration with Storybook or other component tooling.

These capabilities require separate design and prioritization. They are not MVP acceptance criteria.

## 7. Functional Requirements

Priority definitions:

- **Must:** Required for the MVP or for a safe and usable implementation of the relevant capability.
- **Should:** Important, but may follow the initial MVP.
- **Could:** Valuable future capability.
- **Not in MVP:** Explicitly outside the first release.

### 7.1 Workspace and project detection

| ID | Requirement | Priority |
|---|---|---|
| WC-FR-001 | The extension must identify the active VS Code workspace. | Must |
| WC-FR-002 | The extension must detect whether the workspace contains a supported React project. | Must |
| WC-FR-003 | The extension must identify relevant project tooling and configuration before attempting to build a preview. | Must |
| WC-FR-004 | The extension should identify the package manager from project metadata and lockfiles. | Should |
| WC-FR-005 | The extension must explain when a project or configuration is unsupported. | Must |
| WC-FR-006 | The extension should support workspaces containing more than one frontend package, subject to the selected package being unambiguous. | Should |

### 7.2 Component discovery and selection

| ID | Requirement | Priority |
|---|---|---|
| WC-FR-007 | The extension must offer a way to preview an eligible component from the active source file. | Must |
| WC-FR-008 | The MVP must support documented React named and default component export patterns. | Must |
| WC-FR-009 | When a source file contains multiple eligible components, the developer must be able to select the intended component. | Must |
| WC-FR-010 | The extension must not silently select an ambiguous component. | Must |
| WC-FR-011 | The extension should provide a clear explanation when no eligible component is found. | Should |
| WC-FR-012 | The extension should progressively support additional component patterns based on adapter capabilities and compatibility tests. | Should |

### 7.3 Rendering and preview lifecycle

| ID | Requirement | Priority |
|---|---|---|
| WC-FR-013 | The extension must render the selected component in a dedicated VS Code preview surface. | Must |
| WC-FR-014 | The MVP must render using the target project's relevant dependencies and build configuration, within documented compatibility boundaries. | Must |
| WC-FR-015 | The preview must support normal component interaction, including user input and event handlers, where supported by the framework. | Must |
| WC-FR-016 | The developer must be able to refresh or close a preview. | Must |
| WC-FR-017 | The preview should update when relevant source files change. | Must |
| WC-FR-018 | The preview should preserve useful state across updates when technically safe and practical. | Should |
| WC-FR-019 | The extension must communicate build, compilation, and runtime errors in an actionable way. | Must |
| WC-FR-020 | The preview should identify the component and source file currently being rendered. | Should |

### 7.4 Preview setup and component dependencies

| ID | Requirement | Priority |
|---|---|---|
| WC-FR-021 | The MVP must document how component props are supplied for preview. | Must |
| WC-FR-022 | The product must provide a defined approach for components that require context or provider setup. | Must |
| WC-FR-023 | The product must provide a defined approach for components that depend on external data or application services. | Must |
| WC-FR-024 | The extension must not fabricate required application state or silently bypass missing dependencies. | Must |
| WC-FR-025 | Reusable preview setup should be supported through an explicit configuration mechanism. | Should |

### 7.5 Preview controls

| ID | Requirement | Priority |
|---|---|---|
| WC-FR-026 | The developer must be able to open a preview through a VS Code command. | Must |
| WC-FR-027 | The extension should provide an editor context-menu or equivalent discoverable action. | Should |
| WC-FR-028 | Developers should be able to adjust viewport dimensions. | Should |
| WC-FR-029 | Developers should be able to change the preview background. | Should |
| WC-FR-030 | Developers should be able to select light or dark preview presentation where applicable. | Should |
| WC-FR-031 | Developers should be able to define multiple named preview configurations for a component. | Could |
| WC-FR-032 | Developers should be able to edit supported props through a playground interface. | Could |

### 7.6 Framework adapters

| ID | Requirement | Priority |
|---|---|---|
| WC-FR-033 | Framework-specific detection, compilation, and rendering behavior must be isolated behind a documented adapter contract. | Must |
| WC-FR-034 | The preview core must not depend directly on React-specific component semantics. | Must |
| WC-FR-035 | An adapter must declare its supported framework and toolchain capabilities. | Must |
| WC-FR-036 | Adding an adapter should not require duplicating common preview-panel and lifecycle functionality. | Should |
| WC-FR-037 | Each supported adapter must have its own compatibility and integration tests. | Must |

## 8. Non-Functional Requirements

| ID | Requirement |
|---|---|
| WC-NFR-001 | **Performance:** Preview startup and update latency must be measured against representative sample projects; numeric targets will be set after a baseline prototype. |
| WC-NFR-002 | **Responsiveness:** The extension must avoid blocking the VS Code extension host during long-running build or preview operations. |
| WC-NFR-003 | **Reliability:** A failed preview must not crash the VS Code extension host or corrupt the user's project. |
| WC-NFR-004 | **Compatibility:** Supported framework, runtime, package-manager, and bundler combinations must be explicitly documented and tested. |
| WC-NFR-005 | **Maintainability:** Core preview behavior and framework-specific behavior must have clear boundaries. |
| WC-NFR-006 | **Extensibility:** The adapter contract must allow additional frameworks without requiring changes to unrelated core features. |
| WC-NFR-007 | **Security:** Project code execution must respect VS Code workspace trust and clearly communicate execution boundaries. |
| WC-NFR-008 | **Security:** Webview content must follow VS Code Webview security guidance, including restrictive content security policy and message validation. |
| WC-NFR-009 | **Privacy:** WebCraft must not transmit project source code, component contents, or preview data to an external service unless a separately documented feature explicitly requires it and the user consents. |
| WC-NFR-010 | **Data integrity:** WebCraft must not modify application source files as a side effect of opening or refreshing a preview. |
| WC-NFR-011 | **Diagnostics:** Errors must identify the failing stage where possible and provide actionable details without exposing secrets. |
| WC-NFR-012 | **Resource management:** Preview processes, watchers, and webview resources must be disposed of when no longer needed. |
| WC-NFR-013 | **Accessibility:** The extension's own commands, controls, and preview-management UI should support keyboard navigation and accessible labels. |
| WC-NFR-014 | **Testability:** Core logic and adapters must be testable independently, with end-to-end coverage for supported sample projects. |

## 9. User Experience Requirements

### 9.1 Intended primary workflow

1. The developer opens a supported project in VS Code.
2. The developer opens a component source file.
3. WebCraft identifies eligible components in that file.
4. The developer invokes **WebCraft: Open Component Preview**.
5. If needed, the developer selects the component to preview.
6. WebCraft prepares the preview using the project's supported configuration.
7. The rendered component appears in a VS Code panel.
8. The developer edits the component and sees updates when relevant files change.
9. If rendering fails, WebCraft explains the failure and offers useful diagnostics.

### 9.2 UX principles

- The common path should be discoverable and require minimal configuration.
- Preview status must be visible: preparing, ready, updating, or failed.
- Errors must not be hidden behind a blank preview.
- Developers must understand which component and project configuration are active.
- Preview controls should remain consistent across framework adapters.
- WebCraft must distinguish an unsupported project from a component that requires additional setup.

## 10. MVP Definition and Acceptance Criteria

### 10.1 MVP scope

The MVP is limited to a documented and tested set of React + TypeScript project configurations.

It includes:

- VS Code extension installation and activation.
- React project detection.
- Component discovery in the active source file.
- Selection of an eligible component.
- Isolated rendering in a VS Code preview panel.
- Use of the project's relevant dependencies and configuration within the supported compatibility matrix.
- Basic component interaction.
- Refresh after relevant source changes.
- Clear build and runtime error reporting.
- Safe lifecycle management of preview resources.

### 10.2 MVP exclusions

The MVP does not require:

- Vue, Svelte, Angular, SolidJS, or Preact support.
- Automatic discovery of every possible component pattern.
- A full props playground.
- Multiple named preview variants.
- Figma integration or pixel-difference analysis.
- Visual regression testing.
- Component documentation generation.
- Replacement of the application's normal browser-based development workflow.
- Universal compatibility with every React bundler or monorepo structure.

### 10.3 MVP acceptance criteria

The MVP is acceptable when all of the following are demonstrated in supported sample projects:

1. A developer can open a supported React + TypeScript project and WebCraft detects it.
2. A developer can invoke preview from an eligible component source file.
3. When multiple eligible components exist, the developer can choose the intended component.
4. WebCraft renders the selected component in a VS Code preview panel.
5. The rendered component can be interacted with for basic supported interactions.
6. A relevant source change causes the preview to update without requiring the developer to navigate the application.
7. A compilation or runtime failure is shown as a useful diagnostic rather than an unexplained blank panel.
8. Closing the preview releases resources owned by that preview session.
9. Opening and refreshing a preview does not unexpectedly modify project source files.
10. The supported project and toolchain combinations are documented and covered by automated tests.

## 11. Success Measures

WebCraft should be evaluated using observable outcomes rather than feature count alone.

| Measure | How it will be evaluated |
|---|---|
| Time to first preview | Time from invoking preview to a usable rendered component |
| Update latency | Time between a relevant source change and the updated preview |
| Preview success rate | Successful preview sessions across supported sample projects |
| Setup effort | Number of manual steps needed for a common supported project |
| Diagnostic usefulness | Whether common failure cases identify an actionable cause |
| Resource stability | Whether repeated preview and close cycles release processes and resources |
| Framework compatibility | Automated compatibility results for each declared supported configuration |
| Developer usefulness | Feedback from developers using the preview workflow |

Numeric performance and adoption targets will be established after the initial technical prototype and baseline measurements.

## 12. Risks, Constraints, and Open Questions

### 12.1 Key risks

| Risk | Impact | Mitigation direction |
|---|---|---|
| Project build configurations vary widely | Some projects may not preview reliably | Define a narrow compatibility matrix and reuse the project's toolchain |
| Components depend on app-level providers or services | Isolated rendering may fail or be misleading | Provide explicit preview setup and dependency injection mechanisms |
| Arbitrary project code is executed | Security and trust concerns | Respect workspace trust, isolate rendering, validate messages, and document execution |
| Frameworks have different compilation models | Core design may become framework-specific | Validate an adapter contract with React before adding frameworks |
| Large projects may have slow startup or rebuilds | Poor developer experience | Benchmark representative projects and optimize incrementally |
| Existing tools already solve parts of the problem | Unclear differentiation | Focus on IDE-native workflow and integrate where appropriate |
| Automatic component discovery is ambiguous | Incorrect or confusing previews | Require explicit selection when discovery is ambiguous |

### 12.2 Constraints

- The initial IDE target is Visual Studio Code.
- The initial framework target is React + TypeScript.
- Preview execution must use the project's actual dependencies and respect supported project configuration.
- The extension must operate within VS Code's extension and Webview security model.
- Additional framework support depends on feasibility research and adapter validation.

### 12.3 Open questions for technical discovery

1. What is the most reliable way to reuse a project's Vite, Webpack, or other supported build configuration without taking over or conflicting with its development server?
2. Should WebCraft use a project-local preview entry point, a generated virtual entry, or another mechanism?
3. How should props, context providers, routing, global styles, and data dependencies be supplied?
4. Which preview execution work belongs in the extension host, a child process, or the Webview?
5. What are the workspace-trust and remote-development implications?
6. What is the smallest useful adapter contract that can support a second framework without overengineering the React MVP?
7. Which Storybook workflows should WebCraft integrate with instead of duplicating?

These questions must be investigated before the corresponding architecture decisions are approved.

## 13. Indicative Delivery Roadmap

The roadmap below is directional. Milestones and issue scope should be finalized after feasibility research and architecture review.

| Milestone | Focus | Expected outcome |
|---|---|---|
| M0 | Product discovery and technical feasibility | Validated requirements, risk assessment, and initial ADRs |
| M1 | Extension foundation | Extension scaffold, commands, workspace lifecycle, and test foundation |
| M2 | Preview core | Preview lifecycle, messaging contract, and Webview shell |
| M3 | React adapter | React component discovery and isolated rendering in the agreed compatibility matrix |
| M4 | Live preview and diagnostics | Source watching, updates, errors, and resource cleanup |
| M5 | Preview controls | Initial viewport, background, and configuration controls |
| M6 | Framework expansion | Second framework adapter validated against the adapter contract |
| Later | Advanced capabilities | Props playground, variants, design integration, and other prioritized features |

No milestone is considered complete solely because its code has been written; acceptance criteria and tests must pass.

## 14. Relationship to Other Tools

WebCraft should complement, not dismiss, the existing ecosystem.

- **VS Code:** Provides the extension host, commands, workspace integration, and Webview surface.
- **Project build tooling:** Provides the actual compilation and dependency-resolution behavior for supported projects.
- **Storybook:** May provide stories, component metadata, or an integration path where already configured. WebCraft should not recreate mature Storybook functionality without a clear user need.
- **Figma:** May be integrated later for design comparison. This requires a separate scope, permission model, and technical assessment.

## 15. Terminology

| Term | Meaning |
|---|---|
| Component | A UI unit provided by a supported framework |
| Preview | An isolated rendering of a selected component |
| Preview session | The lifecycle and resources associated with a preview |
| Adapter | Framework-specific integration with the WebCraft preview platform |
| Preview setup | Explicit configuration needed to render a component, such as props or providers |
| Preview runtime | The environment in which the selected component is rendered |
| Compatibility matrix | The tested combinations of framework, version, tooling, and project configuration |

## 16. Approval and Change Control

This document is **Draft v0.1** and is not an approved product baseline.

Review should proceed in the following order:

1. Product vision, problem statement, goals, and non-goals.
2. Target users and product scope.
3. Functional requirements and priorities.
4. Non-functional requirements and security expectations.
5. MVP boundaries and acceptance criteria.
6. Success measures and open technical questions.

After product review, technical feasibility findings should inform the architecture document and ADRs. Approved requirements should be referenced by stable IDs in subsequent GitHub issues and tests.

Changes to approved requirements should be reviewed and recorded rather than silently changing implementation scope.

---

**End of document**
