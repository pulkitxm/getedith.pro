# Screen Saver

Screen Saver is the Edith extension (`screenSaver`, page under Media, command `ed screen-saver`) that fades an idle screen drawn by Edith onto every display after a few minutes without input, and fades it out again at the first key press, click or real mouse movement. It is not a macOS screen saver (`.saver` bundle), it never locks the Mac and it never asks for a password: lock the Mac yourself when you leave it.

## Scenes

There are eight scenes, all drawn by Edith with SwiftUI: Flip Clock, Word Clock, Quiet Dial, Colour Drift, Starfield, Night Rain, Photo Drift and Desk Board. Nothing is downloaded.

- Photo Drift slowly pans and fades through pictures in the folder chosen in Screen Saver settings. It reads only files stored on this Mac: files that live only in the cloud and folders on network volumes are skipped, and nothing is copied.
- Desk Board shows the time and date, plus your next event when Calendar is installed, turned on and allowed to read calendars, and what is playing when Music publishes it. Without them the board shows only the time and date. Presenter's hidden categories hide the event and the track.

The gallery shows a still of each scene. Only the card under the pointer, or the selected one when the pointer is elsewhere, moves. Preview full screen shows the selected scene now.

## When it starts

It starts after the idle minutes in Screen Saver settings (10 by default, 1 to 120) without a key press, click, scroll or mouse movement. It waits instead of starting while:

- an app keeps the display awake, as video players and call apps do (command-line keep-awake tools and Edith itself do not count),
- the microphone or a camera is in use,
- Presenter is on, for example while it detects screen sharing or a meeting (without Presenter, Edith does not detect screen sharing),
- a full screen app is in front, unless Wait while a full screen app is in front is off,
- battery saver is on, the screen is locked or the display sleeps.

Start now on the Home widget, Preview full screen, the shortcut (Control-Option-Command-S by default, changeable in Screen Saver settings) and `ed screen-saver start` show it at once, even while an app keeps the display awake, a call is on, Presenter is on or a full screen app is in front, but not while the screen is locked, the display sleeps or battery saver is on. The press that started it and anything in the first second are ignored.

## When it ends

Any key, click or scroll, or moving the mouse more than a few points, fades it out, and the idle timer starts again. It ends at once, without a fade, when the display sleeps or the screen locks, and it fades out when battery saver turns on, or when Presenter turns on while it started by itself.

## What it costs

While waiting, Edith reads the idle time once and sleeps until the scene could start, at least 30 seconds between checks. Locked screens, sleeping displays and battery saver wait for the system to say they changed instead of checking. The checks for video, calls, Presenter and full screen apps run only when the idle time is up. While it shows, moving scenes draw at most 30 frames a second (15 if chosen, Colour Drift at 15), clocks redraw once a second and Word Clock once a minute. When it ends, its windows and views are removed, so nothing draws.

## Home widget

The Screen Saver widget shows the chosen scene with a still, when it starts or what it waits for, Previous and Next to change the scene, Start now, and Off or Turn on.
