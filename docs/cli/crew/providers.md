# `ed crew providers`

See which agents threads can use, sign in and list their models.

```
ed crew providers <subcommand> [options]
```

Providers are the agent CLIs the agents engine runs threads with, such as Claude
Code or Codex. Each one reports whether it is installed, its version and whether
a newer one is out, and whether you are signed in. The group reads nothing until
a subcommand runs.

## Subcommands

| Command | What it does |
| --- | --- |
| `ed crew providers ls` | List providers with their version and sign-in state. |
| `ed crew providers show` | Show one provider's version, account and features. |
| `ed crew providers models` | List the models a provider offers. |
| `ed crew providers login` | Sign in to a provider. |
| `ed crew providers logout` | Sign out of a provider. |

## Examples

```
ed crew providers ls
ed crew providers models codex
ed crew providers login claude --wait
```

## Where to go next

- [`ed thread`](./thread.md), start a thread with a provider
- [`ed integrations`](./integrations.md), the state hooks each provider can install
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
