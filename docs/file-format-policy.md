# File Format Policy

Rules for file formats, naming, storage layout, and versioning in Harness Engineering.

## Format Policy

| Format | Use For | Rationale |
|---|---|---|
| Markdown (.md) | Specs, procedures, documentation, agent/skill definitions, templates | Human-readable, version-controlled, diff-friendly |
| JSON (.json) | State objects, data payloads, machine-readable structures (Task Object, Handoff Payload, Review Result, Final Package) | Structured, parseable, schema-validatable |
| YAML (.yaml) | Only if a specific runtime requires it | Avoid unless necessary. JSON is preferred for data structures. |

**Rule**: If a file is read by machines, use JSON. If a file is read by humans, use Markdown. If both, use JSON with clear field names and include a Markdown reference doc.

## Spec vs State Separation

| Directory | Content Type | Purpose |
|---|---|---|
| docs/ | Specification | Design documents, architecture, procedures. Static. Changed by humans during design. |
| agents/ | Specification | Agent role definitions. Static. |
| skills/ | Specification | Operating procedures. Static. |
| orchestration/ | Specification | Workflow definitions. Static. |
| templates/ | Specification | Reusable templates. Static. |
| scenarios/ | Specification | Scenario definitions and examples. Static. |
| examples/ | Specification | Walkthroughs. Static. |
| state/ | State | Runtime state objects. Dynamic. Changed by agents during execution. |
| artifacts/ | State | Working artifacts produced during execution. Dynamic. |

**Rule**: Never mix spec and state in the same directory. Specs describe how the system works. State records what is happening in a specific run.

## Artifact Naming

**Pattern**: `{task_id}_{stage}_{type}_{version}.{ext}`

| Component | Format | Example |
|---|---|---|
| task_id | `task_{ulid}` | `task_01HX9G3K7M2N4P5Q6R7S8T9U0V` |
| stage | lowercase, hyphenated | `research-execution`, `draft-writing` |
| type | lowercase, descriptive | `findings`, `draft`, `plan`, `scope`, `review`, `final` |
| version | `v{n}` | `v1`, `v2` |
| ext | `.json` or `.md` | depends on content type |

**Examples:**
```
task_01HX..._decomposition_scope_v1.json
task_01HX..._research-planning_plan_v1.json
task_01HX..._research-execution_findings_v1.json
task_01HX..._draft-writing_draft_v1.md
task_01HX..._draft-writing_draft_v2.md
task_01HX..._review_result_v1.json
task_01HX..._final_package_v1.json
```

## Versioning Policy

1. Increment version on revision (e.g., `draft_v1.md` → `draft_v2.md`).
2. Keep previous versions. Do not overwrite.
3. The Task Object `latest_artifact` always points to the current version.
4. The Final Package `artifacts` list includes all versions.
5. Version numbers are per-artifact-type, not global (e.g., draft versions and review versions are independent).

## Storage Layout

```
state/
├── tasks/
│   └── {task_id}.json                          # Task Object
├── handoffs/
│   └── {task_id}_{stage_from}_{stage_to}.json  # Handoff Payload
├── reviews/
│   └── {task_id}_review_v{n}.json              # Review Result
└── final-packages/
    └── {task_id}_final.json                    # Final Package
```

**Handoff file naming**: Uses `stage_from` and `stage_to` to make transitions traceable. Example:
```
task_01HX..._decomposition_research-planning.json
task_01HX..._research-execution_draft-writing.json
task_01HX..._review_revision.json
```

## Anti-Patterns

| Anti-Pattern | Problem | Correct Approach |
|---|---|---|
| Mixing spec and state | Editing a spec file during a run corrupts the design | Specs in docs/agents/skills/orchestration; state in state/ |
| Unnamed artifacts | Files like `output.json` or `draft.md` with no task context | Use the naming pattern: `{task_id}_{stage}_{type}_{version}.{ext}` |
| Inconsistent formats | Some handoffs in JSON, some in YAML, some in plain text | All state objects use JSON. All specs use Markdown. |
| Overwriting versions | Replacing `draft_v1.md` with new content instead of creating `draft_v2.md` | Always increment version, never overwrite |
| State outside state/ | Storing Task Object updates in docs/ or artifacts/ | All runtime state goes in state/ |
| Orphaned artifacts | Artifacts that exist on disk but are not referenced in the Task Object | Every artifact must be referenced in `latest_artifact` or `handoff_history` |
