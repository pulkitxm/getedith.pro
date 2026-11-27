# `ed launchd show`

[`ed launchd`](./README.md)

[The `ed` command line](../README.md)

```bash
ed launchd show LABEL [--json]
```

Shows one launchd job and reads its live state with `launchctl print`, in your user domain for agents and in the system domain for daemons. The vendor is guessed from the app that contains the program, the Homebrew prefix, the code signature or the label, and the output says which. Does not change anything. An unknown label exits with a not found error.
