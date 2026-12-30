# sefai

This repository currently contains the development workflow. Git and a POSIX shell
are sufficient. No application runtime has been selected.

## Start a task

Open the repository root in your coding assistant. Codex and Cursor can read
[AGENTS.md](AGENTS.md) directly. Claude Code imports it through CLAUDE.md and
GitHub Copilot instructions link to it. For other tools, include AGENTS.md in context.

Give the assistant a concrete goal, scope and acceptance test. For example:

> Improve the error when the Claude import is missing. Limit edits to scripts/check.
> Show the failure in a temporary checkout and verify the healthy checkout passes.

Run `./scripts/check` to validate instruction files and check staged and unstaged
diffs for whitespace errors. Stage new files to include them. Pass a base revision
such as `./scripts/check main` to also check committed changes against that revision.
GitHub Actions runs the same script on pushes and pull requests.

## Parallel work

From the primary checkout, create one worktree per concurrent task.
Replace `docs` with a unique task name for each agent.

```sh
git worktree add -b agent/docs .worktrees/docs HEAD
cd .worktrees/docs
./scripts/check
```

Open that directory as the agent's project root. Each worktree starts from the
current commit and excludes uncommitted edits. Worktrees share Git history and
are not security sandboxes. Keep credentials outside the repository.

After review and integration, return to the primary checkout and run
`git worktree remove .worktrees/docs` followed by `git branch -d agent/docs`.
