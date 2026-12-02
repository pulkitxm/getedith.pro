# `ed crew local`

Turn the local environment on or off, to use this Mac only as a remote.

```
ed crew local <subcommand> [options]
```

With the local environment off, Edith starts no agents engine, agents or
terminals on this Mac and works only with your machines. Saved machines,
projects and history are kept. An engine that is already running on this Mac,
such as a background session, is still shown and used. `ed crew local` with
no subcommand runs `status`.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew local status` | Show whether the local environment is on. |
| `ed crew local on` | Let agents and terminals start on this Mac again. |
| `ed crew local off` | Stop starting agents and terminals on this Mac. |

## Examples

```
ed crew local
ed crew local off
ed crew local on
```

## Where to go next

- [`ed machines balance`](../machines/balance.md), how new threads pick a machine
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
