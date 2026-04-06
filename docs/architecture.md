# Architecture

Harness Engineering uses a three-layer architecture: Agents, Skills, and Orchestration. All three layers interact through a shared Task Object that carries state across the workflow.

## Layer Overview

```
┌─────────────────────────────────────────────┐
│              Orchestration Layer             │
│   Stage routing, state transitions, retry,  │
│   rollback, escalation, approval gates      │
├─────────────────────────────────────────────┤
│               Agent Layer                   │
│   PM · Research · Writer · Reviewer · Exec  │
├─────────────────────────────────────────────┤
│               Skill Layer                   │
│   request-decomposition · research-planning │
│   draft-writing · review-checklist          │
│   handoff-format                            │
├─────────────────────────────────────────────┤
│              Task Object                    │
│   Shared state across all layers            │
└─────────────────────────────────────────────┘
```

## Agent Layer

Agents are role-based execution units. Each agent:

- Owns one or more workflow stages.
- Has a defined set of inputs and outputs.
- Invokes specific skills to perform work.
- Reads the Task Object at stage entry and updates it at stage exit.
- Produces a Handoff Payload when transferring work to the next agent.

Agents do not communicate directly with each other. All inter-agent communication flows through the Task Object and Handoff Payloads, managed by the Orchestration Layer.

| Agent | Stages Owned | Skills Used |
|---|---|---|
| PM | Intake, Decomposition | request-decomposition, handoff-format |
| Research | Research Planning, Research Execution | research-planning, handoff-format |
| Writer | Draft Writing, Revision | draft-writing, handoff-format |
| Reviewer | Review | review-checklist, handoff-format |
| Executor | Finalization, Human Approval, Close | handoff-format |

## Skill Layer

Skills are reusable operating procedures. A skill is not a prompt template. It defines:

- **Inputs**: what the skill needs to operate.
- **Procedure**: step-by-step execution logic.
- **Decision rules**: conditional logic within the procedure.
- **Output format**: structured output specification.
- **Validation**: how to verify the output meets requirements.

Skills are invoked by agents but defined independently. The same skill can be used across multiple agents and scenarios. The `handoff-format` skill, for example, is used by every agent at every stage transition.

## Orchestration Layer

The Orchestration Layer manages workflow execution. It owns:

- **Stage routing**: determines which stage and agent come next based on Task Object state.
- **State transitions**: validates and executes stage/status changes per the [state-transition-table](state-transition-table.md).
- **Retry logic**: tracks retry_count per stage, triggers retry on failure (max 2).
- **Rollback**: reverts to the previous stage when retries are exhausted.
- **Escalation**: routes to a human operator when rollback does not resolve the issue.
- **Approval gates**: enforces the Human Approval stage before Close.

The Orchestration Layer does not perform work. It routes, validates, and tracks.

## Data Flow

```
User Request
    │
    ▼
[Intake] → Task Object created
    │
    ▼
[Decomposition] → Task Object updated (scope, constraints, completion_criteria)
    │                Handoff Payload → Research Agent
    ▼
[Research Planning] → Research plan artifact produced
    │                  Task Object updated
    ▼
[Research Execution] → Research findings artifact produced
    │                   Handoff Payload → Writer Agent
    ▼
[Draft Writing] → Draft artifact produced
    │              Handoff Payload → Reviewer Agent
    ▼
[Review] → Review Result produced
    │        ├─ accepted → Handoff Payload → Executor Agent
    │        └─ revision_required → Handoff Payload → Writer Agent (Revision stage)
    ▼
[Revision] → Revised draft artifact produced
    │          Handoff Payload → Reviewer Agent (re-review)
    ▼
[Finalization] → Final Package assembled
    │             Handoff Payload → Human
    ▼
[Human Approval] → approval_status set by human
    │               ├─ approved → Close
    │               └─ rejected → Revision (with human feedback)
    ▼
[Close] → Task Object status set to closed. Terminal.
```

## Human-in-the-Loop

Humans participate in two ways:

1. **Human Approval stage**: The Executor presents the Final Package. The human reviews and sets `approval_status` to `approved` or `rejected`. This is the only gate between Finalization and Close.

2. **Escalation**: Any stage can escalate to a human when normal processing fails. Escalation sets `current_status` to `escalated` and pauses the workflow. The human can resume (retry or rollback) or abort.

Approval and escalation are distinct. Approval is a planned workflow stage. Escalation is an exception path.

## Failure Handling

Every stage can fail. The failure handling sequence is:

1. **Retry**: Re-execute the current stage. Max 2 retries. `retry_count` increments on each attempt.
2. **Rollback**: If retries are exhausted, roll back to the previous stage with status `pending`. The rollback carries failure context in the Handoff Payload.
3. **Escalation**: If rollback does not resolve the issue, set `current_status` to `escalated`. A human must intervene.

Failure context is always preserved. The Task Object records retry_count, and the Handoff Payload includes failure details when rolling back.

## Extensibility

New scenarios are added by composition, not by rebuilding:

1. **Define the scenario**: stages, deliverable type, constraints.
2. **Map to existing agents and skills**: reuse what fits.
3. **Add new agents or skills only when gaps exist**: a new scenario should not duplicate existing capabilities.
4. **Define orchestration rules**: stage sequence, transition conditions, retry limits.
5. **Validate with a pilot run**: confirm end-to-end execution before declaring the scenario ready.

See [expansion-guide.md](expansion-guide.md) for detailed guidance and anti-patterns.
