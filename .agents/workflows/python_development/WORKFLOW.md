# Bootstrap: Python Development Skills

Version: 1.0 | Last Updated: 2026-04-10

## Purpose

Use this entry point when working on Python implementation tasks.

## Apply These Skill Areas

- `.agents/skills/development-*`

## Priority Order

1. `.agents/skills/development-layered-architecture/SKILL.md`
2. `.agents/skills/development-solid-principles/SKILL.md`
3. `.agents/skills/development-hybrid-module-development/SKILL.md`
4. `.agents/skills/development-extendible-design-by-composition/SKILL.md`
5. `.agents/skills/development-validation/SKILL.md`
6. `.agents/skills/development-dependency-minimization/SKILL.md`
7. `.agents/skills/development-api-design/SKILL.md`
8. `.agents/skills/development-controlled-attribute-access/SKILL.md`
9. `.agents/skills/development-decorator-based-design/SKILL.md`
10. `.agents/skills/development-python-dunder-protocol/SKILL.md`
11. `.agents/skills/development-object-lifecycle-and-state-management/SKILL.md`
12. `.agents/skills/development-algorithm-injection-pattern/SKILL.md`
13. `.agents/skills/development-module-api-surface-management/SKILL.md`

## Python-Specific Defaults

- Use `pyproject.toml` as mandatory package/build metadata entry point.
- Keep tool configs separate by default (`pytest.ini`, `mypy.ini`, `.ruff.toml`).
- Prefer dataclasses for structured internal models before adding heavy dependencies.
- Keep public APIs explicit and stable.

## Hybrid Build Notes

- If native modules exist, prefer CMake + scikit-build-core as the canonical bridge.
- Keep build/tooling concerns outside business logic modules.

## Hybrid Binding Policy (Python Side)

- Default choice for C++-first hybrid modules: pybind11.
- Use Cython when the module is Python-first and benefits from typed Python syntax,
  or when an existing Cython codebase is already established.
- Do not enforce one binding tool universally; choose one per module and document
  the rationale.
- Avoid mixing pybind11 and Cython in the same extension module unless there is a
  clear, documented need.
