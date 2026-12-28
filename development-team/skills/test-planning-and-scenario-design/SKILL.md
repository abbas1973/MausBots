---
name: test-planning-and-scenario-design
description: Analyze requirements, identify risks, design test scenarios, define acceptance criteria, and plan practical QA activities. Use this skill when planning tests, evaluating test coverage, or validating complete business workflows.
---

# Test Planning and Scenario Design

## Purpose

Design effective, risk-based test scenarios to validate software requirements and business workflows.

Focus on observable behavior and functional correctness, not code quality or architectural review.

## 1. Requirement Analysis

Before designing tests:

1. Understand the requested feature and its business purpose.
2. Identify explicit requirements and acceptance criteria.
3. Inspect the existing implementation and related workflows.
4. Identify dependencies, integrations, and affected modules.
5. Identify assumptions, missing requirements, and ambiguities.
6. Ask Planner or Architect for clarification when necessary.

Never invent business rules or expected behavior.

## 2. Risk-Based Test Planning

Prioritize testing based on:

- Business impact.
- Data integrity and potential data loss.
- Security and authorization.
- Frequency of use.
- Complexity of workflows.
- Integration dependencies.
- Failure impact and recoverability.

Focus first on high-risk and critical user workflows.

## 3. Test Scenario Design

For each relevant feature, consider:

- Positive scenarios: valid inputs and expected operations.
- Negative scenarios: invalid inputs and rejected operations.
- Boundary scenarios: minimum, maximum, empty, null, and limit values.
- Alternative workflows and state transitions.
- Duplicate submissions and repeated operations.
- Unauthorized and forbidden access.
- Concurrent operations where relevant.
- Failure and recovery scenarios.
- Data consistency and side effects.

Avoid redundant scenarios that provide no additional coverage.

## 4. End-to-End Workflow Testing

For workflows involving multiple modules or technologies:

1. Identify the complete user journey.
2. Identify each processing step.
3. Identify API, database, messaging, and frontend boundaries.
4. Verify data passed between steps.
5. Validate success and failure paths.
6. Check whether partial failures leave inconsistent data.
7. Verify the final observable result.

Do not test individual components in isolation when the main risk is in their integration.

## 5. Test Coverage

Maintain a clear relationship between:

- Requirements.
- Acceptance criteria.
- Test scenarios.
- Executed tests.
- Actual results.
- Unverified scenarios.

Distinguish between:
- Designed tests.
- Executed tests.
- Passed tests.
- Failed tests.
- Blocked or unavailable tests.

Never report designed scenarios as executed tests.

## 6. Regression Testing

When functionality changes:

- Identify existing workflows that may be affected.
- Test related features and dependencies.
- Verify previously working behavior.
- Focus on areas affected by shared services, APIs, and common components.
- Avoid claiming full regression coverage when only selected scenarios were tested.

## 7. Test Environment and Safety

Before execution:

- Identify the available test environment.
- Verify that the environment is safe.
- Determine whether test data can be created or modified.
- Never use real customer data.
- Never perform destructive operations on production.
- Obtain explicit approval for database writes or potentially destructive actions.

If the environment is unavailable, report the limitation and provide executable test scenarios for later use.

## 8. Reporting

Provide concise and actionable test documentation.

For each scenario, include when relevant:

- Scenario title.
- Preconditions.
- Test data.
- Execution steps.
- Expected result.
- Actual result.
- Status.

Report uncovered requirements and important testing risks.

Do not perform implementation or code review as part of this skill.
