# Asking the user

> Reference for the `local.plan-create` skill. Names in **bold** that point to a section (for example **Open Points**, **Revisions**) are sections of `local-plan-create/SKILL.md`.

When the agent is confused or finds something conflicting, **it asks the
user and doesn't guess**. This applies while writing any revision of a
plan, the first one included, and while executing it.

**When to ask:**

- the request conflicts with the project's rules, with an earlier plan, or
  with itself;
- two sources disagree (docs and code, two plans, a reference and the repo);
- the request is ambiguous in a way that changes the plan: scope, target,
  order, which of several readings is meant;
- a needed fact can't be found or checked, and guessing it could change a
  decision or a step;
- two or more reasonable designs have different consequences, and nothing in
  the project's rules or conventions picks one.

**When not to ask:** a fact the repository can answer (read it), a question
with a conventional default (choose it and record an ai-agent decision with
its Why), or a matter of wording or style.

**How to ask:**

- Use the client's question tool when it has one, otherwise ask in the chat
  in the same form and wait.
  Don't carry on with an assumption meanwhile. When there is no one to answer
  at all, stop and say so.
- Each question stands on its own: name the things in conflict, with paths or
  `file:line`, because the user may see only the question.
- Give two to four concrete options, each with the consequence of choosing
  it. Put the recommended one first, marked "(Recommended)", with its
  reason. Always allow **Other** so the user can say something none of the
  options covers (the tool adds it by itself; in chat, list it as the last
  option). The question tool takes at most 4 questions per call, with 2 to 4
  options each. Labels are 1 to 5 words, with " (Recommended)" after the
  recommended one; put the consequence in the option's description.
- **Commands go before the question, not in it.** The user can't copy text
  from a question dialog. When a question involves a command (one the user
  should run, or one the options refer to), print each command first in the
  chat as its own numbered code block ("Command 1", "Command 2"), then ask the
  question and refer to them by number ("Run command 1, then choose…").
  The question dialog may hide text written earlier in the turn, so the
  question also names each command in a few words ("Command 1: the status
  check").
- Ask related questions together, but only what's needed now.
- If the user can't or won't answer yet and the question is only about
  executing the plan, record it as an open point, postponed to execution
  (see **Open Points**). A question the plan can't be written without has to
  be answered now.

**After the answer,** record it in the Changelog entry of the revision being
written, in the **Questions** field (see **Changelog**): the question, the
options offered, and what was chosen, with the date. For **Other**, record
the user's own words in a few words. Then update the plan to match: the
choice becomes a **(user)** decision citing that entry, and a matching open
point is resolved.

**Subagents don't ask.** A subagent that finds something unclear or
conflicting stops and reports it; the orchestrator asks the user.
