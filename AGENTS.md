# AGENTS

Use these workflow entry points under `.agents/workflows/`.

---

## Configuration Resolution

This project supports local overrides via `AGENTS.local.md`.

Resolution order (later overrides earlier):

1. This file (`AGENTS.md`) — base configuration
2. `AGENTS.local.md` — optional local overrides (gitignored)

Rules:

- If `AGENTS.local.md` exists, it is applied on top of this file
- Local definitions override base definitions when conflicts occur
- Local overrides must not remove core architectural constraints unless explicitly intended

---

## Workflow Routing

See `.agents/workflows/README.md` for canonical workflow entry mappings.

### Stable Cross-Cutting Categories

- Contributor Workflow -> `.agents/workflows/contributor_workflow/WORKFLOW.md`
- Project Scaffolding -> `.agents/workflows/project_scaffolding/WORKFLOW.md`
- Data and Schema Evolution -> `.agents/workflows/data_schema_evolution/WORKFLOW.md`

---

## Extension Mechanism

`AGENTS.local.md` may:

- Override existing skill mappings
- Add new languages or categories
- Adjust priorities or workflows

Example overrides:

- Replace Python documentation style
- Add experimental testing strategies
- Introduce project-specific skills

---

## Notes

- Keep this file stable and shared across the repository
- Use `AGENTS.local.md` for personal or environment-specific customization
- See `README.dev.md` for skill authoring and validation workflow
