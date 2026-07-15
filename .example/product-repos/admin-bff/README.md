# admin-bff (relay / middleware)

Admin BFF for Nexus Platform. **Forwards** backend-api response fields to admin-portal without changing semantics.

After clone:

```bash
spec-first init
/constitute PHP 8.3, Symfony, REST BFF, PHPUnit
```

## Expected spec layout

```
admin-bff/
├── CONSTITUTION.md
├── specs/
│   └── 002-member-invitations-bff/       ← child of EPIC-001 (verify forwarding)
├── src/
└── tests/
```

## Epic link

```yaml
repo: admin-bff
spec_folder: specs/002-member-invitations-bff
role: relay
depends_on: [backend-api]
```

Dispatch after backend-api DESIGN is APPROVED.
