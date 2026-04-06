# Data Model

This document defines the four shared data structures used across all Harness Engineering workflows. These structures are the contracts between agents, the orchestration layer, and human participants.

See also: [task-object.md](task-object.md) for detailed field reference, [state-transition-table.md](state-transition-table.md) for valid state transitions.

## 1. Task Object

The central state record for a workflow run. All agents read from and write to this object. See [task-object.md](task-object.md) for the complete field reference.

**Fields summary:**

| Field | Type | Purpose |
|---|---|---|
| task_id | string | Unique identifier (`task_{ulid}`) |
| scenario_type | string | Workflow type (e.g., `proposal-draft`) |
| title | string | Human-readable title |
| user_goal | string | User's stated objective, verbatim |
| deliverable_type | string | Expected output type |
| scope | string | What the task covers |
| out_of_scope | string | What the task excludes |
| constraints | list[string] | Hard constraints |
| priority | string | `low`, `medium`, `high`, `critical` |
| current_stage | string | Current workflow stage |
| current_status | string | Status within current stage |
| assigned_agent | string | Currently responsible agent |
| retry_count | integer | Retry attempts in current stage (max 2) |
| latest_artifact | string | Path to most recent artifact |
| handoff_history | list[Handoff Payload] | Ordered handoff records |
| review_status | string | Review cycle state |
| approval_status | string | Human approval state |
| open_questions | list[string] | Unresolved questions |
| risks | list[string] | Identified risks |
| next_action | string | Next step to take |
| next_owner | string | Who acts next |
| completion_criteria | list[string] | Conditions for task completion |

## 2. Handoff Payload

The data structure passed between agents at stage transitions. Every stage transition produces a Handoff Payload. This is the primary mechanism for preserving context across the workflow.

**Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| from_agent | string | yes | Agent producing the handoff |
| to_agent | string | yes | Agent receiving the handoff |
| task_id | string | yes | Task this handoff belongs to |
| stage_from | string | yes | Stage being exited |
| stage_to | string | yes | Stage being entered |
| summary | string | yes | What was done in the completed stage |
| artifacts_produced | list[string] | yes | Paths to artifacts created (may be empty list) |
| open_questions | list[string] | yes | Unresolved questions for the next agent |
| risks | list[string] | yes | Risks identified during the completed stage |
| action_required | string | yes | Specific action the next agent must take |
| success_condition | string | yes | How the next agent knows it succeeded |
| escalation_note | string | no | Escalation context if this is a rollback or escalation handoff |
| timestamp | string (ISO 8601) | yes | When the handoff was produced |

**JSON example:**

```json
{
  "from_agent": "Research",
  "to_agent": "Writer",
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "stage_from": "Research Execution",
  "stage_to": "Draft Writing",
  "summary": "Research complete. Compared token bucket, sliding window, and fixed window algorithms. Token bucket recommended for flexibility. HTTP 429 and Retry-After header conventions documented.",
  "artifacts_produced": [
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json"
  ],
  "open_questions": [],
  "risks": ["Per-endpoint configuration complexity may push spec beyond 4000-word limit"],
  "action_required": "Draft the rate limiting specification using research findings. Follow deliverable_type 'specification' format.",
  "success_condition": "Draft covers all scope items, incorporates research findings, meets 2000-4000 word constraint.",
  "escalation_note": null,
  "timestamp": "2026-04-07T10:42:00Z"
}
```

## 3. Review Result

The structured output produced by the Reviewer agent during the Review stage. This is a judgment record, not freeform commentary.

**Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| task_id | string | yes | Task being reviewed |
| reviewer_agent | string | yes | Always `Reviewer` |
| stage | string | yes | Always `Review` |
| verdict | string | yes | `accepted` or `revision_required` |
| findings | list[Finding] | yes | Structured evaluation results |
| revision_instructions | string | conditional | Required if verdict is `revision_required`. Specific, actionable instructions for the Writer. |
| re_review_required | boolean | yes | Whether the revision must go through Review again |
| timestamp | string (ISO 8601) | yes | When the review was completed |

**Finding structure:**

| Field | Type | Description |
|---|---|---|
| category | string | `completeness`, `accuracy`, `clarity`, `structure`, `constraint_compliance`, `scope_alignment` |
| severity | string | `blocker`, `major`, `minor` |
| description | string | What the finding is |
| recommendation | string | What should change |

**JSON example (revision_required):**

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "reviewer_agent": "Reviewer",
  "stage": "Review",
  "verdict": "revision_required",
  "findings": [
    {
      "category": "completeness",
      "severity": "blocker",
      "description": "Client retry guidance section is missing. Completion criteria require it.",
      "recommendation": "Add a section covering recommended client retry behavior after receiving HTTP 429."
    },
    {
      "category": "clarity",
      "severity": "minor",
      "description": "Algorithm comparison section uses inconsistent terminology. 'Rate' and 'throughput' are used interchangeably.",
      "recommendation": "Standardize on 'request rate' throughout the document."
    }
  ],
  "revision_instructions": "1. Add client retry guidance section covering backoff strategy and Retry-After header usage. 2. Standardize terminology: use 'request rate' instead of mixing 'rate' and 'throughput'.",
  "re_review_required": true,
  "timestamp": "2026-04-07T12:30:00Z"
}
```

**JSON example (accepted):**

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "reviewer_agent": "Reviewer",
  "stage": "Review",
  "verdict": "accepted",
  "findings": [
    {
      "category": "completeness",
      "severity": "minor",
      "description": "Could include a brief glossary of terms.",
      "recommendation": "Optional: add a glossary appendix."
    }
  ],
  "revision_instructions": null,
  "re_review_required": false,
  "timestamp": "2026-04-07T14:15:00Z"
}
```

## 4. Final Package

The complete output assembled by the Executor agent during Finalization. This is what the human reviews during the Human Approval stage.

**Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| task_id | string | yes | Task this package belongs to |
| scenario_type | string | yes | Workflow type |
| title | string | yes | Task title |
| deliverable | string | yes | Path to the final deliverable artifact |
| artifacts | list[string] | yes | Paths to all artifacts produced during execution |
| review_history | list[Review Result] | yes | All Review Results from the review cycle |
| approval_status | string | yes | `pending_approval` when presented to human |
| approved_by | string | conditional | Set when human approves |
| approval_timestamp | string (ISO 8601) | conditional | Set when human approves |
| metadata | object | yes | Execution metadata |

**Metadata structure:**

| Field | Type | Description |
|---|---|---|
| created_at | string (ISO 8601) | When the task was created |
| completed_at | string (ISO 8601) | When the task reached Close |
| total_stages_executed | integer | Number of stages executed (including retries) |
| total_revisions | integer | Number of revision cycles |
| escalation_count | integer | Number of escalations during execution |

**JSON example:**

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "scenario_type": "proposal-draft",
  "title": "API Rate Limiting Specification",
  "deliverable": "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_draft-writing_draft_v2.md",
  "artifacts": [
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_decomposition_scope_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-planning_plan_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_draft-writing_draft_v1.md",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_draft-writing_draft_v2.md"
  ],
  "review_history": [
    {
      "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
      "reviewer_agent": "Reviewer",
      "stage": "Review",
      "verdict": "revision_required",
      "findings": [
        {
          "category": "completeness",
          "severity": "blocker",
          "description": "Client retry guidance section missing.",
          "recommendation": "Add client retry guidance section."
        }
      ],
      "revision_instructions": "Add client retry guidance section.",
      "re_review_required": true,
      "timestamp": "2026-04-07T12:30:00Z"
    },
    {
      "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
      "reviewer_agent": "Reviewer",
      "stage": "Review",
      "verdict": "accepted",
      "findings": [],
      "revision_instructions": null,
      "re_review_required": false,
      "timestamp": "2026-04-07T14:15:00Z"
    }
  ],
  "approval_status": "approved",
  "approved_by": "Human",
  "approval_timestamp": "2026-04-07T15:00:00Z",
  "metadata": {
    "created_at": "2026-04-07T09:00:00Z",
    "completed_at": "2026-04-07T15:05:00Z",
    "total_stages_executed": 11,
    "total_revisions": 1,
    "escalation_count": 0
  }
}
```
