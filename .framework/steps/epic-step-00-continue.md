---
name: 'epic-step-00-continue'
description: 'Resume an interrupted epic orchestration workflow'
stateFile: '{epic_folder}/epic-state.md'
childrenFile: '{epic_folder}/children.yaml'
---

# Epic Step 0: Continuation

## STEP GOAL

Resume epic orchestration from the last completed orchestrator step.

## RULES

- READ this entire step file before taking any action.
- Do NOT modify EPIC.md or CONTRACT.md from already completed steps without user approval.
- HALT and WAIT for user input at the menu.

## SEQUENCE

### 1. Load state

Read `{stateFile}` frontmatter. Extract `stepsCompleted`, `epicId`, `epicSlug`, `epicFolder`, `contractStatus`, `childrenSynced`.

Canonical step order:

```
epic-step-01-plan, epic-step-02-contract, epic-step-03-children, epic-step-04-fanout, epic-step-05-status
```

**If `stepsCompleted` is empty or missing:** load `./epic-step-01-plan.md`.

**If valid:** determine next step = first step NOT in `stepsCompleted`. Offer menu:

```
Epic {epicId} — last completed: {last step or none}

[N] Continue to next step ({next step name})
[S] Status only — run epic-step-05-status without advancing
[B] Back — re-run previous step
[X] Exit
```

- **[N]:** Load the next step file.
- **[S]:** Load `./epic-step-05-status.md` (read-only rollup).
- **[B]:** Trim last entry from `stepsCompleted`, load that step file.
- **[X]:** STOP.
