# `ed cleaner categories`

List supported cleanup rules, their filesystem locations, explanations and default selections.

```sh
ed cleaner categories
ed cleaner categories --json
```

The catalogue includes unused apps, leftovers of removed apps, app cache and log files, web app caches, installers, unfinished and old downloads, broken preference files and background items, device backups and updates, Xcode, language and package-manager caches, browser and application caches, crash reports and archives. Additional project rules are discovered under explicit roots. Category identifiers are case-sensitive.

Every category belongs to a group (Apps, System junk, Browsers, App caches, Downloads, iPhone and iPad, Developer tools, Projects) and has a safety level: `safe` (rebuilt or downloaded again), `review` (check each item) or `personal` (can hold your own files). Only safe categories can start selected; unused apps, leftovers, old downloads, device backups and release archives always need deliberate selection. Quit the owning application before removing caches. JSON includes `category`, `name`, `detail`, `group`, `safety`, `paths`, `detector` and `onByDefault` for each catalogue entry; `detector` names the built-in search for categories that are found by inspection rather than fixed paths.

[Cleaner](./README.md) · [All commands](../README.md).
