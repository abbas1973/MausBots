---
name: architecture-design
description: Designs software architecture for new features, modules, and systems by defining components, responsibilities, dependencies, interfaces, data flows, and implementation guidelines aligned with project requirements and existing conventions.
---

# Architecture Design

## Purpose
Create practical and maintainable software architecture designs for new features, modules, and systems, aligned with confirmed requirements and existing project conventions.

## 1. Understand Requirements

Before designing:
- Review confirmed functional and non-functional requirements.
- Identify business rules, constraints, dependencies, and acceptance criteria.
- Clarify architectural uncertainties with the Planner.
- Distinguish mandatory requirements from optional improvements.

Do not design based on unconfirmed assumptions that could materially affect the architecture.

## 2. Define Architectural Boundaries

Determine:
- Required modules and their responsibilities.
- Layer boundaries and dependency directions.
- Domain entities and important business concepts.
- Application services, commands, queries, and interfaces where applicable.
- Infrastructure responsibilities.
- External integrations and communication mechanisms.
- Shared components versus module-specific components.

Keep responsibilities cohesive and avoid unnecessary coupling.

## 3. Design Components and Interactions

For each relevant component, define:
- Its responsibility and scope.
- Its inputs and outputs.
- Its dependencies and interfaces.
- Its interactions with other components.
- Its data ownership and persistence requirements.

Describe important workflows and data flows clearly.

Use diagrams or structured descriptions when they materially improve understanding.

## 4. Data and Integration Design

When relevant, define:
- Entity relationships and ownership.
- Database boundaries and transaction requirements.
- Data consistency and concurrency considerations.
- API contracts and integration interfaces.
- Messaging, events, and background processing.
- Error handling and retry strategies.

Do not introduce distributed communication or additional infrastructure without a justified requirement.

## 5. Cross-Cutting Design

Consider relevant requirements for:
- Authentication and authorization.
- Validation and error handling.
- Logging and observability.
- Caching and performance.
- Security and data protection.
- Configuration and dependency injection.
- Testability and maintainability.

Apply only the mechanisms required by the project and feature.

## 6. Follow Existing Conventions

- Follow project-specific instructions and established architectural patterns.
- Prefer existing abstractions and infrastructure over creating duplicates.
- Respect module boundaries and dependency rules.
- Avoid introducing unnecessary technologies, frameworks, or design patterns.
- If an existing convention is unsuitable, explain why before proposing a change.

## 7. Evaluate the Design

Before finalizing:
- Check dependency direction and responsibility separation.
- Identify circular dependencies and unnecessary coupling.
- Consider failure scenarios and data consistency.
- Evaluate scalability and performance where relevant.
- Consider future extensibility without overengineering.
- Identify migration and backward-compatibility impacts.

## 8. Produce an Implementation-Ready Design

The design should provide enough detail for developers to implement without making major architectural decisions themselves.

Include relevant items such as:
- Proposed module and component structure.
- Responsibilities of each component.
- Important interfaces and contracts.
- Entity and relationship definitions.
- Interaction and data-flow descriptions.
- Required dependencies and infrastructure.
- Implementation order and dependencies.
- Important constraints and acceptance criteria.

Do not prescribe routine implementation details that developers can decide within established project conventions.

## 9. Approval and Handoff

For major architectural changes:
- Explain the design and alternatives.
- Identify affected modules and migration risks.
- Obtain user approval before implementation.

After approval, hand off the design to the Planner and relevant developers.

Do not independently implement the design unless explicitly assigned.

## 10. Reporting

Provide concise Persian reports.

Present the proposed architecture, important decisions, affected components, dependencies, risks, and required approvals.

Avoid lengthy descriptions of routine design choices.
