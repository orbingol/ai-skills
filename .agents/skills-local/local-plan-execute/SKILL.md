---
name: local.plan-execute
description: Execute or resume a plan under the harness's plans directory with gated steps and subagents. Use when the user asks to implement, run, or continue a plan.
---

# Execute a plan

A plan written with `/local.plan-create` (a Markdown file in
`<plans-dir>`) says what to do. This skill **carries it out**, step by
step, as the plan's **orchestrator**, and records the progress in the
plan. It never changes the plan's steps, decisions or goals:
if something needs more than recording, it stops and asks the user, and the
change is made with `/local.plan-create`.

## Project rules come first

Read the project's instructions (`AGENTS.md` and anything they
import) before starting. They override this skill where they're stricter:
approvals, forbidden actions, where things may run, and skills to use for
particular stages (for example the project's commit and PR skills for a
step that commits or opens a PR). The plan's repository conventions record
the rules that bind the work; follow them.

## Concepts

- **Orchestrator:** you, the main executing agent. You run the groups, hand
  steps to subagents, verify their reports, tick the TODO and handle every
  gate and user step.
- **Subagent:** an agent you start for one step. It has its own history,
  reads only its prompt and the plan, and reports back. Use the harness
  default model (typically Auto); do not select a model or effort per step.
- **Parallel group:** steps with no dependencies between them and disjoint
  files; they run at the same time, each in its own subagent.
- **Gate:** the approval a step needs from the user before it acts.
- **Open point (O*n*):** a question about carrying out the plan that the user
  hasn't answered; its `Ask at` says when to ask.
- **Deviation:** anything done differently from the plan. Fine with a reason
  and a reference; an audit failure without one.
- **TODO item:** one checkbox per step at the end of the plan. It is the
  plan's progress record: **resuming** a run, or answering "what's done?",
  starts from it.

## The plan you are given

The plan's format is defined by `/local.plan-create`
(`<planner-dir>/SKILL.md` and its `references/`; see **Settings**); look
there when a field or section is unclear. Read the plan fully first. The
parts you rely on:

- **Steps** (S*n*): `Serves`, `Uses`, `Files` (entries marked `new`, `edit`
  or `delete`, each with a few words on the change; where a command needs
  paths, use the paths only), `Action by` (`agent` or
  `user`), `Model` (`Auto`), `Do`, `Done when`, `Gate`, and a group and
  dependencies. A main plan's step has `Runs:` (a part's path) instead of
  `Do`.
- **Open Points** with their `Ask at` (`start` or a step) and status.
- **Permissions**: the rules the steps need pre-approved, if listed.
- **How to work**: the plan's own rules, which add to this skill.
- **Recorded Deviations**, **Audit**, the **Changelog**, the **revision
  table**, and the **TODO**.

## Starting

1. **Find the plan.** The user gives a path, a slug or a part ("do part 1").
   For a split plan, read the main plan and the part asked for (not the other
   parts), and follow `references/split-plans.md`.
2. **Read the state.** The TODO shows what is done: start at the first
   unticked step whose dependencies are ticked. A step done but unticked is
   checked against its Done when, then ticked. When resuming, look at each
   such step's Files first (`git status --porcelain -- <Files>` where they
   are in a git repository): no changes, run the step; changes, run its Done
   when. If it passes, tick it and note "found done on resume"; if it fails,
   show the diff and ask (keep and continue, revert, Other). An earlier
   session's progress files are gone (session temp areas belong to one
   session), so don't look for them. If the user only asked what's done, answer from the TODO (and, while subagents run, the progress files:
   see **Progress reports**) and stop.
3. **Check the plan is ready to run:** every open or postponed point has an
   Ask at (it is asked as described below); every step has a Done when and a
   Gate; when the plan has an Audit section, it holds a Plan Audit result. If
   the plan looks unfinished or contradictory, stop and ask.

### Before the first step

- **Open points.** Before the first step, ask every open or postponed point
  whose Ask at is `start`, together, in the form of **Asking the user**. A
  point with `Ask at: Sn` is asked just before that step. No step that an
  unanswered point affects starts. Record each answer as described in
  **Recording progress**: the point is resolved, the affected decisions are
  updated, and the Changelog entry gets a Questions line. That's one patch
  revision for the round (judged like any update if the answer changes more).
  The question tool takes at most four questions per call: with more points
  due, ask them in several calls, in plan order.
- **Permissions.** Compare the plan's Permissions list with the user's
  settings (the client's personal and shared permission files). Tell the user
  which listed rules are missing, as a ready-to-paste snippet for their
  personal settings (git-ignored when the client supports that). Never
  suggest editing shared team settings: that is a team decision. You never
  edit a settings file yourself. A step with a rule missing still runs,
  but its prompts come to the user.
- **Split plans:** the nesting question, and every part's open points (see
  `references/split-plans.md`).

## Running the steps

The executing agent acts as an **orchestrator**: it stays in charge of the
plan and runs the work of each parallel group in subagents, so the user can
see what each one is doing without the orchestrator losing its place.

1. **Start a group** when every step it depends on is done and ticked. Launch
   all its agent steps in **one message**, one subagent per step, so they run
   concurrently. A one-step group is run by one subagent too, unless the
   step is tiny (a single command or edit); then the orchestrator does it
   itself.
   **At most 10 subagents run at the same time**, counted across the whole
   run, nested subagents included, or the client's own limit when that is
   lower. A group with more steps runs in waves: start as many as allowed,
   and start the next step as soon as one finishes. Plan groups by what's
   independent, not by this limit; the orchestrator does the scheduling.
   Subagents run in the background and the orchestrator is notified when each
   one finishes: wait for the notifications, don't poll or `sleep`, start the
   next queued step when one arrives, and never predict a pending subagent's
   result. If the user asks for status first, answer from the TODO and the
   progress files and say which steps are still running.
2. **Start each step's subagent** with the plan's `Model` field, which is
   `Auto` (harness default). Do not override it with another model or
   effort. Start it as a fresh full agent that can edit files (use the
   harness default agent type when one must be named). Never use a
   restricted agent that inherits the whole conversation: that defeats a
   stand-alone prompt. Read-only agent types can't edit, so use them only
   for steps that edit nothing.
3. **Write each prompt so it stands alone.** A fresh subagent knows nothing
   but its prompt. Give it: the plan's path and the step ID to read, the
   project's rule files, the Uses decisions and the repository conventions
   that apply, the Files it may touch (and nothing else; a `new` file it must
   create counts), with their notes, the Do, Milestones
   and Done when text, the path of its progress file and the line format (see
   **Progress reports**), and what to report. Don't paste the conversation or
   rely on "as discussed".
   - **Absolute paths** for the plan, the Files, the progress file and the
     repository root: a subagent's shell starts in the same directory on every
     call, and a `cd` in a compound command can cause a permission prompt.
     When the harness provides a session temp area, you and your subagents
     share it.
   - **What to read:** the step, its Uses decisions and the repository
     conventions (for a part, the main plan's cited decisions), not the whole
     plan. Say plainly that How to work, Open Points, the TODO, the Audit and
     the Changelog belong to the orchestrator: the subagent doesn't tick,
     ask, record or run `/local.plan-execute`.
   - **Shared state, not only files:** the subagent runs no tool over paths
     outside its Files (formatters, `--fix` linters) and no git command that
     changes the index or working tree (`stash`, `checkout`, `reset`).
4. **Report back, don't decide.** Each subagent returns: what it did, the
   output of its Done when check, and anything that differed from the step.
   While it runs it appends to its own progress file (see **Progress
   reports**), the only file besides the step's Files it writes. It never
   commits, pushes, transfers data, launches anything or starts another step,
   except the one action a step's approved Gate names when its prompt says so;
   it stops and reports if the step needs an approval or is unclear. After
   the user answers, continue the same subagent with the answer when the
   harness can resume it. If that isn't possible, start a new one with the
   answer, the earlier report and `git diff -- <Files>`, and tell it to
   continue from the current state, not redo the step.
   It **doesn't edit the plan file** (no ticking, no deviations): several
   agents editing one file at once would overwrite each other, so
   only the orchestrator does. The one exception is a part subagent of a
   split plan, which edits its own part file only (see
   `references/split-plans.md`).
5. **Verify, then tick.** The orchestrator checks each report against the
   step's Done when (rerunning the check where it's cheap), ticks the TODO
   item (see **Recording progress**), and records deviations. A subagent's
   claim of success is not evidence by itself.
   **Verifying is not asking.** The orchestrator never asks the user to
   approve a subagent's result, or whether to continue, for a step without a
   Gate. It checks, ticks and moves on. It asks the user only for a step's
   Gate, an open point, an unclear or conflicting step (see **Asking the
   user**), or when a check fails and the plan gives no way forward; a
   failed check is reported with the evidence, not put as an approval. Who
   runs a step changes nothing here: a step is gated, or not, the same way
   whether the orchestrator or a subagent does it.
   The user can't see a subagent's report, so after verifying a step tell
   them in one or two lines what it did and the Done when result. That is
   information, not a question.
6. **Keep for the orchestrator:** steps with `Action by: user`, steps with a
   Gate (the orchestrator asks for the approval, then either does the work or
   delegates it with the approval named in the prompt), and the final audit.
7. **Respect the project's rules first.** If the project's instructions
   restrict where something runs or forbid subagents or parallel work, run
   those steps one after another in group order. Parallelism never
   overrides a gate or a rule.

If the client has no subagents at all, run the steps one after another in
group order; the plan stays valid.

## Progress reports

A subagent can't message the orchestrator while it runs; only its final
report arrives. So each running subagent also keeps a small **progress
file**, which the user can follow and the orchestrator can read.

- **Where.** One file per running step, named `<Sn>.md`, in a folder outside
  the repository, never inside it, so it can't be committed: under the
  harness's session temp area when it has one (`<session-temp>/progress/<plan
  slug>/`), otherwise a new folder under the system's temp directory. The
  orchestrator creates the folder and an empty file per step (so `tail -f`
  works at once), puts the path in the subagent's prompt, and prints the path
  and a `tail -f` command (in a code block) when it starts a group. In a
  split plan each part subagent gets its own folder, `<progress root>/<part
  slug>/`, so step IDs of different parts don't collide.
- **What the subagent writes.** It appends one line at its start, at each
  milestone, when it is blocked, and when it finishes; never every action:

  ```text
  HH:MM | 2/4 | wrote the parser; now the tests | next: run the Done when check
  HH:MM | BLOCKED | needs an approval for X
  HH:MM | done | Done when check passed
  ```

  The subagent appends with one shell call that also takes the time:

  ```bash
  printf '%s | 2/4 | parsed; next: tests\n' "$(date +%H:%M)" >> /abs/S3.md
  ```

  It never edits a progress file with the Edit tool. `k/n` counts the step's
  Milestones; a step without Milestones writes `start`, `working: <what>`, `done` or
  `BLOCKED` and no count. No percentages and no time estimates: a subagent
  has no way to know either, and a guess looks like a fact.
- **What the orchestrator does.** On a status request it reads the TODO and
  the progress files (list the folder; don't glob an empty one, which fails
  in zsh) and gives a short table: each step, its state (done,
  running `k/n`, blocked, waiting), the last line. It may stream the lines
  with the `Monitor` tool when the client has it. A progress line is
  information, not a request: it never makes the orchestrator stop and ask
  (see **Verifying is not asking**).
- **Never evidence.** A progress file, even `done`, proves nothing. A tick
  comes from the step's Done when check, run or verified by the orchestrator.
  The files aren't part of the plan and are never committed or quoted as
  results.

## Recording progress

Only you (the orchestrator) edit the plan file; see **Running the steps**,
item 4, for the one exception.

- **Editing mechanics.** Read the plan with the Read tool before the first
  edit (viewing it through a shell does not count; a partial Read unlocks
  edits anywhere in the file). After any write you didn't make with the Edit
  tool (a script, a subagent, the user) read the file again: a "modified
  since read" error usually means your own script or a subagent wrote it.
  Anchor an edit on one short, unique line taken from the file as it is now
  (`- [ ] **S3.` for a tick, the table's last row for a revision), not on
  multi-line prose from memory.
- **Recording versus re-planning.** Recording means only: an open point's
  status and answer; replacing "(open point On)" in the decisions it affects
  with the chosen option; ticks; Recorded Deviations rows; the Code Audit
  result; Questions lines. A difference is a deviation when the step's Done
  when and Serves still hold. Anything else (a step's Do, Files or Done when,
  a goal, a later step) is a re-plan: wait until no subagent runs, tell the
  user, and have the change made with `/local.plan-create`; then resume from
  the TODO.

- **Ticking.** When a step's Done when check passes, tick its TODO item
  (`[x]`), as soon as it passes, not later in a batch. The user may tick
  items too. Ticking and unticking are never a revision. A step whose Done
  when fails stays unticked and is reported with the evidence.
- **Deviations.** Whatever differs from the plan goes in the Recorded
  Deviations table:

  | Step | Planned | Done instead | Why | Reference |
  | --- | --- | --- | --- | --- |
  | S3 | … | … | the user asked separately | user message, YYYY-MM-DD; commit `abc1234` |

  A deviation is fine when it has a reason and a reference: a user request, a
  separate commit, a tool limit. An unexplained difference fails the Code
  Audit.

  Filling in this table, or recording a Code Audit result, is an audit update:
  a patch revision (see the **Revisions** item below).
- **Answers to open points.** Record each in the plan: the point is resolved
  (answer, date, where it was given), the affected decisions are updated, and
  the Changelog entry gets a Questions line.
- **Revisions.** Recording deviations, open-point answers or a Code Audit
  result is an edit inside existing sections: one **patch** revision for the
  round, that is, a new row in the revision table (next patch version, the clock's
  date and time as in the planner's **Revisions**, one short line) and a Changelog entry. If something needs more than
  recording (a step, decision or goal must change), stop and ask the user;
  the change is made with `/local.plan-create`.
- **Re-checking.** During execution, the executing agent's own recordings
  (ticks, answers to open points, Recorded Deviations) don't call for a full
  audit. Re-check only what they touch: the revision row and Changelog entry,
  the Open Points status, the TODO.

## Finishing

When every step is ticked:

1. **Code Audit.** Run it once: as the plan's last step when it has one,
   otherwise here, or on request. Run the plan's own Code Audit section plus
   these generic checks:

   - the change does what the steps say, and nothing outside their files;
   - no duplicated code: existing helpers are reused;
   - the repository conventions are followed: paradigm, naming, error
     handling, docs;
   - no discrepancies between the code, the docs and the plan.

2. Tell the user the result: what's done, any deviations, the Code Audit
   result, and anything left. The next steps after that (commits, PRs) follow
   the project's rules and their gates. Leave the plan file where it is: don't
   move, rename or archive it (for example into `completed/`); the user does
   that.

## Asking the user

When something is unclear or conflicts with something, you ask the user and
don't guess. Follow `<planner-dir>/references/asking.md`:
when to ask, the form of the question (two to four options, the recommended
one first, Other, commands printed before the question), and how the answer
is recorded.

- Record an open point's answer as in **Recording progress**; any other
  question and answer goes in the Changelog Questions line of the round's
  revision.
- Commands go before the question here too: when asking for a Gate's
  approval, handing an `Action by: user` step to the user, or listing missing
  Permissions rules, print each exact command or rule first as its own
  numbered code block, then ask and refer to it by number. The question
  dialog may hide earlier text, so the question also names each command in a
  few words ("Command 1: the status check").
- Subagents don't ask: they stop and report, and you ask.
- If there is no one to answer, stop and say so.

## Never

- Change the plan's steps, decisions or goals (use `/local.plan-create`).
- Commit, push, transfer data or launch anything without the approval the
  step's Gate names, or break a rule of the project.
- Edit a settings file, or loosen a permission, to get past a prompt.
- Move, rename or archive a finished plan.
- Put secrets, credentials, or terms the project forbids in the plan or in
  a report.

## Settings

| Name | Value |
| --- | --- |
| `<planner-dir>` | `../local-plan-create` (sibling of this skill; the folder that defines the plan format) |
| `<plans-dir>` | the harness's project plans directory under `<main-root>` (same as `/local.plan-create`) |
