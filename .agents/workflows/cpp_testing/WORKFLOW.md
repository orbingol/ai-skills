# Bootstrap: C++ Testing Skills

Version: 1.0 | Last Updated: 2026-04-10

## Purpose

Use this entry point when working on C++ or hybrid native testing tasks.

## Apply These Skill Areas

- `.agents/skills/testing-*`

## Priority Order

1. `.agents/skills/testing-test-architecture/SKILL.md`
2. `.agents/skills/testing-unit/SKILL.md`
3. `.agents/skills/testing-integration/SKILL.md`
4. `.agents/skills/testing-system-end-to-end/SKILL.md`
5. `.agents/skills/testing-tdd/SKILL.md`

## C++-Specific Defaults

- Framework: GoogleTest; use GoogleMock where useful.
- Execution: CMake + CTest as canonical test runner path.
- Label suites by level and execution traits (`unit`, `integration`, `slow`, `hybrid`, `native`).
- Keep unit tests fast and deterministic.

## Hybrid Module Policy

- Python-side tests cover user-facing behavior and workflows.
- Native-side tests cover boundary, ABI-sensitive logic, and low-level failure modes.
- Avoid duplicate assertions across layers; split ownership explicitly.
