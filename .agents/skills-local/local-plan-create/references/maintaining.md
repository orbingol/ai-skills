# Maintaining the two plan skills

> Reference for the `local.plan-create` skill. Not for writing or running a plan.

- **Who owns what.** This skill owns the plan format and every shared rule;
  shared references live in this folder. `local.plan-execute` owns how a plan
  is run (running steps, split plans, progress, recording) and points here;
  it never copies from here, and this skill never depends on it. When a rule
  that the standard How to work block restates changes, change the block in
  the same edit.
- **Propose before restructuring.** For an audit, an optimization, a shrink,
  moving content between files or splitting a skill: measure first (lines per
  section and file), propose numbered options with the effect of each and one
  recommendation, and change nothing until the user answers by number. For a
  described feature: implement it, then list "choices you didn't specify,
  which you can overturn", and flag anything that bends the user's own rules.
  Keep reports short; "be brief" means a few lines.
- **Lose nothing.** The user wants every detail kept. Snapshot the skill
  folders first. A temporary working copy is only for this session's
  comparison: it can be cleared at any time, and personal installs in the
  harness's user-level skill directory are not under this repo's version
  control, so tell the user that isn't a backup they can rely on and ask
  where they want one. Move text word for word, with one script that checks every
  anchor occurs once (`assert text.count(anchor) == 1`) before it writes
  anything. Afterwards compare old and new line by line across all files,
  say that the comparison was run, and account for every difference. Then
  check that moved text still points somewhere: resolve each bold section
  name and each "above/below/this section" against the headings of the file
  it now sits in. A name wrapped over two lines still counts, so join lines
  before matching.
- **Keep `SKILL.md` lean.** Judge an optimization by the length of
  `SKILL.md`, not by the number of files. Add only the main point to
  `SKILL.md` and put detail in the matching `references/` file with a pointer.
  The Plan Audit stays in `SKILL.md` (user decision).
- **Settings.** The values the skill uses (plans folder, subagent limit) live
  in `SKILL.md`'s Settings table and are written into every plan's How to
  work block. When one changes, change the table, the block and
  `local.plan-execute`'s own Settings in the same round. Format features
  reach the executor only through a matching edit there: the executor never
  reads this skill's edits by itself.
- **Existing plans.** When the plan format changes, don't edit the plans in
  `<plans-dir>` unless the user asks. They get the new format the next time
  `/local.plan-create` updates them.
- **Untested.** Whether the numbered command blocks that `references/asking.md`
  prints before a question stay visible in the client's UI has not been
  tested; check it when you next run the skill there.
- **Test on a plan.** After a round of skill edits, dry-run a three-step toy
  plan with one parallel group and one `Ask at: Sn` point through both skills,
  or read the newest plan written with the skill. A rule that plan had to
  write for itself belongs in the skill.
