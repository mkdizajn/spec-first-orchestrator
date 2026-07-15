# fanout

Dispatch epic work to product repositories in rollout order. Each repo runs its own Spec-First `/flow` with contract context from the orchestrator.

Apply `@skills/fanout/SKILL.md`.

## Parse input

User message after `/fanout` is the epic reference (required):

- `/fanout EPIC-001`
- `/fanout EPIC-001-member-invitation-renewal`

Resolve `{epic_folder}` under `epics/` (same rules as `/epic`).

## Preconditions

HALT if any missing:

- `{epic_folder}/children.yaml`
- `{epic_folder}/CONTRACT.md` with Status APPROVED
- `@registry/repos.yaml`

## Execution

Read and follow `@.framework/steps/epic-step-04-fanout.md`.

Pass `{epic_id}`, `{epic_slug}`, `{epic_folder}` to the step file.

## Notes

- Default: **sequential** dispatch (producer → relay → consumer)
- Orchestrator does not replace child repo `/flow` — it coordinates it
- Logs written to `.fanout-logs/` when dispatch runs
