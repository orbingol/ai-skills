# Developer Guide

How to create and maintain skills and workflows in this repository.

## Quickstart

1. Choose a domain prefix (for example `testing`, `development`).
2. Create `.agents/skills/<domain>-<skill>/SKILL.md` with the required template.
3. Add the skill to the relevant `.agents/workflows/<key>/WORKFLOW.md` priority list.
4. If you introduced a new category, add routing in `AGENTS.md`.
5. Check for stale paths and inspect inventory:

```bash
rg "old_name|deprecated_path" .
find .agents/workflows -name WORKFLOW.md | sort
find .agents/skills -name SKILL.md | sort
```

## Skill Template

Every `SKILL.md` needs YAML frontmatter (`name`, `description`) plus these sections in order:

- Goal
- Techniques
- Rules
- Patterns
- Anti-patterns

Also include language-specific defaults, hybrid-boundary notes, and CI/validation guidance when they matter.

## Naming

- Skill directories: flat kebab-case `<domain>-<skill>` matching frontmatter `name` (max 64 chars).
- Logical IDs (optional): dotted `<domain>.<skill>` (for example `testing.unit` → `testing-unit`).
- Workflow directories: snake_case keys under `.agents/workflows/<key>/WORKFLOW.md`.

## Workflows

- Purpose should define when to use the pack.
- Priority order goes from strategic to tactical.
- Keep the list focused; refresh Last Updated when routing changes.

## Definition of Done

- Template complete and scoped to one clear concern
- Wired into the correct workflow priority list
- `AGENTS.md` updated when a new category needs discovery
- No stale path references after renames

## Common Mistakes

- Adding a skill without workflow integration
- Broad catch-all skills with unclear ownership
- Renaming without updating `AGENTS.md` and workflow paths
