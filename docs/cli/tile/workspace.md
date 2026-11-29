# `ed tile workspace`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile workspace ls [--json]
ed tile workspace save NAME [--json]
ed tile workspace restore NAME [--json]
ed tile workspace rm NAME [--yes] [--json]
```

A workspace remembers where every open window sits on every display, by app, window title and display. `ls` lists each workspace with its windows, apps and whether it was saved for the displays connected now. `save` saves every window under a name and replaces a workspace with the same name. `restore` puts each app's windows back, matching them by title first and then in order, and maps displays by name and size. Apps that are not running are reported as missing, or opened in the background when the tool is set to open them, and their windows are placed as they appear. `rm` previews deleting a workspace and deletes it with `--yes`; windows do not move. When the tool is set to, the newest workspace saved for a set of displays is restored when those displays connect.
