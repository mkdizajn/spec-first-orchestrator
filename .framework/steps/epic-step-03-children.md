---
name: 'epic-step-03-children'
description: 'Map epic to child specs in each repo (children.yaml) and inject contract references'
template: '@.framework/templates/children.template.yaml'
injection: '@.framework/templates/CONTRACT-INJECTION.template.md'
skill: '@skills/epic-orchestration/SKILL.md'
stateFile: '{epic_folder}/epic-state.md'
prevStep: './epic-step-02-contract.md'
nextStep: './epic-step-04-fanout.md'
---

# Epic Step 3: Children Map (children.yaml)

## STEP GOAL

Create `children.yaml` linking this epic to concrete child specs in each product repo. Optionally inject contract reference blocks into child SPEC.md files.

## RULES

- Load `@registry/repos.yaml` for `local_path` and roles.
- Each child entry MUST include: `repo`, `spec_id`, `spec_slug`, `spec_folder`, `role`, `contract_sections`.
- `rollout_order` in children.yaml MUST match EPIC.md (producer → relay → consumer).
- Do NOT create child specs in product repos automatically without user confirmation.

## SEQUENCE

### 1. Draft children.yaml

From EPIC.md + CONTRACT.md section IDs, write `{epic_folder}/children.yaml`.

### 2. Verify child spec folders exist

For each child, check `{local_path}/{spec_folder}/` exists (resolve `local_path` from registry). Report missing specs.

### 3. Contract injection (optional)

For each existing child SPEC.md, offer to append/update **Epic Contract Reference** block from `@.framework/templates/CONTRACT-INJECTION.template.md`.

### 4. Gate

```
[C] Continue — children map approved, proceed to Fan-out (step 4)
[I] Inject — update child SPEC.md contract reference blocks
[V] Validate — check all paths and spec IDs exist
[B] Back
[X] Exit
```

On **[C]:**
- Append `epic-step-03-children` to `stepsCompleted`.
- Load `{nextStep}`.
