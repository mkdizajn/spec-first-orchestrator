# Child spec contract injection block
# Copy this section into a child spec's SPEC.md or DESIGN.md under "## Epic Contract Reference"
# Replace placeholders. Do NOT duplicate contract tables — link to orchestrator CONTRACT.md.

## Epic Contract Reference

| Field | Value |
|-------|-------|
| Epic | {EPIC_ID} |
| Contract | `{orchestrator_path}/epics/{EPIC_FOLDER}/CONTRACT.md` |
| Contract Sections | {CONTRACT_SECTIONS} |
| Role in Epic | {ROLE} |

This child spec implements the **{ROLE}** portion of epic **{EPIC_ID}**. The shared interface is defined once in the orchestrator contract above. If the contract changes, update this child spec via `/contract-sync {EPIC_ID}` before implementation.

### Applicable contract sections

- `{section-id}` — [one-line summary of what this repo owns or consumes]

### Cross-repo dependencies

| Direction | Repo | Requirement |
|-----------|------|-------------|
| upstream | | |
| downstream | | |
