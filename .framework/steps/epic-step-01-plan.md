---
name: 'epic-step-01-plan'
description: 'Create or update EPIC.md for a cross-repo feature'
template: '@.framework/templates/EPIC.template.md'
skill: '@skills/epic-orchestration/SKILL.md'
stateFile: '{epic_folder}/epic-state.md'
nextStep: './epic-step-02-contract.md'
---

# Epic Step 1: Plan (EPIC.md)

## STEP GOAL

Create or refine `EPIC.md` — the cross-repo specification that spans all participating repos.

## RULES

- Apply `@skills/epic-orchestration/SKILL.md` completely.
- Use `@.framework/templates/EPIC.template.md` for structure.
- Load `@registry/repos.yaml` to populate the Cross-Repo Scope table with correct roles.
- EPIC.md describes **what** across repos, not **how** in each repo (that stays in child specs).

## SEQUENCE

### 1. Resolve epic folder

- `epic_folder` = `epics/{epic_id}-{epic_slug}/` (e.g. `epics/EPIC-001-member-invitation-renewal/`)
- If folder missing, create it.

### 2. Create or load EPIC.md

- If EPIC.md missing: draft from user requirement + template.
- If exists: offer [E] Edit / [V] View / [C] Continue if APPROVED.

### 3. Gate — Epic approval

Present summary. Menu:

```
[C] Continue — EPIC approved, proceed to Contract (step 2)
[E] Edit — revise EPIC.md
[A] Adversarial — run skeptical review (optional)
[X] Exit
```

On **[C]:**
- Set EPIC.md Status to APPROVED (if not already).
- Create `{epic_folder}/epic-state.md` from template if missing; set `epicId`, `epicSlug`, `epicFolder`.
- Append `epic-step-01-plan` to `stepsCompleted`.
- Load `{nextStep}`.
