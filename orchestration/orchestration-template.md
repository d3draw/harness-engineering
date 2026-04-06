# Orchestration Template

Template for defining an orchestration flow for a Harness Engineering scenario.

---

## Scenario

- **Scenario Type**: `{scenario-type}`
- **Description**: {One-line description of what this scenario produces}

## Start Condition

{What triggers the workflow. Example: "User submits a request of type {scenario-type}."}

## End Condition

{What marks the workflow as complete. Example: "Task Object has current_stage: Close, current_status: closed, approval_status: approved."}

## Stage Overview

| # | Stage | Agent | Description |
|---|---|---|---|
| 1 | {Stage name} | {Agent} | {What happens} |
| ... | ... | ... | ... |

## Stage Definitions

### Stage {n}: {Stage Name}

- **Agent**: {Agent name}
- **Skills**: {Skills invoked}
- **Entry Condition**: {What must be true to enter this stage}
- **Execution**:
  1. {Step 1}
  2. {Step 2}
  3. ...
- **Exit Condition**: {What must be true to exit this stage}
- **Artifacts Produced**: {List of artifacts}
- **Handoff**: To {next agent} with {key context}

## Handoff Rules

{Define what every handoff must contain and how context is transferred between agents.}

## Retry Rules

- Maximum retries per stage: {n}
- On retry: {what happens}
- retry_count reset: {when}

## Rollback Rules

- Trigger: {when rollback occurs}
- Target: {which stage to roll back to}
- Context: {what information carries into the rollback}

## Human Escalation Rules

- Trigger: {when escalation occurs}
- Effect: {what happens to the workflow}
- Resolution: {how a human resumes or aborts}

## Approval Rules

- **Review**: {who reviews, what they produce, what verdicts are possible}
- **Approval**: {who approves, what they review, what decisions are possible}
- Separation: {how review and approval are kept distinct}

## Failure Modes

| Failure | Stage | Effect | Recovery |
|---|---|---|---|
| {Description} | {Where} | {Impact} | {What to do} |

## Observability Notes

{What fields in the Task Object provide visibility into execution state. What should be checked at each transition.}

---

## Usage Guide

When creating a new orchestration flow from this template:

1. **Copy this file** to `orchestration/{scenario-name}-flow.md`.
2. **Fill in all placeholders** — every `{...}` must be replaced with a concrete value.
3. **Reference `proposal-draft-flow.md`** as a working example of a completed flow.
4. **Validate against the checklist below** before declaring the flow ready.

### Completion Checklist

- [ ] Every stage has entry condition, execution steps, exit condition, artifacts, and handoff target.
- [ ] Retry rules specify: max retries, what happens on retry, when retry_count resets, what triggers rollback.
- [ ] Rollback rules specify: target stage, context carried, retry_count behavior.
- [ ] Human escalation rules specify: trigger, effect on workflow, human options (resume/rollback/abort).
- [ ] Approval rules specify: who reviews (agent), who approves (human), what fields they set, and that these are separate stages.
- [ ] Failure modes table covers at least: input failure, agent failure, handoff failure, review failure, approval failure.
- [ ] The flow is consistent with [state-transition-table.md](../docs/state-transition-table.md) — no invalid state combinations.
- [ ] All agents referenced exist in `agents/` and all skills referenced exist in `skills/`.
