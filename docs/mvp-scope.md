# MVP Scope

## MVP Goal

Complete one end-to-end run of the `proposal-draft` scenario with:
- All 10 stages executed in sequence.
- All 5 agents performing their assigned roles.
- All 5 skills invoked at the appropriate stages.
- Task Object tracking state accurately across all transitions.
- Handoff Payloads carrying full context between agents.
- Review producing a structured Review Result.
- Human approval recorded as a separate, explicit action.
- All artifacts produced and correctly referenced.

## In Scope

- **One scenario**: `proposal-draft`. No other scenarios.
- **5 agents**: PM, Research, Writer, Reviewer, Executor. No additional agents.
- **5 skills**: request-decomposition, research-planning, draft-writing, review-checklist, handoff-format. No additional skills.
- **10 stages**: Intake through Close. Full sequential execution.
- **Task Object**: JSON-based state tracking per [task-object.md](task-object.md).
- **Handoff Payloads**: Structured context transfer at every stage transition.
- **Review Result**: Structured review output with verdict, findings, and revision instructions.
- **Final Package**: Assembled deliverable with artifacts, review history, and metadata.
- **Human approval**: Manual sign-off at the Human Approval stage.
- **Retry logic**: Up to 2 retries per stage.
- **Rollback**: To previous stage on repeated failure.
- **Escalation**: To human when rollback does not resolve.
- **State directory structure**: `state/tasks/`, `state/handoffs/`, `state/reviews/`, `state/final-packages/`.

## Out of Scope

- **Multiple concurrent tasks.** The MVP processes one task at a time.
- **Agent auto-selection.** The orchestration flow is pre-defined. No dynamic routing.
- **Persistent memory across scenarios.** Each task run is independent.
- **UI or dashboard.** State inspection is via JSON files.
- **Automated approval.** Human approval is always manual.
- **Multi-scenario orchestration.** Only `proposal-draft` is supported.
- **Parallel stage execution.** All stages are sequential.
- **Agent-to-agent direct communication.** All communication goes through Task Object and Handoff Payloads.
- **Performance optimization.** Latency, throughput, and caching are not concerns for the MVP.
- **External integrations.** No APIs, databases, or third-party services beyond the runtime environment.

## Failure Shape

What a failed MVP looks like — these conditions indicate the scaffold is not working:

- **Untraceable state**: The Task Object does not accurately reflect what stage the task is in or what has happened.
- **Skipped stages**: A stage is bypassed without explicit justification (e.g., jumping from Decomposition to Draft Writing).
- **Lost context**: A Handoff Payload is missing required fields, or the receiving agent lacks information needed to do its work.
- **Conflated review and approval**: The Reviewer approves the task, or the human performs a quality review instead of a go/no-go decision.
- **No artifacts**: A stage completes without producing a referenced artifact.
- **Silent failures**: A stage fails without updating retry_count or triggering rollback/escalation.

## Exit Criteria

The MVP is considered successful when:

1. A `proposal-draft` task runs from Intake to Close without manual state fixes.
2. The Task Object at Close contains: `current_stage: Close`, `current_status: closed`, `review_status: accepted`, `approval_status: approved`.
3. All 10 stages have at least one entry in `handoff_history`.
4. At least one Review Result exists in `state/reviews/`.
5. A Final Package exists in `state/final-packages/`.
6. The human approval is recorded with `approved_by` and `approval_timestamp`.
7. All artifacts referenced in the Task Object and Final Package exist on disk.
