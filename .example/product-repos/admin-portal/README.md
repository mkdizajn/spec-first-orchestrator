# admin-portal (consumer)

Admin React UI for Nexus Platform. **Consumes** capability flags from admin-bff; must not infer action eligibility from status strings alone.

After clone:

```bash
spec-first init
/constitute React 19, TypeScript, Vitest, react-admin i18n, feature-based locales
```

## Expected spec layout

```
admin-portal/
├── CONSTITUTION.md
├── specs/
│   └── 003-member-invitation-ui/         ← child of EPIC-001 (Renew CTA, i18n, names)
├── src/
│   ├── features/
│   └── locales/
└── package.json
```

## Epic link

```yaml
repo: admin-portal
spec_folder: specs/003-member-invitation-ui
role: consumer
depends_on: [backend-api, admin-bff]
```

SPEC.md should contain **Epic Contract Reference** linking to orchestrator `CONTRACT.md` — not a duplicate flag table.
