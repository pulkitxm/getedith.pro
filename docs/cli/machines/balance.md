# `ed machines balance`

Choose how often new agent threads go to each machine.

```
ed machines balance <subcommand> [options]
```

`ed crew thread launch --machine auto` starts a thread on the machine with the
most free CPU and memory among those that have the project. Each machine starts
at `normal`; `prefer` favors it while it has room, `less` gives it a smaller
share and `manual` leaves it out of automatic choices. A machine whose CPU is 95%
busy or that has 5% of its memory left is skipped. These are preferences, not
fixed shares. `ed machines balance` with no subcommand runs `ls`.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed machines balance ls` | List each machine's balancing preference. |
| `ed machines balance set` | Set a machine's balancing preference. |
| `ed machines balance check` | Read every machine's load and show which one wins. |

## Examples

```
ed machines balance
ed machines balance set box prefer
ed machines balance check
```

## Where to go next

- [`ed crew thread`](../crew/thread.md), launch threads with `--machine auto`
- [`ed machines routes`](./routes.md), reach one machine over several addresses
- [`ed machines`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
