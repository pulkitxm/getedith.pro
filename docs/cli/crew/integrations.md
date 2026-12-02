# `ed crew integrations`

Install the hooks that let agents report their state to the engine.

```
ed crew integrations <subcommand> [options]
```

Each agent CLI that supports hooks or plugins can tell the agents engine when it
starts working, finishes or waits for you, which is faster and more exact than
reading the screen. These commands install, update and remove those hooks on
this Mac or on a machine. The group reads nothing until a subcommand runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew integrations ls` | Show which agents have engine hooks and whether they are current. |
| `ed crew integrations install` | Install or update engine hooks for agents. |
| `ed crew integrations uninstall` | Remove engine hooks from agents. |
| `ed crew integrations repair` | Update every outdated or broken engine hook. |

## Examples

```
ed crew integrations ls
ed crew integrations install claude codex
ed crew integrations repair --machine box
```

## Where to go next

- [`ed providers`](./providers.md), which agent CLIs are installed
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
