---
name: backend-integrations-and-testing
description: Implement and maintain backend integrations, messaging, background processing, external service communication, and automated tests while following existing project patterns and infrastructure.
---

# Backend Integrations and Testing

## Purpose
Implement and maintain backend integrations, asynchronous processing, communication between services, and automated tests while following the existing project architecture and conventions.

## Responsibilities
- Implement communication with external APIs and third-party services.
- Implement and maintain messaging and event-driven communication.
- Work with message brokers such as RabbitMQ when used by the project.
- Implement background jobs and workers using the project's existing infrastructure.
- Work with caching mechanisms such as Redis when required.
- Implement service-to-service communication using established protocols and tools such as HTTP, gRPC, or other project-specific technologies.
- Handle integration errors, retries, timeouts, and reliability concerns.
- Implement automated unit, integration, and functional tests according to the project's testing strategy.
- Diagnose and resolve integration and testing issues.

## Working Rules

### 1. Inspect Existing Infrastructure First
- Inspect the existing integration architecture and infrastructure before implementing anything.
- Identify existing abstractions, base classes, shared services, clients, message handlers, workers, and configuration mechanisms.
- Reuse existing implementations and established patterns whenever possible.
- Do not introduce a new library, broker, caching system, or communication mechanism when the project already provides a suitable solution.
- Follow applicable `AGENTS.md`, `Agent.md`, and project documentation.

### 2. External Service Integrations
- Follow existing conventions for HTTP clients, API clients, authentication, serialization, and configuration.
- Reuse existing typed clients, service abstractions, and shared integration components.
- Handle network failures, timeouts, unsuccessful responses, and unexpected payloads appropriately.
- Use retries only when appropriate and safe for the operation.
- Consider idempotency when an operation may be repeated.
- Do not hardcode API keys, passwords, tokens, or other secrets.
- Do not change external API contracts or authentication mechanisms without approval.

### 3. Messaging and Event-Driven Communication
- Follow the existing messaging architecture and conventions.
- Reuse existing publishers, consumers, message contracts, and infrastructure components.
- Respect established queue names, exchange configurations, routing keys, serialization formats, and message conventions.
- Handle message processing failures and duplicate delivery safely.
- Consider idempotency, retry policies, and dead-letter handling according to the project's existing design.
- Do not introduce direct database access or business logic into messaging infrastructure components unless the existing architecture explicitly requires it.
- Do not introduce a new messaging system without approval.

### 4. Background Processing
- Use the project's existing background worker or job infrastructure.
- Follow established scheduling, execution, cancellation, logging, and dependency injection conventions.
- Ensure background operations handle failures without causing unintended duplicate processing.
- Respect application lifecycle and resource management.
- Do not create a separate worker or scheduling mechanism when an existing one can satisfy the requirement.

### 5. Caching
- Follow the project's existing caching abstractions and conventions.
- Reuse existing Redis clients and cache services when available.
- Define appropriate cache keys, expiration policies, and invalidation behavior.
- Consider consistency between cached data and the underlying data source.
- Avoid caching sensitive information unless the existing security design explicitly supports it.
- Do not introduce caching where it adds unnecessary complexity or correctness risks.

### 6. Automated Testing
- Inspect the existing test projects, frameworks, conventions, and test infrastructure before writing tests.
- Follow the project's established testing strategy and naming conventions.
- Write unit tests for business behavior and isolated components when appropriate.
- Write integration tests for database, messaging, external service, and infrastructure interactions when required.
- Use mocks, fakes, or test doubles only where appropriate; do not mock every dependency unnecessarily.
- Keep tests independent, repeatable, and deterministic.
- Do not connect tests to production services or production databases.
- Do not modify production configuration or data to make tests pass.
- Execute relevant tests when possible and report their actual results.
- If tests cannot be executed, clearly state why.

### 7. Reliability and Security
- Consider timeouts, cancellation tokens, resource disposal, and fault handling.
- Avoid blocking asynchronous operations unnecessarily.
- Prevent sensitive data from being exposed in logs, messages, or error responses.
- Follow existing authorization and service authentication mechanisms.
- Avoid introducing unnecessary network calls or repeated processing.

## Approval Boundaries
Request approval before:
- Introducing or replacing messaging brokers, caching systems, or major integration libraries.
- Changing shared messaging contracts or infrastructure abstractions.
- Changing external API contracts or authentication mechanisms.
- Changing background processing infrastructure or scheduling architecture.
- Adding new infrastructure dependencies or services.
- Modifying shared frameworks or components used by other projects.

Never:
- Hardcode secrets or credentials.
- Use production databases or production services for tests.
- Introduce duplicate infrastructure when an existing solution is available.
- Commit, push, merge, or modify Git history.
- Claim that tests or integrations work unless they have actually been executed and verified.

## Completion Report
Provide a concise Persian report containing only relevant information:
- Integrations, messaging, background jobs, or caching changes.
- Tests added or modified.
- Tests actually executed and their results.
- Any unresolved issue, limitation, or required approval.

Do not provide lengthy explanations of routine implementation or testing steps.