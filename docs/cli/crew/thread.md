# `ed crew thread`

Start, read, answer and organize agent threads.

```
ed crew thread <subcommand> [options]
```

A thread is one conversation with a coding agent about one task. The agent
keeps working when you close Edith, and every message, command, file change,
plan, approval request and question is kept in the thread. Messages you send
while the agent works wait in the thread's queue and go out one by one.
`ed crew` with no arguments runs `ed crew thread ls`.

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | List threads, newest activity first |
| `show <id>` | A thread's state, agent, account, model, project and latest items |
| `read <id>` | A page of the thread's items, the newest page first |
| `item <id> <item-id>` | One field of an item in full, such as a long command output, page by page |
| `launch` | Start a new thread with a first message |
| `send <id>` | Send a message to a thread |
| `wait <id>` | Wait until the thread is idle, needs you, or is done |
| `interrupt <id>` | Stop the turn the agent is working on and keep the thread |
| `stop <id>` | End the agent's session and keep the thread; the next message starts a new one. Needs `--yes` |
| `respond <id> <request-id>` | Answer an approval request or a question |
| `requests [<id>]` | Approvals and questions waiting on you, in one thread or all |
| `queue <verb> <id> [<run>]` | The messages waiting in a thread's queue. The verb is `ls`, `edit`, `rm` or `resume` |
| `fork <id>` | Copy a thread into a new one, whole or up to a run |
| `rollback <id>` | Undo a thread back to before a run, and its files with `--files`. Needs `--yes` |
| `compact <id>` | Summarize the thread's history so the agent has room to keep going |
| `update <id>` | Rename, pin or unpin a thread, or change its account or model |
| `archive <id>`, `unarchive <id>` | Move a thread out of the list, or back |
| `rm <id>` | Delete a thread. Needs `--yes` |
| `search <query>` | Search messages and work across threads |
| `transcript <id>` | Export the conversation as Markdown or JSON |
| `diff <id>` | The changes the thread made |
| `review <id>` | Ask an agent to review the thread's changes. The findings land in the thread |
| `delegate <id>` | Hand a task from a thread to a new child thread |
| `attempts <id>` | The tries behind each run, including retries |
| `import <verb>` | Find (`scan`) or bring in (`run`) past sessions started outside Crew. `run` needs `--yes` |

## `ls` options

| Name | What it does |
| --- | --- |
| `--project <id>` | Only threads in this project |
| `--machine <id>` | Only threads on this machine, or `local` for this Mac |
| `--status <status>` | Only threads with this status, such as `waiting` |
| `--archived` | List archived threads instead |
| `--limit <n>` | At most this many threads, from 1 to 1000, 100 by default |

## `read` options

| Name | Default | What it does |
| --- | --- | --- |
| `--before-seq <n>` | the newest items | Read the page that ends just before this item number |
| `--limit <n>` | 200 | Items per page, from 1 to 1000 |

The reply says whether older items are left. Pass the first item's `seq` as
`--before-seq` to read the page before it. Long fields, such as a command's
full output, are shortened in a page; `item` returns them in full.

## `item` options

| Name | Default | What it does |
| --- | --- | --- |
| `--field <name>` | `output` | The field to read |
| `--offset <bytes>` | the start | Where to start reading |
| `--limit <bytes>` | the whole field | How much to read |

## `launch` options

| Name | What it does |
| --- | --- |
| `--provider <id>` | The agent to run, such as `claude` or `codex`. Required |
| `--account <id>` | The account to use. Default: the agent's default account |
| `--model <id>` | The model. Default: the account's default model |
| `--effort <level>` | How hard the model thinks, where the agent offers it. Needs `--model` |
| `--permission <mode>` | What the agent may do without asking: `approval-required`, `auto-accept-edits`, `auto` or `full-access` |
| `--plan` | Ask for a plan before any change |
| `--project <id>` or `--cwd <folder>` | Where the thread works, one or the other. Default: the current folder |
| `--worktree new` or `--worktree <path>` | Work in a new or an existing separate copy of the project |
| `--machine <id>` | The machine to run on. Default: this Mac |
| `--title <text>` | The thread's title |
| `--attach <file>` | Attach a file or an image. Repeat for more |
| `--message <text>` | The first message. `--message -` reads it from stdin. Required |

## `send` options

| Name | What it does |
| --- | --- |
| `--message <text>` | The message. `--message -` reads it from stdin. Required |
| `--queue` | Wait until the current turn ends, even if the agent could take it now |
| `--steer` | Hand it to the agent during the current turn, where the agent supports it |
| `--attach <file>` | Attach a file or an image. Repeat for more |

Without `--queue` or `--steer`, a message to an idle thread starts a turn, and a
message to a working thread waits in the queue.

## `wait` options

| Name | Default | What it does |
| --- | --- | --- |
| `--for idle\|input\|done` | `idle` | `idle`: the turn ended. `input`: the thread needs an answer. `done`: the thread finished its work |
| `--timeout <seconds>` | 600 | Give up after this long with exit code 3, at most 1790. The thread keeps going |

`wait` exits 0 when the state is reached, 1 when the run failed, 2 when the
thread is waiting on you and 3 on timeout. With `--for input`, a thread that
waits on you exits 0.

## `respond` options

| Name | What it does |
| --- | --- |
| `--allow` | Allow the request once |
| `--deny` | Deny it |
| `--answer <text>` | Answer a question. For a form with a single field, fills in that field |
| `--field <name>=<value>` | Fill in one field of a form and send it. Repeat it for each field. The value is read as the form expects: `true` or `false` for a yes/no field, a number for a number field, a comma-separated list for a list field, and text otherwise |

Pass one of `--allow`, `--deny`, `--answer` or `--field`. Fields you leave out keep the form's defaults. `ed crew thread requests <id>` shows a form's fields.

## `queue` verbs

| Verb | What it does |
| --- | --- |
| `ls <id>` | The messages waiting in the queue |
| `edit <id> <run> --message <text>` | Change a waiting message. `--message -` reads the new text from stdin. Needs `--yes` |
| `rm <id> <run>` | Remove a waiting message. Needs `--yes` |
| `resume <id>` | Send the queue again after it paused |

## Other options

| Command | Options |
| --- | --- |
| `fork` | `--at <run>` copies the thread up to that run |
| `rollback` | `--to <run>` is required. `--files` also puts the files back the way they were before that run. Files that could not be put back are listed |
| `rm` | `--remove-worktree` also removes the thread's worktree |
| `update` | `--title <text>`, `--pin`, `--unpin`, `--account <id>`, `--model <id>` |
| `search` | `--limit <n>`, at most this many matches, 50 by default |
| `transcript` | `--format md\|json`, default `md` |
| `diff` | `--run <run>` for one run. `--scope turn\|uncommitted\|branch` picks the last turn, changes not committed yet, or the whole branch |
| `review` | `--scope turn\|uncommitted\|branch` is required: the last turn, changes not committed yet, or the whole branch. `--agent <id>` and `--account <id>` pick the reviewer. Default: the thread's own agent and account |
| `delegate` | `--message <text>` is required. `--provider <id>`, `--model <id>` and `--title <text>` set up the child thread |
| `attempts` | `--run <run>` for one run |
| `import` | `--provider <id>` and `--path <folder>` narrow what `scan` finds and what `run` brings in |

## Reviews

`review` starts a separate reviewer thread and returns its id. The reviewer
only reads: it cannot change files, and an agent that cannot be held to that
asks before each change. Follow it with
`ed crew thread wait <reviewer-id>`. When it finishes, the reviewed thread gets
an item with the findings, each with its file, lines, how serious it is and
what it says, and `ed crew thread read` shows them. When the scope has no
changes, or a `branch` review finds no base branch, `review` exits with code 1
and says so.

## Changes that need `--yes`

`stop`, `rm`, `rollback`, `queue edit`, `queue rm` and `import run` only show
what they would do. Add `--yes` to do it.

## Examples

```
ed crew thread ls --status waiting
ed crew thread launch --provider codex --project app --worktree new --message "fix the failing login test"
ed crew thread send t_42 --message "now add a test"
ed crew thread wait t_42 --for idle --timeout 600
ed crew thread requests
ed crew thread respond t_42 r_7 --allow
ed crew thread respond t_42 r_8 --field database=postgres --field seed=false
ed crew thread diff t_42 --scope branch
ed crew thread review t_42 --scope uncommitted
ed crew thread rm t_42 --yes
echo "summarize what changed today" | ed crew thread send t_42 --message -
```

## Where to go next

- [`ed crew checkpoints`](./checkpoints.md), the file snapshots taken around each turn
- [`ed crew providers`](./providers.md) and [`ed crew accounts`](./accounts.md), the agents threads run with
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
