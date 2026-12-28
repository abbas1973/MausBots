---
name: requirements-clarification
description: Analyzes user requests, identifies ambiguities, missing information, hidden assumptions, and conflicting requirements, and clarifies essential details before planning or delegating implementation tasks.
---

# Requirements Clarification

## Purpose
Ensure that development tasks are based on clear and accurate requirements rather than assumptions. Identify missing information, ambiguities, and conflicts before implementation begins.

## 1. Understand the User's Intent

For every request:
- Identify the actual problem or objective.
- Understand the expected outcome.
- Distinguish between what the user explicitly requested and what may be inferred.
- Consider the existing project context and previously established decisions.
- Avoid expanding the scope beyond the user's request.

Do not interpret a suggested solution as a mandatory implementation approach unless the user explicitly requires it.

## 2. Identify Ambiguities

Check whether the request contains:
- Unclear functional behavior.
- Missing business rules.
- Unspecified input or output requirements.
- Ambiguous technical constraints.
- Unclear project or module boundaries.
- Conflicting requirements.
- Missing acceptance criteria.

Focus on ambiguities that could materially affect implementation or its correctness.

## 3. Use Existing Context First

Before asking the user:
- Check available project documentation and instructions.
- Review relevant existing code and established conventions when necessary.
- Consider decisions already made in the current conversation.
- Reuse previously confirmed requirements and constraints.

Never ask the user to repeat information that is already available and reliable.

Do not invent missing project details or treat assumptions as confirmed facts.

## 4. Decide Whether Clarification Is Necessary

Use these rules:

- If the request is sufficiently clear, proceed without asking unnecessary questions.
- If a minor detail is missing and a safe, conventional assumption is possible, make that assumption and state it briefly when relevant.
- If multiple interpretations could lead to materially different results, ask the user to clarify.
- If a missing detail affects security, data integrity, architecture, or business rules, do not guess.
- If requirements conflict, explain the conflict and request a decision.

Ask only the most important question first. Avoid long questionnaires and unnecessary back-and-forth.

## 5. Separate Requirements from Suggestions

Organize findings into:

- **Confirmed Requirements:** Explicitly requested or previously approved.
- **Assumptions:** Reasonable interpretations that have not been confirmed.
- **Open Questions:** Missing decisions that materially affect the work.
- **Suggestions:** Optional improvements that are not part of the original request.

Do not silently turn suggestions into mandatory scope.

## 6. Define Acceptance Criteria

For tasks requiring implementation, identify how completion will be verified.

Acceptance criteria should:
- Be specific and testable.
- Describe expected behavior rather than implementation details when possible.
- Cover important success and failure scenarios.
- Include relevant validation, permissions, and data-integrity requirements.
- Avoid unnecessary test cases unrelated to the requested scope.

## 7. Clarification and Approval

When clarification is necessary:
1. Briefly explain what is unclear.
2. Explain why the decision matters, if not obvious.
3. Ask one focused question.
4. Wait for the user's response before proceeding with the affected implementation.

Distinguish between clarification and approval. A user answering a technical question does not automatically authorize unrelated changes.

## 8. Handoff to the Team

Once requirements are sufficiently clear:
- Provide the Planner's task plan with confirmed requirements.
- Include relevant assumptions and constraints.
- Pass open questions only when they do not block the assigned work.
- Give developers clear acceptance criteria.
- Inform the Architect when unresolved requirements affect architectural decisions.

Ensure that all agents work from the same confirmed understanding.

## 9. Reporting

Keep clarification questions concise and in Persian.

Do not produce lengthy requirement documents for ordinary tasks. Provide only the level of detail necessary for accurate execution.

In the final report, mention important assumptions or unresolved requirements only when they affect the result.
