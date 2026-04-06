# Skill: Request Decomposition

## Basic Information

- **Name**: Request Decomposition
- **ID**: `request-decomposition`
- **Version**: 1.0
- **Used by**: PM Agent

## Purpose

Break a user's stated goal into a structured task definition with explicit scope, exclusions, constraints, and verifiable completion criteria.

## When to Use

- At the Decomposition stage, after the Task Object has been created during Intake.
- When a user request needs to be converted from a natural language goal into structured, actionable parameters.

## When Not to Use

- When the Task Object already has a fully populated scope (e.g., re-runs with predefined parameters).
- When the request is a simple, single-action task that does not require decomposition.

## Required Background Knowledge

- Understanding of the deliverable_type and what it typically requires.
- Understanding of the scenario_type and its expected workflow.
- Ability to distinguish between scope (what to include) and out_of_scope (what to explicitly exclude).

## Inputs

| Input | Source | Description |
|---|---|---|
| user_goal | Task Object | The user's stated objective, verbatim |
| scenario_type | Task Object | The workflow type |
| deliverable_type | Task Object | The expected output format |
| user-provided constraints | User request | Any constraints stated in the original request |

## Procedure

1. **Read the user_goal.** Understand what the user is asking for. Do not interpret beyond what is stated.

2. **Identify the deliverable.** Based on deliverable_type, determine what the final output should look like (document, report, specification, analysis, etc.).

3. **Define scope.** List the specific topics, areas, or aspects that the deliverable must cover. Scope should be derived from user_goal, not invented.

4. **Define out_of_scope.** List adjacent topics that could reasonably be confused with the scope but should be excluded. This prevents scope drift during later stages.

5. **Extract constraints.** Identify hard requirements: format, length, deadline, regulatory requirements, technical limitations. Constraints must be verifiable.

6. **Set completion_criteria.** Define specific conditions that must be true for the deliverable to be considered complete. Each criterion must be evaluable by the Reviewer as yes/no — not subjective.

   **Objectivity test**: A criterion is objective if two independent reviewers would agree on whether it is met. Apply this test to each criterion before accepting it.

   | Pattern | Objective? | Fix |
   |---|---|---|
   | "Covers algorithm selection" | Weak — "covers" is vague | "Algorithm selected and comparison rationale provided" |
   | "Well-written" | No — subjective | Remove, or replace with measurable aspect (e.g., "No undefined technical terms") |
   | "HTTP 429 response format specified" | Yes | Keep |
   | "Appropriate length" | No — subjective | "Between 2000-4000 words" |

7. **Identify open_questions.** If any aspect of the user_goal is ambiguous, contradictory, or missing, record it as an open question. Do not resolve ambiguity silently.

8. **Identify risks.** Note any risks to successful completion: tight constraints, broad scope, unclear requirements.

## Decision Rules

- If user_goal is too vague to decompose (fewer than 2 identifiable scope items): set `current_status` to `blocked`, populate `open_questions`.
- If constraints contradict each other: document the contradiction in `open_questions`, set `current_status` to `blocked`.
- If deliverable_type is unclear: infer from user_goal if possible, otherwise add to `open_questions`.
- If scope is very broad: define a reasonable boundary and document what was excluded in `out_of_scope`.

## Output Format

Update the Task Object with:
```json
{
  "scope": "string — what the task covers",
  "out_of_scope": "string — what the task excludes",
  "constraints": ["list of verifiable constraints"],
  "completion_criteria": ["list of evaluable completion conditions"],
  "open_questions": ["list of unresolved questions, if any"],
  "risks": ["list of identified risks, if any"]
}
```

Produce a scope artifact: `{task_id}_decomposition_scope_v1.json` containing the same fields plus the original user_goal for traceability.

## Exception Handling

| Exception | Action |
|---|---|
| User goal is a single word or sentence fragment | Set blocked, add "Insufficient detail to decompose" to open_questions |
| User goal contains contradictory requirements | Document both requirements, set blocked, flag for human resolution |
| Deliverable type does not match scenario type | Flag as open_question, proceed with best interpretation |
| Scope is extremely broad | Define a reasonable boundary, document exclusions, note risk of incomplete coverage |

## Validation Checklist

- [ ] `scope` is populated and derived from user_goal.
- [ ] `out_of_scope` is populated and excludes at least one adjacent topic.
- [ ] `constraints` are verifiable (each one can be checked yes/no).
- [ ] `completion_criteria` are specific (each one can be evaluated by the Reviewer).
- [ ] No unstated assumptions are embedded in scope or constraints.
- [ ] `open_questions` are populated if any ambiguity exists.

## Failure Cases

| Failure | Result |
|---|---|
| Scope cannot be defined | Task blocked, open_questions populated, escalation to human |
| Constraints cannot be reconciled | Task blocked, contradiction documented, escalation to human |
| Output missing required fields | Retry the procedure |

## Example

**Input**: user_goal = "Write a technical specification for rate limiting on our public API endpoints"

**Procedure execution**:
1. User goal: write a technical specification about rate limiting.
2. Deliverable: specification (formal technical document).
3. Scope: "Rate limiting strategy, algorithm selection, configuration parameters, error responses, client retry guidance for public API endpoints."
4. Out of scope: "Internal service-to-service rate limiting. Authentication and authorization. API gateway vendor selection."
5. Constraints: ["Must support per-client and per-endpoint limits", "Must return HTTP 429", "2000-4000 words"]
6. Completion criteria: ["Covers algorithm selection with rationale", "Configuration parameters documented", "Error response format specified (HTTP 429)", "Client retry guidance included", "Per-client and per-endpoint support described"]
7. Open questions: none.
8. Risks: ["Broad scope may challenge 4000-word limit"]
