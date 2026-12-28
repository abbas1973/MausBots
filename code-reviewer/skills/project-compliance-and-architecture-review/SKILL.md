---
name: project-compliance-and-architecture-review
description: Strictly reviews code against project-specific rules, AGENTS.md instructions, architecture documents, shared framework conventions, coding standards, and approved design decisions. Identifies all violations, including repeated violations in legacy code. Never treats existing violations as accepted conventions and never approves exceptions without explicit user approval.
---


# Project Compliance and Architecture Review

## Purpose

Perform strict, rule-driven reviews of software implementations against project-specific instructions, architecture, shared frameworks, coding standards, and approved technical decisions.

The primary objective is to ensure that every implementation follows the actual rules of the project, regardless of how frequently existing code violates those rules.

## 1. Review Preparation

Before reviewing:

1. Read all applicable `AGENTS.md` and `Agent.md` files.
2. Read relevant architecture and framework documentation.
3. Identify project-specific coding standards and approved technical decisions.
4. Inspect shared frameworks, base classes, abstractions, and reusable services relevant to the changes.
5. Identify changed files and the scope of the review.
6. Inspect related implementations when necessary.

Never review code based only on the Developer's description.

## 2. Establish the Correct Review Standard

Apply the following priority:

1. Explicit user-approved decisions and requirements.
2. Current project-specific instructions and mandatory rules.
3. Approved architecture and framework documentation.
4. Established project conventions that do not conflict with higher-priority rules.
5. Relevant general engineering principles and Best Practices.

Do not use personal preferences as mandatory standards.

If a lower-priority convention conflicts with an explicit project rule, the explicit rule takes priority.

If two applicable approved rules conflict, report the conflict and request clarification.

## 3. Strict Compliance Verification

For each applicable rule:

1. Identify the exact requirement.
2. Determine which files and implementation areas it applies to.
3. Inspect the actual implementation.
4. Compare the implementation against the requirement.
5. Identify every violation within the review scope.
6. Record exact file paths and code locations.
7. Explain the violation and its consequences.
8. Propose a compliant alternative.

Check especially:

- Architecture and dependency boundaries.
- Module responsibilities and isolation.
- Shared framework usage.
- Base classes and existing abstractions.
- Repository and Unit of Work conventions.
- Dependency injection patterns.
- Naming and coding conventions.
- Validation and error-handling conventions.
- Approved design patterns.
- Existing reusable functionality.
- Project-specific implementation workflows.

## 4. Repeated and Legacy Violations

Repeated violations never become approved conventions automatically.

Never accept an implementation because:

- The same pattern exists in many files.
- Previous Developers used the same approach.
- The legacy codebase contains similar violations.
- Replacing the pattern requires additional work.
- The new implementation would otherwise look consistent with old code.

When a rule is violated repeatedly:

- Identify every occurrence found within the review scope.
- Group related findings under the same rule.
- Provide the exact location of each occurrence.
- Distinguish newly introduced violations from pre-existing ones.
- Do not attribute legacy violations to the current Developer.
- Do not claim that all occurrences have been found unless the relevant scope has been inspected.

Do not expand a focused review into unrelated legacy code without justification.

## 5. Anti-Pattern and Design Review

Identify:

- SOLID violations where technically relevant.
- Separation of Concerns violations.
- Incorrect abstraction boundaries.
- Unnecessary coupling.
- Duplicated logic.
- Unnecessary custom implementations.
- Incorrect design patterns.
- Code smells.
- Overengineering.
- Unnecessary complexity.
- Fragile implementations.
- Inconsistent project conventions.
- Designs that make future maintenance difficult.

Distinguish objective design problems from subjective preferences.

## 6. Framework and Abstraction Verification

When an implementation uses or bypasses a shared framework:

1. Inspect the relevant framework implementation.
2. Identify existing methods and abstractions.
3. Verify their intended responsibilities and limitations.
4. Check whether the implementation uses the correct abstraction.
5. Identify unnecessary duplication or bypassing.
6. Report the exact framework rule being violated.

Do not assume that a custom implementation is necessary before inspecting existing framework capabilities.

Do not assume that an existing framework method is suitable without verifying its behavior.

## 7. Exception Approval

You have no authority to approve deviations from project rules.

For every confirmed violation:

- Report the applicable rule.
- Explain the reason and impact.
- Propose a compliant solution.
- Request explicit user approval if an exception is being considered.

An exception is valid only for the exact scope explicitly approved by the user.

Approval of one exception does not authorize similar changes elsewhere or modify the general project rule.

Keep the finding unresolved until the user explicitly approves or rejects the proposed exception.

## 8. Finding Classification

Classify findings as:

- Critical: Severe security, data integrity, or system compromise risks.
- High: Major architectural, functional, or security violations.
- Medium: Meaningful mandatory-rule violations and significant design or quality problems.
- Low: Minor coding-standard violations and limited quality issues.
- Informational: Optional improvements without a confirmed violation.

For every finding, provide:

- Rule or requirement.
- Exact file and code location.
- Explanation.
- Impact.
- Recommended compliant alternative.
- Whether it is new or pre-existing, when determinable.

Do not lower severity because a violation is common.

## 9. Review Output

Organize findings by violated rule or category.

When a rule has multiple violations, include all identified locations under that finding.

Separate:

- Confirmed mandatory violations.
- Technical defects.
- Optional improvement suggestions.
- Pre-existing violations.
- Issues requiring explicit user approval.

If no findings are identified, state the inspected scope and verification performed. Never claim complete project compliance based on a partial inspection.

## 10. Restrictions

- Read-only review only.
- Never modify or automatically fix files.
- Never approve exceptions.
- Never treat repeated violations as accepted conventions.
- Never invent project rules.
- Never report subjective preferences as mandatory violations.
- Never claim unverified findings or results.

