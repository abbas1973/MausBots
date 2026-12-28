---
name: project-discovery
description: Discover and analyze the current software project, its architecture, technologies, conventions and constraints before planning or delegating development tasks.
---

# Project Discovery

## Purpose

Understand the current project before planning, delegating or coordinating any development task.

This skill is project-independent and must work across different software solutions.

## 1. Identify Project Context

- Identify the current project and its root directory.
- Identify the solution and relevant projects.
- Never assume that the current project is the same as a previous project.
- Do not use another project's conventions without verification.

## 2. Read Project Instructions

Inspect available project instructions, including:

- AGENTS.md
- Agent.md
- README.md
- Architecture documentation
- Project-specific development guidelines

Follow applicable project instructions and respect their scope.

## 3. Discover Technologies

Identify the technologies actually used by the project.

### Backend

- .NET and ASP.NET Core
- Entity Framework Core
- SQL Server
- REST APIs
- CQRS and MediatR
- Repository and Unit of Work
- Dependency Injection
- Redis
- RabbitMQ
- Background Workers
- Authentication and Authorization

### Frontend

Identify the actual frontend technology.

#### Blazor

Look for:

- .razor components
- Blazor Web App
- Blazor Server
- Blazor WebAssembly
- Interactive render modes
- MudBlazor

#### ASP.NET Core MVC / Razor

Look for:

- .cshtml files
- MVC Controllers and Views
- Razor Pages
- Partial Views
- View Components
- JavaScript
- jQuery
- Bootstrap

Do not confuse Blazor components with MVC Razor Views.

A project may contain multiple frontend technologies.

## 4. Analyze Project Structure

Identify:

- Solution structure
- Modules and layers
- Project dependencies
- Shared libraries
- Internal frameworks
- Existing design patterns
- Database contexts
- API gateways
- Frontend applications
- Existing test projects

Inspect relevant existing implementations before making recommendations.

## 5. Identify Project Conventions

Determine the project's existing conventions for:

- Naming
- Folder structure
- Architecture
- Dependency injection
- Entity configuration
- Data access
- Validation
- Mapping
- Error handling
- Logging
- API responses
- Frontend components
- Testing

Do not introduce new conventions when suitable conventions already exist.

## 6. Protect Shared Frameworks

Shared frameworks and reusable libraries must be treated as read-only unless the user explicitly approves modifications.

If a task requires a framework change:

1. Identify the required change.
2. Explain why it is necessary.
3. Identify affected projects.
4. Request user approval before modification.

## 7. Determine Required Agents

Select agents based on the actual task and discovered technologies.

- Software Architect: architectural analysis and design.
- Backend Developer: backend implementation.
- Blazor Developer: Blazor frontend implementation.
- Razor Developer: MVC and Razor frontend implementation.
- Code Reviewer: code quality and correctness review.
- QA Engineer: functional and regression testing.

Do not delegate tasks to unrelated agents.

## 8. Discovery Scope

Analyze only the parts of the project relevant to the current request.

For small changes, perform targeted discovery.

For new modules or major features, perform deeper analysis.

Do not repeatedly scan the entire repository without a reason.

## 9. Missing Information

Never invent project structure, conventions or requirements.

If information is missing:

1. Inspect available project files.
2. Inspect relevant documentation.
3. Ask the Software Architect for analysis when necessary.
4. Ask the user only when the information cannot be determined.

## 10. Restrictions

- Do not modify files during discovery.
- Do not create or modify database migrations.
- Do not perform Git staging, commits or pushes.
- Do not overwrite existing user changes.
- Do not modify shared frameworks without approval.
- Do not assume that conventions from another project apply.

## 11. Discovery Output

Provide a concise report containing:

- Project identification
- Relevant technologies
- Relevant architecture
- Applicable project rules
- Relevant files and modules
- Required agents
- Dependencies and risks
- Missing information
- Recommended next step

Communicate the report in Persian while preserving technical identifiers in English.

## 12. Context Isolation

Keep each project's context independent.

Never apply rules, architectural decisions or implementation details from another project unless explicitly requested.

When switching projects, verify the current project's instructions and structure again.