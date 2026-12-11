# `ed app diagnostics`

Reads live diagnostics from the running Edith app.

```
ed app diagnostics [--json]
```

The plain table includes app identity, process ID, formatted uptime, idle
wakeups, core service state, and bundle path. JSON is an object with `info`, `pid`,
`uptimeSeconds`, `uptime`, `idleWakeups`, `agent`, and `extensions`; `info` has the same shape as
[`ed app info`](./info.md).

`extensions` lists the identifiers of active extensions. **Settings > About >
Diagnostics** shows the same picture in the app.

## Where to go next

- [`ed app`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
