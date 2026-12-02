# `ed crew workflows`

Run and steer multi-step agent workflows.

```
ed crew workflows <subcommand> [options]
```

A workflow is a list of steps the agents engine runs in order and keeps across
restarts: send a message to a thread, wait for its turn, wait for a signal, sleep,
watch a pull request or call an engine method. Definitions are JSON; register
one, then start runs of it with a key so a repeated start returns the same run.
The group reads nothing until a subcommand runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew workflows ls` | List workflow runs, newest first. |
| `ed crew workflows show` | Show a run and the state of each step. |
| `ed crew workflows start` | Start a workflow run. |
| `ed crew workflows wait` | Wait until a run ends or needs a signal. |
| `ed crew workflows questions` | List runs waiting for a signal. |
| `ed crew workflows signal` | Wake a run that waits for a signal. |
| `ed crew workflows resume` | Continue a paused run. |
| `ed crew workflows cancel` | Cancel a run. |
| `ed crew workflows defs` | List registered workflow definitions. |
| `ed crew workflows def` | Show a workflow definition's steps and triggers. |
| `ed crew workflows register` | Register or replace a workflow definition. |
| `ed crew workflows unregister` | Delete a registered workflow definition. |
| `ed crew workflows hooks` | List the webhooks and timers that start workflows. |

## Examples

```
ed crew workflows register release.json
ed crew workflows start release --input '{"name":"v1.4"}' --key v1.4
ed crew workflows ls --status waiting
ed crew workflows signal run_01 approve '{"choice":"yes"}'
```

## Where to go next

- [`ed schedules`](./schedules.md), a single prompt on a timer or webhook
- [`ed thread`](./thread.md), the threads workflow steps talk to
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
