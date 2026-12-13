# Splitting a plan

> Reference for the `local.plan-create` skill. Names in **bold** that point to a section (for example **Asking the user**, **Open Points**) are sections of
`local-plan-create/SKILL.md`.

Sometimes a plan is better as several. The **main plan** then orchestrates
**part plans**, each a complete plan in the structure of `SKILL.md` (**The sections**), and the work is
run part by part. A split is the exception, not the default. A single plan
stays the norm, and **the user decides on every split**.

**When to consider it,** while writing or updating:

- **The plan is long** (a guideline, not a rule: more than about 12 steps, or
  more than a few hundred lines), so that one agent can't comfortably hold it
  or the user can't comfortably review it;
- **It splits along a logical seam:** goal items that can be delivered and
  checked on their own; separate areas, tools or environments; sequential
  phases that each end in a stable state; independent workstreams that could
  run in parallel;
- **If the plan is logically one piece, split only for ease of execution:**
  a part that a subagent can run alone; the user's gates falling between
  parts instead of inside them; a place to review or stop between phases.

**When not to:** the pieces share many decisions, files or steps, or steps
depend on each other across the seam, so splitting only adds coordination.
Prefer a single plan with parallel groups.

**Ask first.** When it looks worthwhile, ask the user in the form of
**Asking the user**: the proposed parts (name and one line each), the reason
in a sentence or two (for example "14 steps; the docs and the code changes
share nothing, so they can run in parallel"), and the options: **Split into
N parts (Recommended)**, **Keep one plan**, **Other** (a different split).
Record the question and the answer under Questions in the Changelog, and the
choice as a (user) decision in the main plan. If the user keeps one plan,
record that too, and don't ask again unless the plan has changed enough to
raise the question anew. A user who asks for a split outright is not asked
again whether to split, only to confirm the parts if they are unclear.

**Files.** The main plan is `<slug>.md`. Each part is `<slug>-part<N>-<name>.md`
in the same folder (flat, like the plans already there), and every file is
checked for being ignored as in `SKILL.md` (**Writing a plan**, step 5).

**Main plan.** A full plan in the same structure, with these differences:

- Goal, Methodology and Design (including the decisions and repository
  conventions **shared by the parts**, which have one home here), Open Points
  that span parts, and Audit are the main plan's own.
- Execution Steps has **one step per part**, with a `Runs:` field holding
  the part's path in place of Do, and the usual dependencies, groups, model
  (`Auto`) and gate. Independent parts form a parallel group, and parts in
  one group must not share files (compare the Files of their steps). The
  orchestrator may run a part itself when it is tiny or needs the
  conversation's context.
- Its TODO has one item per part, with the part's path.
- Its Changelog lists the parts, and records the split (see below).

**Part plan.** A full plan in the same structure (its own revision table,
Goal, steps, Audit, Changelog and TODO), with these differences:

- Right under the revision table: `Part N of <main plan path>. Read the main
  plan first.` The part cites shared decisions as `main:D3`, and never
  repeats them. Its own IDs (G, D, S, O) start at 1; a reference from
  outside the part is qualified (`part2:S3`).
- Its Goal says what the part delivers toward the main goal items.
- It has no group on the main plan's behalf. Its steps carry their own
  `Model: Auto` and group for when the part is run on its own.

**Running a split plan** (the main plan, nested subagents, a single part) is
the executing agent's job and isn't described here.

**Versions.** Each file has its own revision table, and bumps by the rules
of **Revisions** for its own text. Splitting an existing plan is a **major**
bump of the main plan (most of it changes); each new part starts at `v1.0.0`
with a first Changelog entry "Split from `<main plan path>` at `<version>`"
(the main plan's version at the split) and the relevant dated lines of the
main plan's Changelog. A change inside one part
doesn't bump the main plan, unless the main plan's text changes.

**Audit.** The Plan Audit runs on every file and also checks that: every part
file exists and is listed once in the main plan, each with a step; every main
goal item is served by a part; parts cite shared decisions by `main:Dn`
and repeat none; cross-part references are qualified; every part says which
plan it belongs to; the main TODO matches the parts.

**Skeletons for a split plan.**

A step of the main plan (write `<plans-dir>` out as the folder from the
**Settings** table of `SKILL.md`):

```markdown
**S2. <Imperative title>.** Group A, no dependencies.
- **Serves:** G1. **Uses:** D1.
- **Action by:** agent
- **Model:** Auto
- **Runs:** `<plans-dir>/<slug>-part1-<name>.md`
- **Done when:** <the part's TODO is fully ticked and its Done when checks pass>
- **Gate:** <approval, or none>
```

An item of the main plan's TODO, which ends with the part's path:

```markdown
- [ ] **S2. <Short imperative title>:** <what exists when the part is done> (G1) `<plans-dir>/<slug>-part1-<name>.md`
```

The line under the revision table of a part:

```markdown
Part 1 of `<plans-dir>/<slug>.md`. Read the main plan first.
```
