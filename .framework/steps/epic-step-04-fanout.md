---
name: 'epic-step-04-fanout'
description: 'Dispatch child spec work to product repos in rollout order'
skill: '@skills/fanout/SKILL.md'
stateFile: '{epic_folder}/epic-state.md'
childrenFile: '{epic_folder}/children.yaml'
prevStep: './epic-step-03-children.md'
nextStep: './epic-step-05-status.md'
---

# Epic Step 4: Fan-out

## STEP GOAL

Dispatch work to each product repo in `rollout_order`, one repo at a time (or parallel only when user explicitly opts in and producer gate is satisfied).

## RULES

- Apply `@skills/fanout/SKILL.md` completely.
- **Producer first:** Do not dispatch consumer repos until producer child spec has SPEC + DESIGN approved (or user overrides with explicit consent).
- Each repo dispatch uses that repo's **Spec-First Framework** `/flow {spec_id}` — the orchestrator does not re-implement child workflows.
- You are the **orchestration controller**; product repos are **workers**.

## SEQUENCE

### 1. Load children.yaml and registry

Resolve absolute paths: `orchestrator_root + registry.local_path + spec_folder`.

### 2. Pre-flight checklist

For each child in rollout_order:
- Repo path exists and is a git repo
- Child spec folder exists
- CONTRACT.md is APPROVED
- Upstream dependencies satisfied (for relay/consumer)

### 3. Dispatch menu

```
Fan-out epic {epic_id} — rollout: {rollout_order as comma list}

[1] Dispatch next repo only ({next_repo})
[A] Dispatch all remaining (sequential, respect gates)
[P] Parallel dispatch (all pending — requires producer COMPLETE)
[S] Skip — go to status
[B] Back
[X] Exit
```

### 4. Per-repo dispatch

For the selected repo:
1. Read CONTRACT.md sections listed in `contract_sections` for this child.
2. Open context on `{local_path}` (Task subagent or instruct user to run in that repo).
3. Instruct worker: run `/flow {spec_id}` in that repo with epic contract context pasted from CONTRACT.md.
4. Record result in `epic-state.md` rollup table and `lastFanoutAt`.
5. Append dispatch log to `.fanout-logs/{epic_id}-{repo}-{timestamp}.md` if directory exists.

### 5. Complete step

When user chooses **[S]** or all children dispatched:

```
[C] Continue to Status rollup (step 5)
[X] Exit
```

On **[C]:** append `epic-step-04-fanout` to `stepsCompleted`; load `{nextStep}`.
