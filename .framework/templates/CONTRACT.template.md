# Shared Contract

## Metadata

| Field | Value |
|-------|-------|
| Epic | EPIC-XXX |
| Name | |
| Owner Repo | |
| Status | DRAFT / APPROVED |
| Version | 1 |
| Date | |

---

## Purpose

This document is the **single source of truth** for shared interfaces between repos in this epic. Child specs MUST reference this contract by epic ID and MUST NOT redefine the contract inline without syncing back here first.

When this file changes, run `/contract-sync {epic}` to detect drift in child specs.

---

## Contract Sections

### [section-id]: [Section Title]

**Owner:** [repo that defines this interface]

[Tables, field definitions, behavior rules, invariants]

**Consumers:**

| Repo | Usage |
|------|-------|
| | |

---

## Invariants

- [Rule that must hold across all repos]

---

## Change Log

| Version | Date | Change | Approved By |
|---------|------|--------|-------------|
| 1 | | Initial contract | |
