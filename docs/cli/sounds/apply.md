# `ed sounds apply`

[`ed sounds`](./README.md)

[The `ed` command line](../README.md)

```bash
ed sounds apply ID [--json]
```

Turns sounds on with that pack. With the alert sound theme on, the pack's alert is written to `~/Library/Sounds` and becomes the macOS alert sound; the previous one is saved and put back by `off`. An unknown id exits with a not found error. JSON output reports `action`, `changed` and `status`.
