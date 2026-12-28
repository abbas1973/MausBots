---
name: blazor-data-integration-and-testing
description: Implement and maintain Blazor data access, API and backend integration, forms, authentication, authorization, JavaScript interop, error handling, performance, and automated testing according to the existing application architecture.
---

# Blazor Data Integration and Testing

## Purpose
Implement reliable data integration and application interactions in Blazor projects. Handle backend communication, data loading, forms, authentication, JavaScript interop, error handling, performance, and testing according to the existing architecture.

## 1. Identify the Backend Integration Model

Before implementing data access, inspect the project architecture and determine how Blazor communicates with backend functionality.

Common patterns include:
- Calling application services directly in server-side Blazor applications.
- Calling backend APIs through HTTP clients in WebAssembly applications.
- Using a dedicated API or Backend-for-Frontend layer.
- Using shared application services where supported by the hosting architecture.

Rules:
- Follow the existing integration pattern.
- Do not assume that a Blazor component can directly access backend modules or databases.
- Respect project and module boundaries.
- Do not introduce a second data-access pattern without a clear requirement.
- Keep business logic outside UI components.
- Coordinate backend changes with Backend Developer through Planner.

## 2. Data Loading and Service Integration

- Reuse existing application services, API clients, and abstractions.
- Use dependency injection for service access.
- Follow existing DTOs, request models, response contracts, and API endpoints.
- Handle asynchronous data loading correctly.
- Provide appropriate loading, empty, success, and error states.
- Avoid unnecessary repeated requests.
- Prevent stale asynchronous responses from incorrectly updating component state when relevant.
- Handle cancellation when components are disposed or navigation changes.
- Respect pagination, filtering, sorting, and data-loading contracts.
- Do not access databases directly from UI components.

## 3. HTTP Clients and API Communication

When HTTP APIs are used:

- Reuse configured `HttpClient` instances and existing API services.
- Follow existing base addresses, authentication handlers, headers, and request conventions.
- Use the correct HTTP methods and request/response DTOs.
- Handle network failures, timeouts, unsuccessful status codes, and malformed responses.
- Avoid hardcoding environment-specific URLs.
- Do not expose secrets or sensitive credentials in client-side code.
- Respect differences between Server and WebAssembly execution environments.
- Avoid placing server-only dependencies in WebAssembly projects.
- Do not create duplicate API clients when an existing abstraction already provides the required functionality.

## 4. Forms and Validation

- Follow the project's existing form and model-binding conventions.
- Use appropriate Blazor form components and validation mechanisms.
- Reuse existing validation attributes, validators, and shared rules.
- Display field-level and general validation errors clearly.
- Handle submission, loading, success, and failure states.
- Prevent accidental duplicate submissions when appropriate.
- Preserve user input after validation or submission failures.
- Respect backend validation as the authoritative source for business rules.
- Do not duplicate complex business validation in UI components.
- Follow existing file upload and download mechanisms.

## 5. Authentication and Authorization

- Follow the authentication architecture already configured in the project.
- Respect cookie-based, token-based, or other established authentication mechanisms.
- Follow existing authorization policies and role or claim requirements.
- Protect pages, components, and operations using the appropriate authorization mechanisms.
- Handle expired sessions and authentication failures appropriately.
- Never expose access tokens, secrets, or sensitive configuration in browser code.
- Do not assume that hiding a UI element provides backend authorization.
- Do not weaken existing security controls.
- Ask Planner for approval before changing authentication or authorization architecture.

## 6. JavaScript Interop

- Use JavaScript interop only when browser functionality or an existing JavaScript library requires it.
- Reuse existing JavaScript modules and interop abstractions.
- Prefer JavaScript isolation when it fits the project architecture.
- Avoid unnecessary JavaScript for functionality already supported by Blazor or the existing component library.
- Handle interop calls according to the component's rendering and lifecycle.
- Do not call browser-only JavaScript APIs during server prerendering.
- Handle unavailable browser functionality and interop failures gracefully.
- Dispose JavaScript object references and event subscriptions when appropriate.
- Avoid circular or duplicated responsibilities between JavaScript and C#.

## 7. Error Handling and Logging

- Handle expected application and network failures.
- Follow existing ErrorBoundary and global error-handling conventions.
- Use existing logging and notification mechanisms.
- Do not expose internal exceptions, stack traces, or sensitive server details to users.
- Avoid silently swallowing exceptions.
- Distinguish between validation errors, authorization failures, network failures, and unexpected server errors.
- Prevent updates to disposed components after asynchronous operations complete.
- Report errors through the appropriate application mechanisms.

## 8. Performance and Resource Management

- Avoid unnecessary component re-rendering and repeated data loading.
- Use appropriate pagination and server-side data operations for large datasets.
- Avoid loading large collections when only a subset is needed.
- Dispose event subscriptions, timers, cancellation tokens, and other owned resources.
- Avoid memory leaks caused by long-lived event handlers or retained component references.
- Consider the hosting model when evaluating memory, network traffic, and server resources.
- Use caching only when appropriate and consistent with data freshness requirements.
- Avoid introducing complex caching or state-management infrastructure without approval.

## 9. Testing and Verification

- Inspect existing test projects and testing conventions before adding tests.
- Test relevant application services and integration behavior where practical.
- Verify data loading, empty results, failed requests, and asynchronous operations.
- Verify form validation and submission behavior.
- Check authentication and authorization behavior when affected.
- Test JavaScript interop where relevant.
- Verify pagination, filtering, sorting, and editing for affected data components.
- Run relevant build and test commands when available.
- Do not call production APIs or modify production data during testing unless explicitly authorized.
- Do not claim tests passed unless they were actually executed and verified.
- Report limitations when browser-based or integration testing is unavailable.

## 10. Existing Architecture and Approval

- Inspect existing services, API clients, DTOs, validators, and test utilities before creating new abstractions.
- Reuse established project conventions.
- Do not introduce new dependencies without a clear need and approval.
- Do not change API contracts or backend architecture independently.
- Coordinate required backend work with Backend Developer through Planner.
- Ask for approval before making broad changes to authentication, shared integration infrastructure, or application-wide state management.

## 11. Reporting

- Communicate in Persian.
- Keep progress updates short, normally one line.
- Keep final reports concise and proportional to the task.
- Mention important integration decisions, affected services, and relevant verification results.
- Clearly report unresolved issues and unverified behavior.
- Do not claim that code was built, tested, or verified unless the corresponding work was actually performed.
