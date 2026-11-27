# `ed contexts guard add`

[`ed contexts`](./README.md)

[The `ed` command line](../README.md)

```bash
ed contexts guard add PATTERN [--yes] [--json]
```

Previews adding a guard pattern, or adds it with `--yes`. A pattern matches any context, profile, project or subscription that contains it, ignoring case; a pattern with `*` must match the whole name. Patterns are 1 to 64 characters without spaces. Guarded contexts are shown in red on the page and flagged in the widget.
