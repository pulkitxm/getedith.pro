# `ed crew checkpoints`

List, compare and restore the snapshots Crew takes of your files.

```
ed crew checkpoints <subcommand> [options]
```

Crew snapshots a git repository before and after every agent turn, so you can
see what a turn changed and put files back. Snapshots never touch your branches
or your commit history.

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | The checkpoints of the repository in a folder, newest first. `--cwd <folder>` picks it; default: the current folder |
| `show <id>` | One checkpoint and the files it changed |
| `diff <id> [<to>]` | What changed between a checkpoint and another one, or the folder as it is now |
| `create` | Take a checkpoint now. `--cwd <folder>` picks the folder and `--label <text>` names it |
| `restore <id>` | Put files back the way a checkpoint had them. `--force` restores over uncommitted changes. Needs `--yes` |
| `rm <id>` | Delete a checkpoint. Needs `--yes` |
| `prune --keep <n>` | Delete all but the newest `n` checkpoints of each folder. Needs `--yes` |

Without `--yes`, `restore`, `rm` and `prune` only show what they would do.
`restore` lists the files it could not put back and then exits 1.

To undo a thread's turn together with its conversation, use
`ed crew thread rollback <id> --to <run> --files --yes` instead.

## Examples

```
ed crew checkpoints ls --cwd ~/code/app
ed crew checkpoints diff cp_12
ed crew checkpoints restore cp_12 --yes
ed crew checkpoints prune --keep 50 --yes
```

## Where to go next

- [`ed crew thread`](./thread.md), the threads whose turns take these snapshots
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
