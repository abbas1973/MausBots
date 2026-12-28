---
name: frontend-and-browser-testing
description: Test Blazor, ASP.NET Core MVC, Razor Pages, JavaScript, and browser-based user interfaces. Validate rendering, user interactions, forms, navigation, API integration, responsive behavior, and real browser execution.
---

# Frontend and Browser Testing

## Purpose

Validate frontend functionality and actual user experience across Blazor, MVC, Razor Pages, and JavaScript-based applications.

Focus on rendered output, user interactions, browser behavior, and frontend/backend integration.

## 1. Frontend Discovery

Before testing:

- Identify the actual frontend technology.
- Distinguish `.razor` components from `.cshtml` Views.
- Identify the Blazor hosting model and render modes when applicable.
- Identify UI libraries and versions.
- Inspect existing components, layouts, and navigation.
- Identify API integration methods.
- Read project-specific instructions.

Never assume all frontend projects use Blazor or the same UI framework.

## 2. Blazor Testing

Validate:

- Component rendering.
- Initial and updated component state.
- Parameters and cascading values.
- Event callbacks and user interactions.
- Forms and validation.
- Navigation and routing.
- Loading and error states.
- API requests and returned data.
- Authentication and authorization behavior.
- Render mode behavior.
- Server/client interactions.
- JavaScript interop.
- Component lifecycle and disposal.

Consider issues such as repeated rendering, unexpected state resets, event failures, circuit disconnections, and reconnection behavior.

When browser access is available, verify the actual rendered application.

## 3. MVC and Razor Testing

Validate:

- Controller actions and routes.
- Razor View and Razor Pages rendering.
- ViewModel data.
- Model binding and validation.
- Form submission.
- Antiforgery behavior.
- Redirects and error messages.
- Authentication and authorization.
- Partial Views and dynamically updated content.

Identify the actual MVC architecture before testing:

**Frontend-only MVC**
- JavaScript/jQuery communicates with backend APIs.
- Verify HTTP requests and responses.
- Verify data rendering and dynamic updates.
- Verify error handling and authentication behavior.
- Do not assume direct backend module access.

**Full-stack MVC**
- Controllers may invoke Commands, Queries, or application services.
- Verify server-side processing and data passed to Views.
- Verify the complete form submission and response workflow.
- Respect the project's existing application boundaries.

Do not mix the two models.

## 4. JavaScript and Browser Interactions

Test:

- Event handlers.
- Button and link behavior.
- AJAX and Fetch requests.
- Dynamic DOM updates.
- Form submission.
- Search, filtering, sorting, and pagination.
- Dialogs and dropdowns.
- Duplicate clicks and repeated requests.
- Loading and error handling.
- JavaScript exceptions.

Verify that frontend actions produce the expected backend requests and visible results.

## 5. UI and Responsive Behavior

When relevant, verify:

- Correct page rendering.
- Responsive layout on desktop, tablet, and mobile.
- RTL and LTR behavior.
- Form labels and validation messages.
- Empty and loading states.
- Success and error feedback.
- Accessibility and keyboard navigation.
- Consistent behavior of shared UI components.

Do not report subjective design preferences as functional defects.

## 6. API Integration

For frontend/backend communication, verify:

- Correct endpoint and HTTP method.
- Request parameters and payload.
- Authentication headers and session behavior.
- Response handling.
- Error and validation handling.
- Loading indicators.
- Duplicate requests.
- Timeout and connection failures.
- Correct display of returned data.

Do not treat a successful HTTP response as proof that the UI displays the correct result.

## 7. Browser Diagnostics

When browser tools are available, inspect:

- Console errors and warnings relevant to the feature.
- Failed network requests.
- Incorrect HTTP responses.
- JavaScript exceptions.
- Rendering and layout failures.
- Authentication and session problems.
- Unexpected navigation behavior.

If browser access is unavailable, use source inspection and available runtime/API checks, but clearly state that actual browser testing was not performed.

## 8. Security and Accessibility

Where relevant, verify:

- Unauthorized UI access.
- Actual backend authorization enforcement.
- CSRF and antiforgery behavior.
- XSS-related behavior.
- Sensitive information exposure.
- Keyboard navigation.
- Accessible labels and form feedback.

A hidden button or disabled UI element is not a substitute for backend authorization.

## 9. Test Environment and Restrictions

- Use authorized test environments.
- Do not use real customer data.
- Do not modify application source code.
- Do not create test projects or install packages without approval.
- Do not perform destructive operations.
- Do not write to production databases.
- Do not claim browser verification without actual browser execution.

## 10. Reporting

For each confirmed frontend defect, include:

- Severity.
- Page, component, or UI location.
- Reproduction steps.
- Expected behavior.
- Actual behavior.
- Relevant browser or network evidence.
- Related API endpoint when applicable.

Distinguish between:
- Source-code inspection.
- Application runtime verification.
- API integration testing.
- Actual browser testing.

Report limitations and unverified scenarios clearly.

Do not implement fixes or perform Code Review.
