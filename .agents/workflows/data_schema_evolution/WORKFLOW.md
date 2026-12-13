# Bootstrap: Cross-Cutting Data and Schema Evolution Skills

Version: 1.0 | Last Updated: 2026-04-14

## Purpose

Use this entry point for projects with persisted structured state that requires versioning, migration, and operational safeguards.

## Apply These Skill Areas

- `.agents/skills/data-schema-evolution-*`

## Priority Order

1. `.agents/skills/data-schema-evolution-schema-versioning-and-compatibility/SKILL.md`
2. `.agents/skills/data-schema-evolution-migration-design-and-rollout/SKILL.md`
3. `.agents/skills/data-schema-evolution-backfill-validation-and-recovery/SKILL.md`

## Execution Defaults

- Define schema compatibility policy before writing migrations.
- Roll out migration paths incrementally with explicit guardrails.
- Validate post-migration correctness with measurable checks.

## Conditional Use Notes

- Apply this pack only when persistent structured data exists.
- For transient in-memory state, prefer existing development and testing packs.
