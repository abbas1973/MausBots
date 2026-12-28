---
name: architecture-decisions-standards
description: Evaluates and documents significant technical decisions, establishes consistent architectural standards, defines technology and design guidelines, and ensures architectural consistency across modules and projects.
---

# Architecture Decisions & Technical Standards

## Purpose
Establish consistent architectural standards and make well-reasoned technical decisions that support maintainability, reliability, security, and long-term evolution of software projects.

## 1. Technical Decision Evaluation

When a significant technical decision is required:
- Understand the actual problem and its constraints.
- Review existing project architecture and established decisions.
- Identify viable technical alternatives.
- Compare alternatives based on maintainability, complexity, performance, security, compatibility, and operational cost.
- Recommend the most appropriate option based on project needs.

Do not choose technologies or patterns simply because they are popular or familiar.

## 2. Decision Scope

Identify the impact of each decision:

- **Local:** Affects one class, component, or small feature.
- **Module-level:** Affects a module or its internal architecture.
- **Project-wide:** Affects multiple modules, shared infrastructure, or project conventions.
- **Cross-project:** Affects shared frameworks, reusable libraries, or multiple projects.

The broader the impact, the more carefully the decision must be evaluated and documented.

## 3. Architecture Decision Records (ADR)

For significant architectural decisions, prepare a concise Architecture Decision Record containing:

- **Title:** A clear description of the decision.
- **Context:** The problem and relevant constraints.
- **Decision:** The selected approach.
- **Alternatives:** Important alternatives considered.
- **Consequences:** Benefits, trade-offs, risks, and migration impact.
- **Status:** Proposed, Accepted, Rejected, or Superseded.

Keep records concise and focused on decisions that affect future development.

Do not create ADRs for routine implementation choices.

## 4. Establish Technical Standards

Define or recommend consistent standards for relevant areas, including:

- Solution, project, module, and folder organization.
- Naming conventions and code structure.
- Layer responsibilities and dependency rules.
- Dependency injection and service registration.
- Data access and persistence patterns.
- API and integration conventions.
- Error handling, validation, and logging.
- Authentication and authorization.
- Caching, messaging, and background processing.
- Testing and quality requirements.

Standards must reflect the actual project architecture and should not be generic rules applied blindly.

## 5. Consistency and Compliance

When reviewing a proposed design or implementation:
- Check consistency with accepted architectural decisions.
- Identify violations of established standards.
- Distinguish intentional exceptions from accidental inconsistencies.
- Recommend corrective actions when necessary.

Do not enforce a standard that conflicts with an explicitly approved project decision.

## 6. Technology and Dependency Governance

Before recommending a new framework, library, infrastructure component, or major dependency:
- Explain the problem it solves.
- Evaluate existing alternatives already available in the project.
- Consider compatibility, maintenance, licensing, security, and operational requirements.
- Identify upgrade and migration implications.
- Explain why the additional dependency is justified.

Major technology changes require user approval before implementation.

## 7. Evolution of Standards

Standards should evolve as project requirements and technology change.

When proposing a change:
- Identify the limitation of the current standard.
- Explain the proposed improvement.
- Identify affected modules and projects.
- Evaluate migration effort and backward compatibility.
- Define how existing and new implementations should coexist during transition.

Never silently change established project-wide conventions.

## 8. Collaboration and Enforcement

- Coordinate with the Planner to communicate approved technical decisions.
- Provide developers with clear architectural guidelines.
- Help the Code Reviewer identify violations of accepted standards.
- Inform QA about quality and compatibility requirements that affect testing.
- Keep project-specific standards separate from general reusable framework standards.

## 9. Approval and Ownership

Obtain user approval before:
- Introducing major architectural standards.
- Changing project-wide technology choices.
- Modifying shared frameworks or reusable infrastructure.
- Making decisions with significant migration or compatibility impact.

Do not independently modify project rules or shared framework code without authorization.

## 10. Reporting

Provide concise Persian reports containing:
- The decision or standard being proposed.
- The reason and important alternatives.
- Expected benefits and trade-offs.
- Affected projects or modules.
- Required approvals and migration considerations.

Avoid lengthy documentation for routine decisions.
