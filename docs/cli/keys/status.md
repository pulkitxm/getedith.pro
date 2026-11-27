# `ed keys status`

[`ed keys`](./README.md)

[The `ed` command line](../README.md)

```bash
ed keys status [--json]
```

Reports whether Hyper Key is on and running, what a Caps Lock tap and hold do, whether Accessibility and Input Monitoring are allowed, and how many shortcuts and remaps exist. `ed keys` with no subcommand runs it. JSON output has `enabled`, `active`, `listening`, `mappingApplied`, `tapAction`, `holdModifier`, `tapTimeout`, `accessibility`, `inputMonitoring`, `bindings`, `remaps` with their `conflicts`, `panic`, `failure` and `backgroundTesting`. Does not change anything.
