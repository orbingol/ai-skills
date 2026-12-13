# Parallel work while planning

> Reference for the `local.plan-create` skill. Names in **bold** that point to a section (for example **Asking the user**, **Open Points**) are sections of `local-plan-create/SKILL.md`.

Building the plan (reading rules and existing plans, surveying the
repository, collecting references, researching) can be split across
subagents. That's separate from running the plan's steps:

- **Rules first.** Do it only when the project's instructions and the user's
  messages allow subagents and don't restrict what may be read or where.
  When they restrict it, or you're unsure, do the work yourself.
- **Read-only research only.** Hand out independent questions (for example
  "what conventions does this area of the codebase follow?", "which existing
  docs or plans already cover this?"), each with a narrow scope and a request
  for file paths and `file:line` evidence. Launch them in one message. Don't
  delegate what a few reads can answer, and don't repeat a subagent's search
  yourself.
- **You write the plan.** Subagents never write or edit the plan file. Check
  what they return against the files before it goes in: it's evidence, not a
  conclusion.
- **Nothing sensitive leaves.** A research prompt carries only what the task
  needs, and honors the project's rules on confidential or forbidden terms.
- **Subagents use the harness default model** (typically Auto). Do not pick
  a model per research task. Prefer a read-only agent type when the harness
  offers one: tell it to change no files even if it has a shell. Use a full
  agent when a convention survey needs whole files rather than excerpts.
- **Wait for them.** Background research reports through a notification:
  don't poll, and don't start writing the plan until every report is in.
- **Limits travel with the prompt.** Copy the project's read limits (folders
  not to read, files that are private) into each research prompt; a subagent
  doesn't see them otherwise.
