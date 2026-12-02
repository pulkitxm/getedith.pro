# `ed crew checkpoints`

List, compare and restore the snapshots agents take of your files.

```
ed crew checkpoints <subcommand> [options]
```

The agents engine snapshots a repository before and after every agent turn, so
you can see what a turn changed and put files back. Snapshots live in hidden git
refs and never touch your branches. The group reads nothing until a subcommand
runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew checkpoints ls` | List checkpoints, newest first. |
| `ed crew checkpoints show` | Show one checkpoint and the files it changed. |
| `ed crew checkpoints diff` | Show what changed after a checkpoint. |
| `ed crew checkpoints create` | Take a checkpoint now. |
| `ed crew checkpoints restore` | Put files back the way a checkpoint had them. |
| `ed crew checkpoints rm` | Delete checkpoints. |
| `ed crew checkpoints prune` | Delete all but the newest checkpoints. |

## Examples

```
ed crew checkpoints ls --cwd ~/code/app
ed crew checkpoints diff cp_01 --stat
ed crew checkpoints restore cp_01
```

## Where to go next

- [`ed thread`](./thread.md), the threads whose turns take these snapshots
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
