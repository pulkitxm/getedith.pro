# `ed network interfaces`

[`ed network`](./README.md)

[The `ed` command line](../README.md)

```bash
ed network interfaces [--json]
```

Lists each network interface with its name, kind, state, local IPv4 and IPv6 addresses, hardware address, MTU and link speed, and marks the one that carries the default route with `*`. Adds the Wi-Fi signal, noise, channel, band, width, rate, mode and security that macOS shares without the Location permission. The Wi-Fi network name needs Location access, so Network leaves it out. Does not change anything. `ifs` is an alias.

JSON output reports `interfaces`, `primaryInterface`, `gateway` and `wifi`.
