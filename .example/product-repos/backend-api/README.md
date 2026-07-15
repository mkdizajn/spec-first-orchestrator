# backend-api (producer)

Core REST API for Nexus Platform. **Owns shared contracts** referenced by orchestrator `CONTRACT.md`.

After clone:

```bash
spec-first init
/constitute Python 3.12, FastAPI, PostgreSQL, pytest 80%, REST API
```

## Expected spec layout

```
backend-api/
├── CONSTITUTION.md
├── specs/
│   ├── 001-member-invitation-renewal/    ← child of EPIC-001 (orchestrator)
│   └── 010-base-member-invite/           ← dependency
├── src/
└── tests/
```

## Epic link

Orchestrator `children.yaml` entry:

```yaml
repo: backend-api
spec_folder: specs/001-member-invitation-renewal
role: producer
```

Run `/flow 001` in **this repo** when orchestrator `/fanout EPIC-001` dispatches here.
