---
name: 'epic-step-05-status'
description: 'Aggregate cross-repo epic status and contract drift'
skill: '@skills/epic-status/SKILL.md'
contractSync: '@skills/contract-sync/SKILL.md'
stateFile: '{epic_folder}/epic-state.md'
childrenFile: '{epic_folder}/children.yaml'
---

# Epic Step 5: Status Rollup

## STEP GOAL

Produce a single-pane view of epic progress across all child repos and contract drift state.

## RULES

- Apply `@skills/epic-status/SKILL.md` for rollup logic.
- Optionally apply `@skills/contract-sync/SKILL.md` when user requests drift check.
- Read each child `{spec_folder}/.workflow-state.md` and artifact Status fields (SPEC, DESIGN, TASKS, REVIEW).

## SEQUENCE

### 1. Load children.yaml + registry paths

### 2. For each child, collect

| Signal | Source |
|--------|--------|
| stepsCompleted | `{spec_folder}/.workflow-state.md` |
| SPEC status | `{spec_folder}/SPEC.md` metadata |
| DESIGN status | `{spec_folder}/DESIGN.md` metadata |
| TASKS status | `{spec_folder}/TASKS.md` metadata |
| REVIEW verdict | `{spec_folder}/REVIEW.md` if exists |
| Blocked | upstream repo not complete per rollout_order |

### 3. Update epic-state.md rollup table

Set `lastStatusCheckAt` to now.

### 4. Contract drift (optional)

If user asked or `childrenSynced: false`, run contract-sync comparison and update drift table.

### 5. Menu

```
Epic {epic_id} status updated.

[F] Fan-out — return to step 4 for pending repo
[R] Refresh — re-scan all repos
[D] Drift check — run /contract-sync logic
[X] Exit
```

On exit after full epic complete: set epic `status: COMPLETE` in children.yaml and EPIC.md if all children done.

Append `epic-step-05-status` to `stepsCompleted` when user exits after a full refresh.
