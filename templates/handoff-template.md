# Handoff Payload Template

Use this template when producing a Handoff Payload at any stage transition. All fields marked "required" must be populated before the transition can proceed.

---

## Routing Information

| Field | Value | Required |
|---|---|---|
| from_agent | {PM, Research, Writer, Reviewer, Executor} | yes |
| to_agent | {PM, Research, Writer, Reviewer, Executor, Human} | yes |
| task_id | {task_id from Task Object} | yes |
| stage_from | {Stage being exited} | yes |
| stage_to | {Stage being entered} | yes |
| timestamp | {ISO 8601 timestamp} | yes |

## Task Summary

**Summary**: {Concise description of what was accomplished in the completed stage. Focus on outcomes, not process.}

## Required Context

The following context must be available to the next agent:

- **Task Object location**: `state/tasks/{task_id}.json`
- **Scope**: {Brief restatement of scope or reference to scope artifact}
- **Constraints**: {Key constraints the next agent must observe}
- **Completion criteria**: {Criteria relevant to the next stage}

## Completed Work

**Artifacts produced**:
- `{artifact_path_1}`
- `{artifact_path_2}`

If no artifacts were produced, set to empty list `[]`.

## Output Summary

{What the produced artifacts contain. Enough detail for the next agent to understand what they are receiving without reading every artifact in full.}

## Open Questions

- {Unresolved question 1}
- {Unresolved question 2}

If no open questions, set to empty list `[]`. Do not suppress questions to appear complete.

## Risks

- {Risk 1}
- {Risk 2}

If no risks, set to empty list `[]`.

## Action Required from Next Agent

**action_required**: {Specific, actionable statement of what the next agent must do. Must be concrete enough to begin work without additional clarification.}

Bad example: "Continue with the next stage."
Good example: "Draft the specification using research findings. Cover all scope items. Follow 'specification' deliverable format."

## Success Condition for Next Stage

**success_condition**: {Verifiable statement of what success looks like for the next stage.}

Bad example: "Produce a good draft."
Good example: "Draft covers all scope items, incorporates research findings, meets 2000-4000 word constraint."

## Escalation Note

**escalation_note**: {Required if this handoff is due to rollback or escalation. Describe what failed, why, and what was attempted. Set to `null` for normal transitions.}

---

## JSON Payload

```json
{
  "from_agent": "",
  "to_agent": "",
  "task_id": "",
  "stage_from": "",
  "stage_to": "",
  "summary": "",
  "artifacts_produced": [],
  "open_questions": [],
  "risks": [],
  "action_required": "",
  "success_condition": "",
  "escalation_note": null,
  "timestamp": ""
}
```

## Validation Before Transition

Before the orchestration layer accepts this handoff:

- [ ] `from_agent` is the agent that performed the work.
- [ ] `to_agent` is the correct next agent per the orchestration flow.
- [ ] `task_id` matches the current Task Object.
- [ ] `stage_from` and `stage_to` are valid stages.
- [ ] `summary` describes outcomes (not just "work was done").
- [ ] `artifacts_produced` lists actual file paths that exist on disk.
- [ ] `action_required` is specific and actionable.
- [ ] `success_condition` is verifiable.
- [ ] `escalation_note` is set if this is a rollback/escalation handoff.
- [ ] `timestamp` is set.
