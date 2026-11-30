# `ed bifrost`

`ed bifrost` controls Bifrost, Edith's keyboard launcher. It opens the bar,
previews search results, inspects the application index and evaluates expressions.
The extension identifier is `bifrost`; its displayed name is Bifrost.

| Command | What it does |
| --- | --- |
| [`ed bifrost open [query]`](./open.md) | Opens the bar with an optional query |
| [`ed bifrost search <query>`](./search.md) | Previews results without executing them |
| [`ed bifrost ls`](./ls.md) | Lists or searches indexed applications |
| [`ed bifrost calc <expression>`](./calc.md) | Evaluates arithmetic |
| [`ed bifrost convert <sentence>`](./convert.md) | Converts units |
| [`ed bifrost reindex`](./reindex.md) | Rebuilds the application index |
| [`ed bifrost clear`](./clear.md) | Resets learned ranking, retaining favorites and aliases |
| [`ed bifrost actions [query]`](./actions.md) | Lists, or with `--run` performs, the actions running extensions offer |
| [`ed bifrost gestures`](./gestures.md) | Assigns extra mouse buttons and drags to launcher actions |

All commands accept `--json`. `ed bifrost` defaults to `ls`; `list` is an alias
for `ls`. Commands are served by the installed extension through Edith's CLI.
Use a development slot's bundled `ed` when checking a local package.

The application index scans the standard application folders without Spotlight.
It is cached under the extension's data root and refreshed on first use or when
opening the bar after five minutes. `reindex` requests a fresh scan and returns
before it completes. Use `ls` after indexing finishes.

## Extension actions

The Extension actions command turns the bar into a list of what your running
extensions offer, such as Caliper's tools or a Home card's buttons, with a
Recent scope. A catalog action also shows up in ordinary searches. `ed bifrost
actions` lists the same actions and `--run <key>` performs one. Both need Edith
running with Bifrost on, and exit 4 otherwise or when an action is refused.

## Sources

Bifrost includes applications, math, unit/currency conversion, developer utilities,
web keywords and explicit file paths. Clipboard and file search are separate modes.
Additional sources are configurable in Bifrost settings:

| Source | Setting | Default |
| --- | --- | --- |
| Edith integration actions | `bifrostSourceIntegrations` | On |
| Browser bookmarks | `bifrostSourceBookmarks` | Off |
| Quicklinks | `bifrostSourceQuicklinks` | On |
| Snippets | `bifrostSourceSnippets` | On |
| Shell commands | `bifrostSourceShellCommands` | On |
| Apple Shortcuts | `bifrostSourceAppleShortcuts` | On |
| Window actions | `bifrostSourceWindowActions` | On |
| System actions | `bifrostSourceSystemActions` | On |
| Running apps | `bifrostSourceRunningApplications` | On |
| Open windows | `bifrostSourceOpenWindows` | Off |

```sh
ed config ls --group bifrost --json
ed config set bifrostSourceBookmarks true
ed bifrost search "base64 hello" --json
```

Window actions and automatic snippet insertion require Accessibility. Without it,
a snippet copies to the clipboard. Safari bookmarks may require Full Disk Access.
The Clipboard and Machines integrations require their respective providers.

Give one a keyword and it becomes a prefix: type `gh edith` and the bar runs the
quicklink keyed `gh` with `edith` as `{query}`, skipping every other result. A
keyword on its own is just a search. Values going into a web URL are
percent-encoded, and snippets and file quicklinks get them as typed. Shell
commands never see the text itself: each placeholder becomes a quoted reference
to an environment variable (`EDITH_BIFROST_1`, `EDITH_BIFROST_2`, ...) holding
the value, so clipboard text such as `; rm -rf ~` stays data whether the
placeholder sits bare, inside double quotes or inside single quotes.

## Libraries and ranking

Quicklinks, snippets and shell commands are editable in settings and support local
JSON import/export. Plain Raycast Quicklinks and Snippets JSON can be imported.
Supported placeholders are `{query}`, `{argument}`, `{clipboard}`, `{selection}`,
`{date}`, `{time}`, `{uuid}` and `{cursor}`. A format after a colon customizes dates
and times. `{cursor}` marks where Longhand leaves the cursor after expanding a
snippet keyword; `ed longhand ls` lists the keywords it expands.
Shell placeholder values are passed through environment variables rather than
interpolated as executable input.

Command-K on a result offers favorites, exact aliases, copy and applicable file
actions. Ranking learns successful selections and decays over time. Read-only
`search` does not teach ranking, open links or copy values.

See `docs/bifrost.md` for examples,
provider requirements and the current coverage limits.

[All terminal commands](../README.md)
