# `ed launchd kickstart`

[`ed launchd`](./README.md)

[The `ed` command line](../README.md)

```bash
ed launchd kickstart LABEL [--yes] [--json]
```

Without `--yes` prints what would happen and changes nothing. With `--yes` it asks launchd to start the agent's program right away with `launchctl kickstart gui/<uid>/LABEL`. Works only for agents in your own LaunchAgents folder; other jobs, jobs that come with macOS and Edith's own jobs are refused before anything runs. JSON output reports `applied`, `changed`, `message` and the refreshed `job`.
