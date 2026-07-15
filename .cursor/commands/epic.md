# epic

Run the cross-repo epic orchestration workflow: plan EPIC.md → CONTRACT.md → children.yaml → optional fan-out → status rollup.

The orchestrator is the **super-admin layer above** per-repo Spec-First `/flow`. Use this for features spanning backend-api, admin-bff, admin-portal, etc.

If the user provides no message after `/epic`, ask which epic to work on or whether to start a new one.

## 1. Parse user input

Split on first colon (`:`):

- Before `:` → **epic reference** (e.g. `EPIC-001`, `EPIC-001-member-invitation-renewal`)
- After `:` → **requirement description** (for new epics)

Examples:
- `/epic EPIC-002-sso-login: Admins sign in with SSO across admin stack`
- `/epic EPIC-001` → resume existing epic
- `/epic 001-member-invitation-renewal` → normalize to EPIC-001-member-invitation-renewal

## 2. Resolve epic folder

Search `epics/` for folder starting with `{epic_id}`:

- **One match** → use `epics/EPIC-NNN-slug/`
- **No match + slug known** → create `epics/EPIC-NNN-slug/` on first save
- **No match + slug unknown** → ask for slug

Variables for all step files:
- `{epic_id}` e.g. `EPIC-001`
- `{epic_slug}` e.g. `member-invitation-renewal`
- `{epic_folder}` e.g. `epics/EPIC-001-member-invitation-renewal`

## 3. Load registry

Read `@registry/repos.yaml`. If missing, STOP.

## 4. Check epic state

Look for `{epic_folder}/epic-state.md`.

### Case A: State exists with non-empty stepsCompleted

Read and follow `@.framework/steps/epic-step-00-continue.md`.

### Case B: Fresh epic

1. Create `{epic_folder}/epic-state.md` from `@.framework/templates/epic-state.template.md`
2. Fill `epicId`, `epicSlug`, `epicFolder` in frontmatter
3. Read and follow `@.framework/steps/epic-step-01-plan.md`
4. Pass requirement description if provided

## Skill Application Protocol

When a step says "Apply {skill}":
1. Read the skill file completely
2. Follow ALL sections including halt conditions
3. Load registry before any path resolution

## Reference

- Steps: `@.framework/steps/epic-step-00-continue.md` through `epic-step-05-status.md`
- Skills: `@skills/epic-orchestration/SKILL.md`
- Templates: `@.framework/templates/EPIC.template.md`, `CONTRACT.template.md`, `children.template.yaml`
- Registry: `@registry/repos.yaml`
