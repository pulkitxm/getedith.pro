# The `ed` command line

`ed` is the command line for Edith. It ships inside the app, links itself onto
your `PATH` the first time the app runs, and reaches everything the UI reaches:
settings, extensions, permissions, agent usage, this Mac's metrics, playback,
your clipboard, your calendar, and the machines Edith can talk to over SSH.

`edith` is the same command under its full name. Every example in these pages
works with either name.

The built-in manual is `ed guide`, which is written for agents and humans alike
and is the shortest path to being useful. These pages are the complete
reference: one page per command group, every flag, every default, every JSON
key.

## Agent discovery

Start with `ed guide`, use `ed guide --json` for the complete command catalog,
then use `ed <group> --help` and the reference page for the selected command.
Prefer `--json` when a command offers it, read only stdout
as the result document, and treat stderr and the exit code as diagnostics. Shell
completion knows every command, option and value, so Tab is a quick way to
explore.

Use `ed status --json` to inspect the command-line links and shell completion
installation without opening Settings. `ed completions source` prints the
fallback startup-file line without changing anything.

For extension automation, start with `ed extensions status --json`. Preview setup
with `ed extensions setup <id> --dry-run --json`, apply it with
`--install-tools` when required, then run `ed extensions verify <id> --json`.
`ed extensions doctor --json` reports recovery across the registry. An unhealthy
report still exits 0, so read `verified`, `state.phase`, `state.runtimePhase`,
`checks`, and `remediation`.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting started](./getting-started/README.md) | Installing and linking the CLI, `ed guide`, `ed schema`, `ed version`, shell completion, and the `ed <machine> ...` shorthand |
| [Conventions and contracts](./conventions.md) | The `--json` guarantee, stdout versus stderr, the exit code table, and which commands need the app running |

## This Mac

| Page | What it covers |
| --- | --- |
| [`ed config`](./config/README.md) | Every setting the UI exposes, and the full setting catalogue |
| [`ed app`](./app/README.md) | App identity, diagnostics, paths, external links, and one-shot actions |
| [`ed agent`](./agent/README.md) | The headless background agent: registration, live state and its job table |
| [`ed mcp`](./mcp/README.md) | Serving every Edith operation to an agent over MCP, and registering it with Claude, Codex, Cursor and VS Code |
| [`ed jev`](./jev/README.md) | The TypeSafe Jev key, its status, and raw typed decisions |
| [`ed docs`](./docs/README.md) | This reference in the app and on the command line, and asking which command handles a request |
| [`ed extensions`](./extensions/README.md) | Installing, updating, enabling and removing extensions, checking readiness, planning setup, and recovering failures |
| [`ed invoke`](./invoke/README.md) | Sending JSON to an enabled extension |
| [Keystroke Highlight](./keystroke-highlight/README.md) | Showing key presses on screen for demos and recordings |
| [Dock Peek](./dock-peek/README.md) | Window previews for the Dock: listing, showing and arranging an app's windows through `ed invoke` |
| [Screen Ink](./screen-ink/README.md) | Zoom, drawing, spotlight and break timer for talks through `ed invoke` |
| [Pin Window](./pin-window/README.md) | Always on top and Crop and lock: pinning windows and regions of windows, and moving, fading and closing pins through `ed invoke` |
| [`ed lid-awake`](./lid-awake/README.md) | Closed-lid sessions, battery auto-pause and live state |
| [`ed permissions`](./permissions/README.md) | Inspecting and requesting Edith's macOS permissions |
| [`ed usage`](./usage/README.md) | Agent usage: limits, cost, tokens, projects, sources, and machine attribution |
| [`ed menu-bar-stats`](./menu-bar-stats/README.md) | CPU, memory, load, network and mounted volumes |
| [`ed music`](./music/README.md) | Playback control and the local music library |
| [`ed latex`](./latex/README.md) | LaTeX source projects, checked edits, PDF compilation, and GitHub pull requests |
| [`ed studio`](./studio/README.md) | Studio: edit, convert and compress images, PDFs, video, audio and documents |
| [`ed calendar`](./calendar/README.md) | Your agenda, open times and meeting cost |
| [`ed camera`](./camera/README.md) | Edith Camera: framing, looks, backgrounds, overlays, scenes and pausing for any video app |
| [`ed audio`](./audio/README.md) | Per-app volume for whatever is playing |
| [`ed audio-devices`](./audio-devices/README.md) | Output and microphone switching, favorites, device priority and per-app output |
| [`ed presenter`](./presenter/README.md) | Manual presenter mode, screen annotation and the pointer ring |
| [`ed agents`](./agents/README.md) | Live Herdr sessions on this Mac and your SSH machines |
| [`ed crew`](./crew/README.md) | Beta: agents on Edith's own engine, here and on your SSH machines |
| [`ed corvo`](./corvo/README.md) | Beta: Corvo agent sessions here and on your SSH machines, and setting Corvo up everywhere |
| [`ed code-review`](./code-review/README.md) | Discover, inspect and launch Quinjet review workspaces locally or on a configured machine |
| [`ed database`](./database/README.md) | Saved database connections and what each one can do |
| [`ed clipboard`](./clipboard/README.md) | Clipboard history: read, copy, pin and prune |
| [`ed attention`](./attention/README.md) | Application, website, music, focus and distraction insight |
| [`ed color`](./color/README.md) | Launching the colour picker and reading its swatch history |
| [`ed bifrost`](./bifrost/README.md) | The launcher bar: the application index behind it, and the sums and unit conversions it answers |
| [`ed emoji-picker`](./emoji-picker/README.md) | Opening the emoji picker, listing what this Mac can render, typing one, and the default skin tone |
| [`ed skills`](./skills/README.md) | The Edith skill library: preview, copy, and install into detected agents |
| [`ed download`](./download/README.md) | The download queue and the tools that back it |
| [`ed running-apps`](./running-apps/README.md) | Running applications, and quitting them |
| [`ed run` and `ed runs`](./run-inbox.md) | Wrapping a long command, its saved output and exit status, and completion notifications |
| [Terminal](./terminal/README.md) | Opening a project folder in a new tab and exporting a demo from a VHS tape |
| [`ed ports`](./ports/README.md) | Local servers listening on this Mac: who holds a port, opening and stopping them |
| [What's Using This](./whats-using/README.md) | What holds a file, folder or disk open, quitting it, and ejecting a disk or explaining what blocks it |
| [Default Apps](./default-apps/README.md) | Which app opens each file and link type: changing one or a whole group with a preview, undo, and exporting or importing the setup |
| [`ed network`](./network/README.md) | Live network speed, traffic per app and per day, speed test, addresses and Wi-Fi |
| [`ed keyboard`](./keyboard/README.md) | Locking the keyboard so you can clean the keys |
| [`ed longhand`](./longhand/README.md) | Expanding Bifrost snippet keywords as you type, and importing Espanso matches |
| [`ed tools`](./tools/README.md) | The command line tools Edith can install for you |
| [`ed flags`](./flags/README.md) | Join or leave the Edith beta |
| [`ed shelf`](./shelf/README.md) | Files parked on the Shelf |
| [`ed cleaner`](./cleaner/README.md) | Scanning and reclaiming disk space |
| [`ed brew`](./brew/README.md) | Searching and managing Homebrew formulae and casks |
| [`ed http`](./http/README.md) | Saved HTTP requests: listing, sending, running a collection, and converting curl commands |
| [`ed cursors`](./cursors/README.md) | Cursor themes: listing packs, applying one, and restoring the macOS pointers |
| [`ed voice`](./voice/README.md) | On-device dictation: status, history, vocabulary, language, and transcribing a file |
| [`ed launchd`](./launchd/README.md) | Background items in Running Apps: launch agents, daemons and cron jobs, their logs, and controlling your own agents |
| [`ed grab`](./grab/README.md) | Text Grab: reading text in images and the clipboard, and the grab history |
| [`ed scratchpad`](./scratchpad/README.md) | Scratchpad notes: listing, reading, adding, searching, exporting and restoring deleted notes |
| [`ed keys`](./keys/README.md) | Caps Lock as Hyper, Hyper shortcuts and turning every key back |
| [`ed mouse`](./mouse/README.md) | Mouse Tuner: smooth scrolling, button actions, device profiles and apps left alone |
| [Quick Toggles](./quick-toggles/README.md) | Listing switches and actions, flipping a switch, running an action, the Trash, the layout and restoring originals |
| [Finder Plus](./finder-plus/README.md) | Cut and paste, renaming in bulk with a preview, new files from templates, copying paths, pasting images and undo |
| [Power Timer](./power-timer/README.md) | Scheduling sleep, shut down, restart, log out, lock or display sleep, its status and cancelling it |
| [Radial Menu](./radial-menu/README.md) | Profiles per app, adding, moving and removing slices, opening the menu and running a slice |
| [Input Switch](./input-switch/README.md) | Keyboard layout per app, fixed layouts, a default, apps left alone, favorites and the cycle shortcut |
| [Battery Care](./battery-care/README.md) | The charge limit, sailing, discharge to the limit, heat protection, top ups before events and the charging state |
| [`ed health`](./health/README.md) | System Health: live CPU, GPU, memory, temperature and power readings, battery health, energy use, Bluetooth and USB devices, and alerts |
| [Hosts & Environment](./hosts-editor/README.md) | Hosts entries and groups, turning entries on and off, profiles, diffs, backups and the shell's environment block |
| [Viewer](./viewer/README.md) | Opening files, playback and document controls, inspecting and preparing media, subtitles, tables, playlists and recent files |
| [`ed screen-saver`](./screen-saver/README.md) | An idle screen drawn by Edith: listing scenes, starting or stopping it, the scene and the idle minutes |
| [`ed lights-out`](./lights-out/README.md) | A dim night screen that mutes the Mac: turning it on or off, the style and what turns it on by itself |
| [`ed windows`](./windows/README.md) | Window switching: listing windows in recent order and focusing one by id |
| [`ed tile`](./tile/README.md) | Window tiling: tiling the front window, zones, arranging every window, workspaces and app rules |
| [App Behavior](./app-behavior/README.md) | Per-app quitting, Command Q protection, the green button, Dock clicks, fixed Spaces order and grabbing windows |
| [`ed pet`](./pet/README.md) | A small animated pet beside the notch: listing pets, picking one, playing a mood and moving it |
| [`ed menu-bar-styles`](./menu-bar-styles/README.md) | Menu bar styles: listing them, applying one, turning it off, and choosing displays |
| [`ed cursor-effects`](./cursor-effects/README.md) | Pointer trails and click effects: listing styles, applying one, and turning them off |
| [`ed wallpapers`](./wallpapers/README.md) | Live wallpapers: listing scenes, applying one or a video, pausing, and turning it off |
| [`ed sounds`](./sounds/README.md) | Sound packs for typing, clicks and alerts: listing, applying, previewing and volume |
| [`ed app-updates`](./app-updates/README.md) | Verified app installs, updates, inventory, and review-first removal |
| [`ed site-audit`](./site-audit/README.md) | Site audits: projects, page selection, page scores, saved runs, and TLS certificates |
| [Dependency Evidence](./dependency-evidence/README.md) | Read-only license and notice evidence for a local repository |
| [Locale Lens](./locale-lens/README.md) | Read-only localization coverage and checklist actions |
| [`ed spec-compare`](./spec-compare/README.md) | Compare two local OpenAPI contracts with grouped findings and source locations |
| [`ed schema-check`](./schema-check/README.md) | Validate local JSON documents against a local JSON Schema with property paths |
| [`ed file-changes`](./file-changes/README.md) | Workspace change bursts, exclusions, watcher restart and debugging bookmarks |
| [Project checklist](./project-checklist/README.md) | Plain-text checklist reads, toggles, additions, archiving and open-task copies |
| [Test run ledger](./test-run-ledger/README.md) | Local JUnit imports and run comparisons through `ed invoke` |
| [`ed chime`](./chime/README.md) | Quick reminders: add, list, snooze, complete and cancel |
| [Spanwell](./spanwell/README.md) | Image and display measurements, exports and annotated images through `ed invoke` |
| [`ed pare`](./pare/README.md) | Image optimization: lossless and lossy PNG, JPEG, GIF and SVG copies |
| [Tracepad](./tracepad/README.md) | Screenshot editors, clipboard images and flattened PNG hand-offs through `ed invoke` |
| [Crossway](./crossway/README.md) | Link routing rules, projects and previews through `ed invoke` |
| [Launchweave](./launchweave/README.md) | Project presets: save, open, retry and cancel through `ed invoke` |
| [Release inbox](./release-inbox/README.md) | RSS and Atom release feeds, read state and saves to Memory through `ed invoke` |
| [Inbox scope](./inbox-scope/README.md) | Local Mailpit projects, captured messages, codes and links, checks, read state and delete through `ed invoke` |
| [Desk Loom](./desk-loom/README.md) | Saved window desks: save, preview, restore, rename, delete and automatic restores through `ed invoke` |
| [Switchyard](./switchyard/README.md) | Local rules: save, run, pause, dry run, import, export and run history through `ed invoke` |
| [Wayline](./wayline/README.md) | Nearby transfers with LocalSend devices: receive, find, send, accept and history through `ed invoke` |
| [`ed code-stats`](./code-stats/README.md) | Your GitHub mirror, refresh schedule, identities, and code report |
| [`ed memory`](./memory/README.md) | Local memory health, status, Markdown ingest and episodes |

## Other machines

| Page | What it covers |
| --- | --- |
| [`ed machines`](./machines/README.md) | The machine directory: add, edit, connect, inspect, plus snippets and forwards |
| [Running commands on a machine](./machines-remote/README.md) | The `ed <machine> ...` shorthand, `ed machines exec`, remote working directories and completion |
| [`ed machines docker`](./machines-docker/README.md) | Containers, images, volumes, networks and compose projects |
| [`ed machines files`](./machines-files/README.md) | Browsing, transferring and editing files over SSH, and the undo model |
| [`ed machines env`](./machines-env/README.md) | Compare allowlisted environment names across two saved project shells |
| [`ed machines power`](./machines-power/README.md) | Power state, processes and system services |
| [`ed machines thermal`](./machines-thermal/README.md) | Thermal readings and temporary or persistent performance profiles |
| [`ed machines terminal`](./machines-terminal/README.md) | Send a line to terminal tabs already open in the Edith app |
| [`ed machines control`](./machines-control/README.md) | Brightness, audio, radios, airplane mode, Do Not Disturb, Caffeinate and keyboard lighting |
| [`ed machines workspace`](./machines-workspace/README.md) | Workspaces and panes |

## The short version

```
ed guide                         the built-in manual
ed config ls                     every setting and its current value
ed lid-awake on --for 30m --yes  keep running with the lid closed for 30 minutes
ed usage limits --json           the numbers behind the rate-limit rings
ed menu-bar-stats stats --follow         this Mac, sampled continuously
ed machines ls                   the computers Edith can reach
ed devbox docker ps                 run anything on one of them
```

Every reporting command that advertises `--json` prints exactly one document on
stdout, except the two documented streaming modes. Errors, hints and notes go
to stderr. Exit codes are part of the contract, so an agent can drive Edith
headlessly. See
[conventions and contracts](./conventions.md) for the details.
