# Overview

## What Harness Engineering Is

Harness Engineering is a methodology and operating design for converting one-shot prompt usage into reusable, state-tracked execution workflows.

It is not a software framework. It is a structural approach to organizing AI-assisted knowledge work into defined stages, agent roles, operating procedures (skills), and orchestration rules -- all tracked through a persistent task object.

The core unit of work is a **scenario**: a defined type of knowledge task (e.g., drafting a proposal, conducting a research review, producing a technical summary) that follows a repeatable workflow from intake to close.

Each scenario is executed by **agents** (role-based execution units) that invoke **skills** (reusable operating procedures) under the control of an **orchestration layer** (state-based flow management). The entire execution is tracked by a **task object** that records stage, status, artifacts, handoff history, and approval state.

## Why It Exists

Ad-hoc prompt usage has five structural problems that Harness Engineering directly addresses:

**1. No workflow memory.** Each prompt interaction starts from zero. There is no accumulated state, no record of prior decisions, no context carried forward. Harness Engineering maintains a task object across all stages, preserving full execution context.

**2. No defined stages.** Work proceeds as a single undifferentiated block. There is no separation between scoping, research, drafting, and review. Harness Engineering defines 10 explicit stages (Intake through Close), each with entry conditions, execution steps, and exit conditions.

**3. No role separation.** A single prompt does everything: scoping, research, writing, review. Quality suffers because there is no specialization and no adversarial review. Harness Engineering assigns 5 distinct agents with non-overlapping roles.

**4. No failure handling.** When a prompt produces a bad result, the only option is to start over or manually intervene. Harness Engineering provides retry logic (max 2 per stage), rollback to the previous stable state, and escalation to a human operator.

**5. No approval separation.** Review and approval are conflated or skipped entirely. Harness Engineering separates review (quality judgment by the Reviewer agent) from approval (explicit sign-off by a human).

## Pilot Scope

The initial scenario is **proposal-draft**: producing a structured written proposal from a user request.

This scenario exercises all 10 stages, all 5 agents, and all 5 skills. It is intentionally chosen as the pilot because it requires decomposition, research, drafting, review, and approval -- covering the full workflow surface.

**Pilot parameters:**
- Scenario type: `proposal-draft`
- Stages: Intake, Decomposition, Research Planning, Research Execution, Draft Writing, Review, Revision, Finalization, Human Approval, Close
- Agents: PM, Research, Writer, Reviewer, Executor
- Skills: request-decomposition, research-planning, draft-writing, review-checklist, handoff-format
- Deliverable: A complete proposal document with execution trace

The pilot is not a demo. It is a validation run. The goal is to confirm that the workflow structure, handoff format, retry logic, and approval gates work correctly before expanding to additional scenarios.

## Expected Outcomes

After validating the pilot scenario, the system should demonstrate:

1. **Reusable workflows.** The proposal-draft scenario can be executed repeatedly with consistent structure and quality. New requests of the same type follow the same stages, use the same agents and skills, and produce comparable outputs.

2. **Structured handoffs.** Every stage transition carries full context: what was done, what was produced, what the next agent needs to know, and what the completion criteria are. No information is lost between stages.

3. **Traceable state.** At any point during execution, the task object shows: current stage, current status, assigned agent, retry count, latest artifact, handoff history, review status, approval status, open questions, and next action. Debugging is possible without re-running the workflow.

4. **Human approval gates.** No output is delivered without explicit human sign-off. The Human Approval stage is structurally separate from the Review stage. Rejection at approval triggers a revision loop, not a restart.

5. **Failure recovery.** When a stage fails, the system retries (up to 2 times), rolls back to the previous stable state if retries are exhausted, and escalates to a human operator if rollback does not resolve the issue. Failures are logged in the task object.

## Non-Goals

Harness Engineering is explicitly **not** the following:

- **Not a chatbot framework.** There is no conversational interface, no dialogue management, no user-facing chat loop. Agents execute stages; they do not converse.

- **Not a prompt library.** Skills are operating procedures with defined inputs, steps, and outputs. They are not prompt templates or snippet collections.

- **Not full automation.** The system requires human approval for final outputs. It is designed for human-in-the-loop operation, not autonomous execution.

- **Not a general-purpose agent framework.** Agents are defined for specific roles within specific scenarios. There is no generic agent runtime, no plugin system, no marketplace.

- **Not an optimization system.** The MVP prioritizes clarity, debuggability, and structure. Performance optimization, parallel execution, and latency reduction are out of scope for the initial design.

## Related Documentation

- [README](../README.md) -- project definition, core concepts, design principles
- [Architecture](architecture.md) -- 3-layer design, data flow, failure handling
- [Execution Flow](execution-flow.md) -- 10-stage model with retry/rollback/approval logic
- [Expansion Guide](expansion-guide.md) -- adding scenarios, agents, skills; anti-patterns
