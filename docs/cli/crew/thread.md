# `ed crew thread`

Start, read and steer structured agent threads.

```
ed crew thread <subcommand> [options]
```

Threads are agent conversations the agents engine runs through the agent's own
protocol instead of a terminal, so their messages, plans, commands and approval
requests can be read and answered one by one. Messages sent while the agent
works wait in the thread's queue (`ed crew thread queue`) and start one by one.
The group reads nothing until a subcommand runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew thread ls` | List agent threads. |
| `ed crew thread launch` | Start a new agent thread with a first message. |
| `ed crew thread read` | Read a thread's messages and work. |
| `ed crew thread wait` | Wait until a thread reaches a status. |
| `ed crew thread show` | Show a thread's state and its latest messages. |
| `ed crew thread send` | Send a message to a thread. |
| `ed crew thread interrupt` | Interrupt the turn a thread is working on. |
| `ed crew thread respond` | Answer an approval request or a question. |
| `ed crew thread stop` | End a thread's agent session and keep the thread. |
| `ed crew thread search` | Search messages and work across threads. |
| `ed crew thread update` | Rename, organize or reconfigure a thread. |
| `ed crew thread queue ls` | List the messages waiting in a thread. |
| `ed crew thread queue edit` | Change, move, remove or start a queued message. |
| `ed crew thread queue resume` | Start a held queue again. |
| `ed crew thread requests` | List approvals and questions waiting for you. |
| `ed crew thread fork` | Copy a thread into a new one. |
| `ed crew thread rollback` | Undo a thread back to before a run. |
| `ed crew thread compact` | Summarize a thread's history to free context. |
| `ed crew thread rm` | Delete a thread. |
| `ed crew thread projects` | List the projects threads can start in. |
| `ed crew thread settle` | Mark a thread as done, or active again. |
| `ed crew thread snooze` | Hide a thread until a time, or wake it. |
| `ed crew thread unread` | Mark a thread unread, or read. |
| `ed crew thread transcript` | Export a thread's conversation. |
| `ed crew thread delegate` | Hand a task from a thread to a new child thread. |
| `ed crew thread merge-back` | Bring what a forked thread learned back. |
| `ed crew thread storage` | Show the space threads use. |
| `ed crew thread reclaim` | Compact the thread database and drop unused files. |
| `ed crew thread family` | Show the forks and delegated threads around a thread. |
| `ed crew thread attempts` | List the tries behind a thread's runs. |
| `ed crew thread handoffs` | List the context a thread was handed. |
| `ed crew thread item` | Show one message or piece of work from a thread. |
| `ed crew thread titles` | Print the titles of several threads at once. |
| `ed crew thread scopes` | List the checkpoint scopes behind a thread's runs. |
| `ed crew thread output` | Hand in the structured result a thread's run was asked for. |
| `ed crew thread prepared` | Show or retry the workspace a run is waiting for. |
| `ed crew thread detach` | Let go of a thread's agent session so the next message starts fresh. |

## Examples

```
ed crew thread ls
ed crew thread launch . --provider codex -- fix the failing login test
ed crew thread send th_01 "now add a test" --wait
ed crew thread show th_01
ed crew thread queue ls th_01
ed crew thread queue edit th_01 run_04 --start-now
```

## Where to go next

- [`ed checkpoints`](./checkpoints.md), the file snapshots taken around each turn
- [`ed providers`](./providers.md), the agent CLIs threads run with
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
