# Input Example: proposal-draft

## User Request

> We need a technical specification for implementing rate limiting on our public API. The spec should cover which algorithm to use and why, how to configure limits per client and per endpoint, what error responses look like (we want standard HTTP 429), and how clients should handle being rate-limited. Keep it between 2000 and 4000 words. This is high priority — the engineering team needs it by end of week.

## Extracted Parameters

| Field | Value |
|---|---|
| scenario_type | `proposal-draft` |
| user_goal | "We need a technical specification for implementing rate limiting on our public API..." (verbatim) |
| deliverable_type | `specification` |
| priority | `high` |

## Initial Task Object

After Intake, the PM Agent creates this Task Object:

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "scenario_type": "proposal-draft",
  "title": "API Rate Limiting Specification",
  "user_goal": "We need a technical specification for implementing rate limiting on our public API. The spec should cover which algorithm to use and why, how to configure limits per client and per endpoint, what error responses look like (we want standard HTTP 429), and how clients should handle being rate-limited. Keep it between 2000 and 4000 words. This is high priority — the engineering team needs it by end of week.",
  "deliverable_type": "specification",
  "scope": null,
  "out_of_scope": null,
  "constraints": ["2000-4000 words", "High priority — needed by end of week"],
  "priority": "high",
  "current_stage": "Intake",
  "current_status": "in_progress",
  "assigned_agent": "PM",
  "retry_count": 0,
  "latest_artifact": null,
  "handoff_history": [],
  "review_status": "not_started",
  "approval_status": "not_started",
  "open_questions": [],
  "risks": [],
  "next_action": "Decompose the user request into structured scope and constraints",
  "next_owner": "PM",
  "completion_criteria": []
}
```

## Notes

- `scope`, `out_of_scope`, and `completion_criteria` are null/empty at Intake. They are populated during Decomposition.
- `user_goal` is preserved verbatim — the PM does not paraphrase or interpret at Intake.
- `constraints` includes both format constraints (word count) and timeline constraints extracted from the request.
