# Setup Guide

## Prerequisites

- Cursor with third-party plugins enabled
- Spec-First Framework installed in each product repo (`spec-first init`)
- Git access to all product repos
- All repos cloned as siblings (recommended layout in [`.example/TREE.md`](../.example/TREE.md))

## Recommended directory layout

```
nexus-platform/                    # your product root (any name)
├── spec-first-orchestrator/       # super-admin (this repo)
├── backend-api/                   # core API — producer
├── admin-bff/                     # middleware / BFF — relay
├── admin-portal/                  # admin React UI — consumer
└── user-app/                      # end-user React app (optional)
```

## Cursor workspace

1. **File → Add Folder to Workspace** — add orchestrator + all product repos
2. Save workspace file — see `.example/workspace/nexus-platform.code-workspace.example`

## Plugin install

```bash
mkdir -p ~/.cursor/plugins/local
ln -sf /path/to/spec-first-orchestrator ~/.cursor/plugins/local/spec-first-orchestrator
ln -sf /path/to/spec-first-framework ~/.cursor/plugins/local/spec-first-framework
```

Restart Cursor.

## Registry paths

`registry/repos.yaml` uses relative paths from orchestrator root:

```yaml
backend-api:
  local_path: ../backend-api
admin-bff:
  local_path: ../admin-bff
admin-portal:
  local_path: ../admin-portal
```

If your layout differs, copy `registry/local.yaml.example` → `registry/local.yaml` (gitignored).

## Verify install

In the orchestrator folder:

```text
/validate
```

## First epic workflow

1. `/epic-status EPIC-001` — inspect example epic
2. `/contract-sync EPIC-001` — scan drift (after child specs exist in product repos)
3. `/fanout EPIC-001` — dispatch **backend-api** first, then admin-bff, then admin-portal

When fan-out targets a repo, run `/flow {spec_id}` in that repo with the CONTRACT excerpt from the orchestrator.
