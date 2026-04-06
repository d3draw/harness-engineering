# Expansion Guide

How to add new scenarios, agents, and skills to Harness Engineering after the pilot (`proposal-draft`) is validated.

## Expansion Principles

1. **Validate before expanding.** The pilot scenario must work end-to-end before adding new scenarios. Expanding on an unvalidated foundation compounds structural problems.
2. **Reuse before creating.** Map new scenarios to existing agents and skills first. Only add new components when there is a clear gap.
3. **One scenario at a time.** Add, validate, then add again. Do not batch multiple new scenarios.
4. **Preserve separation.** New scenarios must maintain the review/approval split, handoff structure, and state tracking. No shortcuts.

## When to Add a New Agent

Add an agent when:

- A new scenario requires a role that no existing agent covers (e.g., a `Legal Review` role for contract scenarios).
- An existing agent is being asked to perform a fundamentally different function (e.g., the Writer being asked to also do technical validation).
- Domain expertise separation would improve handoff quality (e.g., splitting Research into `Domain Research` and `Market Research` for scenarios that need both).

Do **not** add an agent when:

- The work can be handled by an existing agent with a new skill.
- The new "role" is really just a sub-step of an existing agent's procedure.
- You are adding the agent to make the architecture look more sophisticated.

## When to Add a New Skill

Add a skill when:

- A procedure is used across multiple agents or scenarios.
- A procedure is complex enough that inline execution would be error-prone.
- The procedure has defined inputs, steps, decision rules, and outputs — it is a real operating procedure, not a prompt fragment.

Do **not** add a skill when:

- The procedure is a single step or trivial decision.
- The procedure is specific to one stage in one scenario and will not be reused.
- The "skill" is really just a prompt template or instruction string.

## Recommended Expansion Sequence

1. **Define the scenario.** Write a scenario definition: what the user requests, what the deliverable is, what stages are needed, what the completion criteria are.
2. **Map to existing components.** Identify which existing agents, skills, and orchestration patterns apply.
3. **Identify gaps.** What stages, roles, or procedures are missing? Be specific.
4. **Add minimal new components.** Create only the agents, skills, or orchestration rules needed to fill gaps. Do not over-build.
5. **Define the orchestration flow.** Write the stage sequence, transition conditions, retry limits, and approval rules for the new scenario.
6. **Create a scenario directory.** Add scenario.md, input-example.md, intermediate-output.md, and final-output.md under `scenarios/{scenario-name}/`.
7. **Validate with a pilot run.** Execute the scenario end-to-end. Check all handoffs, state transitions, and artifacts.
8. **Review and iterate.** Fix any issues found during the pilot run before declaring the scenario ready.

## Anti-Patterns

### Agent Proliferation
Adding agents without clear role separation. Symptoms: agents with overlapping responsibilities, agents that exist for a single step, agents that do not produce distinct artifacts.

### Prompt-Fragment Skills
Skills that are just instruction strings without structure. A skill must have defined inputs, a procedure with steps, decision rules, an output format, and validation criteria. If it does not have these, it is not a skill.

### Orchestration Without State
Adding stages without tracking them in the Task Object. Every stage must update `current_stage`, `current_status`, and `assigned_agent`. If a stage does not update the Task Object, it is not part of the workflow.

### Skipping Review/Approval Separation
Combining review and approval into a single step. Review is a quality judgment by an agent. Approval is a sign-off by a human. New scenarios must maintain this separation.

### Copy-Paste Scenarios
Duplicating an entire scenario and modifying it slightly. If two scenarios share 80% of their structure, extract the shared parts and compose the differences. Do not maintain parallel copies.

### Over-Engineering Early
Adding parallel execution, dynamic agent selection, or automated approval before the basic sequential workflow is validated. These are optimization concerns, not structural ones.
