# `ed mouse status`

[`ed mouse`](./README.md)

[The `ed` command line](../README.md)

```bash
ed mouse status [--json]
```

Reports whether Mouse Tuner is on and running, whether Accessibility and Input Monitoring are allowed, the scroll settings, the mouse scroll direction, whether pointer acceleration is off, connected mice, device profiles and apps left alone. `ed mouse` with no subcommand runs it. JSON output has `enabled`, `active`, `accessibility`, `inputMonitoring`, `smoothScroll`, `scrollSpeed`, `scrollResponse`, `linearScroll`, `linesPerNotch`, `verticalDirection`, `horizontalDirection`, `horizontalModifier`, `naturalScrolling`, `accelerationOff`, `accelerationApplied`, `backForward`, `buttons`, `gestureButton`, `gestureDistance`, `threeFingerMiddleClick`, `clickFilter`, `clickFilterWindow`, `devices`, `activeDevice`, `profiles`, `excludedApps`, `failure` and `backgroundTesting`. Does not change anything.
