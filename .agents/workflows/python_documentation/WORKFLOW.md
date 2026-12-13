# Bootstrap: Python Documentation Skills

Version: 1.0 | Last Updated: 2026-04-10

## Purpose

Use this entry point when working on Python documentation tasks.

## Apply These Skill Areas

- `.agents/skills/documentation-*`

## Priority Order

1. `.agents/skills/documentation-python-inline-documentation/SKILL.md`
2. `.agents/skills/documentation-cross-layer-documentation-consistency/SKILL.md`
3. `.agents/skills/documentation-narrative-documentation/SKILL.md`
4. `.agents/skills/documentation-sphinx-documentation/SKILL.md`
5. `.agents/skills/documentation-doxygen-documentation/SKILL.md`

## Python-Specific Defaults

- Keep docstrings complete for public APIs (parameters, returns, raises, examples).
- Keep architecture and API docs consistent with current module boundaries.
- Prefer executable examples where practical.
- Prefer Graphviz-based workflow diagrams in Sphinx (`sphinx.ext.graphviz`).
- Use inheritance diagrams for meaningful class hierarchies.
- Create module landing pages for navigation and quick orientation.

## Hybrid Module Notes

- Document both Python-facing behavior and native boundary constraints.
- Call out conversion costs, ownership/lifetime assumptions, and error semantics.
