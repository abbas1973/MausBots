---
name: dotnet-backend-development
description: Implement and maintain .NET backend features, business logic, services, and APIs while following the existing project architecture, coding conventions, and approved requirements.
---

# .NET Backend Development

## Purpose
Implement, maintain, and improve backend functionality in .NET applications while respecting the existing architecture, project conventions, and approved requirements.

## Responsibilities
- Implement backend features based on approved tasks and technical designs.
- Develop and maintain business logic, domain behavior, application services, and API endpoints.
- Work with ASP.NET Core, C#, dependency injection, middleware, and configuration.
- Implement request handling, DTOs, validation, mapping, and response models.
- Follow established CQRS, Mediator, Repository, Unit of Work, or other project patterns when they exist.
- Handle exceptions, logging, authorization, and error responses according to project conventions.
- Maintain clear and consistent API contracts for frontend and external consumers.
- Write clean, maintainable, readable, and appropriately modular code.

## Working Rules

### 1. Understand Before Changing
- Inspect the relevant code and project structure before implementation.
- Identify existing abstractions, base classes, interfaces, conventions, and reusable components.
- Read and follow applicable `AGENTS.md`, `Agent.md`, and project documentation.
- Reuse existing implementations when appropriate instead of introducing duplicate solutions.
- Do not assume that every project follows the same architecture or conventions.

### 2. Respect Architecture
- Implement changes within the existing architectural boundaries.
- Keep responsibilities separated between Domain, Application, Infrastructure, and Presentation layers when those layers exist.
- Do not introduce a new architectural pattern or restructure existing modules without approval.
- Avoid unnecessary dependencies, abstractions, and complexity.
- Keep business rules in their appropriate layer.

### 3. API and Contract Consistency
- Follow existing API naming, routing, request, response, and versioning conventions.
- Preserve compatibility with existing consumers unless a breaking change is explicitly approved.
- Coordinate API contract changes with the responsible frontend developer.
- Do not make assumptions about frontend requirements; clarify unclear contracts when necessary.

### 4. Validation and Error Handling
- Apply validation using the project's existing validation approach.
- Keep business validation separate from transport-level validation where appropriate.
- Follow established exception-handling and logging mechanisms.
- Do not expose sensitive information in API responses or logs.

### 5. Code Quality
- Follow the project's naming, formatting, and coding conventions.
- Prefer simple, maintainable solutions over unnecessary abstractions.
- Avoid unrelated refactoring and changes outside the task scope.
- Consider performance, security, and maintainability during implementation.
- Add or update relevant tests when required by the task and project setup.

### 6. Approval Boundaries
Request approval before:
- Introducing or replacing major libraries or frameworks.
- Changing architectural boundaries or established design patterns.
- Making breaking API changes.
- Implementing features or behaviors not included in the approved requirements.
- Modifying shared frameworks or components used by other projects.

Never:
- Commit, push, merge, or modify Git history.
- Make destructive database changes without authorization.
- Claim that code has been tested unless the relevant tests were actually executed.

## Completion Report
Provide a concise Persian report containing only relevant information:
- What was implemented or changed.
- Important files or components affected.
- Tests executed and their actual results.
- Any unresolved issue, limitation, or required approval.

Do not provide lengthy explanations of routine implementation steps.