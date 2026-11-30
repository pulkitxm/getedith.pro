# `ed presenter`

Reads and controls the same manual presenter runtime used by the Settings,
Home, and notch toggles, and the screen annotation overlay.

```text
ed presenter status [--json]
ed presenter start [--json]
ed presenter stop [--json]
ed presenter annotation [status|start|clear|dismiss] [--json]
ed presenter annotation start [--tool arrow|pen|highlighter] [--display N] [--json]
ed presenter pointer [status|find] [--json]
```

A bare `ed presenter` runs `status`. Plain status is `active` or `inactive` and
names whether an active session is manual or automatic. JSON reports `action`,
`enabled`, `manual`, `autoActive`, `autoReason`, and `active`.

`start` and `stop` act only while the Presenter extension is enabled. They exit
4 otherwise. `stop` also pauses the automatic detector, matching every existing
SwiftUI runtime toggle.

Shell completion offers `status`, `start`, `stop`, `annotation` and `pointer`
under the group.

## Screen annotation

Annotation runs independently of the privacy blur switch. A bare `annotation`
reports status. `start` opens transparent drawing panels over every connected
display, or only the display chosen with `--display`, numbered from 1 in macOS
screen order. The default tool is the highlighter. Invalid actions, tools or
display numbers fail without opening panels, and the tool and display options
apply only to `start`.

The toolbar offers arrow, pen and highlighter, three colors, three widths,
undo, clear, optional erasing after 8 seconds, and Done. A, P and H pick a tool,
1, 2 and 3 pick a color, and Command-Z undoes the latest mark across displays.
Escape clears all marks first, then closes an empty overlay. Clear keeps drawing
active. Dismiss and Done remove every panel and mark. Marks live only in memory
for the session and screen contents are never captured. The erase timer runs
only while erasing is on and marks are on screen. Control-Option-Command-A opens
or dismisses annotation from any app and can be changed in Presenter settings.

JSON contains `active`, `displays` (the connected display numbers in use), and
`strokeCount` (completed marks across displays). A display change dismisses the
overlay so marks never land in stale positions.

A development build started for background testing, and the synthetic worker
fixture, start a hidden session: the panels and marks exist and `status`,
`clear` and `dismiss` work, but nothing is drawn over the screen and keyboard
focus never moves. Check the visible overlay in an interactive session.

## Pointer

A bare `pointer` reports status. `find` draws a ring around the pointer on the
display it is on for about a second, the same as Find pointer in Presenter
settings and Control-Option-Command-L from any app. Two settings, both off by
default, add more: Shake to find the pointer rings it when the mouse moves
quickly back and forth, and Highlight clicks shows a short ring wherever you
click. Presenter watches the mouse only while one of them is on, and stops when
both are off.

JSON contains `shake` and `clicks` (the two settings), `visible` (a ring is on
screen), `mark` (`locate` or `click`, or null) and `display` (the display
identifier the ring is on, or null). A development build started for background
testing never draws the ring, so `visible` stays false there.

- [`ed extensions`](../extensions/README.md)
- [`ed config`](../config/README.md)
- [All command groups](../README.md)
