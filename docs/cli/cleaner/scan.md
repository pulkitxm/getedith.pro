# `ed cleaner scan`

Measure how much disk space you can reclaim from caches, logs, unused apps, leftovers of removed apps, downloads and generated project artifacts without changing files. This is the default subcommand.

```sh
ed cleaner scan --json
ed cleaner scan --category chromeCache
ed cleaner scan --category unusedApps --json
ed cleaner scan --root ~/code --category nodeModules --older-than 2w
```

`--category` selects an exact identifier from `ed cleaner categories`. `--root` adds project discovery and may be repeated. `--older-than` filters by modification age, with units `m`, `h`, `d`, `w`, `mo` or `y`. `--json` includes the complete category and item list with allocated sizes and paths, each category's `group` and `safety`, and for each item a `note` explaining why it was found and any `related` paths that move with it, such as an unused app's settings and caches.

Unused apps are apps in Applications that macOS records as not opened for at least six months; running apps, menu bar helpers and apps without a recorded last use are skipped. Leftovers are bundle-ID-named items in your Library that no installed app uses and that have not changed for 30 days. App containers and group containers are never read. Persistent path protections apply to discovery and removal. Cache children, including hidden children, are individually listed. Cache content dates reflect the newest measured modification. Project scanning uses project markers to distinguish generated artifacts from similarly named ordinary folders. A scan does not change the filesystem and does not authorize a later cleanup.

For general files, duplicates and installers use `ed cleaner review <folder>`. For filesystem allocation and largest-folder views use `ed cleaner map <folder>`.

[Cleaner](./README.md) · [All commands](../README.md).
