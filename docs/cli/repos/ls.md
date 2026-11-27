# `ed repos ls`

[`ed repos`](./README.md)

[The `ed` command line](../README.md)

```bash
ed repos ls [--dirty] [--stale] [--json]
```

Scans the folders you added, to the search depth in Repo Radar settings, skipping dependency and build folders such as `node_modules` and `.build`, and lists each repository followed by its linked worktrees. `--dirty` keeps only checkouts with staged, unstaged, untracked or conflicted files. `--stale` keeps only linked worktrees whose branch is merged into the default branch or whose upstream branch is gone. Reads local state only and never fetches.

JSON output has `roots`, `missingRoots` and `repositories`. Each repository reports `path`, `name`, `repository`, `root`, `linked`, `branch`, `head`, `detached`, `upstream`, `upstreamGone`, `ahead`, `behind`, `staged`, `unstaged`, `untracked`, `conflicts`, `dirty`, `stashes`, `lastCommit`, `lastSubject`, `operation`, `merged`, `stale`, `missing`, `locked`, `largeFolders` (`path`, `bytes`, `approximate`), `mergedBranches` and `error`.
