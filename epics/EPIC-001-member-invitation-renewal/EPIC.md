# Epic

## Metadata

| Field | Value |
|-------|-------|
| ID | EPIC-001 |
| Name | Member invitation renewal (expired invitations) |
| Status | IN_PROGRESS |
| Author | Platform Team / AI-assisted |
| Date | 2026-07-14 |
| Approved By | Product Owner |
| Approval Date | 2026-07-14 |
| Jira Epic | NEXUS-INVITE |

---

## Overview

Team member invitations expire after a fixed window. When an invitation lapses, administrators need to recover onboarding without creating duplicate accounts. This epic spans **backend-api** (capability flags + resend semantics), **admin-bff** middleware (forwarding flags unchanged), and **admin-portal** (Renew vs Resend CTA, member display name, i18n). The shared contract is the invitation capability-flag matrix — defined once in `CONTRACT.md`.

---

## Cross-Repo Scope

| Repo | Role | Child Spec | Responsibility |
|------|------|------------|----------------|
| backend-api | producer | 001-member-invitation-renewal | Expired invitations renewable via resend; read model reports `can_resend=true`, `can_revoke=false` |
| admin-bff | relay | 002-member-invitations-bff | Forward `can_resend_invitation` and `can_revoke_invitation` on member rows to admin-portal |
| admin-portal | consumer | 003-member-invitation-ui | Derive Renew CTA from flags; member full name; invitation string i18n |

---

## User Stories

- As a platform administrator, I want to renew a member invitation after it expired, so that onboarding can continue without duplicate accounts.
- As an admin operator, I want the resend action labeled **Renew** when flags indicate expired-renewable state, so I can distinguish renewing a lapsed invitation from nudging a pending one.
- As an admin operator, I want member full names in the member list with sensible fallbacks, so I can recognize people without decoding identifiers.
- As a localization maintainer, I want invitation action strings in the translation catalog, so labels can be localized.

---

## Cross-Cutting Acceptance Criteria

End-to-end criteria verified at epic level:

- [ ] Given a member whose invitation is expired, when listed through backend-api → admin-bff → admin-portal, then `can_resend_invitation=true`, `can_revoke_invitation=false`, and the CTA reads **Renew**.
- [ ] Given a pending invitation, when listed end-to-end, then both flags are `true` and the CTA reads **Resend**.
- [ ] Given an admin triggers renewal for an expired invitation, when the resend operation completes, then a fresh token is issued, prior unused tokens are invalidated, and success feedback is shown in admin-portal.
- [ ] Given a member has first/last name, when the member list renders, then full name is shown (with email → user id fallbacks).

---

## Rollout Order

1. **backend-api** (producer) — CONTRACT approved; capability flags + resend behavior implemented and tested
2. **admin-bff** (relay) — both flags forwarded on organization member rows
3. **admin-portal** (consumer) — CTA, i18n, member name display

---

## Dependencies

- Spec **010** (backend-api base member invite) — base invitation lifecycle
- Spec **002** (admin-bff member invitations) — BFF mapping
- Spec **004** (admin-portal member list) — flag-driven action availability principle

---

## Out of Scope

- New backend fields beyond existing `can_resend_invitation` / `can_revoke_invitation`
- Non-English translation values in this epic (keys + English only)
- user-app end-user frontend
- Separate renewal HTTP route (reuses existing resend)

---

## Open Questions

No open questions remain.

---

## Decisions Made

| Question | Decision |
|----------|----------|
| New backend field for renewal? | No — reuse `can_resend_invitation` + `can_revoke_invitation` combination |
| Renew detection in admin-portal? | Flag-driven: `can_resend && !can_revoke`, not `invitation_status` |
| Dedicated admin-bff spec? | Child spec 002 covers forwarding verification |

---

## Child Spec Links

| Repo | Spec Folder | Tracker | Status |
|------|-------------|---------|--------|
| backend-api | specs/001-member-invitation-renewal | NEXUS-101 | IN_PROGRESS |
| admin-bff | specs/002-member-invitations-bff | NEXUS-102 | VERIFY |
| admin-portal | specs/003-member-invitation-ui | NEXUS-103 | IN_PROGRESS |

---

## Amendment History

| CR ID | Date | Description | Approved By |
|-------|------|-------------|-------------|
| — | 2026-07-15 | Initial epic scaffold (fictional Nexus Platform example) | Product Owner |
