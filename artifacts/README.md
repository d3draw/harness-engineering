# Artifacts Directory

Working artifacts produced during workflow execution. These are intermediate outputs created by agents during their stages (e.g., draft documents, research notes, working files).

Artifacts that represent formal state (Task Objects, Handoff Payloads, Review Results, Final Packages) belong in `state/`, not here.

## Naming

Use the standard artifact naming convention: `{task_id}_{stage}_{type}_{version}.{ext}`

See [file-format-policy.md](../docs/file-format-policy.md) for full policy.
