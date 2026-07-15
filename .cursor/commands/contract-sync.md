# contract-sync

Detect drift between orchestrator `CONTRACT.md` and contract references in child specs across product repos. Propose fixes; never silently edit child repos.

Apply `@skills/contract-sync/SKILL.md`.

## Parse input

- `/contract-sync EPIC-001` — required epic reference
- `/contract-sync EPIC-001 --fix` — after report, propose patches (still requires user approval)

## Resolve epic folder

Same as `/epic` → `{epic_folder}`.

## Preconditions

- `{epic_folder}/CONTRACT.md` exists
- `{epic_folder}/children.yaml` exists
- `@registry/repos.yaml`

## Execution

1. Run drift detection per contract-sync skill
2. Update `{epic_folder}/epic-state.md` Contract Drift table
3. Set `childrenSynced: true` only when zero CRITICAL/MAJOR drift
4. Present report and recommended next action (fan-out safe or blocked)

## Reference

- Injection template: `@.framework/templates/CONTRACT-INJECTION.template.md`
