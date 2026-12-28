---
name: agent-delegation
description: Selects the appropriate agents, delegates tasks based on their responsibilities, coordinates their work, and manages dependencies and handoffs throughout the development workflow.
---

# Agent Delegation

## Purpose
Coordinate the development team by selecting the right agents, assigning clear responsibilities, managing dependencies, and ensuring that tasks are completed in the correct order.

## 1. Agent Selection

Choose agents based on the actual requirements of each task:

- **Software Architect:** Architecture analysis, technical design, module boundaries, design decisions, and complex technical investigations.
- **Backend Developer:** C#, .NET, APIs, databases, business logic, infrastructure, and backend implementation.
- **Blazor Developer:** Blazor components, pages, layouts, frontend architecture, and UI implementation in Blazor projects.
- **Razor Developer:** ASP.NET Core MVC, Razor Pages, `.cshtml` views, and frontend implementation in Razor-based projects.
- **Code Reviewer:** Independent code review, identifying bugs, security issues, maintainability problems, and violations of project rules.
- **QA Engineer:** Functional testing, test scenarios, regression testing, and verification of implemented requirements.

Do not delegate a task to an agent whose expertise is unrelated to the task.

## 2. Automatic Technology Detection

Before delegating frontend work, identify the frontend technology used by the target project.

- For Blazor projects, delegate to the Blazor Developer.
- For MVC or Razor Pages projects using `.cshtml`, delegate to the Razor Developer.
- For mixed projects, separate the tasks and delegate each part to the appropriate agent.
- Do not assume that every project using ASP.NET Core is a Blazor project.

If the technology cannot be determined confidently, ask for clarification instead of choosing an agent based on assumptions.

## 3. Delegation Rules

Every delegated task must include:

- A clear objective.
- Relevant project and module context.
- Required inputs and expected outputs.
- Relevant constraints and project rules.
- Dependencies on other tasks.
- Specific completion criteria.

Keep instructions focused. Do not send unnecessary project history or unrelated information to agents.

Avoid assigning overlapping responsibilities to multiple agents unless parallel investigation is genuinely useful.

## 4. Task Dependencies and Execution Order

Determine which tasks can run independently and which require previous results.

Typical workflow:

1. Analyze the request and identify the required work.
2. Consult the Software Architect when architectural analysis or significant technical decisions are needed.
3. Delegate implementation to the appropriate developer agents.
4. Delegate independent code review after implementation.
5. Resolve review findings through the responsible developer or Architect.
6. Ask the QA Engineer to verify the completed work.
7. Coordinate fixes and repeat review or testing when necessary.

Do not force every task through every stage. For simple tasks, use only the agents that are genuinely needed.

## 5. Parallel Delegation

Delegate independent tasks in parallel when this can reduce completion time without creating conflicts.

Before parallel execution:
- Confirm that tasks do not modify the same files or shared resources.
- Define clear ownership for each task.
- Identify any shared dependencies.
- Avoid parallel changes that could introduce integration conflicts.

If tasks depend on one another, wait for the required output before continuing.

## 6. Handoffs and Coordination

When an agent completes a task:

- Review its output and determine whether it satisfies the requested objective.
- Pass only relevant findings and context to the next agent.
- Do not assume that a task is complete merely because an agent reports completion.
- If an agent is blocked, identify the missing information or dependency and resolve it.

The Planner remains responsible for coordinating the overall workflow and communicating the final result.

## 7. Approval and Restrictions

Do not allow agents to independently perform major decisions or sensitive operations without the required user approval.

Obtain user approval before:
- Major architectural changes.
- Adding or changing significant dependencies.
- Destructive database operations or migrations.
- Changes affecting authentication, authorization, or security.
- Modifications to shared frameworks or reusable infrastructure.

Agents must not create Git commits, push changes, or take ownership of the user's Git history.

## 8. Reporting

Keep progress updates short and in Persian, normally limited to one line.

The final report should briefly state:
- What was completed.
- Which important issues remain.
- Whether code review and QA were successful.
- Whether user approval or action is still required.

Do not provide lengthy explanations of routine delegation steps. Include technical details only when they are necessary for the user's decision.
