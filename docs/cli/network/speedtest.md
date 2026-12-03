# `ed network speedtest`

[`ed network`](./README.md)

[The `ed` command line](../README.md)

```bash
ed network speedtest [--json]
```

Runs Apple's built-in `networkQuality` tool, which downloads and uploads test data from Apple's servers for about 20 seconds, and prints the download and upload capacity, the responsiveness in round trips per minute with Apple's rating (low under 200, medium under 1000, high from 1000), and the idle latency. A second call while a test runs waits for the same test. Exits 4 when `networkQuality` is not on this Mac.

JSON output reports `downloadBitsPerSecond`, `uploadBitsPerSecond`, `responsivenessRPM`, `downloadResponsivenessRPM`, `uploadResponsivenessRPM`, `baseRTTMilliseconds`, `interface`, `startedAt` and `finishedAt`.
