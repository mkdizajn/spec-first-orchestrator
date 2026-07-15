# validate

Verify orchestrator repo integrity: registry, templates, steps, skills, and epic folder consistency.

## Checks

1. **Registry** — `@registry/repos.yaml` parses; every child in active epics references a known repo
2. **Templates** — all files in `@.framework/templates/` present
3. **Steps** — epic-step-00 through epic-step-05 present; nextStep/prevStep links valid
4. **Skills** — epic-orchestration, fanout, contract-sync, epic-status each have SKILL.md
5. **Commands** — `.cursor/commands/` has epic, fanout, contract-sync, epic-status, validate
6. **Epics** — each `epics/EPIC-*/` has EPIC.md + children.yaml; if CONTRACT.md exists, section IDs referenced in children.yaml exist in CONTRACT.md
7. **Paths** — for each child in each epic, `{local_path}/{spec_folder}` exists on disk (warn if missing)

Report PASS/FAIL per check. FAIL on broken cross-references.
