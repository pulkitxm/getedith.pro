# `ed machines routes`

Reach one machine over several addresses, such as LAN, Tailscale and VPN.

```
ed machines routes <subcommand> [options]
```

A machine's host is its first route. Extra routes are other addresses of the same
machine. Edith connects over the first route that answers, so put the fastest
first. While connected over a later route it checks the earlier ones again after
a minute and after the Mac wakes, and uses the first that answers for the next
connection. Host keys are checked against the machine's own host on every route.
The group reads nothing until a subcommand runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed machines routes ls` | List a machine's routes in the order Edith tries them. |
| `ed machines routes add` | Add another address of a machine. |
| `ed machines routes rm` | Remove a route from a machine. |
| `ed machines routes move` | Change the order Edith tries a machine's routes in. |
| `ed machines routes check` | Check which of a machine's routes answer now. |

## Examples

```
ed machines routes ls box
ed machines routes add box 192.168.1.20 --first
ed machines routes check box
```

## Where to go next

- [`ed machines balance`](./balance.md), how new threads pick a machine
- [`ed machines`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
