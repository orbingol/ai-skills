# Running a split plan

> Reference for the `local.plan-execute` skill. Names in **bold** that point to a section are sections of its `SKILL.md`.

What happens depends on what the user asks to
implement: the main plan, or a single part.

*The main plan.* The orchestrator reads the main plan, asks its open points
(see the plan's Open Points and **Before the first step**), and runs the part steps by the rules of **Running
the steps**: each part goes to one subagent, started in one
message per group, with the main plan's path, the part's path and the
project's rules in its prompt. The part's subagent stops and reports at any
gate, unclear step or open point of its part, and the orchestrator asks the
user, then continues the same subagent with the answer when the harness can
resume it. Only if that isn't possible does it start a new one, with the
answer, the earlier report and `git diff -- <Files>`. The part's
subagent ticks its own part TODO as its steps pass, and edits no other plan
file. The orchestrator ticks the main TODO item when the part's TODO is
fully ticked and the part's Done when checks pass.

Before the first part starts, read every part's Open Points section (only
that section). Ask its `Ask at: start` points together with the main plan's.
An `Ask at: Sn` in a part names that part's own step. Put each answer in that
part's subagent prompt; the part subagent records it in its own part file, so
each file keeps a single writer.

*Nested subagents.* A part may have parallel groups of its own. Letting its
subagent start subagents for them is faster and shows the user each step's
agent, but it nests one level deeper, can spend tokens in bursts, and some
clients don't allow it (start part subagents as fresh full agents that can
start step subagents. A restricted agent that must not delegate is never
right for a part. Other clients differ). So it is **the
user's choice, asked when execution of a split plan starts**, in the form of
**Asking the user**:

- the question names the parts that have parallel groups worth running that
  way, and says what nesting adds and costs;
- options: **No, each part runs its steps in order (Recommended)**, **Yes,
  parts run their parallel groups in subagents**, **Other** (for example, only
  for named parts). Recommend Yes only when a part has a large parallel
  group and the client allows it;
- the answer is recorded in the Changelog (Questions) like any other, and
  applies to this run only;
- the limit on running subagents (10, or the client's if lower) counts the
  part subagents and their step subagents together, so the orchestrator
  budgets them: for example, two parts running with up to three step
  subagents between them. Put each part subagent's budget (its maximum step
  subagents) and its progress folder (`<progress root>/<part slug>/`) in its
  prompt;
- nesting goes **one level**: orchestrator, part subagent, step subagents.
  The part subagent then follows **Running the steps** for its own
  groups, but every gate, user step and open point is still reported up to
  the orchestrator, because only the orchestrator talks to the user.

A plan that isn't split has no such question; its orchestrator runs the
groups directly.

*A single part.* The user may ask to implement one part, for example "do
part 1". The agent reads **the main plan and that part** (not the other
parts) and becomes the part's orchestrator:

- it checks in the main plan which parts this part depends on, and that
  they are ticked in the main TODO; if not, it asks the user;
- it asks the open points of the main plan that affect the part and the
  part's own, per **Before the first step**;
- it runs the part's groups with subagents, as for any plan, so the nesting
  question doesn't arise;
- it ticks the part's TODO as steps finish and, when all are ticked and the
  Done when checks pass, the part's item in the main TODO.
