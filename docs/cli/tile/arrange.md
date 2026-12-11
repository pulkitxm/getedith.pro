# `ed tile arrange`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile arrange [--style STYLE] [--json]
```

Tiles every window on the front window's display at once, with the front window as the main one, up to 16 windows. Running it again cycles from main and stack to columns to a grid. `--style` picks `main-stack`, `columns`, `grid` or `zones` (the display's zone layout). Excluded apps and windows on other displays stay where they are, and `ed tile restore` puts every arranged window back. JSON output reports `style`, `display` and `windows`.
