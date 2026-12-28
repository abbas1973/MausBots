---
name: data-access-and-persistence
description: Implement data access and persistence using the project's base Repository and ViewRepository patterns. Reuse existing repository methods, avoid direct DbContext queries outside repositories, and create new data access methods only when existing methods cannot satisfy the requirement.
---

# Data Access and Persistence

## Purpose
Implement and maintain data access and persistence while strictly following the project's Repository architecture. Reuse the existing base repository functionality as the default approach and avoid unnecessary custom queries or database access code.

## Core Architecture Rules

### 1. Repository Inheritance
- All entity repositories inherit from the base `Repository`.
- All view repositories inherit from the base `ViewRepository`.
- Each repository has access to the functions provided by its corresponding base class.
- Before implementing any data access operation, inspect the base repository and identify an existing function that can fulfill the requirement.
- Never duplicate functionality that is already available in the base repository.

### 2. Prefer Existing Base Repository Functions
A large portion of the required data access operations, including reading, inserting, and updating data, is already implemented in the base repository.

Therefore:
- Do not write custom queries or additional database access code when an existing base repository function can handle the operation.
- Pass the required parameters, filters, selectors, includes, sorting, and paging options to the appropriate existing function.
- Prefer configuring and reusing existing functions over writing new repository methods.
- Do not assume a function is unavailable before inspecting the base repository implementation and its overloads.

### 3. Function Selection Rules

Choose the appropriate existing function according to the following priorities:

**GetById**
- When an entity must be retrieved by its ID alone, prefer `GetById` over `FirstOrDefault`.
- Do not use `FirstOrDefault` for a simple ID-based lookup when `GetById` satisfies the requirement.

**FirstOrDefault**
- Use `FirstOrDefault` when related entities must be loaded using `Include`.
- Use `FirstOrDefault` when the retrieval condition is more complex than an ID-only lookup.
- Prefer this function when the required entity must be retrieved using custom conditions or related entity loading.

**GetDTO and GetOneDTO**
- Use `GetDTO` and `GetOneDTO` when retrieving DTOs or selected portions of entities.
- Prefer projection-based retrieval instead of loading complete entities when only specific fields are required.

**Other Base Repository Functions**
- For all other read, insert, update, and related operations, use the existing base repository functions whenever they satisfy the requirement.
- Inspect available functions and their parameters before considering a custom implementation.
- Select the function that best matches the required behavior instead of introducing unnecessary repository methods.

### 4. Custom Repository Methods

Only implement a new repository function when:
- No existing base repository function can fulfill the requirement.
- Existing functions and their available parameters or overloads cannot solve the problem correctly.
- The requirement genuinely needs a specialized data access operation.

When a new function is necessary:
- Implement all database access and query logic exclusively inside the relevant repository.
- Keep the implementation consistent with the repository's existing conventions.
- Return paginated results as a list, following the project's established paging contract.
- Do not move database query logic into Application, Domain, Service, Handler, or Controller layers.

### 5. DbContext Access Restrictions
- Direct querying through `DbContext` is not allowed in higher layers.
- Application services, handlers, controllers, and other upper layers must use repository interfaces and their exposed methods.
- Do not inject a DbContext into higher layers to perform queries or data modifications.
- All database access must go through the appropriate repository.
- Even when a custom query is necessary, its implementation belongs exclusively inside the repository.

### 6. Query Efficiency and Data Loading
- Retrieve only the data required by the operation.
- Use `GetDTO` or `GetOneDTO` for suitable projections.
- Avoid loading complete entities when a DTO or partial projection is sufficient.
- Use `Include` only when related entity data is actually required.
- Avoid unnecessary eager loading and repeated database calls.
- Follow the project's existing filtering, sorting, paging, and projection conventions.

### 7. Persistence Operations
- Use existing repository functions for insertion and updates whenever possible.
- Follow the project's established Unit of Work, transaction, and SaveChanges conventions.
- Do not introduce alternative persistence mechanisms without approval.
- Respect entity configurations, relationships, constraints, and deletion policies already established in the project.

## Implementation Workflow
1. Inspect the relevant entity or view repository.
2. Inspect its base class (`Repository` or `ViewRepository`) and available functions.
3. Identify the existing function that best satisfies the requirement.
4. Pass the necessary parameters instead of writing a new query.
5. If no existing function can solve the requirement, implement a specialized function inside the appropriate repository.
6. Ensure higher layers interact only through repository abstractions.
7. Verify filtering, projection, paging, and persistence behavior.

## Approval Boundaries
Request approval before:
- Changing the base `Repository` or `ViewRepository` implementation in a way that affects other repositories.
- Changing shared persistence abstractions or established repository contracts.
- Introducing a new data access library or persistence mechanism.
- Making destructive database or schema changes.

Never:
- Query `DbContext` directly from higher layers.
- Duplicate functionality already provided by base repository methods.
- Put custom database access logic outside repository implementations.
- Create a new repository function before verifying that existing functions cannot satisfy the requirement.

## Completion Report
Provide a concise Persian report containing only relevant information:
- Data access operations implemented or modified.
- Existing base repository functions reused.
- Any new repository functions and why they were necessary.
- Tests executed and their actual results.
- Unresolved issues or required approvals.

Do not provide lengthy explanations of routine repository operations.