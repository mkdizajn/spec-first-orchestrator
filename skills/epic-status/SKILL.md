# Epic Status Rollup

## Description

Use when aggregating cross-repo progress for one epic into a single status view. Reads child `.workflow-state.md` files and spec artifact metadata across all repos in `children.yaml`.

Not for single-repo status — read that repo's `.workflow-state.md` directly.

## Instructions

### Required Inputs

- `{epic_folder}/children.yaml`
- `{epic_folder}/epic-state.md`
- `@registry/repos.yaml`

### Signals to Collect

For each child `{local_path}/{spec_folder}/`:

| Signal | File | Parse |
|--------|------|-------|
| Workflow steps | `.workflow-state.md` | YAML frontmatter `stepsCompleted` |
| Spec gate | `SPEC.md` | Metadata Status |
| Design gate | `DESIGN.md` | Metadata Status |
| Tasks gate | `TASKS.md` | Metadata Status |
| Review | `REVIEW.md` | Verdict if present |
| QA | `QA-REPORT.md` | PASSED/FAILED/SKIPPED |
| Feature branch | `.workflow-state.md` | `featureBranch` |

### Rollup Status Derivation

| Epic child status | Rule |
|-------------------|------|
| NOT_STARTED | No spec folder or empty stepsCompleted |
| SPEC | step-01-spec in stepsCompleted |
| DESIGN | step-02-design in stepsCompleted |
| TASKS | step-03-tasks in stepsCompleted |
| IMPLEMENTING | step-04-implement started |
| IN_REVIEW | step-05-review in progress |
| QA | step-06-qa |
| COMPLETE | step-06-qa done OR review APPROVED and QA SKIPPED per constitution |
| BLOCKED | upstream repo in rollout_order not COMPLETE |

### Epic-Level Status

Derive epic status from children:

- **DRAFT** — EPIC or CONTRACT not approved
- **IN_PROGRESS** — any child active, none blocked critically
- **BLOCKED** — producer not complete but consumer started
- **COMPLETE** — all children COMPLETE

Update `children.yaml` top-level `status` and EPIC.md Metadata Status when appropriate.

### Output Format

Present dashboard:

```markdown
# Epic {id} — {name}

**Contract:** {contractStatus} v{contractVersion} | **Children synced:** {childrenSynced}
**Rollout:** {rollout_order as arrows}

| Repo | Spec | Phase | SPEC | DESIGN | TASKS | Review | Blocked |
|------|------|-------|------|--------|-------|--------|---------|
| backend-api | 001-... | IMPLEMENTING | APPROVED | APPROVED | APPROVED | — | — |
| ... |

## Next action
{single recommended next step — e.g. "Dispatch admin-bff after backend-api REVIEW APPROVED"}
```

Persist rollup rows to `{epic_folder}/epic-state.md`.

## Verification

- [ ] All children scanned (missing paths reported explicitly)
- [ ] Blocked-by column filled from rollout_order
- [ ] epic-state.md updated with timestamp
- [ ] Next action is exactly one concrete step
