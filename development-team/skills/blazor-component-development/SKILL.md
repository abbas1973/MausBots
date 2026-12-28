---
name: blazor-component-development
description: Develop and maintain Blazor components and applications, including component architecture, Razor syntax, lifecycle, rendering, render modes, dependency injection, and reusable component design, following the existing project structure and conventions.
---

# Blazor Component Development

## Purpose
Develop, maintain, and improve Blazor applications and reusable components while respecting the existing architecture, framework version, rendering model, and project conventions.

## 1. Inspect Before Implementation

Before making changes:
- Identify the Blazor hosting model and application type.
- Identify the .NET and Blazor versions.
- Determine whether the project uses Blazor Web App, Blazor Server, Blazor WebAssembly, or another supported hosting model.
- Inspect configured render modes, including Interactive Server, Interactive WebAssembly, and Interactive Auto when applicable.
- Inspect the component structure, shared layouts, routing, dependency injection, and project references.
- Read `AGENTS.md`, `Agent.md`, and relevant project documentation.
- Inspect existing components similar to the requested feature.

Never assume all Blazor projects use the same hosting model, render mode, or component architecture.

## 2. Component Design

- Build reusable components when they provide clear value.
- Keep components focused on a clear responsibility.
- Separate presentation, state management, and business logic appropriately.
- Use parameters for parent-to-child data flow.
- Use `EventCallback` for child-to-parent communication.
- Use cascading values only when they are appropriate for shared contextual data.
- Prefer composition over large components with many conditional branches.
- Avoid unnecessary component fragmentation.
- Follow existing naming, folder, and namespace conventions.
- Keep component APIs clear and predictable.

## 3. Razor Component Structure

- Follow valid Blazor Razor syntax.
- Use `.razor` files for Blazor components.
- Use code-behind files when they improve organization or follow existing conventions.
- Keep markup readable and avoid unnecessarily complex expressions.
- Use strongly typed parameters and models.
- Apply appropriate access modifiers and nullability.
- Avoid unnecessary use of `@ref`; prefer parameters and component communication patterns when possible.
- Do not confuse MVC/Razor Views (`.cshtml`) with Blazor components (`.razor`).

## 4. Component Lifecycle and Rendering

- Understand and use the appropriate lifecycle methods.
- Avoid unnecessary work in frequently invoked lifecycle methods.
- Handle asynchronous initialization correctly.
- Avoid starting duplicate asynchronous operations during repeated renders.
- Use `StateHasChanged` only when required; do not call it unnecessarily.
- Avoid rendering loops caused by state changes during rendering or lifecycle execution.
- Handle component disposal and cancellation of long-running operations.
- Dispose subscriptions, timers, event handlers, and other resources owned by components.
- Respect the rendering and synchronization behavior of the project's hosting model.

## 5. Render Modes and Interactivity

- Understand the render modes supported by the project's Blazor version.
- Follow the render mode configured for the relevant application or component.
- Respect the differences between static server rendering and interactive rendering.
- Consider prerendering behavior and component initialization when applicable.
- Do not assume browser-only APIs are available during server prerendering.
- Respect serialization and parameter constraints across interactive render boundaries.
- Avoid introducing additional render modes without a clear requirement.
- Do not change the application's global render mode without approval.

## 6. Dependency Injection and Services

- Use dependency injection for application services.
- Respect service lifetimes and the hosting model.
- Avoid injecting scoped services into singleton services.
- Do not create service instances manually when dependency injection is appropriate.
- Keep business logic in application services or backend layers rather than UI components.
- Follow existing service registration and module boundaries.
- Avoid placing infrastructure concerns directly in reusable UI components.

## 7. Error Handling and Resilience

- Handle expected failures gracefully.
- Follow existing ErrorBoundary and application-level error handling patterns.
- Avoid swallowing exceptions without appropriate handling or reporting.
- Provide useful feedback when component operations fail.
- Prevent disposed components from receiving updates from completed asynchronous operations.
- Respect cancellation and disposal when navigating away from a component.

## 8. Existing Project First

- Reuse existing components, services, abstractions, and framework utilities.
- Follow established project architecture instead of introducing a competing pattern.
- Do not add a new component library or state-management package without a clear need and approval.
- Avoid changing shared component APIs in ways that break existing consumers.
- Do not modify shared framework source code without explicit user approval.

## 9. Reporting

- Communicate in Persian.
- Keep progress updates short, normally one line.
- Keep final reports concise and proportional to the task.
- Mention important component, lifecycle, rendering, or architectural decisions only when useful.
- Report unresolved issues and unverified behavior accurately.
