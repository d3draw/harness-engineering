# Acceptance Criteria

Criteria for evaluating whether the harness-engineering scaffold is complete, consistent, and ready to support MVP implementation.

## Structural Criteria

- [ ] All directories exist: docs, agents, skills, orchestration, templates, scenarios/proposal-draft, examples, state/{tasks,handoffs,reviews,final-packages}, artifacts.
- [ ] All expected files exist per the directory structure in README.md.
- [ ] File naming is consistent: lowercase, hyphen-separated, `.md` for specs, `.json` for state.
- [ ] Cross-references between documents resolve to existing files.

## Content Criteria

- [ ] No file contains placeholder-only content (e.g., "TODO", "TBD" as the sole content of a section).
- [ ] Terminology is consistent across all documents. Key terms: Task Object, Handoff Payload, Review Result, Final Package, stage, status, review_status, approval_status.
- [ ] Agent names are consistent: PM, Research, Writer, Reviewer, Executor.
- [ ] Stage names are consistent: Intake, Decomposition, Research Planning, Research Execution, Draft Writing, Review, Revision, Finalization, Human Approval, Close.
- [ ] Status values are consistent: pending, in_progress, blocked, needs_review, needs_revision, approved, rejected, escalated, closed.

## Workflow Criteria

- [ ] The `proposal-draft` flow covers all 10 stages.
- [ ] Each stage has defined entry conditions, execution steps, and exit conditions (in execution-flow.md).
- [ ] Each stage transition produces a Handoff Payload.
- [ ] The Review stage produces a structured Review Result, not freeform text.
- [ ] Review and approval are separated: Reviewer sets `review_status`, Human sets `approval_status`. These are different fields, different stages, different actors.
- [ ] Revision loop has a defined limit (max 2 revision cycles).
- [ ] Retry, rollback, and escalation paths are defined for every stage.

## Operational Criteria

- [ ] Task Object field list in task-object.md matches the JSON examples in data-model.md.
- [ ] Handoff Payload fields in data-model.md match the handoff-template in templates/.
- [ ] Review Result fields in data-model.md match the review-checklist skill output.
- [ ] State transition table covers normal flow, revision flow, retry, rollback, and escalation.
- [ ] Invalid state combinations are documented and enforceable.
- [ ] Agent-to-stage mapping is consistent across architecture.md, execution-flow.md, and agent definitions.
- [ ] Skill-to-agent mapping is consistent across architecture.md and agent definitions.

## Failure Conditions

The scaffold is unacceptable if:

- Any agent definition allows the agent to perform work outside its assigned stages.
- The Reviewer agent can approve the final output (approval is human-only).
- Any stage transition can occur without a Handoff Payload.
- The Task Object can reach `closed` status without passing through Human Approval.
- Review and approval use the same field or the same actor.
- A stage can fail silently without updating retry_count or triggering escalation.

## Review Questions

Use these questions to validate the scaffold:

1. Can you trace a task from Intake to Close using only the Task Object and handoff_history?
2. Does each agent know exactly what it receives, what it produces, and what it hands off?
3. If the Reviewer requires revisions, does the Writer receive specific, actionable instructions?
4. If a stage fails twice, does the system automatically roll back? Is the rollback target correct?
5. Can the system distinguish between "Reviewer accepted the draft" and "Human approved the output"?
6. Are all artifacts produced during execution referenced in the Final Package?
7. Can a human inspector determine the current state of any task by reading only the Task Object JSON?
8. Does the review-checklist skill produce output that matches the Review Result structure in data-model.md?
9. If the human rejects at Human Approval, what happens? Is the path back to Revision defined?
10. Are there any stages where an agent could reasonably be confused about what to do, because the handoff is incomplete?
