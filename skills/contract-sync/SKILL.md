# Contract Sync

## Description

Use when detecting or fixing **drift** between orchestrator `CONTRACT.md` and contract references copied into child specs across product repos.

Run after CONTRACT.md changes, before consumer implementation, or on a schedule.

## Instructions

You are the **contract sync agent**. Compare authoritative CONTRACT.md against child spec artifacts and report or propose fixes.

### Required Inputs

- `{epic_folder}/CONTRACT.md` (authoritative)
- `{epic_folder}/children.yaml`
- `@registry/repos.yaml`

### Drift Detection Algorithm

For each child in `children.yaml`:

1. Resolve child path: `{local_path}/{spec_folder}/`
2. Read child `SPEC.md` and `DESIGN.md`
3. Look for **Epic Contract Reference** block (or legacy inline tables marked "Cross-Repo")
4. For each `contract_section` in child entry:
   - Extract corresponding section from CONTRACT.md by `section-id`
   - Compare against child content:
     - **Link-only drift**: child missing Epic Contract Reference → DRIFT (missing injection)
     - **Semantic drift**: child table/flags differ from CONTRACT → DRIFT (stale copy)
     - **Orphan drift**: child defines contract table not in CONTRACT → DRIFT (rogue definition)

### Drift Severity

| Severity | Meaning | Action |
|----------|---------|--------|
| CRITICAL | Flag values or API semantics differ | Block consumer fan-out |
| MAJOR | Missing Epic Contract Reference | Propose injection block |
| MINOR | Wording differs, semantics match | Note only |
| OK | Link present, semantics match | No action |

### Output: Drift Report

Write to `{epic_folder}/epic-state.md` under **Contract Drift** table:

| Repo | Child Spec | Severity | Section | Issue |
|------|------------|----------|---------|-------|

### Fix Proposals (user must approve)

For each DRIFT item, propose ONE of:

1. **Update child** — patch SPEC.md/DESIGN.md to link CONTRACT.md and remove duplicate tables
2. **Update contract** — if child is correct and contract stale, amend CONTRACT.md (requires contract version bump)
3. **Ignore** — document exception in epic-state Notes

Use `@.framework/templates/CONTRACT-INJECTION.template.md` for injection patches.

<HARD-GATE>
Do NOT silently edit product repo specs without showing the diff and getting user approval.
</HARD-GATE>

### Post-sync

When all children OK:
- Set `epic-state.md` → `childrenSynced: true`
- Set `lastStatusCheckAt`

## Verification

- [ ] Every child in children.yaml scanned
- [ ] Drift table complete with severity
- [ ] CRITICAL drift blocks fan-out recommendation stated explicitly
- [ ] Fix proposals reference CONTRACT section IDs
