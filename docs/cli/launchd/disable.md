# `ed launchd disable`

[`ed launchd`](./README.md)

[The `ed` command line](../README.md)

```bash
ed launchd disable LABEL [--yes] [--json]
```

Without `--yes` prints what would happen and changes nothing. With `--yes` it marks the agent disabled with `launchctl disable gui/<uid>/LABEL` so it does not load at login. Works only for agents in your own LaunchAgents folder; other jobs, jobs that come with macOS and Edith's own jobs are refused before anything runs. JSON output reports `applied`, `changed`, `message` and the refreshed `job`.
