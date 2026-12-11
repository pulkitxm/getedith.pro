# `ed crew worktrees`

List, create and clean up the separate copies of a project that threads work
in.

```
ed crew worktrees <subcommand> [options]
```

A worktree is a separate checkout of a git repository on its own branch, so
two agents never edit the same files. Crew creates one when a thread starts in
**New worktree**, copies the files you choose (such as `.env` files) into it,
and can remove it once its branch is merged.

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | Every worktree Crew made. `--project <id>` lists one project's |
| `status <path>` | The branch, how far it is ahead of and behind its base, and its changed files |
| `create` | Create a worktree. `--project <id>` and `--branch <name>` are required; `--base <ref>` picks what it starts from |
| `rm <path>` | Remove a worktree. Its branch stays unless you pass `--delete-branch`. Needs `--yes` |
| `cleanup` | Remove the worktrees Crew made that are no longer needed, such as ones whose branch is merged. Needs `--yes` |
| `rename-branch <path> <name>` | Rename the worktree's branch |
| `cancel-setup <setup-id>` | Stop a worktree's setup that is still running. The id is in the worktree's setup events |

## `rm` options

| Name | What it does |
| --- | --- |
| `--force` | Remove it even with uncommitted changes |
| `--delete-branch` | Also delete its branch |
| `--yes` | Remove it. Without it, `rm` only shows what it would do |

## `cleanup` options

| Name | What it does |
| --- | --- |
| `--dry-run` | List what would go, without removing anything |
| `--yes` | Remove them. Without it, `cleanup` lists them like `--dry-run` |

## Examples

```
ed crew worktrees ls --project app
ed crew worktrees create --project app --branch crew/fix-login
ed crew worktrees status ~/code/app-worktrees/crew-fix-login
ed crew worktrees rm ~/code/app-worktrees/crew-fix-login --delete-branch --yes
ed crew worktrees cleanup --dry-run
```

## Where to go next

- [`ed crew projects`](./projects.md), the projects worktrees belong to
- [`ed crew thread`](./thread.md), `launch --worktree new`
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
