# Screen Ink

[CLI reference](../README.md)

Screen Ink is a set of presenter tools in the spirit of ZoomIt: live zoom
around the pointer, drawing on a transparent sheet over every display, a
spotlight that dims everything except the pointer, and a full-screen break
timer. Each mode has its own shortcut, and pressing it again or pressing Escape
leaves the mode. Only one mode is open at a time.

| Shortcut | Mode |
| --- | --- |
| `⌃⌥⌘Z` | Zoom: scroll or `+` and `-` to change the zoom, move the pointer to pan |
| `⌃⌥⌘W` | Draw |
| `⌃⌥⌘H` | Spotlight |
| `⌃⌥⌘R` | Break timer: arrow keys add or remove a minute, Space pauses |

Live zoom needs Screen Recording, which macOS asks for once and applies after
Edith reopens. Screen Ink reads the display only while zoom is open, never
records it and never sends it anywhere. Draw, Spotlight and the break timer
need no permission.

While drawing, `1` to `9` pick red, green, blue, yellow, orange, pink, purple,
black and white. `P`, `H`, `A`, `L`, `R`, `E`, `T` and `X` pick the pen,
highlighter, arrow, line, rectangle, ellipse, text and eraser. Hold Shift to
draw squares, circles and lines at 45 degree steps. `⌘Z` undoes, `⌘⇧Z` redoes,
`C` or Delete clears, and `[` and `]` change the width. With the text tool,
click to place text, type, and press Return or Escape to finish it. Leaving
Draw clears the sheet.

```bash
ed invoke screenInk screenInk.draw --json '{"tool":"arrow","color":"blue"}'
ed invoke screenInk screenInk.break --json '{"duration":"10m","message":"Back at 11"}'
```

## Operations

Every operation takes a JSON object and prints JSON. Errors print a readable
message on stderr and exit non-zero. Points are `[x, y]` pairs in screen
points, with the origin at the bottom left of the main display, as macOS
reports them. Unless noted, an operation prints the status.

| Operation | Input | Result |
| --- | --- | --- |
| `screenInk.status` | `{}` | The open mode (`off`, `zoom`, `draw`, `spotlight` or `break`), whether Screen Recording is allowed, the number of displays, the state of the open mode, the last error and the settings |
| `screenInk.zoom` | `{"scale":3}` | Opens live zoom on the display under the pointer, or changes the zoom while it is open. `scale` is 1 to 16 and defaults to the Start at setting |
| `screenInk.draw` | `{"tool":"pen","color":"red","width":4}` | Opens Draw, optionally with a tool, colour and width |
| `screenInk.spotlight` | `{"radius":200}` | Opens Spotlight, optionally with a circle radius from 40 to 800 points |
| `screenInk.break` | `{"minutes":10,"message":"Back soon"}` | Opens the break timer. Give one of `minutes` (1 to 99), `seconds`, or `duration` such as `90s`, `5m`, `1:30` or `1h` |
| `screenInk.toggle` | `{"mode":"draw"}` | Opens the mode, or leaves it if it is already open, like its shortcut |
| `screenInk.stop` | `{}` | Leaves the open mode |
| `screenInk.tool` | `{"tool":"highlighter"}` | Draw only: `pen`, `highlighter`, `arrow`, `line`, `rectangle`, `ellipse`, `text` or `eraser` |
| `screenInk.color` | `{"color":"green"}` | Draw only: `red`, `green`, `blue`, `yellow`, `orange`, `pink`, `purple`, `black` or `white` |
| `screenInk.width` | `{"width":8}` | Draw only: width from 1 to 24 points |
| `screenInk.shape` | `{"tool":"rectangle","points":[[100,100],[400,300]]}` | Draw only: adds a shape and prints it. Pens keep every point, other tools use the first and last, and text needs `text` |
| `screenInk.erase` | `{"x":250,"y":100}` | Draw only: removes the topmost shape at the point and prints `erased` and the number of `items` left |
| `screenInk.items` | `{}` | The shapes on the sheet, and `canUndo` and `canRedo` |
| `screenInk.undo` | `{}` | Draw only: undoes the last shape, erase or clear |
| `screenInk.redo` | `{}` | Draw only: redoes what was undone |
| `screenInk.clear` | `{}` | Draw only: clears the sheet, which can be undone |
| `screenInk.adjust` | `{"by":60}` | Break timer only: adds or removes seconds from what is left |
| `screenInk.pause` | `{}` | Break timer only: pauses or resumes the countdown |
| `screenInk.permission` | `{}` | Asks macOS for Screen Recording, or opens its pane in System Settings |

When the countdown reaches zero, the timer stays on screen and counts the
overtime, shown as `+0:42`, until you leave it.

## Settings

| Key | Default | Meaning |
| --- | --- | --- |
| `screenInkZoomLevel` | `2` | Zoom when it opens, 1.25 to 8 |
| `screenInkSmoothZoom` | `true` | Animate zoom changes |
| `screenInkColor` | `red` | Starting colour for Draw |
| `screenInkPenWidth` | `4` | Starting width for Draw, 1 to 24 points |
| `screenInkShowHints` | `true` | Show the key strip in Draw and the break timer |
| `screenInkSpotlightRadius` | `180` | Spotlight circle radius, 40 to 800 points |
| `screenInkSpotlightDim` | `65` | How much Spotlight dims the rest of the screen, 10 to 95 percent |
| `screenInkBreakMinutes` | `10` | Break timer length, 1 to 99 minutes |
| `screenInkBreakMessage` | `Back soon` | Message under the countdown |

```bash
ed config set screenInkZoomLevel 3
ed config set screenInkBreakMessage "Back at 11"
```
