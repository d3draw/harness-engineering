# Task Object Specification

The Task Object is the central shared state for every workflow run. All agents read from and write to this object. It is the single source of truth for task progress, ownership, and status.

See also: [data-model.md](data-model.md) for related structures (Handoff Payload, Review Result, Final Package). See [state-transition-table.md](state-transition-table.md) for valid state transitions and rules.

## Field Reference

| Field | Type | Description | Allowed Values |
|---|---|---|---|
| `task_id` | string | Unique identifier for the task. Format: `task_{ulid}`. | Any valid ULID-based string. |
| `scenario_type` | string | Classification of the work scenario. Determines which workflow path and agent behaviors apply. | Application-defined. Examples: `proposal-draft`, `research_report`, `technical_spec`, `code_review`. |
| `title` | string | Human-readable short title for the task. | Free text, max 120 characters. |
| `user_goal` | string | The user's stated objective in their own words. Preserved verbatim from intake. | Free text. |
| `deliverable_type` | string | The type of artifact the user expects at completion. | Application-defined. Examples: `document`, `report`, `specification`, `analysis`. |
| `scope` | string | What this task covers. Written by PM agent during Decomposition. | Free text. |
| `out_of_scope` | string | What this task explicitly excludes. Written by PM agent during Decomposition. | Free text. |
| `constraints` | list[string] | Hard constraints on the task (deadlines, format requirements, length limits, regulatory). | List of free text strings. |
| `priority` | string | Task priority level. Set at Intake, can be escalated. | `low`, `medium`, `high`, `critical` |
| `current_stage` | string | The workflow stage the task is currently in. | `Intake`, `Decomposition`, `Research Planning`, `Research Execution`, `Draft Writing`, `Review`, `Revision`, `Finalization`, `Human Approval`, `Close` |
| `current_status` | string | The status of work within the current stage. | `pending`, `in_progress`, `blocked`, `needs_review`, `needs_revision`, `approved`, `rejected`, `escalated`, `closed` |
| `assigned_agent` | string | The agent currently responsible for the task. | `PM`, `Research`, `Writer`, `Reviewer`, `Executor` |
| `retry_count` | integer | Number of retry attempts in the current stage. Resets to 0 on stage transition. Max 2. | `0`, `1`, `2` |
| `latest_artifact` | string | File path or reference to the most recent artifact produced. Uses naming convention from [file-format-policy.md](file-format-policy.md). | File path string or null. |
| `handoff_history` | list[object] | Ordered list of handoff records. Each entry is a Handoff Payload (see [data-model.md](data-model.md)). | List of Handoff Payload objects. |
| `review_status` | string | Tracks the review cycle state, independent of `current_status`. Reviewer produces `accepted` or `revision_required` only. Escalation for unsalvageable drafts uses `current_status: escalated`, not review_status. | `not_started`, `in_review`, `revision_required`, `accepted` |
| `approval_status` | string | Tracks human approval state during the Human Approval stage. | `not_started`, `pending_approval`, `approved`, `rejected` |
| `open_questions` | list[string] | Unresolved questions that may block progress or affect quality. Any agent can append. | List of free text strings. |
| `risks` | list[string] | Identified risks to task success. Any agent can append. | List of free text strings. |
| `next_action` | string | The specific next step to be taken. Written by the current agent before handoff. | Free text. |
| `next_owner` | string | The agent or role that should act next. | `PM`, `Research`, `Writer`, `Reviewer`, `Executor`, `Human` |
| `completion_criteria` | list[string] | Conditions that must be true for the task to be considered done. Set during Decomposition, referenced during Review and Finalization. | List of free text strings. |

## Status Usage Guide

| Status | When to Use |
|---|---|
| `pending` | Task has arrived at a stage but work has not started. Default status on stage entry. |
| `in_progress` | An agent is actively working on the task in the current stage. |
| `blocked` | Work cannot continue due to missing information, external dependency, or unresolved question. Requires `open_questions` to be populated. |
| `needs_review` | Work in the current stage is complete and ready for the Reviewer agent. Transition to Review stage follows. |
| `needs_revision` | Reviewer has returned the task with required changes. Task moves to Revision stage. |
| `approved` | Reviewer or human has accepted the work. Used in Review (reviewer accepts) and Human Approval (human accepts). |
| `rejected` | Work has been rejected and cannot proceed without significant rework or escalation. |
| `escalated` | Task requires human intervention. Normal workflow is paused. Human must resume or abort. |
| `closed` | Task is complete. Terminal status. Only valid in the Close stage. |

## JSON Example: Task in Draft Writing Stage

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "scenario_type": "technical_spec",
  "title": "API Rate Limiting Specification",
  "user_goal": "Write a technical specification for rate limiting on our public API endpoints",
  "deliverable_type": "specification",
  "scope": "Rate limiting strategy, algorithm selection, configuration parameters, error responses, and client retry guidance for all public API endpoints.",
  "out_of_scope": "Internal service-to-service rate limiting. Authentication and authorization mechanisms. API gateway vendor selection.",
  "constraints": [
    "Must support per-client and per-endpoint limits",
    "Must return standard HTTP 429 responses",
    "Specification length: 2000-4000 words"
  ],
  "priority": "high",
  "current_stage": "Draft Writing",
  "current_status": "in_progress",
  "assigned_agent": "Writer",
  "retry_count": 0,
  "latest_artifact": "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json",
  "handoff_history": [
    {
      "from_agent": "PM",
      "to_agent": "Research",
      "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
      "stage_from": "Decomposition",
      "stage_to": "Research Planning",
      "summary": "Scope defined. Research needed on token bucket vs sliding window algorithms and industry-standard rate limit headers.",
      "artifacts_produced": ["state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_decomposition_scope_v1.json"],
      "open_questions": ["Preferred algorithm family?"],
      "risks": ["Complexity of per-endpoint configuration may exceed spec length constraint"],
      "action_required": "Plan research around algorithm comparison and header standards",
      "success_condition": "Research findings cover algorithm tradeoffs and HTTP header conventions",
      "escalation_note": null,
      "timestamp": "2026-04-07T09:15:00Z"
    },
    {
      "from_agent": "Research",
      "to_agent": "Writer",
      "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
      "stage_from": "Research Execution",
      "stage_to": "Draft Writing",
      "summary": "Research complete. Token bucket recommended. Findings compiled with algorithm comparison and header reference.",
      "artifacts_produced": [
        "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-planning_plan_v1.json",
        "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json"
      ],
      "open_questions": [],
      "risks": [],
      "action_required": "Draft the specification using research findings as source material",
      "success_condition": "Draft covers all scope items and meets length constraint",
      "escalation_note": null,
      "timestamp": "2026-04-07T10:42:00Z"
    }
  ],
  "review_status": "not_started",
  "approval_status": "not_started",
  "open_questions": [],
  "risks": [
    "Complexity of per-endpoint configuration may exceed spec length constraint"
  ],
  "next_action": "Draft the rate limiting specification using compiled research findings",
  "next_owner": "Writer",
  "completion_criteria": [
    "Specification covers rate limiting algorithm, configuration, error responses, and retry guidance",
    "Includes per-client and per-endpoint limit support",
    "HTTP 429 response format documented",
    "Length between 2000-4000 words"
  ]
}
```
