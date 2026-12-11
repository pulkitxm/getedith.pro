# `ed cleaner reset`

Clear caches, history and leftovers on this Mac in one go while sign-ins, passwords, iCloud, git repositories and your documents stay. Reset is in the Beta.

```sh
ed cleaner reset plan --level light
ed cleaner reset plan --level deep --include browserHistory --json
ed cleaner reset plan --level full --include documents
ed cleaner reset apply <plan-id>
ed cleaner reset apply <plan-id> --permanent
ed cleaner reset ls
ed cleaner reset restore <run-id>
ed cleaner reset restore <run-id> --yes
ed cleaner reset purge <run-id>
```

| Command | Purpose |
| --- | --- |
| `plan --level light\|deep\|full` | Preview what a reset would hold, what it always keeps and which apps to quit. Changes nothing. A plan stays valid for 30 minutes. |
| `apply <plan-id>` | Hold everything ticked in the plan for 7 days. Only runs in an interactive terminal after you type `reset`, or `reset` and this Mac's name for a Full reset. |
| `apply <plan-id> --permanent` | Delete everything ticked in the plan right away, with no hold and no undo. Only runs in an interactive terminal after you type `delete`, or `delete` and this Mac's name for a Full reset. |
| `ls` | List reset runs, what each holds and when it is deleted. |
| `restore <run-id> [--path <path>] [--yes]` | Preview, then put back what a run holds. A newer copy an app made since is kept inside the run. |
| `purge <run-id>` | Delete what a run holds for good. Only runs in an interactive terminal after you type `purge`. |

Light holds app and browser caches, logs, developer caches, build leftovers and window restore state. Deep adds leftovers of removed apps, installers, old downloads, Xcode archives, the Trash and, when you include it, browser history. Full adds the files in Downloads, Desktop, Documents, Movies, Music and Pictures and the data of installed apps, all unticked until you include them. `--include` ticks a category that starts unticked and `--exclude` leaves one out. Folders synced to iCloud, photo libraries, git repositories and the data of password managers and apps that keep sign-ins in site data are never offered.

By default nothing is deleted when a reset runs. Every item moves to a holding folder on the same disk and is deleted after 7 days, so disk space frees up then, or sooner with `purge`. With `--permanent` the items are deleted on the spot instead and cannot be restored; if you stop it part way, what already moved stays in the 7-day hold and nothing is deleted. Reset never touches the Keychain, browser cookies, saved passwords and site data, iCloud Drive and synced folders, Mail and Messages, SSH and other keys in hidden folders, licence files, git repositories, other volumes or Edith.

Scripts and coding agents can plan, list and restore, but `apply` and `purge` refuse to run without a person at the keyboard.

[Back to Cleaner](./README.md).

[All commands](../README.md).
