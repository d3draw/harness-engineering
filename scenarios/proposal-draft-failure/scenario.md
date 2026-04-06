# Scenario: proposal-draft (Failure Path)

A walkthrough of the `proposal-draft` scenario where things go wrong: a stage fails, retries are exhausted, rollback occurs, and the task escalates to a human.

## Setup

Same request as the normal scenario: "Write a technical specification for rate limiting on our public API endpoints." But in this run, the Research Execution stage fails to produce sufficient evidence.

## Execution Trace

### Stages 1-3: Normal

Intake, Decomposition, and Research Planning proceed normally. The PM creates the Task Object, defines scope, and hands off to Research. Research produces a research plan.

### Stage 4: Research Execution — First Attempt (FAIL)

Research Agent executes the plan but finds insufficient sources for RQ1 (algorithm tradeoffs). Only one source found instead of the required minimum of 3.

**Task Object after failure:**
```json
{
  "current_stage": "Research Execution",
  "current_status": "in_progress",
  "assigned_agent": "Research",
  "retry_count": 1
}
```

The orchestration increments `retry_count` from 0 to 1 and re-launches the Research session.

### Stage 4: Research Execution — Second Attempt (FAIL)

Research Agent broadens source types, but still finds only 2 sources for RQ1. Findings are below the confidence threshold.

**Task Object after second failure:**
```json
{
  "current_stage": "Research Execution",
  "current_status": "in_progress",
  "assigned_agent": "Research",
  "retry_count": 2
}
```

`retry_count` reaches 2. The third failure triggers rollback.

### Rollback: Research Execution → Research Planning

The orchestration rolls back to Research Planning. `retry_count` resets to 0.

**Rollback Handoff Payload:**
```json
{
  "from_agent": "Research",
  "to_agent": "Research",
  "task_id": "task_01HX9G3K7M2N4P5Q6R7S8T9U0V",
  "stage_from": "Research Execution",
  "stage_to": "Research Planning",
  "summary": "Research Execution failed after 2 retries. Insufficient sources for RQ1 (algorithm tradeoffs). Only 2 sources found, minimum was 3. Confidence level: low.",
  "artifacts_produced": [
    "state/tasks/task_01HX9G3K7M2N4P5Q6R7S8T9U0V_research-execution_findings_v1.json"
  ],
  "open_questions": [
    "Are there alternative source types for algorithm tradeoff analysis?",
    "Should the minimum source requirement for RQ1 be relaxed?"
  ],
  "risks": ["Continuing with low-confidence findings may produce an unreliable specification"],
  "action_required": "Revise the research plan. Consider alternative source types, broader search terms, or adjusted evaluation criteria for RQ1.",
  "success_condition": "Revised research plan addresses the source gap for RQ1.",
  "escalation_note": "Research Execution failed 2x. Primary issue: insufficient sources for algorithm tradeoff analysis. Attempted: expanded source types on retry 2, still insufficient. Rolling back to Research Planning for plan revision.",
  "timestamp": "2026-04-07T11:30:00Z"
}
```

**Task Object after rollback:**
```json
{
  "current_stage": "Research Planning",
  "current_status": "pending",
  "assigned_agent": "Research",
  "retry_count": 0
}
```

### Stage 3 (re-run): Research Planning

Research Agent receives the rollback handoff, sees the `escalation_note`, and revises the plan:
- Adds academic papers and conference proceedings as source types for RQ1.
- Lowers `min_sources` for RQ1 from 3 to 2 (with justification: well-established domain with fewer authoritative sources).

### Stage 4 (re-run): Research Execution

Research Agent executes the revised plan. Finds 2 strong academic sources for RQ1 (Leaky Bucket analysis paper, ACM survey on rate limiting). Combined with the existing API documentation, findings are now at high confidence.

Handoff to Writer proceeds normally.

### Stages 5-6: Draft Writing → Review (FAIL)

Writer produces draft v1. Reviewer evaluates and returns `revision_required`:
- Blocker: algorithm comparison missing sliding window analysis (scope item).

### Stage 7: Revision — First Attempt

Writer applies revision. Adds sliding window section. Produces draft v2.

### Stage 6 (re-review): Review — Second time (FAIL again)

Reviewer finds the added section contains factual errors about sliding window behavior. Returns `revision_required` again:
- Blocker: inaccurate description of sliding window boundary behavior.

### Stage 7: Revision — Second Attempt

Writer corrects the factual errors using the research findings. Produces draft v3.

### Stage 6 (third review): Review

This is now the second revision cycle (Reviewer→Writer count = 2). If the Reviewer returns `revision_required` again, the orchestration will escalate.

Reviewer evaluates draft v3: all findings addressed. **Verdict: `accepted`**.

`review_status → accepted`. Proceeds to Finalization normally.

### Stages 8-10: Normal

Finalization, Human Approval (approved), Close.

## Final Task Object (key fields)

```json
{
  "current_stage": "Close",
  "current_status": "closed",
  "review_status": "accepted",
  "approval_status": "approved",
  "retry_count": 0,
  "handoff_history": [
    {"stage_from": "Decomposition", "stage_to": "Research Planning", "timestamp": "2026-04-07T09:15:00Z"},
    {"stage_from": "Research Planning", "stage_to": "Research Execution", "timestamp": "2026-04-07T09:45:00Z"},
    {"stage_from": "Research Execution", "stage_to": "Research Planning", "escalation_note": "Failed 2x...", "timestamp": "2026-04-07T11:30:00Z"},
    {"stage_from": "Research Planning", "stage_to": "Research Execution", "timestamp": "2026-04-07T12:00:00Z"},
    {"stage_from": "Research Execution", "stage_to": "Draft Writing", "timestamp": "2026-04-07T13:00:00Z"},
    {"stage_from": "Draft Writing", "stage_to": "Review", "timestamp": "2026-04-07T14:00:00Z"},
    {"stage_from": "Review", "stage_to": "Revision", "timestamp": "2026-04-07T14:30:00Z"},
    {"stage_from": "Revision", "stage_to": "Review", "timestamp": "2026-04-07T15:00:00Z"},
    {"stage_from": "Review", "stage_to": "Revision", "timestamp": "2026-04-07T15:30:00Z"},
    {"stage_from": "Revision", "stage_to": "Review", "timestamp": "2026-04-07T16:00:00Z"},
    {"stage_from": "Review", "stage_to": "Finalization", "timestamp": "2026-04-07T16:15:00Z"},
    {"stage_from": "Finalization", "stage_to": "Human Approval", "timestamp": "2026-04-07T16:30:00Z"},
    {"stage_from": "Human Approval", "stage_to": "Close", "timestamp": "2026-04-07T17:00:00Z"}
  ]
}
```

## Key Observations

1. **Retry worked as designed**: Research Execution retried twice, then triggered rollback.
2. **Rollback carried failure context**: The `escalation_note` told Research Planning exactly what failed and what was attempted.
3. **Rollback target was correct**: Research Execution rolled back to Research Planning (immediately previous stage), allowing the plan to be revised rather than re-executing the same failing plan.
4. **`retry_count` reset on rollback**: Research Planning re-entered with `retry_count: 0`.
5. **Revision loop stayed within limit**: 2 revision cycles completed. The third review accepted the draft — if it hadn't, escalation would have triggered.
6. **State was traceable throughout**: The `handoff_history` shows the rollback and both revision loops. An inspector can reconstruct the full failure-and-recovery path.
