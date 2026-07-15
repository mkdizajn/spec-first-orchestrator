---
name: 'epic-step-02-contract'
description: 'Create or approve CONTRACT.md — single source of truth for shared interfaces'
template: '@.framework/templates/CONTRACT.template.md'
skill: '@skills/epic-orchestration/SKILL.md'
stateFile: '{epic_folder}/epic-state.md'
prevStep: './epic-step-01-plan.md'
nextStep: './epic-step-03-children.md'
---

# Epic Step 2: Contract (CONTRACT.md)

## STEP GOAL

Author `CONTRACT.md` — the shared interface document owned by the producer repo. Child specs reference this file; they must not copy contract tables inline without syncing.

## RULES

- CONTRACT.md is owned by the **producer** repo listed in EPIC.md / `children.yaml`.
- Each contract section gets a stable `section-id` (kebab-case) used in `children.yaml` → `contract_sections`.
- Tables and invariants here are authoritative. Child specs link here; `/contract-sync` compares against this file.

## SEQUENCE

### 1. Load EPIC.md

Read cross-repo scope and rollout order. Identify producer repo and shared interfaces.

### 2. Create or update CONTRACT.md

Use `@.framework/templates/CONTRACT.template.md`. Fill contract sections with:
- Field names, types, semantics
- State machines / flag combinations
- Invariants that must hold in every repo

### 3. Gate — Contract approval

```
[C] Continue — CONTRACT approved, proceed to Children map (step 3)
[E] Edit — revise CONTRACT.md
[S] Sync preview — show what child specs would need to change (dry run)
[B] Back — return to EPIC step
[X] Exit
```

On **[C]:**
- Set CONTRACT.md Status to APPROVED.
- Update `epic-state.md`: `contractStatus: APPROVED`, increment `contractVersion` if material change.
- Append `epic-step-02-contract` to `stepsCompleted`.
- Load `{nextStep}`.
