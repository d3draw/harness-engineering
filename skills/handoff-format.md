# Skill: Handoff Format

## Basic Information

- **Name**: Handoff Format
- **ID**: `handoff-format`
- **Version**: 1.0
- **Used by**: All agents (PM, Research, Writer, Reviewer, Executor)

## Purpose

Package the output of a completed stage into a structured Handoff Payload that provides full context for the next agent.

## When to Use

- At the end of every stage, before transitioning to the next stage.
- On rollback (handoff includes failure context).
- On escalation (handoff includes escalation details).

## When Not to Use

- There is no case where a stage transition should skip the handoff. Every transition requires a Handoff Payload.

## Required Background Knowledge

- Understanding of what the next agent needs to perform its work.
- Awareness of what artifacts were produced in the current stage.
- Ability to summarize work concisely without losing critical context.

## Inputs

| Input | Source | Description |
|---|---|---|
| Task Object | state/tasks/ | Current task state |
| Artifacts produced | Current stage | Files or data produced during the stage |
| Open questions | Current stage | Unresolved issues discovered during work |
| Risks | Current stage | Identified risks to task success |
| Next stage | Orchestration | Where the task is going |
| Next agent | Orchestration | Who will handle the next stage |

## Procedure

1. **Identify the recipient.** Determine which agent will receive this handoff and what they need to know.

2. **Summarize completed work.** Write a concise summary of what was done in the current stage. Focus on outcomes, not process.

3. **List artifacts.** Include file paths for all artifacts produced. Use the naming convention from [file-format-policy.md](../docs/file-format-policy.md).

4. **Document open questions.** List any unresolved questions that may affect the next stage. Do not suppress questions to appear complete.

5. **Document risks.** List any risks identified during the current stage that the next agent should be aware of.

6. **Define action required.** State specifically what the next agent must do. This should be concrete enough that the agent can begin work without additional clarification.

7. **Define success condition.** State what a successful next stage looks like. This gives the next agent a clear target.

8. **Add escalation note (if applicable).** If this handoff is due to a rollback or escalation, describe what failed and what was attempted.

9. **Write the Handoff Payload.** Assemble all fields into the standard format.

10. **Save to state/handoffs/.** Name the file per convention: `{task_id}_{stage_from}_{stage_to}.json`.

## Decision Rules

- If no artifacts were produced: set `artifacts_produced` to an empty list, not null.
- If there are no open questions: set `open_questions` to an empty list, not null.
- If this is a rollback handoff: `escalation_note` is required. Describe what failed.
- If `action_required` is vague (e.g., "continue work"): rewrite it to be specific.
- If `success_condition` is unmeasurable: rewrite it with verifiable criteria.

## Output Format

Handoff Payload per [data-model.md](../docs/data-model.md):

```json
{
  "from_agent": "Agent producing the handoff",
  "to_agent": "Agent receiving the handoff",
  "task_id": "task_...",
  "stage_from": "Stage being exited",
  "stage_to": "Stage being entered",
  "summary": "Concise summary of what was done",
  "artifacts_produced": ["paths to produced artifacts"],
  "open_questions": ["unresolved questions"],
  "risks": ["identified risks"],
  "action_required": "Specific action for the next agent",
  "success_condition": "How the next agent knows it succeeded",
  "escalation_note": "Failure context (null if normal transition)",
  "timestamp": "ISO 8601"
}
```

## Exception Handling

| Exception | Action |
|---|---|
| Cannot determine the next agent | Check orchestration flow. If ambiguous, escalate to coordinator. |
| Artifacts were produced but paths are unknown | Locate artifacts in state/ directory before writing handoff. |
| Stage produced no meaningful work (e.g., immediate failure) | Still write a handoff — include failure context in summary and escalation_note. |

## Validation Checklist

- [ ] `from_agent` and `to_agent` are valid agent names.
- [ ] `task_id` matches the current task.
- [ ] `stage_from` and `stage_to` are valid stage names.
- [ ] `summary` is concise and describes outcomes.
- [ ] `artifacts_produced` lists all file paths (or empty list).
- [ ] `action_required` is specific and actionable.
- [ ] `success_condition` is verifiable.
- [ ] `escalation_note` is set if this is a rollback or escalation.
- [ ] `timestamp` is set to current ISO 8601 time.
- [ ] File is saved to `state/handoffs/` with correct naming.

## Failure Cases

| Failure | Result |
|---|---|
| Handoff missing required fields | Transition blocked. Fill in missing fields before proceeding. |
| action_required is vague | Rewrite before transitioning. The next agent must know what to do. |
| Artifacts referenced but do not exist on disk | Locate or regenerate artifacts before writing handoff. |

## Example

**Context**: Research Agent completing Research Execution, handing off to Writer Agent.

**Output**:
```json
{
  "from_agent": "Research",
  "to_agent": "Writer",
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "stage_from": "Research Execution",
  "stage_to": "Draft Writing",
  "summary": "Research complete. Token bucket recommended over sliding window for flexibility and simplicity. HTTP 429, Retry-After, and RateLimit-* headers documented. Client retry best practice: exponential backoff with jitter.",
  "artifacts_produced": [
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json"
  ],
  "open_questions": [],
  "risks": ["Per-endpoint configuration detail may push draft beyond 4000-word limit"],
  "action_required": "Draft the rate limiting specification. Cover all scope items. Use research findings as source material.",
  "success_condition": "Draft covers algorithm selection, configuration, error responses (HTTP 429), and client retry guidance. Word count between 2000-4000.",
  "escalation_note": null,
  "timestamp": "2026-04-07T10:42:00Z"
}
```
