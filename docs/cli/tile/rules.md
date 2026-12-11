# `ed tile rules`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile rules ls [--json]
ed tile rules add BUNDLE-ID PLACEMENT [--display N] [--yes] [--json]
ed tile rules rm BUNDLE-ID [--yes] [--json]
```

An app rule tiles every new window of an app as it opens. A placement is a position action such as `right`, `first-third`, `top-left`, `maximize` or `center`, or a zone written as `zone:LAYOUT:NUMBER`, for example `zone:thirds:2`. `--display` sends new windows to that display, counted from the left starting at 1; without it they stay on the display they open on. `add` previews the rule and saves it with `--yes`, replacing the app's rule when it has one. `rm` previews removing a rule and removes it with `--yes`; open windows do not move. Rules only run while app rules are on in the tool's settings, and never for excluded apps. JSON output lists `bundleID`, `app`, `placement` and `display`.
