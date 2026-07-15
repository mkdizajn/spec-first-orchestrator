# Epic

## Metadata

| Field | Value |
|-------|-------|
| ID | EPIC-XXX |
| Name | |
| Status | DRAFT / APPROVED / IN_PROGRESS / COMPLETE |
| Author | |
| Date | |
| Approved By | |
| Approval Date | |
| Jira Epic | |

---

## Overview

[What is this cross-repo feature? Why does it span multiple repositories? Maximum 4 sentences.]

---

## Cross-Repo Scope

| Repo | Role | Child Spec | Responsibility |
|------|------|------------|----------------|
| | producer / relay / consumer | | |

---

## User Stories

- As a [role], I want to [action across repos], so that [benefit].

---

## Cross-Cutting Acceptance Criteria

Criteria that must hold **end-to-end** across all repos (verified at epic level, not only in one child spec):

- [ ] Given [context spanning repos], when [action], then [result visible in final product].

---

## Rollout Order

1. **Producer** — [repo]: contract must be approved and implemented first
2. **Relay** — [repo]: forwarding verified against contract
3. **Consumer** — [repo]: UI/client implements against contract

---

## Dependencies

- Child specs in each repo (see `children.yaml`)
- Shared contract in `CONTRACT.md` (single source of truth for interfaces)

---

## Out of Scope

- [What this epic explicitly does NOT cover in any repo]

---

## Open Questions

- [ ] [Unresolved cross-repo decision]

---

## Decisions Made

| Question | Decision |
|----------|----------|
| | |

---

## Child Spec Links

| Repo | Spec Folder | Jira | Status |
|------|-------------|------|--------|
| | | | |

---

## Amendment History

| CR ID | Date | Description | Approved By |
|-------|------|-------------|-------------|
