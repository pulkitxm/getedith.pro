# `ed menu-bar-styles status`

[`ed menu-bar-styles`](./README.md)

[The `ed` command line](../README.md)

```bash
ed menu-bar-styles status [--json]
```

Reports whether a style is on, which one, whether it uses the light or dark look, and for each display whether it shows and why not. Display numbers in the table are the ones `display` takes. JSON output has `active`, `style`, `name`, `shape`, `look` (`light` or `dark`), `appearance` (`auto`, `light` or `dark`), `color` (`preset`, `theme` or `custom`), `customColor`, `tinted`, `supported`, `reduceTransparency`, `message` and `displays` (each with `id`, `number`, `name`, `width`, `height`, `barHeight`, `notch`, `enabled`, `showing` and `reason`: `turnedOff`, `autoHidden`, `noMenuBar`, `unsupported` or `styleOff`).
