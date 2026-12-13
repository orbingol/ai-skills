# Bootstrap: Cross-Cutting Project Scaffolding Skills

Version: 1.0 | Last Updated: 2026-04-14

## Purpose

Use this entry point when creating a new repository or standardizing layout, tooling, and first-pipeline defaults.

## Apply These Skill Areas

- `.agents/skills/project-scaffolding-*`

## Priority Order

1. `.agents/skills/project-scaffolding-repository-layout-blueprints/SKILL.md`
2. `.agents/skills/project-scaffolding-initial-tooling-and-configs/SKILL.md`
3. `.agents/skills/project-scaffolding-bootstrap-tasks-and-first-ci/SKILL.md`

## Execution Defaults

- Start with a minimal, explicit repository topology.
- Add tooling only when ownership and operational value are clear.
- Land a first CI pass that proves install, lint, and test loops.

## Hybrid Boundary Notes

- For Python + C++ repositories, separate native and Python surfaces early.
- Keep packaging, build, and test concerns distinct from domain logic.
