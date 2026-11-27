# `ed launchd`

`ed launchd` is the command-line surface for the Background Items page under Developer. It lists what runs in the background on this Mac: your launch agents, the agents and daemons installed for every user, jobs that apps registered with launchd, and the lines in your crontab, with each schedule in plain words, the live state and the last exit code.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed launchd ls`](./ls.md) | Lists background jobs, or only failing jobs or orphans. |
| [`ed launchd show`](./show.md) | Shows one job's program, schedule, vendor, files and live state. |
| [`ed launchd logs`](./logs.md) | Prints the end of a job's output or error log. |
| [`ed launchd kickstart`](./kickstart.md) | Previews running one of your agents now, or does it with `--yes`. |
| [`ed launchd disable`](./disable.md) | Previews turning one of your agents off, or does it with `--yes`. |
| [`ed launchd enable`](./enable.md) | Previews turning one of your agents back on, or does it with `--yes`. |

Only agents in your own `~/Library/LaunchAgents` folder can be changed. Agents and daemons in `/Library`, jobs registered by apps, cron lines, jobs that come with macOS and Edith's own jobs are read only. Login items and the background items apps register with macOS are listed by `sfltool dumpbtm`, which needs an administrator, so they are not shown.
