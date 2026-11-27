# `ed repos`

`ed repos` is the command-line surface for the Repo Radar page under Developer. It finds every Git repository and linked worktree under the folders you added and reports what still needs you: uncommitted files, unpushed and unpulled commits, stashes, merges or rebases in progress, and worktrees whose branch is merged or gone upstream.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed repos ls`](./ls.md) | Lists every repository and worktree, optionally only dirty or stale ones. |
| [`ed repos status`](./status.md) | Shows one repository or worktree in detail. |
| [`ed repos fetch`](./fetch.md) | Runs `git fetch --prune` for one repository or all of them. |
| [`ed repos prune`](./prune.md) | Previews or removes clean stale worktrees. |

Every command reads repositories with the `git` command line, using fixed arguments, no shell, a timeout and `GIT_OPTIONAL_LOCKS=0`, so it never takes the index lock away from your editor. Only `fetch` touches the network. Nothing is ever forced: a worktree with uncommitted files is never removed, and merged branches are deleted with `git branch -d` from the page only after you confirm. Add folders on the Repo Radar page or with the `repoRadarRoots` setting.
