# AI Agent Skills

## Introduction

This repository contains curated skill definitions, workflows, and routing guidance
for AI-assisted software engineering across development, testing, documentation,
debugging, engineering review, and delivery engineering.

## How to Use

- Start from [AGENTS.md](AGENTS.md) to understand routing and configuration.
- Use [.agents/workflows/README.md](.agents/workflows/README.md) to find the canonical workflow entry points.
- Use [README.dev.md](README.dev.md) to create or maintain skills and workflows.

## Layout

- Skills live flat under `.agents/skills/<domain>-<skill>/SKILL.md` (Agent Skills / `SKILL.md` notation).
  Logical IDs use dots (`testing.unit`); on disk they are hyphenated (`testing-unit`), like GitHub spec-kit.
- Optional / excluded harness skills may live under `.agents/skills-local/` (not discovered with domain skills).
- Workflows live under `.agents/workflows/<workflow-key>/WORKFLOW.md` (repo convention for routed entry packs).

## Scripts

- See [scripts/README.md](scripts/README.md) for brief usage of repository scripts.

## License

- All code in this repository is licensed under the __Apache License 2.0__ unless otherwise specified.
- [AGENTS.behavioral.md](AGENTS.behavioral.md) is sourced from
 [andrej-karpathy-skills repository](https://github.com/forrestchang/andrej-karpathy-skills)
 and licensed under the MIT License.
