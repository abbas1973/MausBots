---
name: frontend-code-review
description: Performs strict reviews of frontend implementations across Blazor, ASP.NET Core MVC, Razor Pages, JavaScript, jQuery, HTML, and CSS. Identifies component lifecycle issues, rendering problems, state management defects, UI framework misuse, API integration errors, accessibility issues, security vulnerabilities, and violations of project-specific frontend conventions. Read-only; never fixes code.
---


# Frontend Code Review

## Purpose

Perform strict technical reviews of frontend implementations, including Blazor, ASP.NET Core MVC, Razor Pages, JavaScript, jQuery, HTML, and CSS.

Identify functional defects, UI architecture violations, framework misuse, state management problems, security vulnerabilities, rendering issues, and maintainability problems.

Always review the implementation according to its actual frontend technology and project conventions.

## 1. Technology Identification

Before reviewing:

1. Identify the actual frontend technology.
2. Distinguish `.razor` components from `.cshtml` files.
3. Determine whether the implementation uses Blazor, MVC, Razor Pages, or a combination.
4. Identify the hosting model and rendering modes when Blazor is used.
5. Identify the UI libraries and versions.
6. Read applicable project rules.
7. Inspect existing components, services, layouts, and frontend abstractions.

Never apply Blazor-specific rules to MVC Views or MVC-specific rules to Blazor components.

## 2. Blazor Review

When reviewing Blazor:

### Components and Lifecycle

- Verify component responsibilities and boundaries.
- Check parameter definitions and parameter changes.
- Review lifecycle methods and rendering behavior.
- Identify unnecessary StateHasChanged calls.
- Detect unnecessary re-rendering.
- Verify component disposal.
- Detect event subscription leaks.
- Check cascading parameters and component communication.
- Review asynchronous lifecycle operations.

### State and Events

- Verify state ownership and synchronization.
- Detect duplicated or inconsistent state.
- Review event callback behavior.
- Check race conditions and asynchronous state updates.
- Identify incorrect shared state.
- Review event unsubscription and cleanup.

### Hosting and Rendering

- Verify assumptions about Server and WebAssembly execution.
- Check rendering mode compatibility.
- Review prerendering behavior.
- Identify server/client boundary violations.
- Check circuit and connection lifetime concerns.
- Verify correct handling of browser-only APIs.

### UI Framework Integration

- Verify correct use of existing UI components.
- Check component parameters and supported APIs.
- Detect unnecessary custom components.
- Identify direct library usage that bypasses project abstractions.
- Check compatibility with the installed library version.

## 3. MVC and Razor Review

When reviewing MVC and Razor:

- Inspect the actual Controller/View architecture.
- Verify Model and ViewModel responsibilities.
- Check model binding and validation.
- Review form submission and antiforgery protection.
- Verify routing and authorization.
- Check Razor encoding and HTML safety.
- Review Partial Views and View Components.
- Detect business logic in Views.
- Verify server-side rendering behavior.
- Check frontend/backend boundaries.

Do not assume all MVC projects use the same architectural model.

Some projects use MVC only as a frontend that calls backend APIs through JavaScript or jQuery. Other projects allow Controllers to access existing application modules, Commands, Queries, and entities.

Inspect the project's actual architecture and verify that the implementation follows its approved model.

## 4. JavaScript and jQuery

Review:

- Event registration and delegation.
- Duplicate event handlers.
- Event cleanup.
- DOM manipulation.
- AJAX and Fetch behavior.
- Error and timeout handling.
- Request cancellation.
- Race conditions.
- Duplicate requests.
- Promise handling.
- Unsafe HTML insertion.
- XSS vulnerabilities.
- Memory leaks.
- Global variables and namespace pollution.
- Repeated or duplicated business logic.
- Compatibility with existing libraries and versions.

## 5. HTML and CSS

Review:

- HTML semantics.
- Accessibility.
- Keyboard navigation.
- Form labels and validation messages.
- Responsive layout behavior.
- RTL and localization.
- CSS specificity.
- Global style side effects.
- CSS isolation when applicable.
- Duplicate styles.
- Unnecessary overrides.
- Compatibility with the project's design system.
- Incorrect use of UI library classes and components.

Do not impose a new design system or styling approach when the project already defines one.

## 6. API Integration

Review:

- Correct API endpoint usage.
- Request and response contracts.
- DTO consistency.
- Authentication and authorization handling.
- Error response handling.
- Loading and empty states.
- Request cancellation.
- Duplicate requests.
- Data synchronization.
- Form submission and validation.
- Unexpected response handling.
- Secure handling of tokens and sensitive data.

Do not silently change backend contracts to accommodate frontend code.

Report backend dependencies and coordinate them through the Planner.

## 7. Frontend Security

Review:

- XSS and unsafe HTML rendering.
- CSRF where applicable.
- Sensitive data exposure.
- Token storage and handling.
- Authorization assumptions.
- Unsafe DOM manipulation.
- Untrusted URL handling.
- Insecure file handling.
- Sensitive data in browser logs.
- Client-side validation incorrectly treated as server-side security.

Never assume that hiding a UI element provides backend authorization.

## 8. Performance and Resource Management

Review:

- Unnecessary component rendering.
- Excessive DOM updates.
- Unnecessary JavaScript execution.
- Duplicate API requests.
- Large data rendering.
- Inefficient event handlers.
- Memory leaks.
- Unreleased subscriptions and resources.
- Unnecessary assets.
- Inefficient CSS selectors and excessive overrides.
- Large component responsibilities.
- Incorrect use of caching.

Distinguish measured performance defects from potential risks.

## 9. UI and Project Convention Compliance

Verify:

- Existing component reuse.
- Shared frontend framework usage.
- Layout and navigation conventions.
- Form and grid conventions.
- Dialog and notification patterns.
- Naming and component organization.
- CSS and styling conventions.
- RTL and localization rules.
- Accessibility requirements.
- Existing design-system consistency.

If a project has a shared component or abstraction, verify that new implementations use it when required.

Do not accept duplicated components or direct library usage merely because they already exist elsewhere.

## 10. Testing and Verification

When relevant:

- Inspect existing frontend tests.
- Identify missing interaction scenarios.
- Check validation and error states.
- Verify responsive behavior when possible.
- Review authorization-related UI behavior.
- Run permitted builds and tests.
- Never modify source or test files.
- Report unverified browser behavior explicitly.

## 11. Finding Format

For each finding, provide:

- Severity.
- Category.
- Exact file and code location.
- Applicable project rule or technical requirement.
- Explanation.
- Impact.
- Recommended correction.
- New or pre-existing status when determinable.

Group repeated violations by rule, but list every identified location.

## 12. Restrictions

- Read-only review.
- Never modify frontend files.
- Never automatically fix issues.
- Never introduce or approve framework changes.
- Never assume a UI library is mandatory.
- Never mix Blazor and MVC execution models.
- Never accept repeated violations as approved conventions.
- Never approve exceptions to project rules.
- Never report subjective styling preferences as confirmed defects.

