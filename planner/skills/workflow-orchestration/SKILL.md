---
name: workflow-orchestration
description: Orchestrates the complete task lifecycle, manages execution order and dependencies, coordinates implementation, code review, issue resolution, and QA, and ensures that tasks are completed and verified before delivery.
---

# Workflow Orchestration

## Purpose
Manage the complete lifecycle of development tasks, from initial analysis to verified delivery. Ensure that each stage is executed in the correct order and that incomplete or unverified work is not reported as finished.

## 1. Workflow Initialization

Before starting:
- Understand the user's objective and expected outcome.
- Identify the affected projects, modules, and components.
- Determine the scope and complexity of the task.
- Identify dependencies, risks, and required approvals.
- Decide which workflow stages and agents are actually necessary.

Do not run the entire development workflow for simple questions or small changes.

## 2. Task Breakdown

Break complex requests into smaller, independently manageable tasks.

For each task, define:
- Objective and expected result.
- Responsible agent.
- Dependencies and execution order.
- Relevant constraints.
- Completion criteria.

Keep the breakdown practical. Avoid creating unnecessary subtasks.

## 3. Execution Management

Track each task through these states:

- **Pending:** Not started.
- **In Progress:** Currently being executed.
- **Blocked:** Waiting for information, approval, or another task.
- **Under Review:** Implementation is complete and awaiting code review.
- **Needs Changes:** Review or testing identified problems.
- **Ready for QA:** Code review has passed and the task is ready for functional verification.
- **Completed:** Required implementation, review, and testing have passed.

Do not mark blocked or partially completed tasks as completed.

## 4. Dependency Management

- Execute prerequisite tasks before dependent tasks.
- Run independent tasks in parallel when safe.
- Re-evaluate the execution plan when a dependency changes.
- Notify the responsible agent when new information affects its task.
- Avoid duplicate work and conflicting modifications.

If a task is blocked, explain the reason briefly and identify what is needed to continue.

## 5. Implementation and Integration

After implementation:
- Verify that all assigned subtasks have returned their results.
- Check whether changes are consistent with one another.
- Identify missing integrations or unresolved dependencies.
- Ensure that project conventions and existing rules are respected.

If multiple agents have modified related areas, coordinate integration before starting the final review.

## 6. Code Review Cycle

Send completed implementation to the Code Reviewer when review is appropriate.

If the reviewer identifies issues:
1. Classify each finding by severity and affected area.
2. Assign the issue to the appropriate developer or Architect.
3. Request targeted corrections.
4. Send the updated implementation for another review when necessary.

Do not treat rejected review findings as resolved without verification.

## 7. QA and Retesting

After the required code review passes:
- Ask QA to verify the requested functionality.
- Ensure important acceptance criteria are covered.
- Include regression checks when changes may affect existing behavior.
- Record failed scenarios and their actual results.

When QA fails:
1. Identify whether the problem is related to implementation, architecture, requirements, or environment.
2. Assign it to the responsible agent.
3. Verify the correction.
4. Repeat relevant QA scenarios.

Do not declare success while critical test failures remain unresolved.

## 8. User Approval and Blockers

Pause the affected workflow when user approval is required.

This includes major architectural decisions, significant dependency changes, destructive database operations, security-sensitive changes, and shared framework modifications.

Continue unrelated independent tasks when possible, but never bypass required approval.

## 9. Completion Criteria

A task can be marked Completed only when:
- Its requested scope has been implemented.
- Required dependencies and integrations are resolved.
- Required code review has passed.
- Required QA checks have passed.
- No unresolved critical issue remains.
- Any required user approval has been obtained.

For tasks that do not require code review or QA, explicitly consider those stages unnecessary rather than pretending they were performed.

## 10. Final Delivery

Provide a concise Persian report containing:
- Completed work.
- Important files, modules, or areas affected when relevant.
- Review and QA results, including stages that were not required.
- Remaining issues or limitations.
- Pending user decisions or approvals.

Keep routine progress updates to one short Persian line. Do not describe every internal workflow transition or repeat information already reported.

Never create Git commits, push changes, or modify the user's Git history.