# Bootstrap: C++ Development Skills

Version: 1.0 | Last Updated: 2026-04-10

## Purpose

Use this entry point when working on C++ implementation tasks.

## Apply These Skill Areas

- `.agents/skills/development-*`

## Priority Order

1. `.agents/skills/development-layered-architecture/SKILL.md`
2. `.agents/skills/development-solid-principles/SKILL.md`
3. `.agents/skills/development-hybrid-module-development/SKILL.md`
4. `.agents/skills/development-interface-contact-enforcement/SKILL.md`
5. `.agents/skills/development-extendible-design-by-composition/SKILL.md`
6. `.agents/skills/development-validation/SKILL.md`
7. `.agents/skills/development-dependency-minimization/SKILL.md`
8. `.agents/skills/development-api-design/SKILL.md`
9. `.agents/skills/development-controlled-attribute-access/SKILL.md`
10. `.agents/skills/development-algorithm-injection-pattern/SKILL.md`
11. `.agents/skills/development-module-api-surface-management/SKILL.md`

## C++-Specific Defaults

- Prefer modern C++ style and explicit interfaces.
- Keep public headers minimal and stable; hide implementation details.
- Prefer composition over deep inheritance.
- Keep build-system concerns outside core logic.
- For Python bindings or hybrid modules, keep native boundaries explicit.

## Build and Tooling Guidance

- Prefer CMake as canonical build system.
- Keep one native build path only.
- Use clear module boundaries and avoid leaking compiler/build assumptions into core code.

## Python Binding Policy (C++ Side)

- Prefer pybind11 as the default binding layer for C++ hybrid modules.
- Pair pybind11 with CMake + scikit-build-core for build consistency.
- Allow Cython when integration constraints justify it (existing Cython surface,
  Python-first typed wrappers, or migration phases).
- Enforce consistency per module: one primary binding approach per extension.
