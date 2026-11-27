# `ed tile window`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile window ACTION [--display N] [--json]
ed tile ACTION [--display N] [--json]
```

Runs one action on the front window: `left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`, `first-third`, `center-third`, `last-third`, `first-two-thirds`, `last-two-thirds`, `center`, `maximize`, `almost-maximize`, `grow`, `shrink`, `restore`, `next-display` or `previous-display`. Running a half or quarter again on the same window cycles from a half to a third to two thirds. `--display` picks the display, counted from the left starting at 1; it cannot be combined with `next-display` or `previous-display`. An unknown action exits with a not found error, and a missing Accessibility grant exits as unavailable. JSON output reports `action`, `app`, `title`, `frame`, `display`, `step` and `changed`.
