# Epic state — managed by /epic and /epic-status. Do not edit manually unless recovering from corruption.

---
epicId: EPIC-001
epicSlug: member-invitation-renewal
epicFolder: epics/EPIC-001-member-invitation-renewal
stepsCompleted:
  - epic-step-01-plan
  - epic-step-02-contract
  - epic-step-03-children
jiraEpic: NEXUS-INVITE
contractVersion: 1
contractStatus: APPROVED
childrenSynced: false
lastFanoutAt: ''
lastStatusCheckAt: ''
---

## Rollup

| Repo | Child Spec | Role | Spec Status | Design | Tasks | Implement | Review | Blocked By |
|------|------------|------|-------------|--------|-------|-----------|--------|------------|
| backend-api | 001-member-invitation-renewal | producer | DRAFT | — | — | — | — | — |
| admin-bff | 002-member-invitations-bff | relay | DRAFT | — | — | — | — | backend-api DESIGN |
| admin-portal | 003-member-invitation-ui | consumer | DRAFT | — | — | — | — | admin-bff verify |

## Contract Drift

| Repo | Child Spec | Drift | Last Checked |
|------|------------|-------|--------------|
| backend-api | 001 | PENDING — run /contract-sync | — |
| admin-bff | 002 | PENDING — run /contract-sync | — |
| admin-portal | 003 | PENDING — run /contract-sync | — |

## Notes

- Fictional Nexus Platform example epic — replace with your product's epics.
- Run `/contract-sync EPIC-001` then `/epic-status EPIC-001` after child specs exist in product repos.
- Run `/fanout EPIC-001` to dispatch in rollout order: backend-api → admin-bff → admin-portal.
