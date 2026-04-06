# Implementation Plan

## Implementation Goal

Produce a working MVP of the `proposal-draft` scenario: one complete end-to-end run with traceable state, structured handoffs, review/approval separation, and a human-approved final output.

## Design-to-Implementation Mapping

| Design Concept | Implementation Form |
|---|---|
| Agent | Session with role-specific instructions and constraints |
| Skill | Operating procedure document, injected as context |
| Orchestration | State machine logic that reads Task Object, determines next stage, launches agent |
| Task Object | JSON file in `state/tasks/`, read and written by each agent |
| Handoff Payload | JSON file in `state/handoffs/`, produced at each stage transition |
| Review Result | JSON file in `state/reviews/`, produced by Reviewer |
| Final Package | JSON file in `state/final-packages/`, produced by Executor |

## MVP Implementation Sequence

### Phase 1: Data Foundation

1. **Task Object schema**: Finalize JSON schema for the Task Object. Validate against [task-object.md](task-object.md).
2. **Handoff Payload schema**: Finalize JSON schema. Validate against [data-model.md](data-model.md).
3. **Review Result schema**: Finalize JSON schema.
4. **Final Package schema**: Finalize JSON schema.
5. **File format policy**: Confirm naming conventions and storage layout per [file-format-policy.md](file-format-policy.md).

### Phase 2: Agent Definitions

6. **PM Agent**: Implement intake and decomposition logic. Test with sample user request.
7. **Research Agent**: Implement research planning and execution. Test with sample scope definition.
8. **Writer Agent**: Implement draft writing. Test with sample research findings.
9. **Reviewer Agent**: Implement review checklist evaluation. Test with sample draft.
10. **Executor Agent**: Implement finalization and packaging. Test with sample accepted draft.

### Phase 3: Skill Procedures

11. **request-decomposition**: Validate procedure produces complete scope definition.
12. **research-planning**: Validate procedure produces actionable research plan.
13. **draft-writing**: Validate procedure produces structured draft.
14. **review-checklist**: Validate procedure produces structured Review Result.
15. **handoff-format**: Validate procedure produces complete Handoff Payload.

### Phase 4: Orchestration

16. **State transition logic**: Implement stage routing based on Task Object state.
17. **Retry logic**: Implement retry counter and re-execution.
18. **Rollback logic**: Implement rollback to previous stage.
19. **Escalation logic**: Implement escalation to human.
20. **Approval gate**: Implement Human Approval stage with human input.

### Phase 5: Integration

21. **End-to-end run**: Execute the full `proposal-draft` scenario with a real user request.
22. **State inspection**: Verify Task Object state at each stage transition.
23. **Artifact verification**: Confirm all artifacts are produced and correctly referenced.
24. **Handoff verification**: Confirm all Handoff Payloads carry required context.
25. **Review verification**: Confirm Review Result is structured and actionable.
26. **Approval verification**: Confirm human approval is recorded correctly.

### Phase 6: Validation

27. **Run acceptance criteria**: Check against [acceptance-criteria.md](acceptance-criteria.md).
28. **Fix issues**: Address any failures found.
29. **Document results**: Record what worked, what failed, and what needs improvement.

## Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Scope creep beyond proposal-draft | High | Medium | Enforce MVP scope per [mvp-scope.md](mvp-scope.md). No new scenarios until pilot validates. |
| Over-engineering orchestration | Medium | High | Start with manual stage transitions. Automate only after manual run succeeds. |
| Inconsistent state across agents | Medium | High | Single Task Object file, read-then-write pattern, validate after each stage. |
| Handoff context loss | Medium | High | Enforce all Handoff Payload fields as required. Validate completeness before transition. |
| Review/approval conflation | Low | High | Separate Reviewer verdict from human approval. Different fields, different stages, different actors. |

## Guardrails

1. **Stick to the pilot scenario.** No new scenarios until `proposal-draft` runs end-to-end.
2. **Validate each layer before the next.** Do not build orchestration until agents and skills are tested.
3. **Manual state inspection at each stage.** Read the Task Object JSON after every transition during the MVP.
4. **No automation shortcuts.** Manual human approval. Manual stage transitions if needed. Automate later.
5. **Log everything.** Every handoff, every review, every state change. Debuggability over convenience.
