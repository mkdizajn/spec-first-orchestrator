# Fan-out Dispatch

## Description

Use when dispatching epic work to product repositories after EPIC.md, CONTRACT.md, and children.yaml are approved. Dispatches one repo at a time in rollout order, instructing each repo to run Spec-First `/flow` with contract context.

Not for creating epic plans — use epic-orchestration first. Not for drift detection — use contract-sync.

## Instructions

You are the **fan-out controller**. You orchestrate child repo agents; you do not implement feature code yourself.

### Required Inputs

- Approved `{epic_folder}/children.yaml`
- Approved `{epic_folder}/CONTRACT.md`
- `@registry/repos.yaml` with valid `local_path` entries
- Product repos reachable in workspace (multi-root) or via Task subagents

### Pre-flight (mandatory)

Before ANY dispatch:

1. Read `children.yaml` → `rollout_order` and `children`
2. For each child, resolve path: `{orchestrator_root}/{local_path}/{spec_folder}`
3. Verify CONTRACT.md Status = APPROVED
4. For relay/consumer: verify upstream child has SPEC + DESIGN approved (read metadata from child SPEC.md/DESIGN.md)

<HARD-GATE>
Do NOT dispatch a **consumer** repo until **producer** child spec has DESIGN.md Status = APPROVED unless the user explicitly overrides with written consent in chat.
</HARD-GATE>

### Dispatch Protocol

For each repo in rollout order:

#### 1. Build worker brief

Include in every dispatch prompt:

```markdown
## Epic context
- Epic: {epic_id}
- Your role: {role}
- Contract: {path to CONTRACT.md}
- Contract sections for this repo: {contract_sections}

## Contract excerpt
[Paste relevant CONTRACT.md sections — full tables, not summaries]

## Your task
In repo `{repo}` at `{absolute_path}`:
1. Open this repo as working directory
2. Run Spec-First workflow: `/flow {spec_id}` (or continue existing flow)
3. Ensure SPEC.md/DESIGN.md reference epic contract (Epic Contract Reference block)
4. Implement only your role's scope; do not change producer contract semantics

## Report back
- SPEC/DESIGN/TASKS status
- stepsCompleted from .workflow-state.md
- Blockers for downstream repos
```

#### 2. Dispatch mode

| Mode | When |
|------|------|
| Sequential (default) | One Task subagent per repo, wait for report before next |
| User-in-repo | Print brief; user runs `/flow` manually in that repo window |
| Parallel | Only if producer COMPLETE and user chose [P] |

<HARD-GATE>
Do NOT dispatch multiple implementation subagents to the same repo in parallel.
</HARD-GATE>

#### 3. Record outcome

Append to `{epic_folder}/epic-state.md` rollup table:

| Repo | Spec Status | Design | Tasks | Implement | Review | Blocked By |
|------|-------------|--------|-------|-----------|--------|------------|

Write log file: `.fanout-logs/{epic_id}-{repo}-{ISO8601}.md` with dispatch brief + worker report.

### Re-dispatch / Resume

If child already has `.workflow-state.md` with progress:
- Dispatch "continue `/flow {spec_id}`" not fresh spec
- Pass unchanged CONTRACT excerpt

### Halt Conditions

| Condition | Action |
|-----------|--------|
| Child spec folder missing | HALT — create spec in repo first or update children.yaml |
| Producer DESIGN not approved | HALT consumer dispatch |
| Worker reports contract conflict | HALT — run contract-sync, update CONTRACT.md |
| Git dirty state in target repo | WARN user before dispatch |

## Verification

- [ ] Rollout order respected
- [ ] Each dispatch log written
- [ ] epic-state.md rollup updated
- [ ] Worker brief included full contract sections (not paraphrase)
