# `ed crew engine`

See the state of the background agents, read their log, restart or update
them, and see how much space threads use.

```
ed crew engine [status]
ed crew engine logs [--lines <n>]
ed crew engine restart
ed crew engine update [--machine <id>]
ed crew engine call <method> [--params <json>] [--timeout <seconds>]
ed crew engine storage
ed crew engine reclaim
```

`ed crew engine` runs `ed crew engine status`. It answers within a second and
never opens a terminal session or a picker.

Without `--yes`, `restart`, `update` and `reclaim` only show what they would do.

## Subcommands

| Command | What it does |
| --- | --- |
| `status` | Version, whether it is running, whether an update is waiting, and whether it runs in the background |
| `logs` | The last lines of the log. `--lines <n>` sets how many, 200 by default. Works while the agents are stopped |
| `restart` | Restart the background agents. Needs `--yes` |
| `update` | Install the version that came with Crew. `--machine <id>` updates one machine instead of this Mac. Needs `--yes` |
| `call <method>` | Send one request and print the reply, for scripts and troubleshooting |
| `storage` | The space threads, attachments and checkpoints use |
| `reclaim` | Free space: drop files no thread uses any more and compact the thread history. Needs `--yes` |

## `call` options

| Name | What it does |
| --- | --- |
| `--params <json>` | The request's parameters as JSON. `--params -` reads them from stdin |
| `--timeout <seconds>` | Give up after this long with exit code 3, at most 600 |
| `--yes` | Send a request that changes or deletes something. Without it, such a request is only shown |

Requests that only read, such as `ping` or `thread.list`, run right away.
Requests that change or delete something, such as removing a thread, only
show what they would send until you add `--yes`. `call` refuses `server.*`
requests other than `server.status` and `server.schema`; use
`ed crew engine restart` and `ed crew engine update` instead.

## Examples

```
ed crew engine
ed crew engine logs --lines 50
ed crew engine update --yes
ed crew engine call ping
ed crew engine storage
```

## Where to go next

- [`ed crew background`](./background.md), turn on, turn off and check the background agents that run every thread
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
