# Plan skeleton

> Reference for the `local.plan-create` skill. Names in **bold** that point to a section (for example **Open Points**, **Revisions**) are sections of `local-plan-create/SKILL.md`.

````markdown
# <Title: what the plan delivers>

| Version | Date and time | Summary |
| --- | --- | --- |
| v1.0.0 | YYYY-MM-DD HH:MM TZ | Initial plan |

## Summary

<What this plan is about, in up to five lines.>

## Goal

- **G1. <Output>:** <what it looks like; when it's done>
- **G2. <Output>:** <…>

## Methodology and Design

### D0. Concepts

- **<Term>:** <one or two lines>

### Approach

<How the problem is solved, and why that way.>

### D1. <Decision title>

- **Decision (user | ai-agent):** <the choice>
- **Why:** <the reason>
- **Consequence:** <if it matters>
- **Not chosen:** <option>, because <reason>

### Dn. Repository conventions

- **<Area>:** <the convention>, for example `path/file:line`

### Dn. Related plans

- `<path>`: <what it delivers; order; what this plan takes from it>

## Open Points

- **O1. <Question>** Options: <a>, <b>. Recommended: <a>, because <reason>.
  Affects: D1, S3. Ask at: start. Status: open.

When there are none, write `No open points.` in their place.

## Execution Steps

**How to work:**

<the standard block from Execution Steps, with the values from Settings written in and the plan's own rules filled in>

**Permissions** (pre-approve in the client's personal settings using that
client's rule syntax, or "None needed."):

| Capability | Used by | Why |
| --- | --- | --- |
| edit the plans directory | orchestrator | tick the TODO, record deviations |
| run the project's linters | S2, S4 | Done when checks |
| read-only git inspect (diff, status) | S5 | inspect changes |

Not pre-approved, they keep their prompt: commit (S6), push (S7).

| Step | Title | Serves | Depends on | Group | Model | Skill | Uses |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | <title> | G1 | — | A | Auto | — | D1 |

**S1. <Imperative title>.** Group A, no dependencies.
- **Serves:** G1. **Uses:** D1.
- **Files:** <new `path` — purpose; edit `path` — what changes; delete `path`; or none (read-only)>
- **Action by:** agent
- **Model:** Auto
- **Skill:** <optional: `/name` of an existing skill this step runs, and what for>
- **Do:** <exact actions>
- **Milestones:** <optional: 2 to 5 checkpoints, in order>
- **Done when:** <check>
- **Gate:** <approval, or none>

```
flowchart LR
    S1 --> S2
```text
(The graph goes under the overview table, and only when the plan has more
than about five steps.)

## Audit

### Plan Audit

- <each check, with its result>

### Code Audit

<What will be checked after execution.>

### Recorded Deviations

None yet.

## Follow up

- **User requested:**
  - **F1. <Title>:** <what would change and why, or "none">
- **AI suggested:**
  - **F2. <Title>:** <what would change and why, or "none">

## Changelog

References are at `<short sha>` on `<branch>`.

- **Previous work:** <earlier plans, commits, files, with paths>
- **References:** <links and documents the user gave>

### v1.0.0 (YYYY-MM-DD HH:MM TZ)

- **Request:** <the request>
- **Decisions:** YYYY-MM-DD: <one line> → D1, O1
- **Questions:** YYYY-MM-DD: <question> Options: <a>, <b>, Other. Chosen: <b> → D2
- **Changes:** Initial plan.

## TODO

- [ ] **S1. <Short imperative title>:** <what exists when it's done> (G1)
- [ ] **S2. <Short imperative title>:** <what exists when it's done> (G1, user)
```

Follow up is the one optional section: leave it out when it has nothing to
hold. The revision table, Audit (its Plan Audit result), Changelog and TODO
are always there.
