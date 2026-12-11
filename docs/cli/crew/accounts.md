# `ed crew accounts`

Add the accounts each coding agent runs with, sign them in, and see their usage
limits.

```
ed crew accounts <subcommand> [options]
```

An agent can have several accounts, such as a work and a personal Claude
subscription. Each thread runs on one account, and you can move a thread to
another account when one reaches its limit. Each account keeps its own sign-in,
so two accounts of the same agent never share a login.

## Subcommands

| Command | What it does |
| --- | --- |
| `ls` | Every account, grouped by agent. `--provider <id>` lists one agent's accounts |
| `show <id>` | One account: agent, kind, plan, sign-in state and limits |
| `add` | Add an account |
| `rename <id> <name>` | Rename an account |
| `rm <id>` | Remove an account. Threads that used it keep their history. Needs `--yes` |
| `login <id>` | Sign an account in. `--method <id>` picks the sign-in method when the agent offers more than one |
| `logout <id>` | Sign an account out. Needs `--yes` |
| `test <id>` | Check that the account works and list its models |
| `default <provider> <id>` | Make this the account new threads of that agent use |
| `limits [<id>]` | Usage and reset times for one account, or all. `--refresh` asks the agent for fresh numbers |
| `import-agents` | Bring in the Claude accounts saved in the Agents extension, once |

## `add` options

| Name | What it does |
| --- | --- |
| `--provider <id>` | The agent, such as `claude` or `codex`. Required |
| `--kind profile\|token\|api-key\|cloud` | `profile`: sign in with your subscription. `token`: a setup token. `api-key`: an API key. `cloud`: a cloud provider account. Required unless you pass `--current-login` |
| `--name <name>` | The name Crew shows, such as `Work`. Required |
| `--from-stdin` | Read the token or key from stdin |
| `--current-login` | Use the login already on this Mac, from `~/.claude` for Claude Code or `~/.codex` for Codex. Takes no `--from-stdin`, and `--kind` only as `profile` |

With `--current-login`, the account uses that login as it is, so you do not
sign in again. Crew never signs out of it or deletes it: `rm` only removes the
account from Crew. Only Claude Code and Codex have a login to use, and `add`
exits with code 1 when that folder is missing.

Secrets are only read from stdin, never from the command line, and are never
printed again. Output shows the last 4 characters at most.

Without `--yes`, `rm` and `logout` only show what they would do.

## Signing in

`login` prints what the agent needs to finish signing in: a web address to
open, or a web address and a code to type there. It returns once the sign-in is
done or fails. Some agents can only sign in interactively; then `login` says so
and prints the command to run in a terminal.

## Examples

```
ed crew accounts ls --provider claude
ed crew accounts add --provider claude --kind profile --name Work
ed crew accounts add --provider codex --current-login --name "This Mac"
ed crew accounts login a_2
ed crew accounts add --provider codex --kind api-key --name CI --from-stdin < key.txt
ed crew accounts default claude a_2
ed crew accounts limits
```

## Where to go next

- [`ed crew providers`](./providers.md), the agents accounts belong to
- [`ed crew thread`](./thread.md), `launch --account` and `update --account`
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
