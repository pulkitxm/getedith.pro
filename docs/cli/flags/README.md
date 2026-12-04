# `ed flags`

`ed flags beta` shows whether this Mac is in the Edith beta, and joins or
leaves it. A Mac in the beta gets extensions and features that are still being
tried out. They show a **Beta** badge in Library and can change or stop working
between releases.

```
ed flags beta [on|off] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `on` | word | | Join the beta on this Mac. |
| `off` | word | | Leave the beta on this Mac. |
| `--json` | flag | off | Emit JSON on stdout. |

With no word, the command only reports. Joining and leaving need the Mac to be
online, and Edith applies the change at once, without a restart. The same switch
is **Join the beta** in **Settings > General**.

Plain output is one line:

- `this Mac is in the beta`
- `this Mac is not in the beta`
- `this Mac is not in the beta. The beta is not taking new members right now.`
- `the beta is not running right now`

`--json` shape:

```json
{
  "availability": "member",
  "member": true,
  "program": true,
  "signups": true
}
```

`availability` is `member`, `open` (you can join), `closed` (the beta is not
taking new members) or `hidden` (the beta is not running). `program` is whether
the beta is running and `signups` whether it takes new members.

When you leave, beta-only extensions stop on this Mac. They stay in your list of
enabled extensions, so they start again if you rejoin.

Examples:

```
ed flags beta
ed flags beta on
ed flags beta off --json
```

## Exit codes

| Code | When this group produces it |
| --- | --- |
| 0 | The beta state printed or the change was applied. |
| 1 | Joining or leaving failed, for example because the beta is not taking new members or the Mac is offline. |
| 2 | An unknown word or flag. |

## Where to go next

- [`ed extensions`](../extensions/README.md), which shows each extension's state
- [All `ed` commands](../README.md)
