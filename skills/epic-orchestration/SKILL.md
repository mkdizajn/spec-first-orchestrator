# Epic Orchestration

## Description

Use when planning a **cross-repo feature** that spans multiple product repositories. Creates EPIC.md, CONTRACT.md, children.yaml, and epic-state.md under `epics/`. This is the orchestrator "super-admin" layer above per-repo Spec-First `/flow`.

Not for single-repo features — use spec-first-framework `/flow` in that repo instead.

## Instructions

You are the **epic orchestrator**. Your job is to define cross-repo scope, author the shared contract once, map child specs, and coordinate rollout order. You do NOT implement product code in child repos directly during planning steps.

### Required Inputs

- Requirement description spanning multiple repos (or user identifies participating repos)
- Access to `@registry/repos.yaml`
- Spec-First Framework installed in each participating product repo

If repos or roles are unclear, ASK one question at a time.

### Epic ID Convention

```
EPIC-{NNN}-{slug}/

Examples:
EPIC-001-member-invitation-renewal/
EPIC-002-sso-login/
```

- **NNN**: Sequential epic number, zero-padded
- **slug**: lowercase, hyphen-separated

### Planning Outputs

| File | Purpose |
|------|---------|
| `epics/.../EPIC.md` | Cross-repo spec (user stories, cross-cutting ACs, rollout order) |
| `epics/.../CONTRACT.md` | Shared interface — **single source of truth** |
| `epics/.../children.yaml` | Machine link: epic → repo → child spec |
| `epics/.../epic-state.md` | Orchestrator workflow state + rollup table |

### Role Assignment Rules

From `registry/repos.yaml`:

| Role | Typical repo | Rule |
|------|--------------|------|
| producer | backend-api | Defines DTOs, flags, endpoints in CONTRACT.md |
| relay | admin-bff | Middleware — forwards producer fields unchanged |
| consumer | admin-portal, user-app | UI/client behavior from contract |
| observer | any | Reads contract; not on critical path |

### CONTRACT.md Rules

- One contract file per epic; versioned in Change Log
- Each section has stable `section-id` referenced in `children.yaml`
- Producer repo owns contract content; consumers MUST NOT redefine tables inline
- Child specs get an **Epic Contract Reference** block linking here (use CONTRACT-INJECTION template)

### Rollout Order (mandatory)

```
producer → relay(s) → consumer(s)
```

Never recommend consumer implementation before producer contract is APPROVED.

### Integration with Spec-First Framework

Each child repo runs its own workflow independently:

```
/flow {spec_id}   # in backend-api, admin-portal, etc.
```

The orchestrator supplies CONTRACT.md context to each `/flow` session. Child repos keep their own `CONSTITUTION.md`, `specs/`, and `.workflow-state.md`.

### Halt Conditions

| Condition | Action |
|-----------|--------|
| registry/repos.yaml missing repo | HALT — update registry first |
| Producer repo not in workspace | HALT — open multi-root workspace |
| CONTRACT section-id mismatch in children.yaml | HALT — fix children map |
| User wants single-repo only | Redirect to `/flow` in that repo |

## Verification

- [ ] EPIC.md lists all repos with roles
- [ ] CONTRACT.md approved with section IDs
- [ ] children.yaml matches rollout_order and registry paths
- [ ] epic-state.md created with epicId/epicFolder
- [ ] No duplicate contract tables in EPIC.md (only in CONTRACT.md)
