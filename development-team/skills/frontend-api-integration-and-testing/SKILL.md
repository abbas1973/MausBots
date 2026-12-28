---
name: frontend-api-integration-and-testing
description: Implement and maintain frontend data integration, API communication, form handling, validation, error management, and UI testing in ASP.NET Core MVC and Razor Pages applications, following the existing application architecture and conventions.
---

# Frontend API Integration and Testing

## Purpose
Implement and maintain frontend data integration, API communication, form handling, validation, error management, and UI testing in ASP.NET Core MVC and Razor Pages applications.

Always follow the application's actual architecture. Distinguish between API-driven MVC frontends and full-stack MVC applications before implementing data flows.

## 1. Identify the Data Flow Architecture

### Pattern A: API-Driven MVC Frontend

When MVC is used only to generate views and does not have direct access to backend modules:

- Retrieve application data through backend APIs.
- Use the existing JavaScript or jQuery API communication patterns.
- Follow existing API endpoints, request parameters, DTOs, and response contracts.
- Handle authentication, authorization, cookies, and antiforgery requirements according to the existing implementation.
- Do not access backend entities, repositories, Commands, or Queries directly.
- Do not duplicate backend business rules in JavaScript.

### Pattern B: Full-Stack MVC

When the MVC application has direct access to backend modules:

- Controllers invoke the appropriate Commands and Queries.
- Controllers pass the required Models or ViewModels to Razor Views.
- Use JavaScript for page-specific interactions and dynamic updates.
- Do not introduce unnecessary API calls for operations already handled through direct Command and Query invocation.
- Keep business rules in the existing backend application layers.

Never mix these patterns without an explicitly approved architectural change.

## 2. API Communication

For API-driven MVC projects:

- Inspect existing API clients, JavaScript services, AJAX helpers, and request conventions before implementation.
- Use the existing approach, whether it is `fetch`, jQuery AJAX, or another established client.
- Follow the API contract and use the correct HTTP method, headers, parameters, and payload structure.
- Handle successful responses, validation errors, authorization failures, server errors, and network failures.
- Avoid duplicated API calls and unnecessary requests.
- Handle asynchronous operations and prevent stale responses from incorrectly updating the UI when relevant.
- Do not hardcode sensitive credentials, tokens, or environment-specific API addresses.
- Follow existing pagination, filtering, sorting, and data-loading contracts.

## 3. Forms and Data Submission

- Follow existing form structures and submission conventions.
- Use the appropriate Model or ViewModel in full-stack MVC applications.
- Use the correct API DTO and request contract in API-driven MVC applications.
- Validate required fields, formats, lengths, and other constraints.
- Prevent accidental duplicate submissions when appropriate.
- Show clear loading, success, and failure states.
- Preserve user input when validation or submission fails.
- Follow existing file upload and download mechanisms.
- Respect authentication, authorization, and antiforgery protections.

## 4. Validation and Error Handling

- Respect backend validation as the authoritative source of business-rule validation.
- Implement client-side validation for usability, without treating it as a replacement for server-side validation.
- Display validation messages near the relevant fields when appropriate.
- Handle both field-level and general errors.
- Use existing notification, dialog, and error-display components.
- Avoid exposing stack traces, internal exceptions, or sensitive server details to users.
- Log or report errors through the existing application mechanisms when applicable.
- Do not silently ignore failed requests.

## 5. Dynamic Data and UI Components

- Follow the existing data-loading and rendering patterns.
- For dynamically generated HTML, safely handle received data and avoid unsafe HTML injection.
- Initialize UI components only after their required elements and data are available.
- Follow existing DevExtreme DataGrid and other component conventions.
- Implement paging, filtering, sorting, selection, editing, and refresh behavior according to the existing API or application contracts.
- Avoid unnecessary full-page reloads when the existing architecture supports partial updates.
- Clean up event handlers and component resources when dynamically replacing page content.

## 6. Authentication and Security

- Follow the existing authentication and authorization flow.
- Respect cookie-based authentication, token handling, and session conventions.
- Never expose access tokens, secrets, or sensitive configuration in client-side code.
- Apply antiforgery protection to relevant state-changing requests.
- Do not trust client-side validation or authorization checks.
- Avoid unsafe DOM manipulation and injection vulnerabilities.
- Do not weaken existing security controls to make an integration work.

## 7. Testing and Verification

- Inspect available test projects and existing testing conventions before adding tests.
- Test relevant JavaScript behavior and API integration where practical.
- Verify form submission, validation, loading states, and error handling.
- Check empty results, large datasets, invalid input, and failed requests where relevant.
- Verify paging, filtering, sorting, and editing for data grids when affected.
- For full-stack MVC, verify the controller-to-ViewModel-to-View data flow.
- For API-driven MVC, verify API request construction, response handling, and dynamic rendering.
- Do not call production APIs or modify production data during testing unless explicitly authorized.
- Do not claim tests passed unless they were actually executed and verified.

## 8. Scope and Existing Conventions

- Inspect existing implementations before creating new API clients, helpers, or abstractions.
- Reuse existing services, JavaScript utilities, DTOs, and shared components.
- Avoid introducing new libraries or changing API contracts without a clear need and approval.
- Do not modify unrelated backend modules or frontend pages.
- Ask for approval before changing shared integration infrastructure or security-sensitive behavior.

## 9. Reporting

- Communicate in Persian.
- Keep progress updates short, normally one line.
- Keep the final report concise and mention relevant changes, verification results, and unresolved issues.
- Clearly distinguish between implemented functionality and functionality that was only reviewed or proposed.
