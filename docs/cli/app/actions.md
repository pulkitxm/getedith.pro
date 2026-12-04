# `ed app actions`

Lists Edith's one-shot actions and whether this copy of Edith can run each one.

```
ed app actions [--json]
```

`ls` is an alias, and `actions` is the group's default subcommand, so
`ed app actions`, `ed app ls` and a bare `ed app` all print the same table.

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit JSON on stdout. |

`--json` is a top-level array with one object per action, in the order of the
table below. The first two entries:

```json
[
  {
    "action": "test-notification",
    "available": true,
    "needs": "app",
    "summary": "Send a test notification."
  },
  {
    "action": "open",
    "available": true,
    "needs": "app",
    "summary": "Open the Edith panel."
  }
]
```

`needs` is always `app`. `available` is `false` for an action this copy of Edith
does not provide; running that action exits 4.

Examples:

```
ed app actions
ed app ls --json
ed app
```

```
$ ed app actions
ACTION             NEEDS  STATE  WHAT
test-notification  app    ready  Send a test notification.
open               app    ready  Open the Edith panel.
quit               app    ready  Close Edith windows.
check-updates      app    ready  Check for an Edith update.
rollback           app    ready  Go back to the previous Edith version.
reveal             app    ready  Reveal an Edith section.
snapshot           app    ready  Capture Edith windows as images.
notch              app    ready  Show, open or close the notch.
desktop            app    ready  Place, move and remove desktop widgets.
```

The human table writes `STATE` as `ready` or `unavailable`. The command changes
nothing.

## Where to go next

- [`ed app`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
