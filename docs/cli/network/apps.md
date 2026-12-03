# `ed network apps`

[`ed network`](./README.md)

[The `ed` command line](../README.md)

```bash
ed network apps [--limit N] [--json]
```

Lists the apps sending or receiving data, busiest first, with their current download and upload speed and the bytes counted this session and today. Counts come from the built-in `nettop` tool every few seconds (Check apps every, in Network settings) and stay on this Mac. Processes with the same name, such as browser helpers, are added together. `--limit` takes 1 to 500 and defaults to 15. Does not change anything.

JSON output reports `tracking`, `available`, `message`, `updatedAt` and `apps`, each with `name`, `processes`, `downloadBytesPerSecond`, `uploadBytesPerSecond`, `session` and `today`.
