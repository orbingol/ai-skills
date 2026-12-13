# Bootstrap: Cross-Cutting Debugging Skills

Version: 1.0 | Last Updated: 2026-04-11

## Purpose

Use this entry point for defect investigation, triage, and regression-proof fixes across Python, C++, and hybrid modules.

## Apply These Skill Areas

- `.agents/skills/debugging-*`

## Priority Order

1. `.agents/skills/debugging-hybrid-debugging-workflow/SKILL.md`
2. `.agents/skills/debugging-python-debugging-workflow/SKILL.md`
3. `.agents/skills/debugging-cpp-debugging-workflow/SKILL.md`

## Execution Defaults

- Start from reproducible failing scenario before code edits.
- Use evidence-first triage (stack traces, logs, sanitizer output).
- Add regression tests as part of the fix.

## Hybrid Boundary Notes

- Attribute failures by layer first (Python, binding, native).
- Validate from both sides of the boundary before closing.
