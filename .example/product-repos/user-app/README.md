# user-app (optional consumer / observer)

End-user React frontend for Nexus Platform. Often **off the critical path** for admin-only epics.

After clone:

```bash
spec-first init
/constitute React 19, TypeScript, Vitest, Tailwind CSS v4
```

## Expected spec layout

```
user-app/
├── CONSTITUTION.md
├── specs/
│   └── (feature specs unrelated to admin epics)
└── src/
```

Not included in `EPIC-001` rollout by default. Add to `children.yaml` only when an epic spans the user-facing app.
