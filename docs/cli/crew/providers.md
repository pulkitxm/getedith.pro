# `ed crew providers`

See which coding agents Crew can run, install one, list its models, and add
your own.

```
ed crew providers <subcommand> [options]
```

A provider is a coding agent such as Claude Code, Codex, OpenCode or Cursor,
or any agent that speaks the Agent Client Protocol. Each one reports whether it
is installed, its version, what it can do, and the accounts you added for it.
Sign-in belongs to an account, not to the provider: see
[`ed crew accounts`](./accounts.md).

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | Every provider with its version, install state and accounts |
| `show <id>` | One provider: version, accounts and what it supports, such as images, plans or steering |
| `models <id>` | The models the provider offers. `--account <id>` lists the models that account can use |
| `install <id>` | Install an agent Crew knows how to install. Needs `--yes` |
| `custom <verb> [<id>]` | Agents you added yourself. The verb is `ls`, `add` or `rm` |

## `custom` verbs

| Verb | What it does |
| --- | --- |
| `ls` | The agents you added |
| `add <id>` | Add your own agent under a short id. Needs `--yes` |
| `rm <id>` | Remove an agent you added. Needs `--yes` |

## `custom add` options

| Name | What it does |
| --- | --- |
| `--command <path>` | The program to run, best given as a full path. A relative path is read from the folder you run the command in. Required |
| `--label <name>` | The name Crew shows. Default: the id |
| `--arg <arg>` | An argument for the program. Repeat for more. Write one that starts with `-` as `--arg=--acp` |
| `--env KEY=VALUE` | An environment variable for the agent. Repeat for more |

The agent has to speak the Agent Client Protocol. Without `--yes`, `install`,
`custom add` and `custom rm` only show what they would do.

## Examples

```
ed crew providers ls
ed crew providers models claude --account work
ed crew providers install opencode --yes
ed crew providers custom add my-agent --command /usr/local/bin/my-agent --arg=--acp --yes
```

## Where to go next

- [`ed crew accounts`](./accounts.md), sign in and limits for each agent
- [`ed crew thread`](./thread.md), start a thread with a provider
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
