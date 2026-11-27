# `ed launchd logs`

[`ed launchd`](./README.md)

[The `ed` command line](../README.md)

```bash
ed launchd logs LABEL [--stderr] [--lines N] [--json]
```

Prints the last lines the job wrote to its `StandardOutPath`, or to its `StandardErrorPath` with `--stderr`. `--lines` is between 1 and 1000 and defaults to the Log lines setting. A job without a log file, a log that does not exist yet or one Edith cannot read is reported in `problem`. Does not change anything.
