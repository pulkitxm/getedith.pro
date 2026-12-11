# `ed crew`

Coding agents that work in threads and keep running after Edith quits. Start a
thread with a task, read what the agent did, answer its approvals and questions,
and pick up its changes, from the Crew page or from these commands.

Every command prints JSON, never opens a picker, a pager or a terminal session,
and returns within its own time limit. Commands that need the background agents
answer with exit code 69 when they cannot reach them.

## At a glance

| Command | What it does |
| --- | --- |
| `ed crew` | Runs `ed crew thread ls`, the default subcommand |
| `ed crew thread ...` | Start, read, answer, steer and organize threads |
| `ed crew providers ...` | The coding agents Crew can run, their models and installs |
| `ed crew accounts ...` | Accounts for each agent, sign-in and usage limits |
| `ed crew projects ...` | The folders threads start in |
| `ed crew worktrees ...` | Separate copies of a project for threads |
| `ed crew checkpoints ...` | Snapshots of your files around every agent turn |
| `ed crew background ...` | Turn on, turn off and check the background agents that run every thread |
| `ed crew engine ...` | Status, logs, restart and update of the background agents |
| `ed crew machines ...` | The computers threads can run on |

## Commands

- [`ed crew thread`](./thread.md)
- [`ed crew providers`](./providers.md)
- [`ed crew accounts`](./accounts.md)
- [`ed crew projects`](./projects.md)
- [`ed crew worktrees`](./worktrees.md)
- [`ed crew checkpoints`](./checkpoints.md)
- [`ed crew background`](./background.md)
- [`ed crew engine`](./engine.md)
- [`ed crew machines`](./machines.md)

## Exit codes

| Code | When |
| --- | --- |
| 0 | The command worked |
| 1 | The command failed, or the agent's run failed |
| 2 | The thread is waiting on you: an approval or a question |
| 3 | The time limit passed first. A timeout is not a failure; the thread keeps going |
| 64 | The command line was wrong: an unknown flag, a missing value or a missing id |
| 69 | The background agents are not reachable |

A machine that cannot be reached answers within 2 seconds with
`reachable: false` and the last list Crew saw from it, not an error.

## Notes

- Messages come from `--message`. For `thread launch`, `thread send` and
  `thread queue edit`, pass `--message -` to read the message from stdin
  instead. Only two other commands read stdin: `ed crew engine call --params -`
  reads the request's parameters, and `ed crew accounts add --from-stdin` reads
  a secret.
- Commands that change or remove something, such as `thread rm`,
  `worktrees rm` or `engine update`, only show what they would do. Add
  `--yes` to do it.
- Ids are the ones each group's `ls` prints.
- Turn Crew on in Library, or with `ed extensions enable crew`, so the
  commands and the sidebar item appear.

## Where to go next

- [`ed machines`](../machines/README.md) for the SSH machines Crew can use
- [`ed extensions`](../extensions/README.md) to turn Crew on
- [All `ed` commands](../README.md)
