# Orchestrator Philosophy

## Why a super-admin layer?

Spec-First Framework excels at **one repo, one spec, one traceable pipeline**. Products like **Nexus Platform** ship features across backend-api, admin-bff, and admin-portal. Without orchestration:

- Shared contracts get copy-pasted into multiple SPEC.md files
- Tracker tickets diverge per repo with no machine link
- Consumers implement before producers finalize flags
- No single pane for "is this feature done?"

The orchestrator fixes coordination without moving specs out of product repos.

## Principles

### 1. Centralize contracts, distribute specs

- **CONTRACT.md** lives in orchestrator — one flag matrix, one API shape
- **SPEC.md** stays in each repo — reviewed in that repo's MRs

### 2. Producer before consumer

Rollout order: **backend-api → admin-bff → admin-portal**. API defines truth; middleware forwards; UI consumes.

### 3. Orchestrator coordinates, does not implement

Fan-out tells each repo to run `/flow`. The orchestrator never replaces child CONSTITUTION.md or implementation skills.

### 4. Drift is visible

If a developer edits a contract table inline in admin-portal, `/contract-sync` flags it.

### 5. Fictional examples, real mechanics

This repo uses **Nexus Platform** names so adopters can copy `.example/` without carrying another team's product name. The workflow mechanics are identical for any stack.

## What this is NOT

- Not a monorepo — repos stay separate
- Not a replacement for Spec-First Framework
- Not CI yet (Phase 3)

## Analogy

| GitHub Agentic Workflows | Spec-First Orchestrator |
|--------------------------|-------------------------|
| Upstream push | CONTRACT.md change |
| create-pull-request to downstream | `/fanout` → child `/flow` |
| Multi-target sync | rollout_order in children.yaml |
| Drift check | `/contract-sync` |

Reference: [gh-aw Feature Synchronization](https://github.github.com/gh-aw/examples/multi-repo/feature-sync/)
