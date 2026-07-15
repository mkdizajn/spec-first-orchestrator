# Spec-First Orchestrator

**Super-admin layer** for the [Spec-First Framework](https://github.com/your-org/spec-first-framework). Plans cross-repo epics, owns shared contracts once, fans work out to product repos, and aggregates status.

This repo uses the fictional **Nexus Platform** as its reference product. See [`.example/`](.example/) for the full directory tree other teams should replicate.

```
┌─────────────────────────────────────────────────────────────┐
│  spec-first-orchestrator  (this repo)                       │
│  /epic  /fanout  /contract-sync  /epic-status               │
│  epics/EPIC-XXX/  →  EPIC.md + CONTRACT.md + children.yaml  │
└──────────────────────────┬──────────────────────────────────┘
                           │ coordinates (does not replace)
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   backend-api         admin-bff         admin-portal
   /flow 001           /flow 002         /flow 003
   (producer)          (middleware)      (admin UI)
```

Each product repo keeps its own Spec-First install (`spec-first init`), `CONSTITUTION.md`, and `specs/`. The orchestrator adds **cross-repo coordination** on top.

---

## Installation

### 1. Install both plugins (Cursor)

```bash
git clone git@git.example.com:your-org/spec-first-framework.git
git clone git@git.example.com:your-org/spec-first-orchestrator.git

mkdir -p ~/.cursor/plugins/local
ln -sf /path/to/spec-first-framework ~/.cursor/plugins/local/spec-first-framework
ln -sf /path/to/spec-first-orchestrator ~/.cursor/plugins/local/spec-first-orchestrator
```

Restart Cursor. Enable third-party plugins in **Settings → Features**.

### 2. Multi-root workspace

Open all repos in one Cursor workspace (File → Add Folder to Workspace):

| Folder | Role |
|--------|------|
| `spec-first-orchestrator/` | Epic planning, contracts, fan-out |
| `backend-api/` | Core API (producer) |
| `admin-bff/` | Admin middleware / BFF (relay) |
| `admin-portal/` | Admin React UI (consumer) |
| `user-app/` | End-user React app (optional) |

Copy [`.example/workspace/nexus-platform.code-workspace.example`](.example/workspace/nexus-platform.code-workspace.example) as a starting point.

Adjust `registry/repos.yaml` → `local_path` if your layout differs.

**Already have differently named folders?** Copy `registry/local.yaml.example` → `registry/local.yaml` and map logical names to your clones (e.g. `backend-api` → `../python-api`).

### 3. Spec-First in each product repo

Each product repo still needs:

```bash
cd backend-api && spec-first init   # once per repo
```

Orchestrator does **not** replace this.

---

## Commands

| Command | Purpose |
|---------|---------|
| `/epic EPIC-001-slug: requirement` | Guided epic workflow: EPIC → CONTRACT → children → fan-out → status |
| `/epic EPIC-001` | Resume epic |
| `/fanout EPIC-001` | Dispatch child `/flow` in rollout order |
| `/contract-sync EPIC-001` | Detect contract drift in child specs |
| `/epic-status EPIC-001` | Cross-repo progress dashboard |
| `/validate` | Orchestrator integrity check |

---

## Folder structure

```
spec-first-orchestrator/
├── registry/repos.yaml          # Product repo map + local_path
├── epics/
│   └── EPIC-001-member-invitation-renewal/   # Example epic
│       ├── EPIC.md
│       ├── CONTRACT.md
│       ├── children.yaml
│       └── epic-state.md
├── skills/
├── .framework/
├── .cursor/commands/
├── .cursor-plugin/
└── .example/                    # Reference layout for adopters
```

---

## Quick start

```text
/validate
/epic-status EPIC-001
/contract-sync EPIC-001
/fanout EPIC-001
```

---

## Relationship to Spec-First Framework

| Layer | Repo | Scope |
|-------|------|-------|
| Methodology | spec-first-framework | SPEC, DESIGN, TASKS, implement, review, QA **per repo** |
| Orchestration | **spec-first-orchestrator** (this) | EPIC, CONTRACT, rollout, fan-out, drift **across repos** |

**Framework** = how to build in one repo. **Orchestrator** = how to build one feature across repos.

---

## Documentation

- [Setup guide](docs/SETUP.md)
- [Workflow guide](docs/WORKFLOW.md)
- [Philosophy](PHILOSOPHY.md)
- [**Adopter reference tree**](.example/README.md) — copy this layout for new products

---

## Phase roadmap

| Phase | Status | Capability |
|-------|--------|------------|
| **1** | ✅ This repo | Epic + contract + children + local fan-out + status |
| 2 | Planned | Automated drift patches, cross-repo `/validate` |
| 3 | Planned | CI + Cursor SDK autonomous fan-out MRs |
| 4 | Planned | Epic dashboard + telemetry |
