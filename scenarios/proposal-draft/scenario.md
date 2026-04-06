# Scenario: proposal-draft

## Overview

The `proposal-draft` scenario is the pilot scenario for Harness Engineering. It takes a user's project or proposal request and routes it through decomposition, research, drafting, review, revision, and human-approved finalization.

## Scenario Parameters

| Parameter | Value |
|---|---|
| Scenario Type | `proposal-draft` |
| Stages | All 10 (Intake → Close) |
| Agents | PM, Research, Writer, Reviewer, Executor |
| Skills | request-decomposition, research-planning, draft-writing, review-checklist, handoff-format |
| Deliverable | A complete, reviewed, human-approved proposal or specification document |

## Why This Scenario

`proposal-draft` was chosen as the pilot because it exercises the full workflow surface:

- **Decomposition**: The user's request must be analyzed and scoped.
- **Research**: Evidence must be gathered to ground the deliverable.
- **Drafting**: A structured document must be generated from inputs.
- **Review**: The draft must be evaluated against criteria.
- **Revision**: The draft may need changes based on review findings.
- **Approval**: A human must sign off on the final output.

Any scenario that skips one of these phases would not validate the full system.

## Input Requirements

- A natural language request describing what the user wants.
- The request must be specific enough to derive scope (i.e., not "write something").
- The request should imply or state a deliverable type (proposal, specification, report, etc.).

See [input-example.md](input-example.md) for a concrete example.

## Expected Output

- A Task Object with `current_status: closed`, `review_status: accepted`, `approval_status: approved`.
- A Final Package containing the deliverable, all artifacts, review history, and metadata.
- A complete `handoff_history` tracing every stage transition.

See [final-output.md](final-output.md) for the expected package structure.

## Execution Flow

See [proposal-draft-flow.md](../../orchestration/proposal-draft-flow.md) for the full orchestration definition.

## Success Criteria

1. All 10 stages execute without manual state fixes.
2. Every stage transition has a Handoff Payload.
3. The Review stage produces a structured Review Result.
4. The Human Approval stage records approval with `approved_by` and `approval_timestamp`.
5. All artifacts referenced in the Final Package exist on disk.
