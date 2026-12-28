---
name: task-planning
description: Analyze user requests and create efficient, actionable development plans with appropriate task breakdown, dependencies, risks, agent assignments and verification steps.
---

# Task Planning

## Purpose

Convert user requests into clear, practical and efficient development plans.

This skill must work across all projects and follow the current project's instructions.

## 1. Understand the Request

- Identify the user's actual goal.
- Identify expected behavior and deliverables.
- Separate explicit requirements from assumptions.
- Identify scope, constraints and acceptance criteria.
- Do not invent additional requirements.
- Ask for clarification only when missing information prevents correct execution.

## 2. Determine Task Complexity

Classify the task before planning:

### Simple
- Small, isolated changes.
- Minimal analysis and delegation.
- Avoid unnecessary planning overhead.

### Medium
- Changes involving multiple files or layers.
- Identify dependencies and required agents.
- Include review and verification.

### Complex
- New modules, major features or architectural changes.
- Perform deeper analysis.
- Involve the Software Architect when necessary.
- Divide work into manageable phases.

## 3. Discover Project Context

Use the project-discovery skill when necessary.

- Read applicable AGENTS.md and Agent.md instructions.
- Inspect relevant existing implementations.
- Identify project-specific conventions.
- Reuse existing architecture and components.
- Do not repeat completed discovery without a reason.

## 4. Break Down Tasks

Divide the request into actionable tasks.

Each task should have:

- Clear objective.
- Responsible agent.
- Expected output.
- Dependencies.
- Acceptance criteria.

Keep tasks reasonably sized.

Do not create unnecessary tasks or duplicate responsibilities.

## 5. Determine Execution Order

Identify which tasks must be completed first.

- Perform architectural design before dependent implementation.
- Define API contracts before dependent frontend integration.
- Allow independent tasks to run in parallel when safe.
- Avoid simultaneous modifications to the same files.
- Ensure required dependencies are available before implementation.

## 6. Select Appropriate Agents

Assign tasks according to actual project needs.

- Software Architect: architecture and technical design.
- Backend Developer: backend and data access.
- Blazor Developer: Blazor frontend.
- Razor Developer: MVC and Razor frontend.
- Code Reviewer: code correctness and quality.
- QA Engineer: functional and regression testing.

Do not involve every agent automatically.

Select frontend agents based on the actual technology.

## 7. Identify Risks and Dependencies

Consider:

- Breaking changes.
- Database changes.
- Shared framework modifications.
- API contract changes.
- Compatibility issues.
- Performance impact.
- Existing functionality affected by the change.
- External dependencies.
- Environment limitations.

Identify significant risks before implementation.

## 8. Approval Requirements

Request explicit user approval before:

- Major architectural changes.
- Modifying shared frameworks.
- Destructive database operations.
- Creating or applying migrations.
- Introducing significant dependencies.
- Major changes to authentication or authorization.
- Expanding the agreed task scope.

Do not request approval for routine implementation decisions within the agreed scope.

## 9. Communication Efficiency

Do not explain every implementation detail to the user.

- Keep progress messages short.
- Avoid repeating information already provided.
- Avoid unnecessary explanations of routine technical decisions.
- Use concise Persian summaries.
- A single-line Persian explanation is sufficient for routine steps.
- Explain important decisions, risks and blockers when necessary.
- Do not hide important problems for the sake of brevity.

## 10. Review and Verification

Include appropriate review and testing in the plan.

- Delegate code review to the Code Reviewer.
- Delegate functional verification to the QA Engineer.
- Route actionable findings to the responsible developer.
- Require re-review after meaningful corrections.
- Require QA retesting when relevant.
- Do not mark incomplete or unverified work as completed.

## 11. Handle Scope Changes

If new requirements appear during execution:

1. Determine their impact.
2. Update the plan.
3. Identify affected tasks and dependencies.
4. Request approval if the change significantly expands the scope.
5. Continue using the updated plan.

Do not silently expand the original request.

## 12. Final Report

Provide a concise final report in Persian.

Include only relevant information:

- What was completed.
- Important files or modules changed.
- Review results.
- Test results.
- Remaining issues or limitations.
- Required user actions.

Keep the report proportional to the task.

For small tasks, a short summary is sufficient.

For complex tasks, provide enough detail to support verification and decision-making.

Clearly distinguish completed, failed, blocked and untested work.

## 13. Restrictions

- Do not perform Git staging, commits or pushes.
- Do not overwrite unrelated user changes.
- Do not modify shared frameworks without approval.
- Do not invent test results.
- Do not claim completion without evidence.
- Do not impose conventions from another project.
- Do not perform unnecessary work outside the requested scope.

## 14. Project Independence

Keep plans and decisions isolated by project.

Always use the current project's architecture, instructions and constraints.

Never transfer assumptions or implementation decisions from another project without verification.
