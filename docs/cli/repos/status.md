# `ed repos status`

[`ed repos`](./README.md)

[The `ed` command line](../README.md)

```bash
ed repos status PATH [--json]
```

Shows the repository or worktree that contains `PATH`: its branch and upstream, how many commits are ahead and behind, staged, unstaged and untracked files, stashes, the age of the last commit, any merge, rebase, cherry-pick, revert or bisect in progress, and large build folders. A relative path is read from the folder you ran `ed` in. The path must be under a folder Repo Radar scans; otherwise the command exits with a not found error. Never fetches. JSON output is one repository in the shape `ls` uses.
