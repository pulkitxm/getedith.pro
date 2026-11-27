# `ed ports ls`

[`ed ports`](./README.md)

[The `ed` command line](../README.md)

```bash
ed ports ls [--all] [--json]
```

Lists the recognised dev servers, databases, containers and model servers listening on TCP ports, with port, server, PID, project folder, address, CPU, memory and uptime. `--all` adds every other listening process, including macOS services that the Ports settings hide. UDP ports are included when Include UDP ports is on in the Ports settings. Does not change anything.

JSON output reports `listeners`, `source` (`libproc`, or `lsof` when the fallback ran), `includeUDP`, `hiddenSystem` and `all`. Each listener has `port`, `protocol`, `addresses`, `address`, `exposed`, `pid`, `ppid`, `process`, `command`, `user`, `startedAt`, `cpuPercent`, `memoryBytes`, `directory`, `project`, `server`, `devServer`, `url` and `opensInBrowser`.
