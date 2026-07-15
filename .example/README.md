# Nexus Platform — Adopter Reference

This directory shows the **target layout** when you adopt Spec-First Orchestrator for a multi-repo product. Names are fictional (**Nexus Platform**) so you can copy the pattern without another team's branding.

## What to copy

| From `.example/` | To your machine |
|------------------|-----------------|
| [TREE.md](TREE.md) | Follow as clone/layout guide |
| [registry/repos.yaml](registry/repos.yaml) | `spec-first-orchestrator/registry/repos.yaml` (edit git URLs) |
| [workspace/nexus-platform.code-workspace.example](workspace/nexus-platform.code-workspace.example) | Your Cursor workspace file |
| [product-repos/](product-repos/) | Skeleton for each repo after `spec-first init` |

## Repo naming convention

| Folder | Role | Typical stack |
|--------|------|---------------|
| `spec-first-orchestrator/` | Super-admin — epics & contracts | Markdown + Cursor plugin |
| `backend-api/` | Producer — owns API contracts | Python, FastAPI, Postgres |
| `admin-bff/` | Relay — middleware / BFF | PHP Symfony, Node Express, etc. |
| `admin-portal/` | Consumer — admin UI | React, TypeScript |
| `user-app/` | Optional end-user UI | React, TypeScript |

You can rename folders (e.g. `core-api`, `gateway-admin`) — update `registry/repos.yaml` → `local_path` and git URLs.

## Quick bootstrap

```bash
mkdir nexus-platform && cd nexus-platform

git clone git@git.example.com:your-org/spec-first-orchestrator.git
git clone git@git.example.com:nexus-platform/backend-api.git
git clone git@git.example.com:nexus-platform/admin-bff.git
git clone git@git.example.com:nexus-platform/admin-portal.git
# optional:
git clone git@git.example.com:nexus-platform/user-app.git

# In each product repo:
cd backend-api && spec-first init && cd ..
cd admin-bff && spec-first init && cd ..
cd admin-portal && spec-first init && cd ..

# Cursor plugins (once per machine):
mkdir -p ~/.cursor/plugins/local
ln -sf "$(pwd)/spec-first-orchestrator" ~/.cursor/plugins/local/spec-first-orchestrator
ln -sf /path/to/spec-first-framework ~/.cursor/plugins/local/spec-first-framework
```

Then open the workspace file and run `/epic EPIC-001` from the orchestrator folder.

## Example epic

The orchestrator repo includes a worked example at:

```
spec-first-orchestrator/epics/EPIC-001-member-invitation-renewal/
```

Same content is mirrored here under [epics/](epics/) for documentation-only browsing.
