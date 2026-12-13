# GitHub via `gh`

> Tool reference for `local.create-pr`. Implements the host-specific tasks
> named in that skill. Use only when the remote is GitHub (or the project
> names `gh`).

Requires the GitHub CLI (`gh`), authenticated for the destination repo.

## Remote and destination

```bash
gh repo view --json nameWithOwner
```

Use the result as `<owner>/<repo>`. Treat that as the only allowed PR
destination unless the user and the project's rules say otherwise.

## Default branch

Prefer:

```bash
git symbolic-ref --short refs/remotes/origin/HEAD
```

If that fails, `gh repo view --json defaultBranchRef` and use
`.defaultBranchRef.name`.

## Existing PR

```bash
gh pr view
```

- Exit 0 with a PR for the current branch → follow **Existing pull request**
  in the skill.
- No PR for this branch → follow **Create**.

## Recent PR style

```bash
gh pr list --state merged --limit 3
gh pr view <n> --json body
```

Use those bodies (and titles from the list) to match tone and section shape
before falling back to the skill's default body template.

## Create draft PR

After `git push -u origin <branch>`:

```bash
gh pr create --draft --base <default> --title "<title>" --body-file <body-file>
```

Mark ready only when the user asks, with approval:

```bash
gh pr ready
```

## Update PR body

Read the current PR:

```bash
gh pr view --json number,url,body,commits
```

Edit with approval:

```bash
gh pr edit --body-file <body-file>
```

If that fails, write the new body to a file and use the API instead:

```bash
gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -F body=@<body-file>
```

For example, some tokens lack the `read:org` scope that `gh pr edit` needs.

## Report fields

From `gh pr view --json url,commits` (and the local
`git log --format='%h %s' origin/<default>..HEAD` list): return the URL and
each commit as `<hash> <subject>`.
