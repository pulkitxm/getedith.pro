# `ed network totals`

[`ed network`](./README.md)

[The `ed` command line](../README.md)

```bash
ed network totals [--json]
```

Lists the bytes downloaded and uploaded on each day Network kept, newest first, with this session's total. Days start at local midnight. Network keeps the number of days set in Keep daily totals for (30 by default) in its data folder on this Mac. Does not change anything.

JSON output reports `session`, `sessionStartedAt`, `today`, `day` and `days`, each with `day`, `received` and `sent`.
