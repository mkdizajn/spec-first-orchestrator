# Nexus Platform — Full Multi-Repo Tree

Target layout after bootstrap. Each product repo contains a **vendored copy** of Spec-First Framework (`spec-first init`). The orchestrator repo contains **epics** only — not application source code.

```
nexus-platform/                              # product root (your choice of name)
│
├── spec-first-orchestrator/                 # ◀ SUPER-ADMIN (this repo type)
│   ├── .cursor/
│   │   └── commands/
│   │       ├── epic.md
│   │       ├── fanout.md
│   │       ├── contract-sync.md
│   │       ├── epic-status.md
│   │       └── validate.md
│   ├── .cursor-plugin/
│   ├── .framework/
│   │   ├── steps/                           # epic-step-01 … epic-step-05
│   │   └── templates/                       # EPIC, CONTRACT, children, …
│   ├── skills/
│   │   ├── epic-orchestration/
│   │   ├── fanout/
│   │   ├── contract-sync/
│   │   └── epic-status/
│   ├── registry/
│   │   ├── repos.yaml                       # ◀ map repo names → local_path + roles
│   │   └── local.yaml                       # optional per-dev overrides (gitignored)
│   ├── epics/
│   │   └── EPIC-001-member-invitation-renewal/
│   │       ├── EPIC.md                      # cross-repo spec
│   │       ├── CONTRACT.md                  # ◀ single source of truth for shared API/UI contract
│   │       ├── children.yaml                # ◀ machine link: epic → repo → child spec
│   │       └── epic-state.md                # rollup + orchestrator workflow state
│   ├── .fanout-logs/                        # dispatch logs (gitignored)
│   ├── .example/                            # this reference tree
│   └── README.md
│
├── backend-api/                             # ◀ PRODUCER
│   ├── .cursor/commands/                    # from spec-first init
│   ├── .framework/templates/
│   ├── .framework/steps/
│   ├── skills/
│   ├── CONSTITUTION.md                      # project standards (once)
│   ├── specs/
│   │   ├── 001-member-invitation-renewal/   # ◀ child spec (linked from epic children.yaml)
│   │   │   ├── .workflow-state.md
│   │   │   ├── SPEC.md
│   │   │   ├── DESIGN.md
│   │   │   ├── TASKS.md
│   │   │   ├── IMPLEMENTATION-SUMMARY.md
│   │   │   ├── REVIEW.md
│   │   │   └── QA-REPORT.md
│   │   └── 010-base-member-invite/          # prior spec (dependency)
│   ├── bugs/
│   ├── src/                                 # application code
│   ├── tests/
│   └── pyproject.toml                       # (stack-specific)
│
├── admin-bff/                               # ◀ RELAY (middleware)
│   ├── CONSTITUTION.md
│   ├── specs/
│   │   └── 002-member-invitations-bff/
│   │       ├── SPEC.md                      # verify flag forwarding
│   │       └── ...
│   ├── src/
│   └── ...
│
├── admin-portal/                            # ◀ CONSUMER (admin React UI)
│   ├── CONSTITUTION.md
│   ├── specs/
│   │   └── 003-member-invitation-ui/
│   │       ├── SPEC.md                      # links to orchestrator CONTRACT.md
│   │       ├── UIX-SPEC.md                  # optional Figma
│   │       └── ...
│   ├── src/
│   └── package.json
│
└── user-app/                                # ◀ OPTIONAL (end-user frontend)
    ├── CONSTITUTION.md
    ├── specs/
    └── src/
```

## Data flow (one epic)

```
CONTRACT.md (orchestrator)
       │
       ├──► backend-api/specs/001/     producer implements flags + resend
       │
       ├──► admin-bff/specs/002/       middleware forwards flags
       │
       └──► admin-portal/specs/003/   UI: Renew vs Resend CTA
```

## What each repo owns

| Location | Owned by | Purpose |
|----------|----------|---------|
| `orchestrator/epics/*/CONTRACT.md` | Orchestrator | Shared interface (once) |
| `{repo}/specs/*/` | Each product repo | Per-repo SPEC, DESIGN, TASKS, code |
| `{repo}/CONSTITUTION.md` | Each product repo | Stack-specific standards |
| `{repo}/.framework/` | Each product repo | Vendored Spec-First (from framework repo) |

## Rollout order (always)

```
backend-api  →  admin-bff  →  admin-portal
  (producer)     (relay)       (consumer)
```

Enforced by `/fanout` unless explicitly overridden.
