# Upgrading and converting a plan

> Reference for the `local.plan-create` skill. Names in **bold** that point to a section (for example **Asking the user**, **Open Points**) are sections of `local-plan-create/SKILL.md`.

## Upgrading a plan that has no revision table

A plan written before
revisions existed (it has a Background section, or no history at all) is
upgraded to the current structure by reconstructing its revisions from what
it records. Its text before the upgrade can't be recovered, so the history is
only as detailed as the plan's own dated entries.

1. **`v1.0.0`:** the initial version. It is the earliest date in
   Background (the first request), or the whole plan as found when Background
   has no dates or the plan has no Background or history.
2. **One patch per later date:** each further distinct date in Background
   becomes the next patch version (`v1.0.1`, `v1.0.2`, …), in date order.
   Everything dated the same day is one revision, because that is one round of
   work. An undated line folds into the revision it sits closest to, or into
   `v1.0.0`.
3. **A major bump for the upgrade itself:** `v2.0.0`, summary "Converted to
   the current plan structure" (revision table, Changelog and TODO added,
   several sections restructured), stamped with the clock's date and time of the upgrade (see **Revisions**). This is a
   major bump under the rules in **Revisions**, and it is fixed at major whatever the
   amount of restructuring, because the plan's format and history change
   shape: an upgrade is easy to spot and never hides in an ordinary bump.
4. **Then the update being made**, if there is one, is judged by the rules
   in **Revisions** as the next row (`v2.0.1`, `v2.1.0`, …). The upgrade and the update
   are always separate rows.

How the sections change:

- Background becomes the Changelog: the plan-level facts (pinned commit,
  previous work, references) go at the top, and the dated lines are
  distributed into one entry per reconstructed version, under Request and
  Decisions as they were written. Nothing is rewritten or dropped.
- Reconstructed entries say so in Changes: "Reconstructed from Background; the
  plan text at this version isn't recoverable." Nothing is claimed about what
  the document looked like then, and the table's Summary for these rows is the
  date's request or decision in a few words.
- The TODO section is generated from the steps, ticked for steps recorded as
  done (see **When work has already started**).
- The Plan Audit runs on the upgraded plan, like any update.

Example: a Background with entries dated 2026-12-03, 2026-12-05 (two of
them) and 2026-12-07, upgraded on 2026-12-09, gives `v1.0.0` (12-03), `v1.0.1`
(12-05), `v1.0.2` (12-07) and `v2.0.0` (12-09, conversion).

## Converting an older plan

Only when the user asks. An older plan has another shape (Context,
Verification, Commits, …):

- **Number everything fresh:** G, D, O, S, F from 1. The old plan had no
  stable IDs to keep.
- **Map the old sections:**
  - context and history → Changelog, versioned as in **Upgrading a plan that
    has no revision table** (`v1.0.0`, one patch per later date, then
    `v2.0.0` for the conversion);
  - goals → Goal items;
  - design and decisions → Methodology and Design, marking each decision
    (user) or (ai-agent) from the record;
  - open questions → Open Points; statements found there → Methodology and
    Design;
  - commits → steps, one per commit, each with the Gate the project's rules and
    its commit skill require;
  - the TODO section is generated from the new steps;
  - verification → one or more verification steps;
  - follow-ups → Follow up.
- **Lose nothing:** every fact and decision in the old plan lands
  somewhere. Note in the chat anything dropped as obsolete, and why.
- **Write it in place** of the old file only when the user says so;
  otherwise write it next to it and let the user replace it.
