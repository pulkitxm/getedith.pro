# Cursor effects

Cursor Effects is the Edith extension (`cursorEffects`, page under Mac Utilities, command `ed cursor-effects`) that draws trails, click effects and presenter tools around the mouse pointer. It is the companion to Cursor Packs: Cursor Packs changes the pointer image, Cursor Effects draws around it.

## What it draws

- Trails: 26 styles in four families, filtered on the page. Strokes: Comet, Ribbon, Ink Brush, Prism Band, Soft Glow, Laser, Lightning, Helix, Chalk and Marching Ants. Sparkles: Stardust, Starfall, Bubbles, Spray Paint, Sonar and Bead Chain. Nature: Snowfall, Autumn Leaves, Petals, Flame, Smoke and Fireflies. Playful: Pixel Blocks, Confetti, Hearts and Echo. Every style is drawn procedurally from the pointer path. Each one has its own colours or uses one of fifteen palettes, and Trail length and Trail size set how long it lingers and how wide it draws.
- Click effects: Ripple, Burst, Target Ring, Pulse, Shockwave, Focus Corners, Orbit, Sparkle, Star Pop, Bloom, Heart Pop, Confetti Pop and Firework, with one colour for left clicks and another for right clicks (eleven colours to choose from).
- Spotlight: dims every display except a circle around the pointer while its shortcut (Control Option S by default) is held, or until it is pressed again in Toggle mode.
- Highlight ring: a ring that stays around the pointer for recordings and demos.

## How it draws

Effects draw in one borderless, transparent window per display. The windows ignore the mouse, never become key, join every Space, appear over full screen apps and sit at the screen saver window level, the level Keystroke Highlight uses, which is above normal windows and menus and below the pointer. They are rebuilt when displays are added, removed or rearranged.

The trail and click geometry is computed once per frame and handed to a small pool of Core Animation shape layers with implicit animations turned off. SwiftUI is not involved in the overlay. A display link on the display under the pointer, capped at 60 frames per second, runs only while a trail or click effect is fading. When the pointer stops and the last effect has faded, the display link is invalidated and the windows are ordered out, so a still pointer costs no timers and no frames. The ring and spotlight are redrawn only when the pointer moves. `CursorEffectsCostTests` measures the drawing path with a timer frame source standing in for the display link: it moves a synthetic pointer for one second over a full size overlay canvas, then checks that the frame source stops and almost no CPU is used while the pointer is still.

## Permissions

Pointer tracking uses a global and a local `NSEvent` monitor for mouse moves, drags and button presses. Mouse event monitors do not need Accessibility or Input Monitoring; only keyboard events do, and Cursor Effects reads no keys. The spotlight shortcut is a system hot key registered through Edith's shortcut registrar, and its release is read from the same hot key events, which also need no permission. This is what the macOS API contract says; it has not yet been confirmed on a running macOS 27 build.

## When effects pause

- Apps listed in Off in these apps: trails, clicks and the ring stop while that app is in front.
- Pause behind full screen apps (on by default): trails, clicks and the ring stop while the front app covers a whole display, which includes full screen video.
- Hide trails while sharing the screen (on by default): trails and click effects hide while Presenter publishes that the screen is shared. A Presenter that is starting, stopped or failed does not hide them. The spotlight and ring stay, since they are meant for presenting. Edith only listens for that state while the setting is on and effects are on.
- Battery saver, a locked screen and sleeping displays stop everything, including the spotlight, until they end.

While nothing is turned on, Cursor Effects follows no pointer and listens for nothing but its shortcut.
