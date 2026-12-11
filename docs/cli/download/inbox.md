# `ed download inbox`

[All commands](../README.md) · [Downloads](./README.md)

Inbox is off until you select a folder. It reads that folder only when you run
`ls`, select it, or open the Inbox tab in Downloads. It never watches the folder,
and it never files, renames or deletes anything on its own.

```sh
ed download inbox select --folder ~/Downloads
ed download inbox ls --json
ed download inbox move <id> --folder ~/Documents
ed download inbox reveal <id>
ed download inbox disable
```

| Command | What it does |
| --- | --- |
| `select --folder <path>` | Turns Inbox on for the folder, remembers it, and lists it once. |
| `ls` | Reads the folder and lists up to 100 of its newest regular files. `ed download inbox` with no subcommand runs `ls`. |
| `move <id> --folder <path>` | Moves one ready file into the folder. The name is kept and an existing file is never replaced. |
| `reveal <id>` | Shows one ready file in Finder. |
| `disable` | Turns Inbox off and forgets the folder. Files stay where they are. |

Relative paths use the current directory. Every command accepts `--json` and
prints one snapshot: `folder` (a path or `null`), `notice`, `settling`, and
`items`. Each item has `id`, `name`, `path`, `size` in bytes, `modifiedAt` and
`ready`.

A file is ready once two listings at least three seconds apart see it unchanged
and it has not been modified in the last three seconds. Files with a partial
download extension (`.crdownload`, `.part`, `.download`, `.partial`, `.tmp`,
`.temp`, `.filepart`, `.aria2`) or a matching marker beside them stay waiting.
The Inbox tab refreshes on its own while files are waiting; from the command
line, list again. This is a metadata check, not a browser signal, so a paused
download without a marker can still look finished.

Hidden files, folders and symbolic links are skipped. IDs last for the running
session; list again after a restart, a move or a change. Every action checks the
folder, the file and the partial markers again, so a renamed, replaced or still
growing file is refused. A destination that already holds a file with the same
name, in any letter case, is refused and both files are kept.

If the remembered folder is gone or unreadable, `ls` still succeeds: it prints
an empty listing with a notice (`notice` in JSON) asking you to choose the folder
again with `select`.

## Related commands

- [`ed download`](./README.md)
- [All `ed` commands](../README.md)
