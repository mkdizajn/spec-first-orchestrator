# Orchestrator Workflow

## Mental model

The orchestrator is a **controller**. Product repos are **workers** running Spec-First `/flow`.

```mermaid
sequenceDiagram
    participant Dev
    participant Orch as Orchestrator
    participant API as backend-api
    participant BFF as admin-bff
    participant Portal as admin-portal

    Dev->>Orch: /epic EPIC-001: requirement
    Orch->>Orch: EPIC.md + CONTRACT.md + children.yaml

    Dev->>Orch: /fanout EPIC-001
    Orch->>API: brief + CONTRACT → /flow 001
    API-->>Orch: producer complete

    Orch->>BFF: brief + CONTRACT → /flow 002
    BFF-->>Orch: relay complete

    Orch->>Portal: brief + CONTRACT → /flow 003
    Portal-->>Orch: consumer complete

    Dev->>Orch: /epic-status EPIC-001
    Orch-->>Dev: all green
```

## Repo roles (typical stack)

| Repo | Role | Stack example | Epic responsibility |
|------|------|---------------|---------------------|
| backend-api | producer | Python, FastAPI | Owns CONTRACT.md sections |
| admin-bff | relay | PHP, Symfony | Forwards API fields unchanged |
| admin-portal | consumer | React, TypeScript | UI against capability flags |
| user-app | observer | React | Optional; often off critical path |

## Step flow (`/epic`)

| Step | Output |
|------|--------|
| 1 Plan | EPIC.md |
| 2 Contract | CONTRACT.md |
| 3 Children | children.yaml |
| 4 Fan-out | dispatch logs |
| 5 Status | epic-state.md rollup |

## Rollout order

1. **backend-api** (producer)
2. **admin-bff** (middleware)
3. **admin-portal** (consumer)

`/fanout` enforces sequential dispatch by default.

## Example epic

See `epics/EPIC-001-member-invitation-renewal/` — fictional Nexus Platform member invitation renewal.

```text
/epic-status EPIC-001 --drift
/fanout EPIC-001
```
