---
name: local.create-pr
description: Push a branch and open or update a draft PR after approval. Use when the user asks to create or update a pull request.
---

# Create a pull request

From the repository root. Open a pull request only when the user asks. **Show
exactly what will be pushed and opened, and wait for explicit approval.**
Never merge.

## Project rules come first

Read the project's instructions (`AGENTS.md` and anything they
import) before pushing. They override this skill where they're stricter. For
example, they may:

- require approval for each push or PR;
- allow only certain destinations;
- forbid PRs on upstream or public repos;
- name a different skill for some repos;
- describe tooling limits with workarounds.

## Hosting tool

Pick the hosting tool from the remote and the project's rules, then follow
the matching file under `references/` for every task below that needs a
host-specific command. Do not invent a second tool when one already fits.

| Tool | Reference | When |
| --- | --- | --- |
| GitHub (`gh`) | `references/github.md` | `origin` (or the remote the user means) is a GitHub host, or the project names `gh` |

If no row matches, stop and ask which tool to use. Add a new
`references/<tool>.md` only when the user asks for another host.

Each reference implements the same tasks this skill defines: **remote and
destination**, **default branch**, **existing PR**, **recent PR style**,
**create draft PR**, **update PR body**, and **report fields**.

## Where PRs may go

- **The repo the user means,** normally `origin`, based on its default
  branch. Resolve the owner/name with the tool reference.
- **Nowhere else:** never open a PR, issue or comment on any other repo, such
  as an upstream fork, unless the user explicitly asks and the project's
  rules allow it.
- **Pre-push hooks:** if one refuses a push, report it; don't work around it.

## Branch

- Never push the default branch. Resolve the default branch with the tool
  reference (or `git symbolic-ref --short refs/remotes/origin/HEAD`) and
  compare it with `git rev-parse --abbrev-ref HEAD`.
- On the default branch, stop and ask whether you should create a branch or
  the user will.
- If the tool already shows a PR for this branch, follow **Existing pull
  request** below. Never open a second one.

## Inspect

Run in parallel. `<default>` is the default branch.

```bash
git status
git log --format='%h %s' origin/<default>..HEAD
git diff --stat origin/<default>...HEAD
git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null || true
```

- **No upstream is normal** on a first PR: the last command then prints
  nothing. The `|| true` keeps it from failing the parallel batch.

- **Read every commit** that will be in the PR (`git show <hash>`), not only
  the latest.
- **No commits ahead of the default branch:** warn and stop.
- **Uncommitted work:** don't include it unless the user asked. If they did,
  commit it first with `/local.git-commit`, then inspect again.
- **Content:** check the branch name, every commit message and the planned
  title and body for secrets and forbidden terms (see `/local.git-commit`).

## Optional checks

Run the project's checks (linters, tests) only when the user asks, and only
where the project's rules allow them to run. If a requested check fails, tell
the user. Don't fix it, push or open the PR.

## Body

Match the style of the repo's recent PRs using the tool reference. With no
clear style, use:

```markdown
## Why

One to three sentences on why this pull request exists.

## Summary

- **Brief change.** What changed and why it matters.
- **Brief change.** …

## Proofs

- What was run or checked, and the result. Leave the section out if nothing was.

## Reviewer Notes

- Only when the reviewer needs to check something specific. Leave it out otherwise.
```

- **Scope:** describe the whole PR, not only the newest commit.
- **Wrapping:** write the body in normal Markdown paragraphs and bullets;
  do not hard-wrap to a column width. Let the forge wrap for display.
- **Not allowed in the body:** secrets, tokens and forbidden terms.
- **Attribution:** end the body with the line the session's instructions
  specify, if any.
- **Title:** one short sentence that says what the PR does, in the style of
  recent titles.
- **How to pass it:** write the body to a file outside the repository (the
  harness's session temp area or the system temp directory) and pass that
  file to the tool's create/edit command (see the tool reference). That
  avoids heredoc quoting, and permission rules that block certain words on
  a command line.

## Approval gate

Show exactly what will happen, then wait:

```text
Push:  <branch> -> origin (<owner>/<repo>)
PR:    draft, base <default>, title "<title>"
Body:  <the full body>
```

One approval can cover the push and the PR only when both are listed like
this. Anything that changes after approval, such as a new commit or a
different title, needs a new approval.

## Create

When no PR exists for this branch:

1. Push with `git push -u origin <branch>`.
2. Create a **draft** PR with the tool reference (base `<default>`, title,
   body file).

- **Push form:** use the short `-u`. Some permission setups block
  `--set-upstream`.
- **Never force-push.** A rejected push means the remote has moved: report
  it and stop.
- **Draft:** always create a draft. Mark it ready only when the user asks,
  and with approval (tool reference).

## Existing pull request

When the tool shows a PR for this branch:

1. **Push the new commits,** with approval, so the remote matches the
   checkout: `git push -u origin <branch>`. If the branch is already up to
   date, leave it.
2. **Decide whether the description should change.** Read the current body
   and commits with the tool reference.
   - **Update it** when the new commits change the purpose, add or remove
     something a reviewer should see, or add something specific to check.
   - **Leave it** for minor commits: formatting, wording, whitespace, typos.
3. **Edit it, with approval,** using the tool reference's update-body
   commands. Keep the shape from **Body**, and describe the whole PR. Leave
   the title unless it no longer matches. Never change the draft state on
   your own.

## Report

Return the PR URL, the commits it contains (`<hash> <subject>`), and whether
the description was created, updated or left as it was. Don't merge.
