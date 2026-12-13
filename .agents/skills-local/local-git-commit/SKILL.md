---
name: local.git-commit
description: Split changes into approved commits without pushing. Use when the user asks to commit.
---

# Commit changes

From the repository root. Commit only when the user asks. **Show the plan and
wait for explicit approval before committing.** Never push, never open a pull
request.

## Project rules come first

Read the project's instructions (`AGENTS.md` and anything they
import) before planning. They override this skill where they're stricter. For
example, they may:

- require approval for each commit;
- forbid certain terms or names;
- list files that must never be committed;
- name other skills for particular repos.

## Branch

- Work on a branch; never commit on the default branch.
- Find the default with `git symbolic-ref --short refs/remotes/origin/HEAD`
  (the part after `origin/`), and compare it with
  `git rev-parse --abbrev-ref HEAD`. If `origin/HEAD` is missing, ask which
  branch is the default.
- On the default branch: stop and ask whether you should create a branch, and
  propose a name in the repo's style (see `git branch -a`), or whether the
  user will.
- After creating one, confirm with `git rev-parse --abbrev-ref HEAD` and
  `git status -sb`.

## Inspect

Run in parallel:

```bash
git status
git diff
git diff --cached
git log -10 --format='%h %s'
```

If there's nothing to commit, stop. Never create an empty commit.

## Check before planning

Read every changed file in full. Check the files, the planned messages and the
branch name for:

- **Forbidden terms.** Names or words the project says must never appear,
  such as confidential client or product names. Remove them; don't
  paraphrase them.
- **Secrets.** Leave out credentials, tokens, keys and personal local
  settings. If the user asked for one of these, warn them.
- **Files that don't belong.** Build artifacts and binaries the repo doesn't
  track, generated files, plans, scratch files, logs and working clones.
  `.gitignore` and the project's rules are the guide.

## Split

- One intent per commit. Order the commits so each leaves a coherent tree.
- When one file holds several intents, write each intermediate version and
  commit it before writing the next. The last commit must match the final
  file (`diff -q` against a saved copy).
- No interactive git (`git add -i`, `git add -p`, `git rebase -i`).

## Message

Write it like a `git format-patch` message, without the `[PATCH]` brackets:

- **First line:** a short summary of the change, one imperative sentence of
  at most about 72 characters. Match the repo's recent subjects in
  `git log`: their form, any `area:`/`file:` prefix, and whether they end
  with a period.
- **Blank line,** then **a brief body:** a few sentences with enough detail
  to say what changed and why, wrapped at 72 characters. Don't go into
  every detail; the diff has those.
- **Attribution:** end the message with the attribution line the session's
  instructions specify, if any (the same rule `/local.create-pr` applies to
  the PR body). With no such instruction, add no trailers.
- **How to pass it:** with a heredoc. If a permission rule blocks words that
  appear in the message, write the message to a file outside the repository
  (the harness's session temp area or the system temp directory) and use
  `git commit -F <file>`.

```bash
git commit -m "$(cat <<'EOF'
Add a skill to share and import branches as git bundles

Creates an incremental bundle by default (full on request), outside
every repo, and verifies it before reporting. Imports go into a new
bundle/<branch> branch and never overwrite existing work.
EOF
)"
```

## Approval gate

Show the plan, with each full message (summary line and body), then wait:

```text
Commit 1:
  <summary line>

  <brief body>

  files: <path>, <path>
Commit 2:
  <summary line>

  <brief body>

  files: <path>
Branch: <branch> (nothing is pushed)
```

- One approval can cover several commits only when every commit is listed
  like this: message and files.
- Anything that changes after approval needs its own approval: a new file, a
  reworded message, a fix after a hook rejection.

## Commit

For each approved commit, in order:

1. `git add` only that commit's paths.
2. Commit with the approved message.
3. Git hooks run automatically. If one rejects the commit:
   - Read its message and fix the cause.
   - Ask for approval again if the commit changes.
   - Make a new commit. Never amend a rejected commit.
4. Run `git status` after the last commit.

## Safety

- **Hooks stay on.** Never skip hooks (`--no-verify`) and never change the
  hooks setup (`core.hooksPath`).
- **Git config:** never change it.
- **Destructive commands:** none (`reset --hard`, `checkout -- .`,
  `clean -f`) unless the user explicitly asks.
- **Amending:** only when all of these hold:
  - the user asked;
  - `git log -1 --format='%an %ae'` shows this session made `HEAD`;
  - `git status -sb` shows it's not pushed yet.

  Amending a pushed commit would need a force push.
- **Optional checks:** run quick checks on changed files only when the user
  asks, using whatever syntax or lint checks the project already uses for
  those languages. Follow the project's rules about where builds and tests
  may run.

## Report

List each commit as `<hash> <subject>`. Say whether the branch is ahead of its
remote. Don't push. For a pull request, the next step is `/local.create-pr`.
