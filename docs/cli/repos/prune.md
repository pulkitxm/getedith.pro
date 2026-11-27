# `ed repos prune`

[`ed repos`](./README.md)

[The `ed` command line](../README.md)

```bash
ed repos prune [--dry-run] [--yes] [--json]
```

Lists linked worktrees whose branch is merged into the default branch or whose upstream branch is gone. Without `--yes`, or with `--dry-run`, nothing changes. With `--yes`, each clean, unlocked stale worktree is removed with `git worktree remove`, and worktrees whose folder is already gone are cleaned up with `git worktree prune`. Worktrees with uncommitted files, a lock or an unfinished merge are kept and listed under `skipped`. Branches are never deleted and nothing is forced. JSON output reports `remove`, `prune`, `skipped`, `applied`, `changed` and, after `--yes`, `results`.
