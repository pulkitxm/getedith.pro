# `ed windows focus`

[`ed windows`](./README.md)

[The `ed` command line](../README.md)

```bash
ed windows focus ID [--json]
```

Raises the window with that id and activates its app. A minimised window is restored and a hidden app is shown again. Ids come from `ed windows ls`. An unknown id exits with a not found error, and focusing without Accessibility explains how to allow it. JSON output reports `action`, `focused` and `window`.
