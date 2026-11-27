# `ed repos fetch`

[`ed repos`](./README.md)

[The `ed` command line](../README.md)

```bash
ed repos fetch PATH [--json]
ed repos fetch --all [--json]
```

Runs `git fetch --prune` for the repository that contains `PATH`, or for every repository with `--all`, a few at a time as set by Fetch at most in Repo Radar settings. SSH never prompts: a remote that needs a password fails instead of waiting. Only remote-tracking branches change, so ahead, behind and gone upstream counts are current afterwards. Pass exactly one of `PATH` or `--all`. JSON output reports `failed` and `results`, one per repository with `path`, `ok` and `message`.
