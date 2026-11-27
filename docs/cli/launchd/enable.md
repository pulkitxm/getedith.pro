# `ed launchd enable`

[`ed launchd`](./README.md)

[The `ed` command line](../README.md)

```bash
ed launchd enable LABEL [--yes] [--json]
```

Without `--yes` prints what would happen and changes nothing. With `--yes` it clears the agent's disabled mark with `launchctl enable gui/<uid>/LABEL` so it can load again. Works only for agents in your own LaunchAgents folder; other jobs, jobs that come with macOS and Edith's own jobs are refused before anything runs. JSON output reports `applied`, `changed`, `message` and the refreshed `job`.
