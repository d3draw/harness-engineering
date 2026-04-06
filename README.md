# Harness Engineering

A multi-agent, state-based workflow design system for structured knowledge work. Harness Engineering converts one-shot prompt usage into reusable execution workflows with traceable state, structured handoffs, and human approval gates.

## Problem Statement

One-shot prompting is the default mode for most AI-assisted knowledge work. It has serious structural problems:

- **Fragile**: Results vary across runs with no consistency guarantees.
- **Non-reusable**: Each interaction starts from zero. No workflow memory, no accumulated procedure.
- **Unstructured**: No defined stages, no handoff points, no review separation, no approval gates.
- **Opaque**: No way to trace what happened, why a decision was made, or where a failure occurred.
- **Unrecoverable**: When something goes wrong, there is no rollback, no retry logic, no escalation path.

Harness Engineering addresses these problems by defining workflows as explicit state machines with agents, skills, orchestration rules, and a persistent task object that tracks execution from intake to close.

## Core Concepts

### Agent Layer
Role-based execution units. Each agent owns a distinct function within the workflow. Agents do not freelance; they execute within their assigned stage and hand off to the next agent via the orchestration layer.

**Agents (5):**
| Agent | Role |
|---|---|
| PM | Decomposition, scoping, constraint definition |
| Research | Evidence gathering, source evaluation, findings synthesis |
| Writer | Draft generation from structured inputs |
| Reviewer | Quality judgment, revision requirements, structured findings |
| Executor | Final packaging, status closure, delivery |

### Skill Layer
Reusable operating procedures that agents invoke. Skills are not prompts. They are defined procedures with inputs, steps, and outputs.

**Skills (5):**
| Skill | Function |
|---|---|
| request-decomposition | Break user goal into scoped tasks with constraints |
| research-planning | Define research questions, sources, and evaluation criteria |
| draft-writing | Generate structured draft from research findings and scope |
| review-checklist | Evaluate draft against completion criteria and constraints |
| handoff-format | Package stage output for next agent with full context |

### Orchestration Layer
State-based flow control. The orchestration layer owns stage transitions, retry logic, rollback, escalation, and the task object lifecycle.

### Task Object
The persistent data structure that flows through the entire workflow. Tracks:

```
task_id, scenario_type, title, user_goal, deliverable_type, scope,
out_of_scope, constraints, priority, current_stage, current_status,
assigned_agent, retry_count, latest_artifact, handoff_history,
review_status, approval_status, open_questions, risks, next_action,
next_owner, completion_criteria
```

## Goals

1. Convert ad-hoc prompt interactions into repeatable, traceable workflows.
2. Define clear agent roles with no overlap or ambiguity.
3. Make handoff quality the primary reliability mechanism.
4. Treat failures, retries, rollback, and escalation as first-class operations.
5. Keep humans as the final approval authority on all outputs.
6. Optimize for clarity, debuggability, and structure over speed or automation depth.

## Project Structure

```
harness-engineering/
|-- README.md
|-- docs/
|   |-- overview.md                  # What, why, scope, non-goals
|   |-- architecture.md              # 3-layer architecture, data flow, failure handling
|   |-- execution-flow.md            # 10-stage execution model, retry/rollback, approval
|   |-- expansion-guide.md           # Adding scenarios, agents, skills; anti-patterns
|   |-- task-object.md               # Task Object field reference and status guide
|   |-- data-model.md                # Task Object, Handoff Payload, Review Result, Final Package
|   |-- state-transition-table.md    # Stage/status transitions, retry, rollback, escalation
|   |-- implementation-plan.md       # MVP implementation sequence and guardrails
|   |-- mvp-scope.md                 # In-scope, out-of-scope, exit criteria
|   |-- acceptance-criteria.md       # Structural, content, workflow, operational criteria
|   |-- runtime-mapping.md           # Agent/Skill/Orchestration to runtime mapping
|   |-- openclaw-orchestration-plan.md  # OpenClaw as workflow coordinator
|   |-- codex-integration-notes.md   # Codex role, constraints, fallback strategy
|   |-- file-format-policy.md        # Markdown/JSON/YAML policy, naming, storage layout
|   |-- scaffold-runbook.md          # Pre-run checklist, execution modes, validation
|   +-- review-playbook.md           # Review principles, decision categories, re-review
|-- agents/
|   |-- pm-agent.md                  # Decomposition and scoping
|   |-- research-agent.md            # Evidence and structured findings
|   |-- writer-agent.md              # Draft generation
|   |-- reviewer-agent.md            # Judgment and revision requirements
|   +-- executor-agent.md            # Final packaging and status closure
|-- skills/
|   |-- request-decomposition.md     # Break user goal into scoped tasks
|   |-- research-planning.md         # Define research questions and sources
|   |-- draft-writing.md             # Generate structured draft
|   |-- review-checklist.md          # Evaluate draft against criteria
|   +-- handoff-format.md            # Package stage output for next agent
|-- orchestration/
|   |-- orchestration-template.md    # Generic orchestration flow template
|   +-- proposal-draft-flow.md       # proposal-draft scenario orchestration
|-- templates/
|   |-- agent-template.md            # Agent definition template
|   |-- skill-template.md            # Skill definition template
|   |-- handoff-template.md          # Handoff payload template
|   +-- document-template.md         # Document output template
|-- scenarios/
|   |-- proposal-draft/              # Pilot scenario (normal path)
|   +-- proposal-draft-failure/      # Pilot scenario (failure/rollback path)
|-- examples/
|   +-- proposal-draft-example.md    # End-to-end walkthrough
|-- schemas/
|   |-- task-object.schema.json      # Task Object JSON Schema
|   |-- handoff-payload.schema.json  # Handoff Payload JSON Schema
|   |-- review-result.schema.json    # Review Result JSON Schema
|   +-- final-package.schema.json    # Final Package JSON Schema
|-- runtime/
|   +-- sessions/                    # CLAUDE.md files for OpenClaw agent sessions
|       |-- coordinator/CLAUDE.md    # Workflow coordinator
|       |-- pm/CLAUDE.md             # PM Agent session
|       |-- research/CLAUDE.md       # Research Agent session
|       |-- writer/CLAUDE.md         # Writer Agent session
|       |-- reviewer/CLAUDE.md       # Reviewer Agent session
|       +-- executor/CLAUDE.md       # Executor Agent session
|-- state/
|   |-- tasks/                       # Task Object JSON files
|   |-- handoffs/                    # Handoff Payload JSON files
|   |-- reviews/                     # Review Result JSON files
|   +-- final-packages/              # Final Package JSON files
+-- artifacts/                       # Working artifacts during execution

## Pilot Scenario: proposal-draft

The initial validation scenario is `proposal-draft` -- a structured workflow for producing a written proposal from a user request.

**Flow**: Intake → Decomposition → Research Planning → Research Execution → Draft Writing → Review → Revision → Finalization → Human Approval → Close

**Agents involved**: PM (Intake, Decomposition), Research (Research Planning, Research Execution), Writer (Draft Writing, Revision), Reviewer (Review), Executor (Finalization, Close). Human participates at the Human Approval stage.

**Deliverable**: A complete, reviewed, human-approved proposal document with full execution trace.

## Design Principles

1. **Workflow state over single responses.** Every interaction is a stage in a tracked workflow, not a standalone event.
2. **Handoff quality over agent count.** A clean handoff between two agents beats five agents with lossy transitions.
3. **Skills are operating procedures.** Skills define how work gets done, not what to say. They have inputs, steps, and outputs.
4. **Review is not approval.** The Reviewer evaluates quality and may require revisions. Approval is a separate human action.
5. **Failures, retries, rollback, and escalation are first-class.** The system is designed for things to go wrong. Every stage has retry limits, rollback targets, and escalation paths.
6. **Humans are the final approval authority.** No output leaves the system without explicit human sign-off.
7. **MVP optimizes for clarity, debuggability, and structure.** Not speed, not automation depth, not feature count.
8. **Extensibility through composition.** New scenarios are added by composing existing agents and skills with new orchestration rules, not by rebuilding from scratch.

## Related Documentation

- [Overview](docs/overview.md) -- project scope, rationale, and non-goals
- [Architecture](docs/architecture.md) -- 3-layer design, data flow, failure handling
- [Execution Flow](docs/execution-flow.md) -- 10-stage model with retry/rollback/approval logic
- [Task Object](docs/task-object.md) -- field reference and status guide
- [Data Model](docs/data-model.md) -- all shared data structures with JSON examples
- [State Transitions](docs/state-transition-table.md) -- valid transitions, retry, rollback, escalation
- [MVP Scope](docs/mvp-scope.md) -- what is and is not in scope for the initial build
- [Implementation Plan](docs/implementation-plan.md) -- build sequence and guardrails
- [Expansion Guide](docs/expansion-guide.md) -- adding scenarios, agents, skills; anti-patterns
- [JSON Schemas](schemas/) -- machine-validatable schemas for Task Object, Handoff, Review Result, Final Package
- [Runtime Sessions](runtime/sessions/) -- CLAUDE.md files for OpenClaw agent sessions
- [Failure Scenario](scenarios/proposal-draft-failure/scenario.md) -- retry, rollback, and escalation walkthrough
