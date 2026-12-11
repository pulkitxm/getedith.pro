# `ed mouse exclude`

[`ed mouse`](./README.md)

[The `ed` command line](../README.md)

```bash
ed mouse exclude BUNDLE_ID [--json]
```

Leaves the mouse exactly as macOS sets it while the app is in front. Bundle identifiers match without regard to case, and one ending in `.*` covers every app with that prefix. A name that is not a bundle identifier exits with a usage error. JSON output has `action`, `added`, `app` and `status`.
