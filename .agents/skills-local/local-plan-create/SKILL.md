---
name: local.plan-create
description: Create, revise, split, or upgrade a stand-alone plan under the harness's plans directory. Use when the user asks to draft or update a plan before implementation.
---

# Create a plan

A **plan** is a Markdown file in `<plans-dir>` (see **Settings**), git-ignored,
written before the work it plans starts and revised until the user approves it.
Someone else may execute it later: a fresh agent with no memory of the
conversation, a teammate, or the user. So a plan must **stand alone**, say
**why** as well as what, and leave nothing to guess.

Every plan starts with its title and a **revision table** (see
**Revisions**), then has the sections of the table in **The sections**, in
that order: Summary, Goal, Methodology and Design, Open Points, Execution
Steps, Audit, Follow up (optional), Changelog, TODO (always last).

This skill only plans. It never implements, commits, pushes or changes any
file other than the plan.

## Project rules come first

Read the project's instructions (`AGENTS.md` and anything they
import) before planning. They override this skill where they're stricter,
and they shape the plan itself. For example, they may:

- require approval for commits, pushes or other steps;
- forbid certain terms, tools or places to run things;
- name skills to use for particular stages.

Put the rules that bind the work into the plan's repository conventions
(see **Methodology and Design**), so the executing agent sees them.

A plan for someone else (a teammate, or a plan the user hands off) takes its
gates only from the project's rules, cites only skills the repository itself
provides (never the user's own, such as `/local.plan-execute`), and drops the
first sentence of How to work. When it is unclear whether a plan is the
user's own or handed off, ask.

## Reference files

Read the file when the situation applies. Nothing in them is optional once
it applies. The companion skill `/local.plan-execute` carries a plan out and
reads this skill's files; this skill never depends on its content.

| File | Read when |
| --- | --- |
| `references/skeleton.md` | writing a plan: before writing the first section |
| `references/steps.md` | writing the Execution Steps: before the first step |
| `references/asking.md` | before the first question to the user, while writing or executing |
| `references/splitting.md` | the plan is long or splits along a logical seam, the user asks for a split, or a split plan is being written, updated or run |
| `references/upgrading.md` | updating a plan that has no revision table, or converting a plan of an older shape |
| `references/planning-research.md` | splitting the research for a plan across subagents |
| `references/maintaining.md` | editing, restructuring or optimizing these two skills (not when writing a plan) |

## Concepts

- **Executing agent:** whoever carries out the Execution Steps later. Assume
  it has read only the plan and the project's rules.
- **Revision:** a version of the plan *document*, `vMAJOR.MINOR.PATCH`, one
  row in the revision table and one entry in the Changelog. It tracks edits
  to the document, not progress on the work, and not how big the proposed
  design change is (see **Revisions**).
- **TODO item:** a checkbox in the TODO section standing for one step. It
  records execution progress, so ticking it is not a revision.
- **Goal item (G*n*):** one checkable expectation in Goal. Every step names
  the goal items it serves.
- **Decision (D*n*):** a numbered subsection of Methodology and Design with
  one choice and its reason. Steps cite decisions by number instead of
  restating them. Each decision says who made it: **(user)** or
  **(ai-agent)**.
- **Open point (O*n*):** a question about *carrying out* the plan that only
  the user can answer, and that may wait until execution starts. It stays in
  the plan after it's answered, with the answer. Questions about *writing*
  the plan aren't open points: they're asked at once (see **Asking the
  user**).
- **Step (S*n*):** one action of the Execution Steps, with its dependencies,
  inputs, a check and a gate.
- **Parallel group, orchestrator, subagent:** a parallel group is a set of
  steps with no dependencies between them and disjoint files. When the plan
  runs, the main agent (the **orchestrator**) runs a group's steps at the same
  time, one **subagent** per step; a subagent has its own history and reads
  only its prompt and the plan. Subagents use the harness default model
  (typically Auto); do not pick a model or effort per step. Tiny steps, or
  steps that need the conversation's context, may run in the orchestrator
  instead of a subagent.
- **Main plan and part plans:** when a plan is split, the main plan holds the
  shared goal, decisions and orchestration, and each part plan is a complete
  plan for one logical piece of the work (see `references/splitting.md`).
- **Deviation:** anything done differently from the plan during execution.
  Fine with a reason and a reference; an audit failure without one.
- **Follow-up item (F*n*):** a later piece of work that isn't part of this
  plan's Goal.

## The sections

| Section | Required | Holds | Rules |
| --- | --- | --- | --- |
| Revision table | yes (under the title) | One row per revision of the document | See **Revisions** |
| Summary | yes | What the plan is about | At most about five lines |
| Goal | yes | What the output looks like, the expectations, "done when" | Checkable items G1, G2, …; each one served by at least one step |
| Methodology and Design | yes | Concepts, approach, decisions with their why, Mermaid diagrams, repository conventions, related plans | Numbered subsections (D0, D1, …); one home per decision |
| Open Points | yes (may say "none") | Execution questions for the user and their answers | O1, O2, …; each says when it's asked; open ones are asked when their Ask at says (the start of execution, or just before the step they name) |
| Execution Steps | yes | How to work, the Permissions list (rules to pre-approve, or "None needed."), then the steps | Fixed step form, below; Permissions rules in `references/steps.md` |
| Audit | yes | Plan Audit result (always), Code Audit, Recorded Deviations | Below |
| Follow up | optional | User-requested and AI-suggested later plans | F1, F2, …; one or two lines each |
| Changelog | yes | Previous work, earlier plans, the user's references and links, and per revision the dated requests, decisions and changes | Facts only; links and `file:line` references, not copies; decisions as one-line pointers; one entry per revision |
| TODO | yes (last) | One checkbox per execution step | Brief, linked to the steps by ID; see **TODO** |

- **The Changelog records decisions as pointers.** A dated user decision is
  one line pointing to where it's applied ("2026-12-07: store config under
  X → D1, O1"). The decision itself lives only there.
- **References are pinned.** A `file:line` reference names the commit it
  was read at (`path/file:line` at `<sha>`), because line numbers move
  between branches and commits. Name the commit once at the top of
  the Changelog when every reference uses the same one.
- **Open Points is required even when empty.** "No open points remain" tells
  the executing agent nothing is pending, so it has nothing to ask before
  starting; a missing section would leave that unclear.
- **Repeat only by reference.** A decision, rule or list has one home; other
  sections cite it (`D3`, `O2`, `S4`).
- **No conversation references.** Never "as discussed" or "see above in
  chat". Put the fact, the user's decision and its date in the Changelog.

## Revisions

The revision table sits right under the title and versions the **plan
document**. It doesn't version the work the plan describes: the design
changes all the time while a plan is refined, and even a design change can
be a small document change.

```markdown
| Version | Date and time | Summary |
| --- | --- | --- |
| v1.0.0 | YYYY-MM-DD HH:MM TZ | Initial plan |
| v1.0.1 | YYYY-MM-DD HH:MM TZ | <one short line: what changed> |
```

- **Date and time** come from the computer's clock, never from memory or
  a guess: run `date '+%Y-%m-%d %H:%M %Z'` when writing a row (for example
  `2026-12-09 21:19 PST`). `%Z` gives the zone the machine is in at that
  moment, with its daylight-saving form (PST or PDT), so a user who travels
  gets the right zone without any setting. Use the same stamp in the
  matching Changelog entry. Rows converted from an older plan that only had
  a date keep just the date.

- **Rows** are appended in order, oldest first, and the last row is the
  current version. The Summary is one short line; the detail goes in the
  matching Changelog entry.
- **First version** is `v1.0.0`, written when the plan is first created.
- **One revision per update**, not per edit: everything changed in one
  round of work (one user request, or one batch of answers to open points)
  is one row. Fixes made by the Plan Audit before presenting belong to the
  revision being written.
- **No revision** for ticking or unticking a TODO item.

**Choosing the bump.** Briefly judge how much of the *document text* changed,
not how important the change is. When two levels fit, take the lower.

| Bump | When | Examples |
| --- | --- | --- |
| **Patch** (`v1.0.0` → `v1.0.1`) | Edits inside the existing sections, which all stay | Wording, editing, style; regular content updates, such as a new, removed or changed step, decision, goal item or open point, an open point's answer, a design change inside a decision; audit updates (Plan Audit result, Code Audit, Recorded Deviations) |
| **Minor** (`v1.0.1` → `v1.1.0`) | One section is completely rewritten, or one section is added or removed | Rewriting Methodology and Design; adding Follow up; dropping a section |
| **Major** (`v1.1.0` → `v2.0.0`) | The whole plan or most of it changes | Several sections rewritten, added or removed together; a new Goal that makes most steps and decisions obsolete |

A bump resets the lower numbers (`v1.4.2` → `v1.5.0` → `v2.0.0`). Major bumps
are rare. A rule that fixes the bump for a kind of update (an upgrade, a
split, a recording during execution) must give the level this table gives
for that much document change; don't make exceptions. Restructuring several
sections is major.

**A plan that has no revision table** is upgraded first, by reconstructing
its revisions: see `references/upgrading.md`.

## Methodology and Design

"Design" says what gets built; "Methodology" adds how and why. Write the
subsections in this order, leaving out any that have nothing to say:

- **D0. Concepts:** every term the plan relies on that a reader might not
  know, or that the repo uses in a specific sense. One or two lines each. When
  the project keeps a glossary or context file, use its terms and cite them
  instead of redefining them; never introduce a synonym, and give a new term
  a step that adds it there first. Qualify plan words that collide with
  project terms ("plan deviation", "the plan's Changelog" as opposed to a
  project changelog file).
- **Approach:** a short paragraph on how the problem is solved and why that
  way, before the individual decisions.
- **Decisions (D1, D2, …):** one per subsection, with:
  - **Decision (user)** or **Decision (ai-agent):** the choice, and who
    made it. A user decision cites the dated Changelog entry. An ai-agent
    decision is a proposal the user can overturn; say so when presenting
    the plan;
  - **Why:** the reason, always;
  - **Consequence:** where it matters;
  - rejected options, one line each ("not X, because …"), so they aren't
    proposed again.

  A decision that waits on the user says "(open point O*n*)".
- **Diagrams:** Mermaid code blocks (` ```mermaid `) for flows and
  architecture, when a picture is clearer than a list; the step-dependency
  graph goes under the overview table (`references/steps.md`). Keep each one small, and say in a sentence above it what it shows.
- **Repository conventions:** filled by looking through the repo before
  planning any code change, with `file:line` examples. Cover:
  - languages and their style: version limits, formatting, and language-
    specific flags or idioms the repo already uses;
  - paradigm: how code is actually structured here (for example functional,
    OOP, or procedural). Don't introduce a different one;
  - naming, file layout, helpers and libraries to reuse, error handling,
    comments and docs, tests;
  - the shell the agent's commands run in, and any quoting or expansion rules
    it needs;
  - the docs the project keeps in step with the code (changelog, glossary or
    context file, specs, ADRs, runbooks, inventories) and the skills that
    write them; the commit-message convention and its skill; files never to
    edit (accepted ADRs, managed template files);
  - committed files never cite the plan, its path or its IDs: plans are
    git-ignored;
  - project rules that bind the work: approvals, forbidden actions, where
    builds and tests may run.

  Steps refer to this subsection rather than repeating it.
- **Related plans:** when the plan runs or depends on other plans, list
  each one with its path, what it delivers, the order, and what this plan
  takes from it. Include the specs and ADRs the project keeps on the area:
  cite them instead of restating them, follow them, and plan their update in
  the same change when the work changes their design.

Every subsection except Approach gets a D number so steps can cite it, but only decisions
need a Decision and a Why. Concepts (D0), Approach, Repository conventions
and Related plans are descriptive and exempt.

## Open Points

Open points are about **carrying out** the plan: choices that only matter
once the work runs, and that the user may prefer to settle right before it
starts, or when a step's results are in. They give the user flexibility: a
plan can be approved with open points still open.

Questions about **writing the plan** (scope, conflicts, ambiguity that changes
the document) aren't open points. The agent asks them when it meets them, in
the form of **Asking the user**, and records the answer in the Changelog.

- **Form:** numbered O1, O2, … Each one gives the question, the options, a
  recommendation with its reason, the decisions and steps it affects, and
  **Ask at:** `start` (before the first step, the default) or a step ID
  (`S4`, when the answer depends on what earlier steps found). A point asked
  again for each part or phase says `Ask at: each <part|phase> start` and
  keeps one answer line per occurrence (`part 2: <answer>, <date>`); it stays
  open until its last occurrence.
- **Status:**
  - **open:** not answered yet;
  - **postponed:** the user chose at review to answer it at execution. Record
    the date;
  - **resolved:** with the answer, the date and where it was given (a user
    message, a comment). The affected decisions are updated to match.

  Resolved points stay in the section as a record. End the section with "No
  open points remain." when that's true.
- **Questions only.** A statement, note or assumption isn't an open point.
  Put it in Methodology and Design (an assumption becomes an ai-agent
  decision, with its Why).
- **The plan doesn't lean on the answer.** Anything that depends on an open
  point names it (`Affects`), so the executing agent knows what waits. The
  recommendation is a suggestion; nobody applies it without the user's
  answer, even "use the recommendation" is an answer to record.
- **Answering at execution** is the executing agent's job: it asks each open
  or postponed point when its Ask at says, records the answer, and starts
  nothing that an unanswered point affects.
- **The section comes before Execution Steps** so the executing agent reads
  what it must ask before it reads the steps.

## Asking the user

When the agent is confused or finds something conflicting, **it asks the
user and doesn't guess**, while writing any revision of a plan (the first
one included) and while executing it. Read `references/asking.md` before the
first question: when to ask, the form of a question (options, Other,
commands printed before the question), how the answer is recorded, and why
subagents don't ask.

## Execution Steps

Copy this block into every plan as **How to work**, write in the values from
**Settings** (the subagent limit) and fill in the last line. It restates the
rules a fresh agent needs, so the plan stands alone even when the executing
agent doesn't have the skill. A plan for someone else drops the "Run this
plan with" sentence; the rules under it stand alone.

```markdown
**How to work:**

Run this plan with `/local.plan-execute <this file>` when that skill is
available. Without it, follow these rules:

- Read the whole plan and the project's rules first. Where the project's
  rules are stricter, they win.
- Before the first step, ask the user every open or postponed point whose Ask
  at is `start`; ask the others just before the step they name. Don't start
  a step that an unanswered point affects.
- Follow the repository conventions in Methodology and Design.
- Touch only the files a step lists under Files (`new`, `edit`, `delete`; an
  `(expected)` folder or pattern covers any file inside it). Anything else is
  a deviation: record it.
- Stop for the user's approval at every Gate, and ask the user to do the
  steps with `Action by: user`. Never commit, push, transfer data or launch
  anything without the approval its step names.
- Don't guess. When a step is unclear or conflicts with something, ask the
  user: two to four options, the recommended one first, plus Other. Print any
  commands in code blocks before the question, not inside it.
- Steps in the same group don't depend on each other and may run at the same
  time in subagents: at most `<max-subagents>` at once (or the client's limit,
  if lower), each on the harness default model (typically Auto), each with a
  prompt that stands alone, and only the orchestrating agent edits the plan
  file.
- Check each step's Done when yourself, then tick its item in the TODO
  section. A report after a step is information, not a request: carry on
  unless the next step has a Gate.
- Record anything that differs from the plan under Recorded Deviations.
- <the plan's own rules: tools to use or avoid, gates from the project's rules>
```

Then an overview table (step, title, serves, depends on, group, model,
skill, uses), and the steps in this form:

```markdown
**S3. <Imperative title>.** Group B, after S1 and S2.
- **Serves:** G1. **Uses:** D4, D5.
- **Files:** <new `path` — purpose; edit `path` — what changes; delete `path`; or none (read-only)>
- **Action by:** <agent, or user>
- **Model:** Auto
- **Skill:** <optional: `/name` of an existing skill this step runs, and what for>
- **Do:** <the exact actions, commands where they help>
- **Milestones:** <optional: 2 to 5 checkpoints, in order>
- **Done when:** <a check anyone can run>
- **Gate:** <the approval needed, or none>
```

The overview table carries the same dependencies, group, model and skill;
keep the two in agreement. The Model column is `Auto` (harness default). The
table's Skill column is where the user sees every skill call and can change
it.

- **Skill calls.** When a step runs an existing skill (one the project, the
  toolkit or the user's own skills provide), name it in `Skill` and in Do
  (`/name`, with its arguments), and in the table. The skill runs inside the
  step's subagent with `Model: Auto`. The skill's own gates and rules still
  apply (see Gates below). A skill only the user may start makes the step
  `Action by: user`. Check that the skill exists in the skills listed for the
  session before naming it; never invent one. A plan for someone else names
  only the repository's own skills.

- **Each field answers one question** a fresh agent has: what it's for,
  what to do, what it may touch, how to tell it's done, and when to stop
  for approval.
- **Action by:** `agent` by default. `user` when only the user can do it
  (editing their own settings, an interactive login, an upload). The agent
  then asks the user to do it, waits, and runs the Done when check. That's
  different from a Gate, where the agent does the work after approval. `user`
  also covers a step that runs a skill only the user may start (the client
  refuses to invoke it, or the project calls it user-invoked); the step gives
  the exact slash command, printed before the question.
- **More rules** for writing steps (preconditions, Files, parallel groups,
  the Model, Milestones, clarity, verification steps, and the Permissions
  list) are in `references/steps.md`. Read it before writing the steps.
- **Gates come from the project's rules and from the skills a step uses** (a
  step that commits with the project's commit skill inherits its approval);
  the stricter wins, and the Gate names its source. A step that commits,
  pushes, transfers data or launches anything names its Gate, or `none
  (<rule>)` where the rules waive it; a check the rules still require before
  the action (reading the diff for forbidden terms) goes in Do. The user's own
  batching choices for a piece of work (commits approved together at the end,
  script runs pre-approved) are an open point asked at `start`, never a
  standing decision.

## Audit

### Plan Audit

Run it before presenting a plan, and again after every update the planner
makes. Check:

- every goal item (G*n*) is served by a step, and every step's `Serves:`
  names goal items that exist;
- every `Uses: Dn` points to a subsection that exists;
- every concept the steps use is defined in D0 or is common knowledge;
- every decision subsection has a Why and says (user) or (ai-agent);
- every step that needs the user says `Action by: user`;
- every open point is about carrying out the plan, not writing it, and has a
  recommendation, an Ask at, and the decisions and steps it affects; a
  question about writing the plan was asked and recorded instead;
- no contradictions between sections, and nothing stated in two places
  except the repeats the format requires (the overview table, the TODO, the
  How to work block), which must agree with their source;
- names, paths and identifiers are spelled the same everywhere;
- every step has a "Done when" check and a gate;
- every agent step has `Model: Auto` (and the overview table agrees); a user
  step has `Model: —`;
- every skill a step runs exists, is named the same in `Skill`, in Do and in
  the table, and the step's Gate allows for it;
- every `Milestones` line has 2 to 5 checkpoints in order, the last being
  the step's Done when check, and no percentage or time estimate;
- every `Files` entry says `new`, `edit` or `delete`; a `new` one says what
  it is for, an `edit` one what changes, each in a few words; an unsure path
  is a folder or pattern marked `(expected)`; a step that writes nothing says
  `none (read-only)`; no `edit` names a file the project forbids editing;
- steps in the same parallel group don't depend on each other and have
  disjoint Files (a main plan's parts in one group, the Files of their
  steps); a step handed to a subagent is self-contained (no step
  relies on another step's unwritten context);
- every conflict or confusion met while writing was put to the user (see
  **Asking the user**) and recorded under Questions; no assumption was made
  silently;
- every Permissions rule is used by a named step or by the orchestrator
  (ticking, recording), and none covers a gate or
  something the project's rules deny or ask for;
- the revision table's last row is the current version, its date and time
  come from the clock (see **Revisions**), and the bump matches the rules
  there;
- the Changelog has an entry for every row of the revision table;
- the How to work block is the standard one, with the values from
  **Settings** written in and the plan's own rules filled in;
- the TODO section has exactly one item per step, with the same IDs, the
  same order, and titles that match the steps.

Fix what fails before presenting. Put the result in the plan as a short pass
list under **Plan Audit**.

During execution the executing agent re-checks only what its own recordings
touch.

### Code Audit

Run after execution by the executing agent, on request or as the plan's last
step. The plan's Code Audit section says what will be checked for it.

### Recorded Deviations

A table the executing agent fills in during execution:

| Step | Planned | Done instead | Why | Reference |
| --- | --- | --- | --- | --- |
| S3 | … | … | the user asked separately | user message, YYYY-MM-DD; commit `abc1234` |

A deviation is fine when it has a reason and a reference.

## Follow up

Two short lists, **User requested** and **AI suggested**, numbered F1, F2, …
across both. One or two lines per item: what would change and why, plus a
path once it has its own plan. Items here aren't part of the plan's Goal,
and no step serves them.

## Changelog

What came before the plan, and what the user asked and decided, tied to the
revision table. It sits after Follow up (or after Audit when there's no
Follow up), and before TODO.

- **Plan-level facts first**, once: the commit and branch every reference was
  read at (see "References are pinned"), previous work and earlier plans
  with their paths, and the references and links the user gave.
- **Then one entry per revision**, oldest first, with the same version and
  date and time as the revision table. Each entry has:
  - **Request:** what the user asked for in this round, one or two lines;
  - **Decisions:** dated one-line pointers (`→ D1, O1`);
  - **Questions:** each question the agent asked the user in this round (see
    **Asking the user**), on one line: the question, the options offered
    (including Other), and the one chosen, with the date and a pointer
    (`→ D3`). A chosen option needs no second line under Decisions;
  - **Changes:** the sections and IDs touched, and why the bump level was
    chosen, in a line.

  Leave out a field that has nothing to say.
- **Facts only.** Links and `file:line` references, not copies. Nothing is
  edited after the fact; a correction is a new entry.

## TODO

The last section of the plan, generated from the Execution Steps: one
checkbox item per step, so the plan's status is readable at a glance and an
agent can be asked "what's done?".

```markdown
- [ ] **S1. <Short imperative title>:** <what exists when it's done, in one short line> (G1)
```

- **One item per step**, same ID, same order, title matching the step. The
  line says enough to understand without opening the step: the outcome, not
  the instructions. The ID links it to the step; the goal item it serves
  goes in brackets, followed by `, user` for a step with `Action by: user`,
  as in `(G1, user)`.
- **Ticking** (`[x]`) is done by the executing agent once the step's Done
  when check passes, or by the user. It never changes the revision.
- **Changing the steps changes the TODO** in the same revision: a new step
  gets a new item, a removed step loses its item, a retitled or rescoped step
  gets a matching line. A ticked item is unticked only when the step's Do or
  Done when changes so that the done work no longer satisfies it, and the
  Changelog entry says so; a correction that only records what was done
  (Files, wording) keeps the tick and goes under Recorded Deviations.
- **Work already done** (see **When work has already started**) starts
  ticked, with `(done at <sha>)`.
- It holds nothing else: no sub-items, notes or links to files. The
  exceptions are the `(done at <sha>)` mark and a split plan's main TODO, where each item ends with the part's
  path (see `references/splitting.md`).

## Writing a plan

1. **Read** the project's rules. List the title and Summary of every plan in
   `<plans-dir>` and its subfolders, and of those in any plans folder the
   project's rules name (this step is what sends you there):

   ```bash
   find <plans-dir> -name '*.md' -type f -exec awk 'FNR==1{print "== " FILENAME ": " $0; s=0} /^## /{s=($0=="## Summary"); next} s&&NF' {} +
   ```

   Read in full only those that may cover the request. If an active plan
   (directly in `<plans-dir>`) covers it, update it instead (see **Updating a
   plan**). A plan in a subfolder (`completed/`, `handed-off/`, …) is a
   record: cite it under Related plans, and ask before editing it.
2. **Collect** the user's references and links for the Changelog.
3. **Survey the repository** for its conventions when the plan changes code
   or docs. Read representative files; cite `file:line` with the commit.
   Check too whether the work has already started (see **When work has
   already started**). Look for the project's specs and ADRs on the area and
   its rules about them: a plan is git-ignored working material, not a spec. A
   decision that must outlive the plan gets a step that records it in a
   committed doc with the project's skill; the plan's D*n* is not the record.
   For large work with no spec, ask the user whether a first step should write
   one. Skip folders the project's rules say not to read while gathering
   context.
4. **Check whether to split** the plan into parts once its size and shape
   are clear (see `references/splitting.md`). Never split without asking the
   user.
5. **Pick the path:** `<plans-dir>/<slug>.md`, a short kebab-case slug of the
   topic. When the project names its own plans folder and the plan will be
   shared or handed off, ask which folder to use: `<plans-dir>` (the user's
   own, git-ignored) or the project's (committed, so its gates and commit
   conventions apply to the plan file). Check each file on its own with
   `git -C <main-root> check-ignore -q -- <path>`: exit 0 means ignored, 1
   means not ignored (or tracked), so warn the user and ask before writing;
   any other exit is an error to report (stop). Use `-v` only to see which
   rule matched, never to decide. A split plan has one path per file.
6. **Write** the revision table (`v1.0.0`, the clock's date and time), every section, and
   the TODO section generated from the steps, using the skeleton in
   `references/skeleton.md` (read it first).
7. **Run the Plan Audit**, fix what fails, and record the result.
8. **Present** it (see **Approval gate**).

**In plan mode,** when the client uses a dedicated plan-mode buffer, that
file isn't one of the project's plans, so never list it in step 1. Write the
same structure into it and present it with the client's plan-mode exit/
approval flow, not with a question: the user may not see the plan until then,
so while in plan mode ask only about requirements or approaches, never "is
the plan ready?", and don't ask open points there. Once the user approves,
write the plan to its path after the step 5 check and stop: approving a plan
in plan mode isn't a request to execute it. Then ask the open points as at the
**Approval gate**. Write a split plan after plan mode ends; in plan mode,
describe the parts in the one file.

**Parallel research.** Building the plan can be split across read-only
subagents when the project's rules and the user allow it: see
`references/planning-research.md`.

## Updating a plan

- **Edit with the tools.** Change a plan only with the Read, Edit and Write
  tools (Write for a new file, Edit for changes), after reading it with Read
  (`cat` and `grep` don't count). Never write a plan through a shell heredoc
  or a script: project deny rules match words in the command line, and the
  next Edit fails with "modified since read". Write replaces the whole file,
  so never use it on a plan you have read only in part.
- **Upgrade first** when the plan has no revision table: follow
  `references/upgrading.md`, then make the requested update as its own
  revision.
- **Format refresh.** When the plan predates a format rule the Plan Audit
  checks (annotated Files, the standard How to work block), ask once: refresh
  it now as its own revision, before the requested update, or keep the old
  form and skip those checks for steps the update doesn't touch. Record the
  answer under Questions.
- **Propose before restructuring.** When a request would reorganize the plan
  (shorten, optimize, merge or renumber, split), measure first, propose
  numbered options with the bump each implies, and change nothing until the
  user picks. Move text word for word: every goal, decision, step and
  Changelog line lands in exactly one place. Compare before and after, and
  account for every difference in the Changelog entry.
- **Keep** the structure and the IDs (G, D, O, S, F). Never renumber. A new
  item takes the next free number and sits where it belongs: a new step goes
  where it runs (S16 may sit between S8 and S9, and the TODO follows the
  steps' order), and a decision added after the first version goes after the
  last subsection.
- **Split plans:** change the file the request touches (the main plan for
  shared decisions and orchestration, a part for its own work), and update
  the main TODO when a part's existence or scope changes. Ask whether to
  split when an update makes a plan long (see `references/splitting.md`).
- **Change** only what the request touches.
- **Record** the user's new decisions in the Changelog with the date, resolve
  the matching open points, and update the affected decisions.
- **Update the TODO** whenever the steps change (see **TODO**).
- **Bump the revision:** judge the document change briefly against the rules
  in **Revisions**, add a row to the revision table and an entry to the
  Changelog. Add no revision for a request that only ticks or unticks TODO items.
- **Re-run** the Plan Audit.
- **Say** in the chat what changed, and the new version with the reason for
  the bump.

## Converting an older plan

Only when the user asks, for a plan of another shape (Context, Verification,
Commits, …): see `references/upgrading.md`.

## When work has already started

Check the repo before writing steps (for a first version, or when an update
finds work the TODO doesn't record): `git status`, `git log` on the branch,
and the files the plan touches. If some of the work is already done
(commits, uncommitted edits, new files):

- record what exists in the Changelog, with the commit or `git status` line;
- mark the matching steps "done at `<sha>`" or "done, uncommitted", instead
  of planning them again, and tick their TODO items;
- make the first remaining step a stop-and-ask step, `Action by: user`: the
  user confirms the existing work is theirs to keep before anything builds
  on it. Work recorded by the plan's own ticks and Recorded Deviations is the
  plan's, and needs no such step.

## Plan skeleton

`references/skeleton.md` holds the full skeleton: every section in order,
with its placeholders, and the note on which sections are optional. Read it
before writing a plan.

## Approval gate

Present the plan, then wait:

- the plan's path;
- a short summary of what it proposes, or of what changed, with the version
  (new plans are `v1.0.0`; an update names the bump and why);
- each open point as a question, with its recommendation, so the user can
  answer it now or postpone it to the start of execution;
- the Plan Audit result in one line.

Record each answer under Open Points (and as a Questions line in the
Changelog, see **Asking the user**) and update the plan; mark a postponed
point "postponed" with the date. Execution starts only when the user asks
for it. Points still open or postponed are asked at its start.

## Never

- Implement, run builds or tests, commit, push or open a PR. The plan's
  steps carry their own gates for whoever executes it.
- Change any file other than the plan (for a split plan: its main and part
  files).
- Put secrets, credentials, or terms the project forbids in a plan.

## Report

Give the plan's path and version (every file's, for a split plan), the open
points and which are postponed to execution (or "none"), the Plan Audit
result, and the next step: the user reviews it, then asks for implementation
(for example with `/local.plan-execute`).

## Settings

The values this skill uses. Change them here only; the rest of the file
refers to them by name. When copying How to work into a plan, write the values
in, so the plan stands alone.

| Name | Value |
| --- | --- |
| `<plans-dir>` | the harness's project plans directory under `<main-root>`. In a linked worktree, under the main checkout instead (the parent of `git rev-parse --path-format=absolute --git-common-dir`): a worktree has no plans, and removing it deletes what is in it |
| `<max-subagents>` | `4`, or the client's limit when lower |
