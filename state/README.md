# State Directory

Runtime state for active and completed workflow runs. All files in this directory are dynamic — they are created and modified by agents during execution.

Do not store specifications, procedures, or templates here. Those belong in `docs/`, `agents/`, `skills/`, `orchestration/`, or `templates/`.

## Subdirectories

| Directory | Contents | Format |
|---|---|---|
| `tasks/` | Task Object JSON files | `{task_id}.json` |
| `handoffs/` | Handoff Payload JSON files | `{task_id}_{stage_from}_{stage_to}.json` |
| `reviews/` | Review Result JSON files | `{task_id}_review_v{n}.json` |
| `final-packages/` | Final Package JSON files | `{task_id}_final.json` |

## Naming Conventions

See [file-format-policy.md](../docs/file-format-policy.md) for full naming and versioning rules.
