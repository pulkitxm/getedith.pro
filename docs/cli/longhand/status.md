# `ed longhand status`

Prints whether expansion is on, whether the keyboard is being watched, what
blocks it, and how many Bifrost keywords can expand. It is the default
subcommand, so `ed longhand` on its own runs it. Nothing is changed.

```
ed longhand status [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit JSON on stdout. |

```
$ ed longhand status
expanding 12 keywords
```

`--json` shape:

```json
{
  "active": true,
  "bifrost": "live",
  "block": null,
  "enabled": true,
  "excludedApps": ["com.example.chat"],
  "expanded": 3,
  "keywords": 12,
  "message": null
}
```

`block` is `inputMonitoring`, `accessibility` or `tapFailed` when expansion is
on but cannot run. `bifrost` is `live`, `waiting` or `missing`. `expanded`
counts expansions since Longhand started and is never stored.

## Where to go next

- [`ed longhand`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
