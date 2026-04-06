# Skill: Review Checklist

## Basic Information

- **Name**: Review Checklist
- **ID**: `review-checklist`
- **Version**: 1.0
- **Used by**: Reviewer Agent

## Purpose

Systematically evaluate a draft deliverable against defined criteria and produce a structured Review Result with verdict, findings, and revision instructions.

## When to Use

- At the Review stage, after the Writer Agent produces a draft.
- At re-review, after the Writer Agent produces a revised draft.

## When Not to Use

- Before a draft exists (this skill evaluates, not creates).
- For approval decisions (approval is a separate human action).

## Required Background Knowledge

- Understanding of the deliverable_type and what quality looks like for that type.
- Ability to evaluate claims against evidence.
- Understanding of the difference between review (quality judgment) and approval (go/no-go sign-off).

## Inputs

| Input | Source | Description |
|---|---|---|
| draft | Artifact | The draft to evaluate |
| scope | Task Object | What the draft should cover |
| out_of_scope | Task Object | What the draft should not cover |
| constraints | Task Object | Hard requirements to verify against |
| completion_criteria | Task Object | Specific conditions the draft must satisfy |
| research_findings | Artifact | Evidence the draft should be grounded in |

## Procedure

Evaluate the draft in this order. Record findings as you go.

### Step 1: Scope Alignment

- Does the draft address the user_goal?
- Does the draft stay within scope?
- Does the draft include out_of_scope content?
- **Finding category**: `scope_alignment`

### Step 2: Completeness

- Walk through each item in completion_criteria.
- For each criterion: is it addressed in the draft? (yes/no)
- If no: record as finding with severity `blocker`.
- **Finding category**: `completeness`

### Step 3: Accuracy

- Compare claims in the draft against research findings.
- Are claims supported by evidence?
- Are there unsupported assertions?
- **Finding category**: `accuracy`

### Step 4: Structure

- Does the draft follow the expected format for its deliverable_type?
- Is the content logically organized?
- Are sections in a reasonable order?
- **Finding category**: `structure`

### Step 5: Constraint Compliance

- Check each constraint (word count, format, specific requirements).
- Is each constraint met?
- **Finding category**: `constraint_compliance`

### Step 6: Clarity

- Is the language clear and unambiguous?
- Are terms used consistently?
- Is jargon defined or avoided?
- **Finding category**: `clarity`

## Decision Rules

**Verdict = `revision_required`** if any of these are true:
- At least one finding with severity `blocker`.
- Two or more findings with severity `major`.

Note: A missing completion criterion is always a `completeness` finding with severity `blocker` — it cannot be minor, because completion_criteria are the minimum requirements for the deliverable. This means completeness gaps are already covered by the blocker rule above.

**Verdict = `accepted`** if:
- No `blocker` findings.
- At most one `major` finding that does not compromise the deliverable's purpose.
- All completion_criteria are addressed.

**re_review_required = true** if:
- Any `blocker` or `major` finding triggered revision.
- Scope or constraints changed during the review cycle.

**re_review_required = false** if:
- Only `minor` findings exist and the Writer chose to address them.

## Output Format

Review Result per [data-model.md](../docs/data-model.md):

```json
{
  "task_id": "...",
  "reviewer_agent": "Reviewer",
  "stage": "Review",
  "verdict": "accepted | revision_required",
  "findings": [
    {
      "category": "scope_alignment | completeness | accuracy | structure | constraint_compliance | clarity",
      "severity": "blocker | major | minor",
      "description": "What the issue is — specific, not vague",
      "recommendation": "What should change — actionable"
    }
  ],
  "revision_instructions": "Ordered list of specific changes the Writer must make (null if accepted)",
  "re_review_required": true | false,
  "timestamp": "ISO 8601"
}
```

## Exception Handling

| Exception | Action |
|---|---|
| Draft is completely off-topic | verdict = revision_required, blocker finding, add escalation_note |
| Research findings are insufficient to verify accuracy | Note in findings as `accuracy` / `minor`, do not block on this alone |
| Constraints are contradictory | Note in findings, flag as open_question for human resolution |
| Draft is fundamentally unsalvageable | verdict = revision_required, blocker finding, escalation_note recommending human intervention |

## Validation Checklist

- [ ] All 6 evaluation steps were completed.
- [ ] Every finding has category, severity, description, and recommendation.
- [ ] Verdict is consistent with findings (blocker → revision_required).
- [ ] Revision instructions are specific and actionable (if applicable).
- [ ] Review Result matches the data model schema.
- [ ] No new requirements were introduced that are not in completion_criteria.

## Failure Cases

| Failure | Result |
|---|---|
| Review produces only "looks good" with no findings | Retry — even accepted drafts should have at least a completeness check recorded |
| Findings are vague ("needs improvement") | Retry — findings must be specific and actionable |
| Verdict contradicts findings | Retry — logic must be consistent |
| Reviewer edits the draft | Violation — Reviewer evaluates only, Writer revises |

## Example

**Input**: Draft = rate limiting spec v1, completion_criteria = [algorithm, configuration, error responses, retry guidance, per-client/endpoint, HTTP 429]

**Procedure execution**:
1. Scope alignment: draft covers rate limiting for public APIs. ✓ No out_of_scope content. ✓
2. Completeness: algorithm ✓, configuration ✓, error responses ✓, retry guidance ✗ (missing), per-client/endpoint ✓, HTTP 429 ✓. **Finding: {completeness, blocker, "Client retry guidance section missing", "Add section covering backoff strategy and Retry-After header"}**
3. Accuracy: algorithm comparison matches research. ✓ Headers match RFC. ✓
4. Structure: specification format followed. ✓
5. Constraint compliance: 3100 words (within 2000-4000). ✓
6. Clarity: "rate" and "throughput" used interchangeably. **Finding: {clarity, minor, "Inconsistent terminology", "Standardize on 'request rate'"}**

**Output**: verdict = revision_required, revision_instructions = "1. Add client retry guidance section. 2. Standardize terminology to 'request rate'.", re_review_required = true.
