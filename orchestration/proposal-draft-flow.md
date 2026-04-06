# Orchestration: proposal-draft

The orchestration flow for the `proposal-draft` scenario. This is the pilot scenario for Harness Engineering.

## Scenario

- **Scenario Type**: `proposal-draft`
- **Description**: Produces a structured written proposal from a user request through decomposition, research, drafting, review, and human-approved finalization.

## Start Condition

User submits a proposal request. A Task Object is created with `scenario_type: proposal-draft`.

## End Condition

Task Object has `current_stage: Close`, `current_status: closed`, `review_status: accepted`, `approval_status: approved`.

## Stage Overview

| # | Stage | Agent | Description |
|---|---|---|---|
| 1 | Intake | PM | Capture user request, create Task Object |
| 2 | Decomposition | PM | Define scope, constraints, completion criteria |
| 3 | Research Planning | Research | Define research questions and sources |
| 4 | Research Execution | Research | Gather evidence, produce findings |
| 5 | Draft Writing | Writer | Generate draft from scope + findings |
| 6 | Review | Reviewer | Evaluate draft, produce Review Result |
| 7 | Revision | Writer | Apply revisions per review instructions |
| 8 | Finalization | Executor | Assemble Final Package |
| 9 | Human Approval | Executor + Human | Human reviews and approves/rejects |
| 10 | Close | Executor | Archive task, terminal state |

## Stage Definitions

### Stage 1: Intake

- **Agent**: PM
- **Skills**: none (intake is capture, not analysis)
- **Entry Condition**: User submits a request
- **Execution**:
  1. Receive raw user request.
  2. Create Task Object with task_id, user_goal (verbatim), scenario_type, deliverable_type, priority.
  3. Set current_stage: Intake, current_status: in_progress, assigned_agent: PM.
- **Exit Condition**: Task Object created with required fields.
- **Artifacts Produced**: Task Object (state/tasks/{task_id}.json).
- **Handoff**: Internal (PM continues to Decomposition).

### Stage 2: Decomposition

- **Agent**: PM
- **Skills**: request-decomposition, handoff-format
- **Entry Condition**: Task Object exists with user_goal.
- **Execution**:
  1. Invoke request-decomposition to define scope, out_of_scope, constraints, completion_criteria.
  2. Identify open_questions and risks.
  3. Produce scope artifact.
  4. Produce Handoff Payload for Research Agent.
- **Exit Condition**: scope, out_of_scope, constraints, completion_criteria populated.
- **Artifacts Produced**: `{task_id}_decomposition_scope_v1.json`
- **Handoff**: To Research Agent.

### Stage 3: Research Planning

- **Agent**: Research
- **Skills**: research-planning, handoff-format
- **Entry Condition**: Decomposition handoff received with scope.
- **Execution**:
  1. Invoke research-planning to derive questions, sources, criteria.
  2. Produce research plan artifact.
- **Exit Condition**: Research plan artifact produced.
- **Artifacts Produced**: `{task_id}_research-planning_plan_v1.json`
- **Handoff**: Internal (Research continues to Research Execution).

### Stage 4: Research Execution

- **Agent**: Research
- **Skills**: handoff-format
- **Entry Condition**: Research plan exists.
- **Execution**:
  1. Execute research plan: gather evidence, evaluate sources.
  2. Synthesize findings.
  3. Produce findings artifact.
  4. Produce Handoff Payload for Writer Agent.
- **Exit Condition**: Research findings artifact produced.
- **Artifacts Produced**: `{task_id}_research-execution_findings_v1.json`
- **Handoff**: To Writer Agent.

### Stage 5: Draft Writing

- **Agent**: Writer
- **Skills**: draft-writing, handoff-format
- **Entry Condition**: Research findings available, scope and constraints defined.
- **Execution**:
  1. Invoke draft-writing to generate draft from inputs.
  2. Produce draft artifact.
  3. Set current_status to needs_review.
  4. Produce Handoff Payload for Reviewer Agent.
- **Exit Condition**: Draft artifact produced, status = needs_review.
- **Artifacts Produced**: `{task_id}_draft-writing_draft_v1.md`
- **Handoff**: To Reviewer Agent.

### Stage 6: Review

- **Agent**: Reviewer
- **Skills**: review-checklist, handoff-format
- **Entry Condition**: Draft artifact exists.
- **Execution**:
  1. Invoke review-checklist to evaluate the draft.
  2. Produce Review Result with verdict, findings, revision instructions.
  3. Update review_status.
  4. Produce Handoff Payload.
- **Exit Condition**: Review Result produced.
- **Artifacts Produced**: `{task_id}_review_result_v{n}.json`
- **Handoff**: To Executor (if accepted) or Writer (if revision_required).

### Stage 7: Revision

- **Agent**: Writer
- **Skills**: draft-writing (adapted), handoff-format
- **Entry Condition**: Review Result with verdict = revision_required.
- **Execution**:
  1. Read revision_instructions from Review Result.
  2. Apply changes to the draft.
  3. Produce revised draft artifact (version incremented).
  4. Set current_status to needs_review.
  5. Produce Handoff Payload for Reviewer Agent.
- **Exit Condition**: Revised draft produced.
- **Artifacts Produced**: `{task_id}_draft-writing_draft_v{n+1}.md`
- **Handoff**: To Reviewer Agent for re-review.

### Stage 8: Finalization

- **Agent**: Executor
- **Skills**: handoff-format
- **Entry Condition**: review_status = accepted.
- **Execution**:
  1. Verify all prior stages completed.
  2. Verify all artifacts exist on disk.
  3. Assemble Final Package.
  4. Set approval_status to pending_approval.
- **Exit Condition**: Final Package assembled.
- **Artifacts Produced**: `{task_id}_final.json` in state/final-packages/
- **Handoff**: To Human Approval.

### Stage 9: Human Approval

- **Agent**: Executor (facilitates), Human (decides)
- **Skills**: none
- **Entry Condition**: Final Package exists.
- **Execution**:
  1. Present Final Package to human.
  2. Human reviews deliverable and execution trace.
  3. Human sets approval_status to approved or rejected.
  4. If rejected: human provides feedback.
- **Exit Condition**: approval_status set by human.
- **Handoff**: To Close (approved) or Revision (rejected, with human feedback).

### Stage 10: Close

- **Agent**: Executor
- **Skills**: none
- **Entry Condition**: approval_status = approved.
- **Execution**:
  1. Set current_stage: Close, current_status: closed.
  2. Archive Task Object and Final Package.
- **Exit Condition**: Task is terminal.
- **Artifacts Produced**: Final Task Object (updated).

## Handoff Rules

Every stage transition produces a Handoff Payload per [data-model.md](../docs/data-model.md). Required fields:

- `from_agent`, `to_agent`: who is handing off and who receives.
- `summary`: concise outcome of the completed stage.
- `artifacts_produced`: paths to all artifacts created.
- `action_required`: specific action for the next agent.
- `success_condition`: verifiable target for the next stage.

No stage may transition without a complete Handoff Payload. Incomplete handoffs block the transition.

## Retry Rules

- Maximum 2 retries per stage.
- On retry: `retry_count` increments, `current_status` resets to `in_progress`, same agent re-executes.
- `retry_count` resets to 0 on any stage transition.
- The third failure triggers rollback.
- **Responsibility**: In coordinator-driven mode (Mode 2), the orchestration layer increments `retry_count` automatically. In manual mode (Mode 1), the operator increments `retry_count` in the Task Object JSON before re-running the agent. The agent itself never modifies `retry_count` — this is always an orchestration concern.

## Rollback Rules

- Rollback target: the immediately previous stage.
- `current_status` set to `pending` on the rollback target.
- `retry_count` resets to 0.
- Handoff Payload for rollback must include `escalation_note` with failure description.
- Rollback from Intake: not possible; Intake failure escalates directly.

## Human Escalation Rules

- Triggered when rollback does not resolve the issue.
- `current_status` set to `escalated`.
- Workflow pauses.
- Human options: resume (retry current stage), rollback (to a specific earlier stage), abort (close as failed).
- Also triggered when the Revision loop exceeds 2 cycles without acceptance. A revision cycle = one Review → Revision pair. The orchestration counts the number of Handoff Payloads with `stage_to: Revision` (from Reviewer to Writer). When this count reaches 2 and the Reviewer still produces `revision_required`, the orchestration escalates instead of routing to the Writer.

## Approval Rules

- **Review** (Stage 6): Reviewer agent evaluates quality. Produces a Review Result with verdict = `accepted` or `revision_required`. Sets `review_status`. The Reviewer does not approve the task.
- **Approval** (Stage 9): Human evaluates the Final Package. Sets `approval_status` to `approved` or `rejected`. Only a human can approve.
- These are separate stages, separate actors, separate fields. They must never be conflated.

## Failure Modes

| Failure | Stage | Effect | Recovery |
|---|---|---|---|
| User request too vague | Decomposition | Task blocked | PM populates open_questions, escalates to human |
| Insufficient research evidence | Research Execution | Partial findings | Retry with broader sources; if 2 retries fail, rollback to Research Planning |
| Draft ignores scope | Draft Writing | Quality failure | Retry; if 2 retries fail, rollback to Research Execution |
| Review too vague | Review | Writer cannot revise | Retry review; if 2 retries fail, escalate |
| Revision does not address instructions | Revision | Re-review fails | Retry revision; if 2 retries fail, escalate |
| Missing artifacts at finalization | Finalization | Package incomplete | Trace and recover artifacts; if unrecoverable, escalate |
| Human rejects twice | Human Approval | Repeated rejection | Discuss scope/constraints with user; may require restart |

## Observability Notes

At any point, the Task Object provides:
- `current_stage` + `current_status`: where the task is and what is happening.
- `assigned_agent`: who is responsible.
- `retry_count`: how many retries have occurred in the current stage.
- `handoff_history`: complete transition record with timestamps.
- `review_status` + `approval_status`: independent progress tracking for review and approval.
- `latest_artifact`: pointer to the most recent output.
- `open_questions` + `risks`: known issues.
- `next_action` + `next_owner`: what should happen next and who should do it.
