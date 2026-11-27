# `ed windows recent`

[`ed windows`](./README.md)

[The `ed` command line](../README.md)

```bash
ed windows recent [--limit N] [--json]
```

Shows the windows you used most recently, newest first, up to `--limit` (1 to 100, default 10). Before Window Switcher has seen you switch, the on-screen front-to-back order is used and `tracked` is false. JSON output reports `tracked` and `windows`, with the same fields as `ls`.
