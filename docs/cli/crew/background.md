# `ed crew background`

Turn on, turn off and check the background agents that run every thread.

```
ed crew background [status]
ed crew background on|off|restart|repair
ed crew background env ls
ed crew background env set <name> <value>
ed crew background env unset <name>
```

Crew runs every thread through background agents. With them on, threads keep
running when you quit Edith, when Edith updates and after you log out and back
in. **Keep agents running after Edith quits** in Crew's settings, under
**Background**, is the same switch. It is on by default.
`ed crew background` runs `ed crew background status`.

## Subcommands

| Command | What it does |
| --- | --- |
| `status` | Whether background agents are on and running, and why not when they are not |
| `on` | Turn background agents on and start them |
| `off` | Turn them off. Running agents stop, and Crew can't start or run threads until you turn them back on. Needs `--yes` |
| `restart` | Restart the background agents. Needs `--yes` |
| `repair` | Fix background agents that are stopped, out of date or set up wrong |
| `env ls` | Environment variables every agent gets |
| `env set <name> <value>` | Add or change one |
| `env unset <name>` | Remove one. Needs `--yes` |

Without `--yes`, `off`, `restart` and `env unset` only show what they would do.

Agents read your shell's startup files, so most variables are already there.
Use `env set` for one that is not, such as a proxy address. New turns see a
change; running ones keep the value they started with. If the agents are not
running when you make the change, it applies the next time they start; when a
change could not be applied right away, the reply says to run
`ed crew background restart --yes`.

## Examples

```
ed crew background
ed crew background repair
ed crew background env set HTTPS_PROXY http://proxy.example.test:8080
ed crew background off --yes
```

## Where to go next

- [`ed crew engine`](./engine.md), version, logs and updates
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
