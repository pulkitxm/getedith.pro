# Launchweave operations

[CLI reference](../README.md)

Enable `launchweave`, then use [ed invoke](../invoke/README.md). Launchweave
opens project presets of apps, folders, links, scripts and Edith actions.

## Save, open and retry a preset

```sh
ed invoke launchweave launchweave.save --json '{"preset":{"id":"demo","name":"Synthetic project","resources":[{"name":"Docs","kind":"url","target":"https://example.com"},{"name":"Repository","kind":"folder","target":"/tmp/synthetic-project"}]}}'
ed invoke launchweave launchweave.launch --timeout 1800 --json '{"presetID":"demo"}'
ed invoke launchweave launchweave.retry --timeout 1800 --json '{"presetID":"demo"}'
ed invoke launchweave launchweave.read
```

Use `--timeout` for presets with delays or scripts; the default is 30 seconds.
`launchweave.cancel` from another shell stops a running launch, and the resources
that did not open stay retryable.

## Operations

| Operation | Payload | Result |
| --- | --- | --- |
| `launchweave.read` | `{}` | `library`, the last `report`, `running`, a `notice` and Crossway `linkProjects` |
| `launchweave.save` | `preset` | Snapshot; adds or replaces the preset by `id` |
| `launchweave.delete` | `presetID` | Snapshot |
| `launchweave.move` | `presetID`, `offset` (`-1` or `1`) | Snapshot |
| `launchweave.settings` | Optional `terminal` and `fileManager` bundle identifiers | Snapshot |
| `launchweave.launch` | `presetID`, optional `phase` (`start` or `finish`) or `resourceID` | Report |
| `launchweave.retry` | `presetID` of the last launch | Report with the earlier results kept |
| `launchweave.cancel` | `{}` | Snapshot |
| `launchweave.export` | `{}` | The library |
| `launchweave.import` | `library` | Snapshot; replaces the library after checking it and opens nothing |
| `launchweave.actions` | `{}` | Actions running extensions offer for action resources |

A resource has `name`, `kind` (`app`, `folder`, `file`, `url`, `terminal`, `ssh`,
`shortcut`, `script`, `action`, `quit` or `separator`), `target`, optional
`application`, `group`, `phase` (`start`, `finish` or `manual`), `delay` in
seconds, `enabled` and, for an action, `argument` (the action id; `target` is
its owner). A report lists each resource's `status`: `opened`, `duplicate`,
`failed` or `cancelled`.

## Errors

Saving checks the whole library first and changes nothing on failure: relative
paths, `file:` links, SSH hosts that start with `-`, unknown icons and delays
outside 0 to 300 seconds are refused. Archived presets and templates do not
open. Saving, importing and deleting wait while a launch runs.
