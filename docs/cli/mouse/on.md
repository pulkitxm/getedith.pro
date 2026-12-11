# `ed mouse on`

[`ed mouse`](./README.md)

[The `ed` command line](../README.md)

```bash
ed mouse on [--json]
```

Turns Mouse Tuner on. Wheel scrolling, button actions, the click filter and the other settings start once Accessibility and Input Monitoring are allowed; until then the mouse works as before. Pointer acceleration is turned off right away when that setting is on, after saving the exact previous value. JSON output has `action`, `changed` and `status`.
