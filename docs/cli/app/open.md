# `ed app open`

Opens Edith's main window.

```
ed app open [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit JSON on stdout. |

`--json` shape:

```json
{
  "action": "open",
  "requested": true
}
```

Examples:

```
ed app open
ed app open --json
```

Edith shows its main window, starting first if it is not running. Closing
the window keeps Edith running in the menu bar, so this is the counterpart to
`ed app quit --yes`. Clicking Edith in the menu bar or opening it from
Applications does the same.

## Where to go next

- [`ed app`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
