# `ed tile window`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile window ACTION [--display N] [--json]
ed tile ACTION [--display N] [--json]
```

Runs one action on the front window: `left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`, `first-third`, `center-third`, `last-third`, `first-two-thirds`, `last-two-thirds`, `center`, `maximize`, `almost-maximize`, `grow`, `shrink`, `restore`, `move-left`, `move-right`, `move-up`, `move-down`, `swap-main`, `next-display` or `previous-display`. Running a half or quarter again on the same window cycles from a half to a third to two thirds, or moves it to the next display when the tool is set to. The `move-` actions slide the window to that edge without resizing it, and running one again at the edge crosses to the neighboring display. `swap-main` swaps the window with the main tile of the last arrangement on its display, or with the next tile when it is already the main one, and arranges the display with the window as main when nothing is arranged yet. `restore` steps back one tiling at a time, and puts every window back at once after `ed tile arrange` or a workspace restore. `--display` picks the display, counted from the left starting at 1; it cannot be combined with `next-display` or `previous-display`. An unknown action exits with a not found error, and a missing Accessibility grant exits as unavailable. JSON output reports `action`, `app`, `title`, `frame`, `display`, `step` and `changed`.
