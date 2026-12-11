# `ed tile zone`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile zone NUMBER [--layout LAYOUT] [--display N] [--json]
```

Moves the front window into a zone of the display's zone layout, the same as pressing the zone's number in the layout picker. Zones are numbered from 1 in reading order, left to right and top to bottom. `--layout` uses another layout by id or name without making it active, and `--display` picks the display, counted from the left starting at 1. A zone number the layout does not have exits with a usage error, and an unknown layout exits as not found. JSON output reports `layout`, `zone`, `app`, `title`, `frame`, `display` and `changed`.
