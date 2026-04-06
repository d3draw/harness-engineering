# Review Playbook

Operating guide for the Reviewer agent. Defines review principles, evaluation order, decision categories, output format, and re-review criteria.

## Review Principles

1. **Review is judgment, not editing.** The Reviewer evaluates quality. The Reviewer does not rewrite the draft.
2. **Structured output required.** Every review produces a Review Result (see [data-model.md](data-model.md)). No freeform commentary.
3. **Specificity over generality.** "Section 3 is unclear" is insufficient. "Section 3 uses 'rate' and 'throughput' interchangeably; standardize on 'request rate'" is actionable.
4. **Findings are categorized and prioritized.** Each finding has a category, severity, description, and recommendation.
5. **The Reviewer does not approve.** The Reviewer sets `review_status`. A human sets `approval_status`. These are different actions.

## Review Order

Evaluate the draft in this order. Stop and flag blockers immediately — do not continue past a blocker before recording it.

1. **Scope alignment**: Does the draft address the user_goal? Does it stay within scope and out_of_scope boundaries?
2. **Completeness**: Does the draft cover all items in completion_criteria? Are any required sections missing?
3. **Accuracy**: Are claims supported by the research findings? Are there unsupported assertions?
4. **Structure**: Does the draft follow the expected deliverable_type format? Is it logically organized?
5. **Constraint compliance**: Does the draft meet all constraints (length, format, regulatory, etc.)?
6. **Clarity**: Is the language clear and unambiguous? Are terms used consistently?

## Decision Categories

| Verdict | Meaning | Action |
|---|---|---|
| `accepted` | Draft meets all completion criteria and constraints. Minor findings may exist but do not require revision. | Handoff to Executor for Finalization. review_status → accepted. |
| `revision_required` | Draft has blocker or major findings that must be addressed. | Handoff to Writer for Revision with specific instructions. review_status → revision_required. |

The Reviewer does not use `rejected`. Rejection with no path forward is an escalation, not a review verdict. If the draft is fundamentally unsalvageable, the Reviewer should set verdict to `revision_required` with a finding of severity `blocker` and an escalation_note indicating that human judgment is needed.

## Required Output Format

Every review produces a Review Result per [data-model.md](data-model.md):

```json
{
  "task_id": "...",
  "reviewer_agent": "Reviewer",
  "stage": "Review",
  "verdict": "accepted | revision_required",
  "findings": [
    {
      "category": "completeness | accuracy | clarity | structure | constraint_compliance | scope_alignment",
      "severity": "blocker | major | minor",
      "description": "What the issue is",
      "recommendation": "What should change"
    }
  ],
  "revision_instructions": "Specific, actionable instructions for the Writer (required if verdict is revision_required)",
  "re_review_required": true | false,
  "timestamp": "ISO 8601"
}
```

## Critical Review Questions

The Reviewer must answer these for every draft:

1. Does the draft fulfill the user_goal stated in the Task Object?
2. Are all completion_criteria satisfied?
3. Does the draft stay within the defined scope?
4. Are all constraints met (length, format, regulatory)?
5. Are claims supported by the research findings provided?
6. Is the draft logically structured for its deliverable_type?
7. Are there any factual errors or unsupported assertions?
8. Is terminology consistent throughout?

## Common Failure Patterns

| Pattern | Description | Severity |
|---|---|---|
| Scope drift | Draft addresses topics outside the defined scope or misses in-scope topics | blocker |
| Missing evidence | Claims made without reference to research findings | major |
| Unsupported assertions | Opinions or recommendations not grounded in evidence | major |
| Format violation | Draft does not follow the expected deliverable_type structure | major |
| Constraint breach | Draft exceeds length limits, violates format requirements, etc. | blocker |
| Incomplete coverage | One or more completion_criteria not addressed | blocker |
| Terminology inconsistency | Key terms used interchangeably or ambiguously | minor |
| Weak transitions | Sections do not connect logically | minor |

## Priority Rules

1. **Blockers first.** If there is a blocker, the verdict is `revision_required` regardless of other findings.
2. **Then major findings.** Two or more major findings typically warrant `revision_required`.
3. **Then minor findings.** Minor findings alone do not require revision. They are noted for awareness.
4. **One blocker is enough.** Do not soften a blocker finding by noting that everything else is fine. A blocker blocks.

## Re-Review Criteria

| Condition | Re-Review Required? |
|---|---|
| Blocker finding was addressed in revision | Yes |
| Major finding was addressed in revision | Yes |
| Only minor findings existed, writer chose to address them | No (single-pass sufficient) |
| Human rejection triggered revision | Yes |
| Scope or constraints changed during revision | Yes |

**Revision loop limit**: Max 2 revision cycles. One cycle = one Review → Revision pair. After 2 cycles (Review → Revision → Review → Revision → Review), if the Reviewer still produces `revision_required`, the orchestration escalates to human instead of routing to the Writer. Counting method: the orchestration counts Handoff Payloads with `stage_to: Revision` (from Reviewer to Writer). When this count reaches 2, escalation triggers on the next `revision_required` verdict.
