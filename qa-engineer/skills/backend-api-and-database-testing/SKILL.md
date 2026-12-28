---
name: backend-api-and-database-testing
description: Test .NET backend functionality, REST APIs, business workflows, database operations, transactions, authorization, and integrations. Use this skill when validating backend behavior and data correctness.
---

# Backend, API, and Database Testing

## Purpose

Validate backend functionality, API behavior, business workflows, database operations, and system integrations.

Focus on actual execution results and data correctness.

## 1. Backend Discovery

Before testing:

- Identify the application type and .NET version.
- Inspect API routes, controllers, services, and application handlers.
- Understand the project's architecture and module boundaries.
- Identify authentication and authorization mechanisms.
- Inspect database configuration and available test environments.
- Identify existing test tools and API documentation.
- Read project-specific instructions.

Do not assume a particular database, ORM, architecture, or API structure.

## 2. API Testing

Test relevant endpoints using available tools such as Swagger, HTTP clients, or existing automated tests.

Consider:

- HTTP methods and route parameters.
- Valid and invalid requests.
- Required, missing, null, and empty fields.
- Data types, formats, and boundary values.
- HTTP status codes.
- Response structure and returned data.
- Validation and error messages.
- Authentication and authorization.
- Duplicate submissions.
- Pagination, filtering, and sorting.
- Unexpected server errors.

Verify both response correctness and relevant side effects.

## 3. Business Logic Testing

Test:

- Business rules and calculations.
- Entity creation and updates.
- Valid and invalid state transitions.
- Workflow conditions.
- Duplicate operations.
- Missing dependencies.
- Alternative execution paths.
- Failure handling.
- Data consistency across related operations.

Do not assume that a successful API response proves the business operation is correct.

## 4. Database Testing

Verify:

- Data persistence and retrieval.
- Correct field values.
- Entity relationships.
- Required fields and constraints.
- Update and delete behavior.
- Duplicate prevention.
- Transaction consistency.
- Rollback behavior.
- Unexpected data changes.

For read operations, verify that returned information matches the expected data.

For write operations, use isolated test databases or explicitly authorized test environments.

Never execute test writes against production or real customer data.

## 5. Transactions and Concurrency

For sensitive operations, consider:

- Partial failures.
- Transaction rollback.
- Duplicate concurrent requests.
- Race conditions.
- Lost updates.
- Inconsistent state.
- Idempotency.
- Retry behavior.

Only execute concurrency tests in safe environments.

## 6. Authentication and Authorization

Test:

- Missing credentials.
- Invalid credentials.
- Expired tokens.
- Insufficient permissions.
- Role-based access.
- Access to resources owned by other users.
- Unauthorized state-changing operations.

Verify actual access behavior, not only the presence of authorization attributes in source code.

## 7. Integrations

When applicable, validate:

**Redis**
- Cache hit and miss behavior.
- Cache expiration.
- Cache invalidation after updates.
- Consistency between cache and database.

**RabbitMQ**
- Message publishing and consumption.
- Successful and failed processing.
- Duplicate message handling.
- Retry and dead-letter behavior where configured.

**Background Workers**
- Job execution.
- Scheduling and triggering.
- Failure handling.
- Duplicate execution.
- Retry behavior.

**HTTP and gRPC**
- Successful communication.
- Invalid responses.
- Timeouts and connection failures.
- Cancellation and retry behavior.

Do not assume an integration works because its service is registered or configured.

## 8. Test Execution Without Dedicated Tests

If no test project exists:

1. Inspect available tools and environment.
2. Build the relevant project.
3. Start the application if possible.
4. Inspect Swagger and API routes.
5. Execute safe HTTP requests.
6. Verify responses and application logs.
7. Inspect database effects only in an authorized environment.
8. Report which checks were actually executed.

Do not create a test project or add packages without explicit approval.

## 9. Security and Safety

- Never access real customer data unnecessarily.
- Never modify production data.
- Never run destructive SQL commands.
- Never execute migrations without approval.
- Never expose tokens, passwords, or sensitive responses in reports.
- Obtain explicit approval for database write operations.
- Stop if the target environment cannot be verified as safe.

## 10. Reporting

For each confirmed backend defect, report:

- Severity.
- API endpoint or relevant module.
- Reproduction steps.
- Input data, excluding secrets.
- Expected response.
- Actual response.
- Relevant database effect, if verified.
- Evidence such as response details or logs.

Clearly distinguish functional failures from potential risks.

Do not perform code fixes or architectural reviews.
