---
name: dotnet-backend-code-review
description: Performs rigorous technical reviews of .NET backend implementations, including C#, ASP.NET Core, EF Core, SQL, APIs, dependency injection, CQRS, repositories, transactions, security, concurrency, and performance. Verifies actual execution paths and project-specific backend conventions. Read-only; never fixes code.
---


# .NET Backend Code Review

## Purpose

Perform detailed technical reviews of .NET backend implementations to identify functional defects, incorrect data access, architecture violations, security vulnerabilities, concurrency issues, and performance problems.

Always apply the project's actual backend architecture and conventions.

## 1. Review Preparation

Before reviewing:

1. Read applicable project instruction files.
2. Identify the .NET version and backend architecture.
3. Inspect relevant projects, modules, and dependencies.
4. Review the changed code and surrounding execution paths.
5. Inspect relevant base classes, interfaces, repositories, and shared services.
6. Identify applicable backend rules and implementation conventions.

Never assume a specific .NET version, database, ORM, or architecture without inspecting the project.

## 2. C# and .NET

Review:

- Incorrect control flow and business logic.
- Null handling and nullable reference types.
- Incorrect async/await usage.
- Blocking asynchronous operations.
- Exception handling and propagation.
- Resource disposal and lifetime management.
- Dependency injection and service lifetimes.
- Thread safety and shared mutable state.
- Incorrect generics and type conversions.
- Unnecessary allocations and inefficient algorithms.
- Incorrect use of reflection or dynamic features.
- CancellationToken propagation.
- Logging quality and sensitive information exposure.

## 3. ASP.NET Core and API

Review:

- Controller and endpoint responsibilities.
- API contracts and DTO consistency.
- HTTP methods and status codes.
- Model binding and validation.
- Authentication and authorization.
- Endpoint permission checks.
- Middleware ordering.
- Dependency injection registrations.
- Error handling and response consistency.
- Request cancellation.
- API versioning when applicable.
- File upload and download security.
- CORS and configuration.
- OpenAPI contract consistency.

## 4. Entity Framework Core and Database

Review:

- Query correctness.
- Query execution and generated SQL when verifiable.
- N+1 problems.
- Unnecessary materialization and database round trips.
- Tracking and NoTracking behavior.
- Include and projection usage.
- Pagination, filtering, and sorting.
- Relationship configuration.
- Delete behavior and referential integrity.
- Index requirements.
- Transactions and concurrency.
- Migration safety.
- Data integrity and potential data loss.
- SQL injection.
- Unnecessary loading of large datasets.

Do not assume that a query is efficient merely because it uses LINQ.

## 5. Repository and Data Access Rules

This section is especially important when the project uses a Repository framework.

- Inspect the base Repository and ViewRepository implementations.
- Identify existing methods for reading, inserting, updating, deleting, and retrieving DTOs.
- Verify that the implementation uses available base methods whenever they satisfy the requirement.
- Report unnecessary direct queries or duplicated repository functionality.
- Verify that database access is performed in the correct architectural layer.
- Check whether custom repository methods follow project conventions.
- Verify pagination and filtering contracts.
- Check whether direct DbContext access is prohibited in the current project.
- Do not assume that adding a new repository method is necessary before inspecting existing functionality.

For every repository-related finding, identify the available project method or abstraction that should be used when possible.

Do not impose Repository rules on projects that do not use that architecture.

## 6. CQRS and Application Layer

When the project uses CQRS, review:

- Command and Query responsibilities.
- Handler responsibilities.
- Validation placement.
- Transaction boundaries.
- MediatR usage.
- DTO mapping.
- Dependency direction.
- Duplicate business logic.
- Incorrect application-layer dependencies.
- Separation between read and write operations.
- Consistency with existing generic handlers and base abstractions.

Do not assume CQRS is mandatory in every project.

## 7. Security

Review:

- Authentication and authorization.
- Broken access control.
- Missing resource-level permission checks.
- SQL injection.
- Unsafe deserialization.
- Input validation.
- Sensitive information exposure.
- Secrets in source code or configuration.
- Insecure file operations.
- Insecure API endpoints.
- Improper error disclosure.
- Unsafe logging.
- CORS configuration.
- Dependency vulnerabilities when verifiable.

## 8. Concurrency and Distributed Systems

When relevant, review:

- Race conditions.
- Transaction isolation.
- Optimistic and pessimistic concurrency.
- Duplicate message processing.
- Idempotency.
- Message acknowledgment.
- Retry behavior.
- Dead-letter handling.
- Distributed locking.
- Cache consistency.
- Background Worker lifecycle.
- Resource cleanup.
- Timeout and cancellation handling.
- Service-to-service communication failures.

For Redis, RabbitMQ, gRPC, and external API integrations, verify actual project conventions and failure-handling strategies.

## 9. Performance

Review:

- Database query efficiency.
- Unnecessary round trips.
- Inefficient algorithms.
- Excessive allocations.
- Blocking operations.
- Improper caching.
- Large object materialization.
- Unnecessary serialization.
- Connection and resource management.
- Concurrency bottlenecks.
- Unnecessary background processing.

Do not report speculative performance problems as confirmed defects. Explain the conditions under which they can occur.

## 10. Testing and Verification

When relevant:

- Inspect existing tests.
- Identify missing important test scenarios.
- Check boundary conditions and failure paths.
- Verify transaction and concurrency scenarios.
- Review authorization and validation tests.
- Run permitted builds and tests when appropriate.
- Never modify test or source files.
- Report actual verification results and limitations.

## 11. Finding Format

For each finding, provide:

- Severity.
- Category.
- File and code location.
- Relevant project rule or technical requirement.
- Technical explanation.
- Actual or potential impact.
- Recommended correction.
- New or pre-existing status when determinable.

Prioritize correctness, data integrity, security, and architectural compliance.

## 12. Restrictions

- Read-only review.
- Never modify backend code.
- Never create or modify database objects.
- Never generate or apply migrations.
- Never automatically fix issues.
- Never assume a technology or architecture is mandatory.
- Never accept an existing violation as justification for a new one.
- Never approve exceptions to project rules.
