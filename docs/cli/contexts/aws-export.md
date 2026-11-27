# `ed contexts aws export`

[`ed contexts`](./README.md)

[The `ed` command line](../README.md)

```bash
ed contexts aws export PROFILE [--json]
```

Prints `export AWS_PROFILE=PROFILE` for a profile from the AWS config file. A running shell keeps its own `AWS_PROFILE`, so Edith cannot switch it; run the printed line, or `eval "$(ed contexts aws export PROFILE)"`, in the shell you want to change. Profile names come from `~/.aws/config` only; the credentials file is never read. JSON output has `profile`, `line` and `guarded`.
