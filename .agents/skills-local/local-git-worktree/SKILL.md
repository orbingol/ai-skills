---
name: local.git-worktree
description: Create, list, or remove git worktrees under .worktrees. Use when the user wants an isolated checkout or parallel branch work.
---

# Worktrees

A **worktree** (a linked git worktree) is another checkout of the same
repository, on its own branch, in its own directory. Act only when the user
asks. When the main checkout has other work in progress, or tasks would touch
each other's files, propose a worktree (branch, path, base) and wait.

## Project rules come first

Read the project's instructions (`AGENTS.md` and what it imports) before
creating a worktree. They override this skill where they're stricter.

- **Config is shared.** A linked worktree shares the main checkout's git
  config (remotes, `core.hooksPath`), so the project's hooks already apply.
  Never run a setup script that writes git config from a worktree's own copy:
  a path into the worktree breaks every checkout once it is removed. Run only
  the setup the project's rules name for a linked worktree, from the main
  checkout's copy, and report its output.
- **Ignored files are absent.** Untracked and ignored files don't exist in a
  new worktree. Never copy secrets or personal local settings into one. A plan
  stays under the main checkout's `<plans-dir>`; point to it by path, and copy
  it only when asked (a copy diverges, and is deleted with the worktree).
- **The base's rules apply.** The worktree's `AGENTS.md` and other project
  instruction files are the base branch's versions and may differ from the
  main checkout's. Say so when they do.

## Layout

- **Main root:** the parent of `git rev-parse --path-format=absolute
  --git-common-dir` (git 2.31 or later), whichever checkout you run from. When
  the common dir's base name isn't `.git`, or `git rev-parse --show-toplevel`
  of that parent isn't the parent itself (a bare repository, a submodule,
  `--separate-git-dir`), stop and ask.
- **`<repo>`:** the base name of the main root.
- **Worktree path:** `<worktrees-root>/<name>` (paths may be written absolute
  when passed to git; the root is relative to the main checkout — see
  **Settings**).
- **`<name>`:** the branch name, lowercased, every character outside
  `[a-z0-9-]` replaced by `-`, runs collapsed, cut to `<name-length>` characters, then
  leading and trailing `-` dropped: `feature/publish-docs` becomes
  `feature-publish-docs`.
- **IDE file:** `<main-root>/<repo>.code-workspace`.
- **`<add>`** below stands for
  `git -C <main-root> -c worktree.useRelativePaths=false worktree add`. The
  `-c` keeps the `.git` file in the worktree absolute even if the user's
  config says relative (git's default is already absolute).

Create worktrees only with `git worktree add`, as below.

## Setup (once, idempotent)

1. `mkdir -p <worktrees-root>`.
2. `*.code-workspace` must be ignored by git everywhere. Run
   `git -C <main-root> check-ignore -q --no-index <repo>.code-workspace`:
   exit 0 means ignored, 1 means not, anything else is an error to report
   (stop). When it isn't ignored, append the line `*.code-workspace` to
   `<global-ignore-file>` (see **Settings**; `mkdir -p` its folder), only if
   the line isn't already in it. Tell the user which file you changed.
   Never change the git configuration itself. Never add the pattern to a
   repository's `.gitignore`: the user doesn't want repo ignore files touched
   for this (current decision). A `.code-workspace` file a repository already
   tracks stays tracked.

## Create or check out

One flow for both, by whether the branch exists. `<path>` is the worktree
path; refuse when it exists. If the branch is already checked out in another
worktree (git refuses), report that worktree's path and stop.

1. **The branch exists locally**
   (`git -C <main-root> show-ref --verify --quiet refs/heads/<branch>`):
   `<add> <path> <branch>`.
2. **Otherwise it may be on the remote.** Check
   `git -C <main-root> show-ref --verify --quiet refs/remotes/origin/<branch>`;
   if it isn't there, run `git -C <main-root> fetch --prune origin` once and
   check again (`--prune` so a stale remote-tracking branch isn't mistaken for
   a live one). If the fetch fails (offline, no `origin`, authentication),
   report its error and stop; never fall through to step 3. When the branch
   exists, create a local tracking branch:
   `<add> --track -b <branch> <path> origin/<branch>`.
3. **Otherwise create the branch** from `<base>`: the branch, tag or commit
   the user names; else the remote's default branch
   (`git -C <main-root> symbolic-ref --quiet --short refs/remotes/origin/HEAD`);
   when that is missing, `origin/main` if
   `git -C <main-root> rev-parse --verify --quiet origin/main` succeeds, else
   ask. A fetch creates `origin/HEAD` when it is missing but never updates it.
   Before creating, check the branch name as `/local.git-commit` does: no
   secrets, client or forbidden terms (it also names the folder), and the
   project's naming rules (never invent an ID that a human assigns). When the
   user gave a task, not a name, propose a name in the repo's style
   (`git branch -a`) and wait. Then:
   `<add> --no-track -b <branch> <path> <base>`; `--no-track` so a plain
   `git push` doesn't target the base branch.

Fetch only as in step 2 here and in **Delete**, never to refresh a branch that
already exists. When the repo has a `.gitmodules`, run
`git -C <path> submodule update --init --recursive` and report it; git won't
remove such a worktree without `--force`, so tell the user its removal is
theirs. Then rewrite the IDE file and give the **Report**.

## List

`git worktree list --porcelain`. For each entry: path, branch (`detached` when
there is none), `clean` or `dirty` from `git -C <path> status --porcelain`,
and `locked` or `prunable` as git says. Don't run `status` on a prunable entry
(its directory is gone). Mark a branch whose remote was deleted (see
**Delete**) as `remote branch deleted`. The main checkout is first, marked
main. Worktrees outside `<worktrees-root>/` are listed separately.

## Delete

Refuse the main checkout, and the worktree this session runs in
(`git rev-parse --show-toplevel`): its working directory would disappear. Tell
the user to remove that one from another session. A worktree may be deleted
only when:

- **the user explicitly asked** for it. "All of them" means the worktrees
  under `<worktrees-root>/`; others are removed only when named; or
- **its branch was deleted on the remote.** Only inside a list, delete or
  clean-up request, never as a side effect of create or check out. Run
  `git -C <main-root> fetch --prune origin`, then
  `git -C <main-root> for-each-ref --format='%(refname)|%(upstream)|%(upstream:track)' refs/heads/<branch>`
  and use only the line whose refname is exactly `refs/heads/<branch>`: a
  `[gone]` track qualifies. An empty `%(upstream)` (for example a branch made
  with `--no-track` and pushed without `-u`) can't be told apart from a branch
  never pushed, so ask.

Before removing, **tell the user that ignored and untracked content in the
worktree will be deleted with it** (`git worktree remove` does not prompt for
those). Point them at `git -C <path> status --porcelain --ignored` if they
want to inspect first. Stop and ask whether to keep a copy when anything that
isn't plainly generated would be lost, or when an ignored directory has its
own `.git` (a nested clone; show `git -C <dir> status -sb` and
`git -C <dir> log --oneline --branches --not --remotes`). Never read, print or
move a secret file.

- **A request that names the worktrees:** remind them about ignored/untracked
  content as above, then remove them.
- **A request that names none ("clean up", "delete all"):** list every
  candidate (path, branch, why: asked or remote deleted) and wait for
  approval; the approval covers only what was listed.

```bash
git -C <main-root> worktree remove <path>
```

- No `--force`. When git refuses (modified, staged or untracked files, a
  locked worktree, submodules), report its message, skip that worktree and
  carry on with the others; the user decides.
- Run it from the main root with `-C`. Tell the user that a terminal or
  editor window open in that directory now points at a deleted folder.
- Never delete the branch, never `rm -rf` a worktree, and run
  `git worktree prune` only when the user asks (after a directory was deleted
  by hand).
- Then rewrite the IDE file. Leave the empty `.worktrees` directory if it is
  empty.

## The IDE file

The IDE file is the only file this skill writes in the main checkout, and only
while it is ignored. When the repository tracks it
(`git -C <main-root> ls-files --error-unmatch <repo>.code-workspace` succeeds)
or un-ignores it, don't write it: tell the user and print the folder list
instead. Never stage or commit it.

After every create or check out, and every delete, rewrite it from
`git worktree list --porcelain`: skip `prunable` and `bare` entries; one
folder for the main checkout, named `<repo> (main checkout)`, then one per
other worktree, named by its path's base name and sorted by name, each with an
absolute `path`. Read the existing file first and replace only `folders`,
keeping its other keys (`settings`, `extensions`). The file may contain
comments (JSONC): change the `folders` array with the Edit tool instead of
re-serializing the file.

```json
{
  "folders": [
    { "name": "<repo> (main checkout)", "path": "<main-root>" },
    { "name": "<name>", "path": "<worktree path>" }
  ]
}
```

Don't open it. Print the commands for the user to run. Never run an editor
with `-n`, `--add`, `--remove` or `-r` unless the user asks: those change
their windows and can interrupt running tasks.

## Working in a worktree

- At the start of a task run `git rev-parse --show-toplevel` and
  `git worktree list`. That top-level directory is the only checkout you work
  in.
- Never edit, run or use `git` against the main checkout or another worktree,
  except this skill's own commands (`git -C <main-root>`, `git worktree ...`,
  the remote checks) and the IDE file. Work in a window whose only root is the
  worktree; in a multi-root window (the IDE file), check which root a path
  belongs to before editing.
- Commits, pushes and pull requests follow the project's gates, the same as in
  the main checkout (`/local.git-commit`, `/local.create-pr`).
- State outside the repository (work directories, container and image names,
  ports) is shared by every checkout. Before running the same job in two
  worktrees at once, give each its own (the project's variables) or run them
  one after the other.
- A container that runs git in a worktree needs the top level and the common
  dir mounted at their host paths:

  ```bash
  top="$(git rev-parse --show-toplevel)"
  common="$(git rev-parse --path-format=absolute --git-common-dir)"
  container run --rm -v "$top:$top" -v "$common:$common" -w "$top" <image>
  ```

  Never run `git gc` or `git worktree prune` inside it: the other worktrees'
  paths don't exist there.

## Report

For a create or check out: the path, the branch, which of the three cases
applied (and the base, in case 3), and the commands to run, in code blocks:
`cd <path>` (a session started from the worktree's root),
`code <path>` (a window whose only root is the worktree) and
`code <main-root>/<repo>.code-workspace` (to see every checkout). For a
delete: what was removed, what was skipped and why.

## Never

- Switch the main checkout's branch, reset it, edit its tracked files, or run
  `git gc` or `git worktree prune` on your own.
- Remove with `--force`, delete a branch, delete a directory by hand, or
  delete a worktree outside the two cases in **Delete**.
- Open or change the user's editor windows.
- Copy secrets or personal local settings into a worktree.
- Add `*.code-workspace` to a repository's `.gitignore`.

## Settings

The values this skill uses. Change them here only; the rest of the file refers
to them by name.

| Name | Value |
| --- | --- |
| `<worktrees-root>` | `<main-root>/.worktrees` (repo-relative; write absolute paths only when invoking git) |
| `<plans-dir>` | the harness's project plans directory under `<main-root>` (same as `/local.plan-create`) |
| `<name-length>` | `40`, the longest `<name>` |
| `<global-ignore-file>` | the file `git config --global --type=path --get core.excludesfile` names, if set; otherwise git's default global ignore file, `${XDG_CONFIG_HOME:-$HOME/.config}/git/ignore`, which git reads without any setting |
