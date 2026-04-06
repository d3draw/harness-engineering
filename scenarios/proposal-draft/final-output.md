# Final Output: proposal-draft

The final output of a `proposal-draft` run is a Final Package assembled by the Executor Agent during Finalization.

## Final Package Structure

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "scenario_type": "proposal-draft",
  "title": "API Rate Limiting Specification",
  "deliverable": "state/final-packages/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_final_spec_v2.md",
  "artifacts": [
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_decomposition_scope_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-planning_plan_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_draft-writing_draft_v1.md",
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_draft-writing_draft_v2.md",
    "state/reviews/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_review_v1.json",
    "state/reviews/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_review_v2.json"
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
          "description": "Client retry guidance missing Retry-After header handling.",
          "recommendation": "Add Retry-After header subsection."
        },
        {
          "category": "clarity",
          "severity": "minor",
          "description": "Inconsistent terminology: 'rate' vs 'throughput'.",
          "recommendation": "Standardize on 'request rate'."
        }
      ],
      "revision_instructions": "1. Add Retry-After handling. 2. Standardize terminology.",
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

## What the Human Receives at Approval

At the Human Approval stage, the human sees:

1. **The deliverable**: The final specification document (v2, post-revision).
2. **Review summary**: First review required revision (missing Retry-After section, terminology inconsistency). Second review accepted.
3. **Execution trace**: 11 stages executed (10 normal + 1 revision loop), no escalations.
4. **Open items**: None remaining.

The human can:
- **Approve**: Set `approval_status: approved`. Task moves to Close.
- **Reject**: Provide feedback. Task returns to Revision.

## Task Object at Close

After approval, the final Task Object state:

```json
{
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "scenario_type": "proposal-draft",
  "title": "API Rate Limiting Specification",
  "current_stage": "Close",
  "current_status": "closed",
  "review_status": "accepted",
  "approval_status": "approved",
  "assigned_agent": "Executor",
  "retry_count": 0,
  "latest_artifact": "state/final-packages/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_final.json"
}
```

## Verification Checklist

- [ ] `current_stage: Close`, `current_status: closed`
- [ ] `review_status: accepted`, `approval_status: approved`
- [ ] `approved_by` and `approval_timestamp` are set
- [ ] All artifacts in the Final Package `artifacts` list exist on disk
- [ ] `handoff_history` has entries for all stage transitions
- [ ] `deliverable` path points to the accepted version of the document
