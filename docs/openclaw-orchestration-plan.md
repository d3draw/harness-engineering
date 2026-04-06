# OpenClaw Orchestration Plan

How OpenClaw serves as the workflow coordinator for Harness Engineering.

## OpenClaw as Workflow Coordinator

OpenClaw manages the session lifecycle for each agent. It does not perform work — it routes, tracks, and enforces workflow rules.

**Coordinator responsibilities:**
1. Read the Task Object to determine the current stage and next action.
2. Launch the appropriate agent session with role-specific context.
3. Wait for the agent session to complete.
4. Read the updated Task Object and Handoff Payload.
5. Validate the state transition.
6. Route to the next stage or handle failure (retry, rollback, escalation).

## Session Role Mapping

Each agent maps to an OpenClaw session with a dedicated `CLAUDE.md`.

| Agent | CLAUDE.md Contents |
|---|---|
| PM | PM role definition, request-decomposition skill, handoff-format skill, Task Object location, output expectations |
| Research | Research role definition, research-planning skill, handoff-format skill, Task Object location, research plan/findings output format |
| Writer | Writer role definition, draft-writing skill, handoff-format skill, Task Object location, deliverable format requirements |
| Reviewer | Reviewer role definition, review-checklist skill, handoff-format skill, Task Object location, Review Result output format |
| Executor | Executor role definition, handoff-format skill, Task Object location, Final Package output format, approval gate instructions |

**Session launch pattern:**
```
1. Coordinator reads state/tasks/{task_id}.json
2. Coordinator determines: current_stage → assigned_agent → session CLAUDE.md
3. Coordinator launches agent session
4. Agent reads Task Object + latest handoff
5. Agent performs work, produces artifact
6. Agent writes updated Task Object + new Handoff Payload
7. Agent session ends
8. Coordinator reads updated Task Object
9. Coordinator validates transition → routes to next stage
```

## Stage Routing

The coordinator uses `current_stage` and `current_status` to determine the next action.

| Current Stage | Current Status | Coordinator Action |
|---|---|---|
| Intake | in_progress → completed | Launch Decomposition (PM session) |
| Decomposition | in_progress → completed | Launch Research Planning (Research session) |
| Research Planning | completed | Launch Research Execution (Research session) |
| Research Execution | completed | Launch Draft Writing (Writer session) |
| Draft Writing | needs_review | Launch Review (Reviewer session) |
| Review | approved | Launch Finalization (Executor session) |
| Review | needs_revision | Launch Revision (Writer session) |
| Revision | needs_review | Launch Review (Reviewer session) — re-review |
| Finalization | completed | Launch Human Approval (Executor + Human) |
| Human Approval | approved | Launch Close (Executor session) |
| Human Approval | rejected | Launch Revision (Writer session) with human feedback |
| Any | escalated | Pause. Notify human. Wait for intervention. |

## Task Object Update Plan

**Concurrency constraint**: The MVP assumes strictly serial execution — one agent session active at a time. Only one session reads or writes the Task Object at any given moment. No locking mechanism is required for serial execution. If future versions introduce parallel stages, a file-level lock or versioned write (read version → write only if version matches) must be added to prevent conflicting updates.

Each agent session follows this read-write pattern:

**On session start:**
1. Read `state/tasks/{task_id}.json`.
2. Read the latest Handoff Payload from `state/handoffs/`.
3. Set `current_status` to `in_progress`.
4. Write updated Task Object.

**On session end (success):**
1. Update `current_status` to the appropriate exit status.
2. Set `latest_artifact` to the produced artifact path.
3. Set `next_action` and `next_owner`.
4. Write Handoff Payload to `state/handoffs/`.
5. Append Handoff Payload summary to `handoff_history`.
6. Write updated Task Object.

**On session end (failure):**
1. Increment `retry_count`.
2. If `retry_count` < 2: keep `current_stage`, set `current_status` to `in_progress`.
3. If `retry_count` = 2: coordinator handles rollback.
4. Write updated Task Object with failure context.

## Artifact Handling

- Artifacts are stored in the `state/` directory tree.
- Naming follows [file-format-policy.md](file-format-policy.md): `{task_id}_{stage}_{type}_{version}.{ext}`.
- Each agent session writes artifacts to the appropriate subdirectory.
- The Task Object `latest_artifact` field always points to the most recent artifact.
- The Final Package `artifacts` list references all artifacts produced during execution.

## Approval Handling

Human Approval is not an agent-only session. It requires human input.

**Approval flow:**
1. Executor session assembles the Final Package.
2. Coordinator detects `current_stage: Human Approval`.
3. Coordinator presents the Final Package to the human (via Claude Code CLI or equivalent).
4. Human reviews the deliverable and execution trace.
5. Human sets `approval_status` to `approved` or `rejected` with optional feedback.
6. Coordinator reads the updated Task Object and routes accordingly.

The coordinator does not auto-approve. The coordinator does not skip this stage.

## Retry and Recovery Plan

| Condition | Coordinator Action |
|---|---|
| Agent session fails, retry_count < 2 | Increment retry_count, re-launch same agent session |
| Agent session fails, retry_count = 2 | Rollback: set previous stage as current, reset retry_count, re-launch previous agent with failure context |
| Rollback fails | Escalate: set current_status to escalated, pause workflow, notify human |
| Human resumes after escalation | Reset current_status to pending, re-launch current agent session |
| Human aborts after escalation | Set current_stage to Close, current_status to closed |

**Recovery context preservation:**
- On retry: Task Object retains all state; only retry_count changes.
- On rollback: Handoff Payload includes `escalation_note` describing the failure and what was attempted.
- On escalation: Task Object records the escalation in `handoff_history`.
