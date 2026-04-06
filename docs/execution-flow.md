# Execution Flow

This document defines the 10-stage execution model for Harness Engineering workflows. The pilot scenario (`proposal-draft`) uses all 10 stages in sequence.

## Stage Overview

| # | Stage | Agent | Entry Condition | Exit Condition |
|---|---|---|---|---|
| 1 | Intake | PM | User submits request | Task Object created with user_goal and priority |
| 2 | Decomposition | PM | Task Object exists | scope, out_of_scope, constraints, completion_criteria populated |
| 3 | Research Planning | Research | Decomposition handoff received | Research plan artifact produced |
| 4 | Research Execution | Research | Research plan exists | Research findings artifact produced |
| 5 | Draft Writing | Writer | Research findings available | Draft artifact produced |
| 6 | Review | Reviewer | Draft artifact exists | Review Result produced (accepted or revision_required) |
| 7 | Revision | Writer | Review Result with revision_required | Revised draft artifact produced |
| 8 | Finalization | Executor | Draft accepted by Reviewer | Final Package assembled |
| 9 | Human Approval | Executor | Final Package exists | Human sets approval_status |
| 10 | Close | Executor | approval_status = approved | Task Object status = closed |

## Execution Model

Stages execute sequentially. Each stage follows this pattern:

1. **Enter**: Orchestration routes the task to the assigned agent. Status set to `pending`.
2. **Execute**: Agent reads Task Object and handoff, invokes skills, produces artifacts. Status set to `in_progress`.
3. **Validate**: Agent verifies output against stage completion criteria.
4. **Hand off**: Agent produces Handoff Payload with summary, artifacts, open questions, and next action. Status set per exit condition.
5. **Transition**: Orchestration validates the transition and routes to the next stage.

## Stage Definitions

### 1. Intake

**Agent**: PM
**Purpose**: Capture the user's request and create the initial Task Object.

- Receive raw user request.
- Extract user_goal verbatim.
- Set scenario_type, deliverable_type, priority.
- Create Task Object with initial fields.
- Set `current_stage` to Intake, `current_status` to `in_progress`.

**Completion**: Task Object exists with task_id, user_goal, scenario_type, deliverable_type, priority.

### 2. Decomposition

**Agent**: PM
**Skill**: request-decomposition

- Analyze user_goal for scope, constraints, and ambiguity.
- Define scope and out_of_scope.
- Identify constraints (format, length, deadline, regulatory).
- Set completion_criteria.
- Flag open_questions if requirements are unclear.
- If requirements cannot be decomposed: set status to `blocked`, populate open_questions.

**Completion**: scope, out_of_scope, constraints, completion_criteria populated. Handoff Payload sent to Research Agent.

### 3. Research Planning

**Agent**: Research
**Skill**: research-planning

- Receive scope and constraints from PM handoff.
- Define research questions derived from scope.
- Identify source types and evaluation criteria.
- Produce research plan artifact.

**Completion**: Research plan artifact produced and referenced in latest_artifact.

### 4. Research Execution

**Agent**: Research

- Execute the research plan.
- Gather evidence, evaluate sources, synthesize findings.
- Produce structured research findings artifact.
- Note any gaps or contradictions in findings.

**Completion**: Research findings artifact produced. Handoff Payload sent to Writer Agent.

### 5. Draft Writing

**Agent**: Writer
**Skill**: draft-writing

- Receive scope, constraints, completion_criteria, and research findings.
- Generate draft matching deliverable_type specification.
- Structure draft according to scope requirements.
- Incorporate research findings with attribution.

**Completion**: Draft artifact produced. Handoff Payload sent to Reviewer Agent.

### 6. Review

**Agent**: Reviewer
**Skill**: review-checklist

- Receive draft, scope, research findings, and completion_criteria.
- Evaluate draft against completion_criteria, constraints, and quality standards.
- Produce Review Result with verdict, findings, and revision instructions.
- Verdict: `accepted` (draft meets criteria) or `revision_required` (specific changes needed).
- The Reviewer does not rewrite the draft. The Reviewer does not approve the task. Approval is a separate stage.

**Completion**: Review Result produced. If accepted: handoff to Executor. If revision_required: handoff to Writer with revision instructions.

### 7. Revision

**Agent**: Writer

- Receive Review Result with specific revision instructions.
- Apply required changes to the draft.
- Produce revised draft artifact (incremented version).
- Do not change scope or add content beyond revision instructions.

**Completion**: Revised draft artifact produced. Handoff Payload sent to Reviewer for re-review.

**Loop**: Review → Revision may repeat. Max 2 revision cycles. If the draft is not accepted after 2 revisions, escalate to human.

### 8. Finalization

**Agent**: Executor

- Verify all prior stages completed successfully.
- Verify review_status is `accepted`.
- Assemble Final Package: deliverable, all artifacts, review history, metadata.
- Validate completeness of the Final Package.

**Completion**: Final Package assembled. Handoff to Human Approval.

### 9. Human Approval

**Agent**: Executor (facilitates), Human (decides)

- Present Final Package to human.
- Human reviews deliverable and execution trace.
- Human sets `approval_status` to `approved` or `rejected`.
- If rejected: human provides feedback. Task returns to Revision stage with human feedback as revision instructions.

**Completion**: `approval_status` set by human.

### 10. Close

**Agent**: Executor

- Verify `approval_status` is `approved`.
- Set `current_status` to `closed`.
- Set `current_stage` to `Close`.
- Archive Task Object and Final Package.

**Completion**: Task Object is terminal. No further transitions.

## Retry, Rollback, and Escalation

### Retry

- Any stage can be retried on failure.
- `retry_count` increments on each retry attempt.
- Maximum 2 retries per stage.
- Retry resets `current_status` to `in_progress` without changing `current_stage`.
- Retry preserves the Task Object state from the previous attempt.

### Rollback

- Triggered when retry_count reaches 2 and the stage still fails.
- Rollback moves the task to the previous stage with `current_status` = `pending`.
- `retry_count` resets to 0 for the rolled-back stage.
- The Handoff Payload for rollback includes failure context: what failed, why, and what was attempted.

### Escalation

- Triggered when rollback does not resolve the issue, or when a stage encounters a problem that no agent can handle.
- Sets `current_status` to `escalated`.
- Workflow pauses until a human intervenes.
- Human can: resume (retry the current stage), rollback (to a specific earlier stage), or abort (close the task as failed).

### Revision Loop Limits

- Review → Revision loop: max 2 cycles.
- After 2 revision cycles without acceptance, the task escalates to human.
- The Reviewer cannot endlessly require revisions.

## Approval Logic

Review and approval are separate concerns:

- **Review** (stage 6): Reviewer agent evaluates quality. Produces a structured Review Result. Verdict is `accepted` or `revision_required`. The Reviewer does not approve the final output.
- **Approval** (stage 9): Human evaluates the Final Package. Sets `approval_status` to `approved` or `rejected`. Only a human can approve.

`review_status` and `approval_status` are independent fields on the Task Object. They track different evaluations by different actors.

## Observability

At any point during execution, the Task Object provides:

- `current_stage`: which stage the task is in.
- `current_status`: what is happening within that stage.
- `assigned_agent`: who owns the task right now.
- `retry_count`: how many retries have occurred in the current stage.
- `handoff_history`: complete record of all stage transitions with context.
- `review_status`: current state of the review cycle.
- `approval_status`: current state of human approval.
- `latest_artifact`: pointer to the most recent output.
- `open_questions`: unresolved issues.
- `risks`: identified risks.
- `next_action`: what should happen next.
- `next_owner`: who should act next.
