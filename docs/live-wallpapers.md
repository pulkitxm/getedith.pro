# Live wallpapers

Live Wallpapers is the Edith extension (`liveWallpapers`, page under Media, command `ed wallpapers`) that shows an animated scene or a looping video of your own behind every window. This page explains the scenes, how the wallpaper sits on the desktop, when it rests, what it does to the macOS desktop picture, and what it cannot do.

## Scenes

There are 48 scenes, each drawn by Edith from a small Metal shader rather than from images or video, in six groups:

- Sky and space: Aurora Curtains, Starfield, Nebula, Spiral Galaxy, Event Horizon, Ringed Planet, Meteor Shower and Moonrise.
- Nature: Ocean Swell, Fireflies, Dune Ripples, Misty Peaks, Mirror Lake, Foggy Pines, Windy Meadow, Drifting Clouds, Thunderstorm, Snowfall, Blossom Breeze, Autumn Leaves, Sunlit Shallows, Koi Pond and Jellyfish.
- Abstract: Colour Drift, Ink Clouds, Mesh Gradient, Lava Lamp, Plasma, Silk Folds, Flow Lines, Topography, Bokeh Lights and Iridescent Foil.
- Geometric: Tile Shift, Hex Pulse, Stained Glass, Kaleidoscope, Bauhaus, Truchet Weave and Halftone Waves.
- Retro: Retro Sunset, Code Rain, Circuit Board and Hyperspace.
- Cozy: Rain on Glass, Night City, Fireplace and Lantern Festival.

Every scene has three or four colour presets. The scenes download once to an activated Edith and then work offline; they look the same on every Mac.

The gallery shows a still of each scene, and the chips above it narrow the gallery to one group. Only the card under the pointer, or the one you last picked when the pointer is elsewhere, moves, so the page itself stays cheap. Click a colour dot to pick a preset, then Apply.

## Your own video

Your own video loops a local file, muted, filling the screen and cropping the edges when the shapes differ. Edith plays the file where it is and never copies it. The video never keeps the display awake.

## Where the wallpaper sits

Each covered display gets a borderless window at the desktop level: above the macOS desktop picture, below the desktop icons and every app window. It shows on every Space, ignores the mouse, and follows displays as they are connected, removed or change resolution. Apply covers all displays or one; the page shows a display picker when more than one display is connected, and `--display` takes the numbers `ed wallpapers status` prints.

## When it rests

A resting wallpaper stops drawing completely and keeps its last frame on screen. It rests:

- while every part of a display's wallpaper is covered by windows (each display rests on its own),
- while a full screen app owns the display,
- while the displays sleep or the screen is locked,
- under battery saver (Settings > General > Battery),
- on battery, when Rest on battery is on in Live Wallpapers settings,
- and while you pause it from the page, the Home widget or `ed wallpapers pause`.

Scenes draw at 30 frames per second, or 15 when you choose it in settings. Balanced detail draws at half resolution and scales up, which looks the same for these soft scenes and costs a quarter of the pixels. Measured on an Apple silicon Mac, one scene at 1512 by 982 pixels and 30 frames per second used under 1% of one CPU core and about 2 ms of GPU time per frame, and no scene takes more than about 1 ms of GPU time at the Balanced half resolution; a resting wallpaper does no work at all.

## The macOS desktop picture

When Set the desktop picture to a still of the scene is on (the default), Edith also renders a still of the scene at each display's full resolution, or a frame of your video, and makes it the macOS desktop picture. The desktop then looks right while the wallpaper rests, while Edith starts, and after Edith quits. Before the first change on a display Edith remembers that display's own picture, and it never mistakes one of its stills for yours. Off, turning the option off, narrowing the wallpaper to fewer displays, and disabling or removing Live Wallpapers each put the remembered pictures back and delete the stills.

## What it cannot do

The lock screen keeps its own picture: live wallpapers do not reach the lock screen or the login window. A wallpaper only moves while Edith runs; after Edith quits the desktop shows the still.

## Home widget

The Live Wallpapers widget shows the current scene with a still, whether it is moving, resting or paused, and the reason it rests. It has Previous and Next to walk the gallery, Pause or Resume, and Off, or Turn on when the wallpaper is off.
