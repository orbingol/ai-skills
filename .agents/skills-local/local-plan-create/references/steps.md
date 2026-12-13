# Writing the steps

> Reference for the `local.plan-create` skill. Names in **bold** that point to a section (for example **Open Points**, **Revisions**) are sections of `local-plan-create/SKILL.md`.

Rules for the fields of a step beyond the step form in **Execution Steps**: preconditions, files, parallel groups, the model, milestones, clarity, verification steps, and the Permissions list.

- **Preconditions:** a step that checks the starting state (branch, clean
  tree) serves every goal item it guards; list them.
- **Files:** every file the step creates, changes or removes, one entry
  each: `new <path>` with its purpose, `edit <path>` with what changes
  (add a function, rename an option, fix a paragraph), `delete <path>`. A few
  words each: enough for a fresh agent to see the intended change, not a
  description of the code. They are the step's boundary: a file outside the
  list is a deviation when the plan is run. When the exact file isn't known
  yet, write the folder or a pattern and mark it `(expected)`; that covers
  any file inside it, so creating one there isn't a deviation. A step with
  `Runs:` has none. More cases:
  - a step that writes nothing says `Files: none (read-only)`;
  - a rename or move is `move <old> → <new>`;
  - output outside the repository (a build directory, a scratch copy) goes in
    Do, not Files;
  - never list the plan file, the progress files or files only the
    orchestrator edits (the TODO, the Changelog);
  - never `edit` a file the project's rules forbid editing (accepted ADRs,
    managed template files): the step supersedes or records instead;
  - a skill folder reached through a symlink (for example a client-local
    path linking into the project's skill directory) is listed by its real
    path, the one git tracks;
  - write each entry as the kind, then the path in backticks, for example:
    edit `path/to/file` — add a --dry-run option.
- **Parallel groups:** steps in the same group with no dependency between
  them may run at the same time, each in its own subagent (when the plan is run). Add a Mermaid graph of the steps, under the overview
  table, when there are more than about five. Plan for parallelism: when two steps don't depend on
  each other, put them in one group instead of ordering them for no reason.
  Steps in one group must have **disjoint Files**, because two agents editing
  the same file at once overwrite each other. If two steps need the same
  file, they go in different groups, in order. Disjoint Files isn't enough:
  steps that run repo-wide tools (formatters, `--fix` linters), git commands
  that change the index or working tree (`stash`, `checkout`, `reset`), or use
  the same build directory, port, container or instance go in different
  groups.
- **Model:** write `Auto` on every agent step (harness default). Do not pick
  another model or an effort. A user step has `Model: —`. A subagent's
  history is separate from the orchestrator's, and it reads only the plan and
  the prompt it's given, so each step must be self-contained. Tiny steps, or
  steps that need the conversation's context, may run in the orchestrator
  instead of a subagent (see `/local.plan-execute`); those are never put in a
  parallel group with each other.
- **Milestones** (optional): 2 to 5 short checkpoints, in order, each
  something observable (a file written, a check passing); the last is the
  step's Done when check. They let a running subagent report "2 of 4" to the
  orchestrator and the user. Add them to steps that take a while or have
  several actions; leave them out of tiny steps. They are not a schedule:
  the plan carries no percentage and no time estimate, because an agent can't
  know either.
- **Clarity:** one action per step, concrete paths, no "etc.", no
  references to the conversation. Commands in Do and Done when are written for
  the shell the project uses, with whatever quoting that shell needs.
- **Verification steps** are the exception to one action per step: one step
  may run several related checks, listed one per bullet under Do, each
  with its expected result. The step is done when every check passes. When a
  check fails, the step isn't done: say in Done when what follows only if the
  plan already knows (a fix step, or stop and ask); otherwise the executing
  agent stops and reports, and anything beyond recording goes back to the
  planner.

### Permissions

Subagents, especially ones running in the background, can't stop and wait
for the user's permission prompts: a command that isn't pre-approved may be
denied or interrupt the run. So the plan lists, right after **How to work**,
the low-risk capabilities its steps need pre-approved, and the user can
approve them in the client's personal settings before execution starts.

- **Form:** a table of capability (what to allow), the steps that use it, and
  why. Write the capability in plain language; when the client has a rule
  syntax, the user (or a later settings edit) translates it. Write "None
  needed." when there is nothing to list.
- **Low risk only:** reads, edits to files the steps list, and the checks
  named in Done when.
- **Derive it from Files.** Each `new` or `edit` path (or pattern) becomes
  one edit-capability row. A `delete` or `move` is a shell/filesystem
  capability, unless the project's rules ask for approval, which makes it a
  Gate. Prefer the narrowest scope the client supports (a path or command
  prefix, not a blanket allow).
- **Never list** what a step's Gate covers (commit, push, transfer, launch)
  or anything the project's rules deny or ask for. Those keep their prompt;
  name them in a line under the table.
- **The plan only proposes.** The user adds the rules. The agent never edits
  a settings file itself.
