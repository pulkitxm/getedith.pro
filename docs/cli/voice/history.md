# `ed voice history`

[`ed voice`](./README.md)

[The `ed` command line](../README.md)

```bash
ed voice history [--limit N] [--json]
```

Lists the dictations kept on this Mac, newest first, up to `--limit` (50 by default, which is also the most that are kept). History is off until Keep the last 50 dictations is turned on in Voice Type settings, and turning it off deletes what was saved. JSON output has `enabled` and `entries`, each with `id`, `text`, `words`, `date` (ISO 8601), `locale`, `app` and `appID`.
