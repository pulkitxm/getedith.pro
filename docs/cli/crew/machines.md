# `ed crew machines`

List the computers threads can run on and set Crew up on them.

```
ed crew machines <subcommand> [options]
```

Threads can run on this Mac, on the macOS and Linux machines you added in
Machines, on virtual machines on this Mac, and in Docker containers. A thread
stays on the machine it started on, and Crew never falls back to this Mac when a
machine cannot be reached. Crew is never set up on a machine without you asking.

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | Every machine with its kind, status and whether Crew is set up there |
| `show <id>` | One machine and its version of Crew |
| `sync` | Read the machine list from Machines again now |
| `prepare <id>` | Set Crew up on a machine, or update it there |
| `add container <name>` | Add a Docker container as a machine. `--host <machine>` for a container on another machine |
| `rm <id>` | Remove a container or virtual machine from the list. Needs `--yes` |

Machines you added in the Machines extension appear here on their own, and
virtual machines on this Mac are found on their own. A machine you remove in
Machines leaves this list right away, and a machine with its own SSH port keeps
that port. A machine that cannot be reached shows `reachable: false` and when
it was last seen.

## Examples

```
ed crew machines ls
ed crew machines prepare build-box
ed crew machines add container dev --host build-box
ed crew thread launch --provider claude --machine build-box --cwd /srv/app --message "run the slow test suite"
```

## Where to go next

- [`ed machines`](../machines/README.md), add and manage SSH machines
- [`ed crew thread`](./thread.md), `launch --machine`
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
