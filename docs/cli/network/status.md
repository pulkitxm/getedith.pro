# `ed network status`

[`ed network`](./README.md)

[The `ed` command line](../README.md)

```bash
ed network status [--json]
```

Prints the live download and upload speed added across the physical interfaces, the interface that carries the default route and its gateway, the traffic counted today and since Network started, and the busy interfaces. VPN tunnels, AirDrop and loopback are listed but not added to the totals, so traffic is not counted twice. Speeds come from the kernel's 64-bit interface counters; a counter that goes backwards, such as after an interface restarts, counts only the traffic since the restart. Does not change anything. `ed network` without a subcommand runs `status`.

JSON output reports `downloadBytesPerSecond`, `uploadBytesPerSecond`, `interfaces` (each with `name`, `downloadBytesPerSecond`, `uploadBytesPerSecond`, `virtual` and `reset`), `primaryInterface`, `gateway`, `session` and `today` (each with `received` and `sent` bytes), `day`, `sampleSeconds`, `menuBar` and `updatedAt`.
