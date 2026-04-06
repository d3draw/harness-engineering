# State Transition Table

Defines valid state transitions, retry rules, rollback rules, and escalation rules for Harness Engineering workflows.

See also: [task-object.md](task-object.md) for field definitions, [execution-flow.md](execution-flow.md) for stage descriptions.

## Stage Values

| Stage | Description |
|---|---|
| Intake | User request captured, Task Object created |
| Decomposition | Scope, constraints, completion criteria defined |
| Research Planning | Research questions and sources identified |
| Research Execution | Evidence gathered, findings synthesized |
| Draft Writing | Deliverable draft generated |
| Review | Draft evaluated against criteria |
| Revision | Draft revised per review instructions |
| Finalization | Final Package assembled |
| Human Approval | Human reviews and approves or rejects |
| Close | Task archived, terminal state |

## Status Values

| Status | Description | Valid In |
|---|---|---|
| pending | Stage entered, work not started | All stages except Close |
| in_progress | Agent actively working | All stages except Close |
| blocked | Cannot proceed, open_questions populated | All stages except Close |
| needs_review | Work complete, ready for Reviewer | Draft Writing, Revision |
| needs_revision | Reviewer returned with changes | Review |
| approved | Work accepted | Review (by Reviewer), Human Approval (by Human) |
| rejected | Work rejected, significant rework needed | Review, Human Approval |
| escalated | Human intervention required | Any stage |
| closed | Task complete, terminal | Close only |

## Review Status vs Approval Status

These are independent tracking fields. They measure different evaluations by different actors.

| Field | Who Sets It | When | Values |
|---|---|---|---|
| review_status | Reviewer agent | During Review stage | not_started, in_review, revision_required, accepted, rejected |
| approval_status | Human | During Human Approval stage | not_started, pending_approval, approved, rejected |

A task can have `review_status: accepted` and `approval_status: rejected`. This means the Reviewer found the draft acceptable, but the human did not approve the final output. These are not contradictory — they reflect different evaluation criteria.

## Transition Table

### Normal Flow

| From Stage | From Status | Event | To Stage | To Status | Notes |
|---|---|---|---|---|---|
| — | — | User submits request | Intake | pending | Task Object created |
| Intake | pending | PM starts processing | Intake | in_progress | |
| Intake | in_progress | Task Object populated | Decomposition | pending | |
| Decomposition | pending | PM starts decomposition | Decomposition | in_progress | |
| Decomposition | in_progress | Scope defined | Research Planning | pending | Handoff to Research |
| Research Planning | pending | Research starts planning | Research Planning | in_progress | |
| Research Planning | in_progress | Plan produced | Research Execution | pending | |
| Research Execution | pending | Research starts execution | Research Execution | in_progress | |
| Research Execution | in_progress | Findings produced | Draft Writing | pending | Handoff to Writer |
| Draft Writing | pending | Writer starts drafting | Draft Writing | in_progress | |
| Draft Writing | in_progress | Draft produced | Draft Writing | needs_review | |
| Draft Writing | needs_review | Orchestration routes to review | Review | pending | Handoff to Reviewer |
| Review | pending | Reviewer starts review | Review | in_progress | review_status → in_review |
| Review | in_progress | Draft accepted | Review | approved | review_status → accepted |
| Review | approved | Orchestration routes to finalization | Finalization | pending | Handoff to Executor |
| Finalization | pending | Executor starts packaging | Finalization | in_progress | |
| Finalization | in_progress | Package assembled | Human Approval | pending | approval_status → pending_approval |
| Human Approval | pending | Human reviews | Human Approval | in_progress | |
| Human Approval | in_progress | Human approves | Human Approval | approved | approval_status → approved |
| Human Approval | approved | Orchestration routes to close | Close | closed | Terminal |

### Revision Flow

| From Stage | From Status | Event | To Stage | To Status | Notes |
|---|---|---|---|---|---|
| Review | in_progress | Revision required | Review | needs_revision | review_status → revision_required |
| Review | needs_revision | Orchestration routes to revision | Revision | pending | Handoff to Writer with instructions |
| Revision | pending | Writer starts revision | Revision | in_progress | |
| Revision | in_progress | Revision complete | Revision | needs_review | |
| Revision | needs_review | Orchestration routes to re-review | Review | pending | Handoff back to Reviewer |

### Human Rejection Flow

| From Stage | From Status | Event | To Stage | To Status | Notes |
|---|---|---|---|---|---|
| Human Approval | in_progress | Human rejects | Human Approval | rejected | approval_status → rejected |
| Human Approval | rejected | Orchestration routes to revision | Revision | pending | Human feedback as revision instructions |

### Retry Flow

| From Stage | From Status | Event | To Stage | To Status | Notes |
|---|---|---|---|---|---|
| Any | in_progress | Stage fails, retry_count < 2 | Same | in_progress | retry_count increments |

### Rollback Flow

| From Stage | From Status | Event | To Stage | To Status | Notes |
|---|---|---|---|---|---|
| Any | in_progress | Stage fails, retry_count = 2 | Previous stage | pending | retry_count resets to 0 |

### Escalation Flow

| From Stage | From Status | Event | To Stage | To Status | Notes |
|---|---|---|---|---|---|
| Any | any (except closed) | Unresolvable failure | Same | escalated | Workflow pauses |
| Any | escalated | Human resumes | Same | pending | retry_count resets |
| Any | escalated | Human aborts | Close | closed | Terminal, task failed |

## Retry Rules

1. Any stage can be retried on failure.
2. Maximum 2 retries per stage (`retry_count` max value: 2).
3. Retry keeps the task in the same stage and resets `current_status` to `in_progress`.
4. `retry_count` increments on each retry.
5. `retry_count` resets to 0 on any stage transition (including rollback).
6. Retry preserves all Task Object state from the previous attempt.

## Rollback Rules

1. Rollback is triggered when `retry_count` reaches 2 and the stage still fails.
2. Rollback moves the task to the immediately previous stage.
3. `current_status` is set to `pending` on the rolled-back stage.
4. `retry_count` resets to 0.
5. The Handoff Payload for a rollback must include `escalation_note` describing the failure.
6. Rollback from Intake is not possible — Intake failure escalates directly.

## Escalation Rules

1. Escalation sets `current_status` to `escalated` on the current stage.
2. The workflow pauses. No agent processes the task until a human intervenes.
3. A human can: resume (reset status to `pending`), rollback (move to a specific earlier stage), or abort (move to Close with `closed` status).
4. Escalation is logged in `handoff_history`.

## Invalid State Combinations

| Stage | Invalid Status | Reason |
|---|---|---|
| Close | pending, in_progress, blocked, needs_review, needs_revision, approved, rejected, escalated | Close only allows `closed` |
| Intake | needs_review, needs_revision, approved | Intake does not involve review or approval |
| Decomposition | needs_review, approved | Decomposition does not involve review |
| Research Planning | needs_review, approved | Research Planning does not involve review |
| Research Execution | needs_review, approved | Research Execution does not involve review |
| Human Approval | needs_review, needs_revision | Human Approval uses approval_status, not review status fields |

## Validation Rules

1. `current_stage` must be one of the 10 defined stages.
2. `current_status` must be valid for the current stage (see Invalid State Combinations).
3. `assigned_agent` must match the agent that owns the current stage.
4. `retry_count` must be 0, 1, or 2.
5. If `current_status` is `blocked`, `open_questions` must not be empty.
6. If `current_status` is `closed`, `current_stage` must be `Close`.
7. If `approval_status` is `approved`, `review_status` must be `accepted`.
8. `handoff_history` length must equal or exceed the number of stage transitions completed.
