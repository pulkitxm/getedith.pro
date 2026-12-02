# `ed crew schedules`

Send agents a prompt on a timer or when a webhook arrives.

```
ed crew schedules <subcommand> [options]
```

A schedule sends a prompt to an agent on an interval, at a time of day, once, or
when a webhook is delivered, in a new thread each time or in one thread. The
agents engine keeps schedules running after Edith quits. The group reads nothing
until a subcommand runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew schedules ls` | List schedules. |
| `ed crew schedules show` | Show a schedule's trigger, agent and last run. |
| `ed crew schedules add` | Create a schedule. |
| `ed crew schedules update` | Change a schedule. |
| `ed crew schedules enable` | Turn a schedule on. |
| `ed crew schedules disable` | Turn a schedule off. |
| `ed crew schedules run` | Send a schedule's prompt now. |
| `ed crew schedules rm` | Delete a schedule. |
| `ed crew schedules rotate` | Give a webhook schedule a new secret path. |
| `ed crew schedules deliveries` | List the webhook deliveries a schedule received. |

## Examples

```
ed crew schedules ls
ed crew schedules add "Nightly review" --prompt "Review today's commits" --at 22:00
ed crew schedules add Triage --prompt "Triage {{body.issue.title}}" --webhook
ed crew schedules run sch_01
```

## Where to go next

- [`ed workflows`](./workflows.md), multi-step runs instead of a single prompt
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
