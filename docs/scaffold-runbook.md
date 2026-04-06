# Scaffold Runbook

Step-by-step guide for executing a `proposal-draft` workflow run using the Harness Engineering scaffold.

## Pre-Run Checklist

Before starting a run, verify:

- [ ] All agent definitions exist in `agents/` and contain role, inputs, outputs, constraints.
- [ ] All skill definitions exist in `skills/` and contain procedure, inputs, output format.
- [ ] Orchestration flow exists in `orchestration/proposal-draft-flow.md`.
- [ ] Task Object schema matches [task-object.md](task-object.md).
- [ ] State directories exist: `state/tasks/`, `state/handoffs/`, `state/reviews/`, `state/final-packages/`.
- [ ] Naming conventions follow [file-format-policy.md](file-format-policy.md).
- [ ] A user request is ready (see `scenarios/proposal-draft/input-example.md` for format).

## Execution Modes

### Mode 1: Manual Stage-by-Stage (Recommended for MVP)

The operator manually triggers each stage transition. This provides maximum visibility and control.

1. Create the Task Object from the user request (Intake).
2. Run the PM agent for Decomposition. Inspect the output.
3. Run the Research agent for Research Planning. Inspect the output.
4. Run the Research agent for Research Execution. Inspect the output.
5. Run the Writer agent for Draft Writing. Inspect the output.
6. Run the Reviewer agent for Review. Inspect the Review Result.
7. If revision_required: run the Writer agent for Revision, then re-run Review.
8. Run the Executor agent for Finalization. Inspect the Final Package.
9. Present the Final Package for Human Approval.
10. If approved: run the Executor agent for Close.

**At each transition**: read the Task Object JSON and verify `current_stage`, `current_status`, `assigned_agent`, and `latest_artifact` are correct.

### Mode 2: Coordinator-Driven (Semi-Automated)

The OpenClaw coordinator manages stage transitions automatically, pausing only at Human Approval and on escalation.

1. Provide the user request to the coordinator.
2. The coordinator runs stages 1-8 automatically.
3. The coordinator pauses at Human Approval.
4. Human reviews and approves or rejects.
5. The coordinator completes Close or routes to Revision.

**Monitoring**: inspect `state/tasks/{task_id}.json` at any time to see current state.

### Mode 3: Fully Manual (Debugging)

The operator acts as the orchestrator: manually creating Task Object JSON, running agents individually, writing Handoff Payloads by hand. Useful for debugging individual stages.

## Runtime-Specific Notes

### OpenClaw

- Each agent runs in a separate OpenClaw session.
- The coordinator session manages the workflow loop.
- Agent sessions read/write files in the shared workspace.
- Use `CLAUDE.md` in each agent session to inject role definition and skill procedures.

### Codex

- Suitable for Research Execution and Draft Writing stages.
- Provide the full input package (see [codex-integration-notes.md](codex-integration-notes.md)).
- Parse Codex output and write it to the state directory.
- If Codex fails, fall back to OpenClaw agent session.

### Claude Code

- Suitable for Human Approval and escalated stages.
- Human interacts directly via CLI.
- Task Object and artifacts are accessible as files in the workspace.

## Post-Run Validation

After a run completes (task reaches Close):

- [ ] `current_stage` is `Close` and `current_status` is `closed`.
- [ ] `review_status` is `accepted`.
- [ ] `approval_status` is `approved` with `approved_by` and `approval_timestamp` set.
- [ ] `handoff_history` contains entries for all stage transitions.
- [ ] All artifacts referenced in the Task Object exist on disk.
- [ ] A Final Package exists in `state/final-packages/`.
- [ ] The Final Package `artifacts` list matches the files on disk.
- [ ] No `open_questions` remain unresolved (or they are documented as accepted risks).

## Failure Handling During a Run

| Failure | Action |
|---|---|
| Agent produces incomplete output | Check which required fields are missing. Retry the stage (up to 2 times). |
| Agent produces wrong artifact type | Verify the agent's CLAUDE.md includes the correct output format. Fix and retry. |
| Handoff Payload missing required fields | Do not transition. Fix the Handoff Payload or re-run the stage. |
| Task Object state is inconsistent | Inspect the JSON against [state-transition-table.md](state-transition-table.md) validation rules. **Safe to edit manually**: `current_status`, `retry_count`, `next_action`, `next_owner`, `open_questions`, `risks`. **Edit with caution**: `current_stage`, `assigned_agent` (must match the agent-stage mapping). **Never edit manually**: `task_id`, `handoff_history` (append-only), `review_status` (only set by Reviewer), `approval_status` (only set by Human). After manual correction, re-run the validation rules before resuming the workflow. |
| Reviewer rejects after 2 revision cycles | Escalate to human. Human decides: provide additional guidance for revision, or accept with noted limitations. |
| Human rejects at approval | Route to Revision with human feedback. If human rejects twice, discuss scope or constraints with user. |

## Human Checkpoints

These are the points where a human should inspect progress, even in semi-automated mode:

1. **After Decomposition**: Verify scope, constraints, and completion_criteria are correct before research begins.
2. **After Review**: Verify the Review Result is reasonable and actionable before revision (if needed).
3. **Human Approval**: Required. The human reviews the Final Package and decides.

## Recommended MVP Run Sequence

For the first run:

1. Use Mode 1 (Manual Stage-by-Stage).
2. Use a simple, well-defined user request (see `scenarios/proposal-draft/input-example.md`).
3. Inspect every Task Object update and Handoff Payload.
4. Record any issues encountered.
5. After successful completion, review the full execution trace.
6. Document what worked and what needs improvement before attempting Mode 2.
