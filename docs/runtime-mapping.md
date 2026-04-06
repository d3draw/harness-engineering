# Runtime Mapping

How Harness Engineering design concepts map to concrete runtime environments.

## Concept-to-Runtime Mapping

| Design Concept | Runtime Role |
|---|---|
| Agent | An isolated execution session with role-specific instructions |
| Skill | An operating procedure document injected as session context |
| Orchestration | A coordinator that reads Task Object state and routes to the next agent session |
| Task Object | A JSON file read at session start and written at session end |
| Handoff Payload | A JSON file produced at stage transitions, consumed by the next agent session |
| Review Result | A JSON file produced by the Reviewer session |
| Final Package | A JSON file plus deliverable produced by the Executor session |

## OpenClaw Mapping

OpenClaw is the recommended MVP orchestration runtime.

| Harness Concept | OpenClaw Mechanism |
|---|---|
| Agent | Separate session with role-specific `CLAUDE.md` |
| Skill | Procedure document included in session context or `CLAUDE.md` |
| Orchestration | Coordinator session that reads Task Object, determines next stage, launches agent session |
| Task Object | JSON file in `state/tasks/` within the workspace |
| Stage transition | Coordinator exits current agent session, reads updated Task Object, starts next agent session |
| Human approval | Coordinator pauses and presents Final Package; human provides input via CLI |
| Retry | Coordinator re-launches the same agent session with incremented retry_count |
| Rollback | Coordinator launches previous agent session with failure context |
| Escalation | Coordinator pauses workflow, notifies human via output |

**Session structure:**
- Each agent gets its own session with a dedicated `CLAUDE.md` containing: role definition, constraints, skill procedures, input/output expectations.
- The coordinator session manages the workflow loop: read state → determine next → launch agent → read updated state → repeat.

## ACP Mapping

Agent Communication Protocol (ACP) mapping for future interoperability.

| Harness Concept | ACP Mechanism |
|---|---|
| Agent | Agent Card with capabilities, inputs, outputs |
| Skill | Capability declaration on the Agent Card |
| Orchestration | Task protocol with stage-based routing |
| Task Object | Shared task state passed via task protocol |
| Handoff | Task protocol message with structured payload |

ACP is a future consideration. The MVP does not require ACP compliance.

## Codex Mapping

Codex is suitable for isolated, sandboxed execution tasks.

| Harness Concept | Codex Mechanism |
|---|---|
| Agent (Research, Writer) | Codex task with structured input package |
| Skill | Instructions included in the Codex task prompt |
| Task Object (subset) | Relevant fields passed as input context |
| Artifact output | Codex task output, parsed and stored by coordinator |

See [codex-integration-notes.md](codex-integration-notes.md) for details on what Codex should and should not own.

## Claude Code Mapping

Claude Code is suitable for interactive, human-in-the-loop stages.

| Harness Concept | Claude Code Mechanism |
|---|---|
| Agent | Claude Code session with project context |
| Skill | Instructions in CLAUDE.md or session context |
| Orchestration | Human-driven via CLI commands |
| Task Object | JSON file read/written via tools |
| Human approval | Direct CLI interaction |
| Escalation | Human already present in the session |

Claude Code is the natural runtime for Human Approval and any escalated stages.

## Recommended MVP Runtime Shape

```
┌──────────────────────────────────────────┐
│          OpenClaw Coordinator             │
│  Reads Task Object → Routes to Agent     │
│  Manages retry / rollback / escalation   │
├──────────────────┬───────────────────────┤
│  PM Session      │  Research Session     │
│  (CLAUDE.md)     │  (CLAUDE.md)          │
├──────────────────┼───────────────────────┤
│  Writer Session  │  Reviewer Session     │
│  (CLAUDE.md)     │  (CLAUDE.md)          │
├──────────────────┴───────────────────────┤
│  Executor Session / Claude Code          │
│  (Human Approval via CLI)                │
├──────────────────────────────────────────┤
│  State Directory                         │
│  state/tasks/ handoffs/ reviews/         │
│  final-packages/                         │
└──────────────────────────────────────────┘
```

**MVP runtime stack:**
1. **Coordinator**: OpenClaw session managing the workflow loop.
2. **Agent sessions**: OpenClaw sessions with role-specific CLAUDE.md files.
3. **Human stages**: Claude Code interactive session for Human Approval and escalation.
4. **State storage**: JSON files in the `state/` directory within the workspace.
5. **Optional**: Codex for Research Execution and Draft Writing stages where sandboxed execution is preferred.

**What is not in the MVP runtime:**
- No persistent database.
- No API server.
- No message queue.
- No UI.
- No automated approval.
