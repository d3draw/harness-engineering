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
