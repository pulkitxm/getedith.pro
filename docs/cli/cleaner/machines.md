# `ed cleaner machines`

Scan and clean caches on the computers saved in Machines. Cleaner runs a small POSIX `sh` script on each machine over SSH, so nothing is installed there. The Machines extension must be on. macOS and Linux machines are supported.

```sh
ed cleaner machines
ed cleaner machines scan
ed cleaner machines scan build-box --category pip --json
ed cleaner machines clean
ed cleaner machines clean build-box --yes
ed cleaner machines clean --path /home/dev/.cache/pip/http-v2 --permanently --yes
```

| Command | Effect |
| --- | --- |
| `ls` | List the saved machines Cleaner can reach. The default. |
| `scan [machine...]` | Measure the cache categories on each machine, in parallel. Read only. |
| `clean [machine...]` | Scan, then preview or apply the default selection on each machine. |

Machine names match the name, SSH alias, identifier or a unique prefix. With no names, every saved machine is used.

| Option | Effect |
| --- | --- |
| `--category <id>` | Limit to one cache rule listed by `categories`. Project rules need `--root` and only run on this Mac. |
| `--path <path>` | Clean only these exact discovered remote paths. |
| `--include-review-required` | Also include rules that start unchecked. |
| `--permanently` | Delete instead of moving to the machine's Trash. Still needs `--yes`. |
| `--yes` | Apply. Omit for a read-only preview. |
| `--json` | Emit per-machine reports, planned bytes, moved bytes and failures. |

Linux machines use the XDG locations of each rule (for example `~/.cache/pip`), and `~/Library` rules only apply on macOS. Removal only touches direct children of a rule's folder under the remote home, never symbolic links. Trash moves go to `~/.Trash` on macOS and to the freedesktop Trash (`~/.local/share/Trash`, with a `.trashinfo` file) on Linux, so file managers and `trash-cli` can restore them. Moving to Trash does not free space until that Trash is emptied.

[Cleaner](./README.md) · [All commands](../README.md).
