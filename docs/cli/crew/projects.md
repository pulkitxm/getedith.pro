# `ed crew projects`

List and manage the projects threads start in.

```
ed crew projects <subcommand> [options]
```

A project is a folder, usually a git repository, that Crew groups threads
under. New threads in a project start from its defaults: the agent, the account,
the mode, and whether to work in the project folder or a separate copy.

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | Every project with its folder. `--archived` includes archived projects |
| `show <id>` | One project and its defaults |
| `add <folder>` | Add a folder as a project. `--title <name>` names it and `--provider <id>` picks the agent new threads use |
| `clone <repository>` | Clone a git repository and add it as a project |
| `update <id>` | Rename, pin or archive a project, or change its defaults |
| `rm <id>` | Remove a project from Crew. The folder stays. Needs `--yes` |

## `clone` options

| Name | What it does |
| --- | --- |
| `--into <folder>` | The folder to clone into. Required for a git web address; an `owner/name` repository picks its own folder |
| `--branch <name>` | The branch to check out |
| `--title <name>` | The name Crew shows |

## `update` options

| Name | What it does |
| --- | --- |
| `--title <name>` | The name Crew shows |
| `--provider <id>` | The agent new threads use |
| `--model <id>` | The model new threads use |
| `--pinned true\|false` | Pin the project to the top, or unpin it |
| `--archived true\|false` | Archive the project, or bring it back |
| `--auto-pull true\|false` | Pull the latest changes before each new thread |
| `--edith-tools on\|off` | Give this project's threads Edith's tools, or not. Projects are `on` by default. While Crew's **Give threads Edith's tools** setting is off, no project gets them. Applies the next time an agent starts |

## `rm` options

| Name | What it does |
| --- | --- |
| `--force` | Remove it even when threads use it |
| `--yes` | Remove it. Without it, `rm` only shows what it would do |

## Examples

```
ed crew projects ls
ed crew projects add ~/code/app --title App
ed crew projects clone acme/website
ed crew projects clone https://git.example.test/acme/website.git --into ~/code/website
ed crew projects update app --provider codex --auto-pull true
ed crew projects update app --edith-tools off
ed crew projects rm app --yes
```

## Where to go next

- [`ed crew worktrees`](./worktrees.md), separate copies of a project
- [`ed crew thread`](./thread.md), `launch --project`
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
