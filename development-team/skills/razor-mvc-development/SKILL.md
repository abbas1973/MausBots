---
name: razor-mvc-development
description: Develop and maintain ASP.NET Core MVC and Razor Pages applications. Identify whether MVC is used as an API-driven frontend or as a full-stack application with direct module access, and follow the corresponding architecture and project conventions.
---

# Razor MVC Development

## Purpose
Develop and maintain ASP.NET Core MVC and Razor Pages applications while respecting the existing architecture, project boundaries, and frontend implementation patterns.

This skill covers both API-driven MVC frontends and full-stack MVC applications. These patterns must be identified before implementation and must not be mixed.

## 1. Identify the Application Architecture

Before making changes, inspect the project structure, references, dependencies, controllers, services, and existing pages to determine which MVC architecture the project uses.

### Pattern A: MVC as an Independent Frontend

In this architecture, MVC is responsible only for generating and serving views. It does not directly access backend modules, domain entities, or application-layer functionality.

Typical characteristics:
- MVC controllers primarily return Views and provide the required initial page configuration.
- The frontend communicates with backend services through APIs.
- JavaScript or jQuery handles API requests and receives data.
- HTML is generated dynamically using the retrieved data.
- UI components such as DevExtreme DataGrid are initialized and rendered using JavaScript and dynamically loaded data.
- Frontend behavior, filtering, paging, editing, and other interactions are generally managed on the client side and through API calls.

Rules:
- Never introduce direct references to backend modules, entities, repositories, commands, or queries into this architecture.
- Do not bypass the API layer by accessing backend functionality directly.
- Follow the existing API client, authentication, request, and response-handling conventions.
- Keep API communication and page behavior in the appropriate JavaScript modules or existing frontend structure.
- Generate dynamic HTML and initialize UI components according to the existing implementation patterns.
- Avoid moving business logic into MVC controllers or Razor Views.

### Pattern B: MVC as a Full-Stack Application

In this architecture, the MVC application has access to backend modules and participates in both backend request handling and frontend rendering.

Typical characteristics:
- MVC controllers directly invoke application Commands and Queries.
- Controllers retrieve the required data and pass Models or ViewModels to Razor Views.
- Razor Views render the initial HTML using the supplied models.
- JavaScript manages page-specific interactions and dynamic behavior.
- Backend operations are handled through the existing module and application architecture.

Rules:
- Follow the project's established Command and Query invocation patterns.
- Use the existing application-layer functionality instead of duplicating business logic in controllers.
- Pass the required data to Views through the appropriate Model or ViewModel.
- Keep Razor Views focused on presentation.
- Use JavaScript for page interactions, dynamic updates, and client-side behavior.
- Do not introduce unnecessary API calls when the existing architecture expects controllers to invoke Commands and Queries directly.

## 2. Do Not Mix the Two Patterns

The two architectures have different responsibilities and dependency boundaries.

- Never assume that every MVC project has direct access to backend modules.
- Never assume that every MVC project must communicate with the backend through APIs.
- Do not introduce direct module access into an API-driven frontend.
- Do not unnecessarily convert a full-stack MVC application into an API-driven architecture.
- Preserve the existing architecture unless a change is explicitly requested and approved.
- If the architecture is unclear, inspect references and existing implementation patterns before proceeding.

## 3. MVC and Razor Development

- Follow existing Controller, Action, Routing, Model, and ViewModel conventions.
- Use Razor Views, Layouts, Partial Views, and ViewComponents where appropriate.
- Keep presentation logic separate from business logic.
- Avoid unnecessary duplication between Views and shared components.
- Follow existing validation, error-handling, and model-binding conventions.
- Respect the existing authentication, authorization, and antiforgery mechanisms.
- Do not introduce Blazor components, lifecycle methods, or Blazor-specific dependencies into MVC or Razor Pages projects.

## 4. JavaScript and Page Behavior

- Inspect the existing JavaScript structure before adding or modifying scripts.
- Follow the project's existing JavaScript and jQuery conventions.
- Keep page-specific behavior organized and maintainable.
- Avoid unnecessary global variables and duplicated event handlers.
- For API-driven MVC, follow the existing API communication and dynamic HTML generation patterns.
- For full-stack MVC, use JavaScript to manage page interactions and dynamic behavior without duplicating backend business logic.
- Follow existing DevExtreme initialization, data-source, and event-handling patterns when working with DevExtreme components.

## 5. Existing Project First

Before implementation:
- Inspect relevant controllers, views, models, JavaScript files, and shared components.
- Identify the actual MVC architecture used by the project.
- Read and follow `AGENTS.md` or `Agent.md` and relevant project documentation.
- Reuse existing helpers, services, components, and conventions.
- Avoid introducing new libraries, architectural patterns, or abstractions without a clear need.

## 6. Scope and Approval

- Implement only what is required by the task.
- Do not change architectural boundaries or shared frontend infrastructure without approval.
- Ask for approval before introducing major dependencies, replacing UI frameworks, or making broad changes to shared components.
- Do not modify unrelated pages or functionality.

## 7. Reporting

- Communicate in Persian.
- Keep progress updates short, normally one line.
- Do not explain routine implementation steps in detail.
- In the final report, briefly state what changed, relevant files or areas, and any important issues or tests.
- Do not claim that code was tested unless the corresponding tests or verification were actually performed.