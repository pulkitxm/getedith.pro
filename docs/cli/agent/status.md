# `ed agent status`

Read the live state of the matching app's background services.

```
ed agent status [--json]
```

The table includes state, build, process id, uptime, resident memory, CPU share,
subscriber count, store path, and schema version. The process ID is Edith's own.
JSON also includes the service protocol version.

It exits 4 when Edith or its background services are unavailable.

## Where to go next

- [`ed agent jobs`](./jobs.md), for what it is running
- [`ed agent`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
