# Shared Contract

## Metadata

| Field | Value |
|-------|-------|
| Epic | EPIC-001 |
| Name | Member invitation capability flags |
| Owner Repo | backend-api |
| Status | APPROVED |
| Version | 1 |
| Date | 2026-07-14 |

---

## Purpose

Single source of truth for member invitation **capability flags** and **CTA semantics** across backend-api, admin-bff, and admin-portal. Child specs MUST reference this document; they MUST NOT maintain independent copies of the flag matrix.

Run `/contract-sync EPIC-001` after any change to this file.

---

## Contract Sections

### capability-flags

**Owner:** backend-api (`MemberResponse` read model)

Effective invitation status drives capability flags:

| Invitation state | `invitation_status` | `can_resend_invitation` | `can_revoke_invitation` | Admin CTA (admin-portal) |
|------------------|---------------------|-------------------------|-------------------------|--------------------------|
| Pending (active) | `pending` | `true` | `true` | **Resend** |
| Expired (renewable) | `expired` | `true` | `false` | **Renew** |
| Used | `used` | `false` | `false` | (hidden) |
| Revoked | `revoked` | `false` | `false` | (hidden) |
| No invitation | `null` | `false` | `false` | (hidden) |

**Computation (backend-api):**

```
can_resend_invitation = is_pending OR is_expired
can_revoke_invitation = is_pending
```

**Invariants:**

- Expired MUST NOT be revocable (`can_revoke_invitation=false` when expired).
- Renewal uses the **existing resend endpoint** — no separate route.
- Clients MUST gate CTAs on capability flags, NOT on `invitation_status` alone.

**Consumers:**

| Repo | Usage |
|------|-------|
| admin-bff | Forward both boolean fields unchanged on member list responses |
| admin-portal | `isRenew = can_resend_invitation === true && can_revoke_invitation === false` |

---

### capability-flags-cta-labels

**Owner:** admin-portal (presentation only)

| Condition | Action label | Progress | Success fallback (no backend message) |
|-----------|--------------|----------|---------------------------------------|
| `can_resend && !can_revoke` | Renew | Renewing… | Invitation renewed. |
| `can_resend && can_revoke` (pending) | Resend | Resending… | Invitation resent. |

Translation keys live under `members.invitation.*` in admin-portal i18n catalog.

**Consumers:**

| Repo | Usage |
|------|-------|
| admin-portal only | UI labels — does not affect API contract |

---

### member-display-name

**Owner:** admin-portal (presentation); backend-api/admin-bff may supply `first_name`, `last_name`

Display fallback chain for member list User column:

1. Trimmed, space-joined `first_name` + `last_name`
2. Email
3. User identifier

**Consumers:**

| Repo | Usage |
|------|-------|
| backend-api / admin-bff | Optional supply of name fields on member row |
| admin-portal | Pure `displayMemberName` helper |

---

## Invariants

- admin-bff MUST NOT invert or override flag values from backend-api.
- admin-portal MUST NOT infer Renew eligibility from `invitation_status` when flags are present.
- Contract changes require version bump in Change Log and `/contract-sync`.

---

## Change Log

| Version | Date | Change | Approved By |
|---------|------|--------|-------------|
| 1 | 2026-07-14 | Initial contract | Product Owner |
