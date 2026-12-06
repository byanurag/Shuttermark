<img src="shuttermark.svg" width="96" alt="Shuttermark logo"/>

# Shuttermark

**A screenshot markup tool made for GNOME.**

Shuttermark does not take screenshots itself. It asks GNOME's own
screenshot tool to capture the screen, then gives you a canvas to edit
the result: draw arrows and boxes, add text, highlight or pixelate
parts of the image, and copy or save it.

![Shuttermark window](screenshots/window.png)

> [!NOTE]
> Shuttermark is built for and tested on **GNOME only** (GNOME 42+,
> Wayland or X11). Other desktops are not supported. See
> [Other desktops](#other-desktops).

## Contents

- [Features](#features)
- [Usage](#usage)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Settings](#settings)
- [Privacy](#privacy)
- [How capture works](#how-capture-works)
- [Other desktops](#other-desktops)
- [Contributing](#contributing)
- [License](#license)

## Features

**Capture**
- **Capture region** opens GNOME's screenshot selector; the result
  loads straight into the editor
- Screenshots taken with GNOME's `PrtSc` key open automatically while
  Shuttermark is running
- Open existing PNG, JPEG or WebP images too

**Mark up**
- Pen, arrow, rectangle, ellipse and multi-line text
- Highlight (translucent) and pixelate (actually replaces pixels)
- Move, resize, duplicate and delete any mark; undo with `Ctrl+Z`
- OCR: finds text in the image with Tesseract and highlights each word

**Share**
- Copy the finished image to the clipboard, or export a PNG
- Everything stays on your machine: no uploads, no account

## About this repository

This repository is public so people can read the code. It is not
packaged or distributed, and no installation instructions are provided.

## Usage

**Basic workflow**
1. Click **Capture region** and select an area with GNOME's selector
   (or press `PrtSc` while Shuttermark is open).
2. Pick a tool from the sidebar and mark up the image.
3. Press `Ctrl+C` to copy or `Ctrl+S` to save.

**Tips**
- **Select** is the default tool. Drag a mark to move it, drag its
  square handles to resize it (text changes font size).
- Right-drag moves a mark with any tool. Hold `Shift` while drawing to
  start a new shape on top of an existing one.
- To edit text, click it with the Text tool or double-click it with Select.
- With Select, click one OCR box to remove it; **Clear marks** removes all.
- Images open fitted to the window. Zoom with **+ / −** and use
  **Fit** to go back. Exports are always full resolution.
- To hide passwords or personal data, use **Pixelate**, not
  **Highlight**. A highlight is see-through and leaves text readable.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+S` | Save as PNG |
| `Ctrl+C` | Copy image to clipboard |
| `Ctrl+Z` | Undo |
| `Ctrl+D` | Duplicate selected mark |
| `Del` | Delete selected mark |
| Arrow keys | Nudge selected mark (`Shift` for bigger steps) |
| `Tab` | Cycle through marks |
| `Esc` | Deselect |
| `Ctrl+=` / `Ctrl+-` | Zoom in / out |
| `Ctrl+0` | Fit image to window |
| `F9` | Show / hide sidebar |

## Settings

All in the sidebar, saved to `~/.config/shuttermark/settings.ini`.

- **Auto-open screenshots** (on by default): while Shuttermark is
  open, new screenshots in `~/Pictures/Screenshots` (or files named
  `Screenshot*` in `~/Pictures`) load automatically. The folder name
  follows your language, for example `~/Bilder`. Nothing is watched
  when the app is closed.
- **Appearance**: follows your GNOME light/dark setting by default.
  Choose **Light** or **Dark** to override it.
- **Save location**: where exports go, `~/Pictures` at first. The
  folder you last saved to becomes the new default.

## Privacy

- No network access, telemetry, accounts or uploads.
- OCR runs locally with `tesseract`. Its temporary image is deleted
  right after.
- The only file Shuttermark writes on its own is its settings file.

## How capture works

Shuttermark leaves screen capture to GNOME. It requests a screenshot
through the XDG desktop screenshot portal, which on GNOME opens
GNOME Shell's built-in screenshot UI. On older GNOME sessions without
the portal it falls back to `gnome-screenshot -a`.

This is why it works properly on Wayland: GNOME handles the screen
access and region selection, and Shuttermark only receives the
finished image to edit. It does not use X11 tools such as `xwd` or
ImageMagick screen grabbing.

## Other desktops

Shuttermark is a GNOME app and is only supported on GNOME. On other
desktops, opening and editing existing images may still work, but
capture depends on that desktop's screenshot portal and may behave
differently or not at all. Bug reports for non-GNOME desktops are
low priority. macOS and Windows are not supported.

## Contributing

Bug reports and small pull requests are welcome. Before submitting,
check that the code compiles:

```bash
python3 -m py_compile shuttermark.py
```

By contributing, you agree your changes are released under
GPL-3.0-or-later.

## License

GPL-3.0-or-later. See [`LICENSE`](LICENSE).
