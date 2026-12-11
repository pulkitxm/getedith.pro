# `ed chime`

[CLI reference](../README.md)

Chime (`chime`) keeps quick reminders. Each one notifies you when it is due and
can bring you back to an attached folder or Edith action. Enable `chime` first;
the commands start it on demand.

```sh
ed chime add "check deploy in 10m"
ed chime add "Review the release notes" --in 1h30m
ed chime add "Standup" --at 2026-11-18T09:30:00Z --folder ~/Projects/storefront
ed chime ls
ed chime ls --history --json
ed chime snooze 1a2b3c4d --for 15m
ed chime done 1a2b3c4d
ed chime cancel 1a2b3c4d
```

| Command | What it does |
| --- | --- |
| `ed chime ls` | Scheduled and paused reminders sorted by due time, with short IDs. `--history` lists completed and cancelled ones instead. |
| `ed chime add <text>` | Adds a reminder from text such as `check deploy in 10m`. With `--in <duration>` or `--at <ISO 8601 time>` the text is only the title. `--folder` attaches an existing folder. |
| `ed chime snooze <id>` | Moves a scheduled or overdue reminder to `--for` from now, 5 minutes by default. |
| `ed chime done <id>` | Completes a reminder (alias `complete`). |
| `ed chime cancel <id>` | Cancels a reminder without completing it. |

An ID is the full reminder UUID or its first 4 or more characters, as `ls`
prints them. Durations combine numbers with `s`, `m`, `h` or `d` units, such as
`1h 30m`, from 1 second to 366 days. Every command takes `--json` and then
prints the reminder (or, for `ls`, the list) as JSON with ISO 8601 dates.

Errors exit with a non-zero status and name the problem: an unknown or
ambiguous ID, a time in the past, a title longer than 256 characters, an
attachment that is not an existing folder, or more than 48 active reminders.

## Operations through `ed invoke`

Every operation takes and returns JSON with ISO 8601 dates; mutations return the
same snapshot as `chime.read` (`reminders`, `notifications`, `issue`,
`activeLimit`).

| Operation | Payload |
| --- | --- |
| `chime.read` | `{}` |
| `chime.create` | `input` such as `"check deploy in 10m"`, or `title` and `due`; optional `context` (an absolute folder path) and `actionOwner` plus `actionID` |
| `chime.edit` | `id` and any of `title`, `due`, `context`, `actionOwner` plus `actionID`; omitted fields stay unchanged, `clearContext` and `clearAction` remove attachments |
| `chime.snooze`, `chime.reschedule` | `id`, `due` |
| `chime.pause`, `chime.resume`, `chime.complete`, `chime.cancel` | `id` |
| `chime.repeat` | `id`, `due`: a new reminder with the same title and attachments |
| `chime.clearHistory` | `{}` |
| `chime.actions` | `{}`: actions that running extensions offer for attachments |
| `chime.dismissIssue` | `{}` |

```sh
ed invoke chime chime.create --json '{"input":"check deploy in 10m"}'
ed invoke chime chime.edit --json '{"id":"<uuid>","title":"Check the deploy"}'
```

`chime.permission`, `chime.open` and `chime.export` show system prompts, Finder
or Apple Reminders and are meant for the page.
