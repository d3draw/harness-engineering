# Skill: Draft Writing

## Basic Information

- **Name**: Draft Writing
- **ID**: `draft-writing`
- **Version**: 1.0
- **Used by**: Writer Agent

## Purpose

Generate a structured draft deliverable from defined scope, research findings, and constraints.

## When to Use

- At the Draft Writing stage, after research findings are available.
- At the Revision stage, when applying changes per review instructions (adapted procedure).

## When Not to Use

- When no research findings exist (Draft Writing requires evidence).
- When the task only requires editing an existing document (this skill creates drafts, not edits).

## Required Background Knowledge

- Understanding of the deliverable_type and its expected structure.
- Ability to organize content logically for the target audience.
- Understanding of how to incorporate research findings as supporting evidence.

## Inputs

| Input | Source | Description |
|---|---|---|
| scope | Task Object | What to cover |
| out_of_scope | Task Object | What to exclude |
| constraints | Task Object | Format, length, and other hard requirements |
| completion_criteria | Task Object | Conditions the draft must satisfy |
| deliverable_type | Task Object | Expected output format (document, specification, report, etc.) |
| research_findings | Artifact | Structured findings from Research Execution |
| Handoff Payload | Research Agent | Context including action_required and success_condition |

**Additional inputs for Revision:**

| Input | Source | Description |
|---|---|---|
| review_result | Artifact | Review Result with revision_instructions |
| previous_draft | Artifact | The draft to be revised |

## Procedure

### Draft Writing

1. **Review inputs.** Read scope, constraints, completion_criteria, and research findings. Verify you have enough information to draft.

2. **Outline the deliverable.** Based on deliverable_type, create a section outline that covers all scope items. Map each scope item to one or more sections.

3. **Incorporate research.** For each section, identify relevant research findings. Attribute findings to their sources.

4. **Write sections.** Draft each section following the outline. Prioritize clarity and completeness over style.

5. **Check constraints.** Verify the draft meets all constraints: word count, format requirements, required sections.

6. **Check completion_criteria.** Walk through each criterion and verify it is addressed in the draft.

7. **Identify gaps.** If any scope item or completion criterion is not fully covered, note it in `open_questions`.

### Revision (adapted procedure)

1. **Read revision_instructions.** Understand exactly what changes are required.

2. **Apply changes.** Address each instruction specifically. Do not make unrelated changes.

3. **Verify.** Confirm each revision_instruction has been addressed.

4. **Increment version.** Save as `_v{n+1}`.

## Decision Rules

- If research findings are insufficient for a scope item: check severity. If the scope item maps to a `completion_criteria` entry and no evidence exists at all, set `current_status` to `blocked` and escalate — a draft without evidence for a required criterion will be rejected at Review. If partial evidence exists, write what can be supported and note the gap in `open_questions`.
- If constraints conflict (e.g., scope requires more content than word limit allows): prioritize completion_criteria items by their order, document the tradeoff in `open_questions`.
- If deliverable_type is unfamiliar: use a standard structure (introduction, body sections, conclusion).
- During revision: only change what the revision_instructions specify. Do not "improve" other sections.

## Output Format

Draft artifact: `{task_id}_draft-writing_draft_v{n}.md`

The draft should follow the structure appropriate for its deliverable_type:

**Specification**: Title, Overview, Sections per scope item, Configuration/Parameters, Error Handling, Appendix.
**Report**: Title, Executive Summary, Findings, Analysis, Recommendations, References.
**Document**: Title, Introduction, Body Sections, Conclusion.

## Exception Handling

| Exception | Action |
|---|---|
| Research findings do not cover a scope item | Draft what is possible, add to open_questions |
| Word count significantly exceeds constraint | Trim lower-priority sections, note tradeoff |
| Word count significantly below constraint | Expand high-priority sections with additional detail |
| Revision instructions are contradictory | Apply best interpretation, note ambiguity in Handoff Payload |

## Validation Checklist

- [ ] Every scope item has at least one corresponding section.
- [ ] Research findings are incorporated and attributed.
- [ ] All completion_criteria are addressed.
- [ ] Word count is within constraint range.
- [ ] Format matches deliverable_type expectations.
- [ ] No out_of_scope content is included.
- [ ] For revision: every revision_instruction is addressed.

## Failure Cases

| Failure | Result |
|---|---|
| Draft does not address user_goal | Retry with closer attention to scope |
| Research findings ignored | Retry — draft must be evidence-grounded |
| Format does not match deliverable_type | Retry with correct structure |
| Revision does not address all instructions | Retry — all instructions must be covered |

## Example

**Input**: scope = rate limiting spec, findings = token bucket + headers + retry best practices, constraints = 2000-4000 words, deliverable_type = specification

**Procedure execution**:
1. Inputs verified: scope, findings, constraints, criteria all available.
2. Outline: [1. Overview, 2. Algorithm Selection (Token Bucket), 3. Configuration Parameters, 4. Error Responses (HTTP 429), 5. Client Retry Guidance, 6. Appendix: Algorithm Comparison]
3. Research mapped: RQ1 findings → sections 2+6, RQ2 findings → section 4, RQ3 findings → section 5.
4. Sections drafted.
5. Word count check: 3200 words. ✓ (within 2000-4000)
6. Completion criteria check: algorithm ✓, configuration ✓, error responses ✓, retry guidance ✓, per-client/endpoint ✓.
7. No gaps identified.
8. Output: `task_01HX..._draft-writing_draft_v1.md`
