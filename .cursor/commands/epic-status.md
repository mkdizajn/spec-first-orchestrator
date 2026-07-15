# epic-status

Aggregate cross-repo progress for one epic — child spec gates, workflow steps, blockers, and contract sync state.

Apply `@skills/epic-status/SKILL.md`.

## Parse input

- `/epic-status` — if no epic given, list `epics/` folders and ask
- `/epic-status EPIC-001`
- `/epic-status EPIC-001 --drift` — also run contract-sync logic

## Resolve epic folder

Same as `/epic`.

## Execution

Read and follow `@.framework/steps/epic-step-05-status.md`.

Present dashboard to user and persist rollup to `{epic_folder}/epic-state.md`.

## Output

Single recommended **next action** (e.g. dispatch next repo, fix drift, approve contract).
