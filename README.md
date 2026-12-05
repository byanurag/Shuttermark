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
- [Install](#install)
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

## Install

### 1. Dependencies

| Distro | Command |
| --- | --- |
| Fedora | `sudo dnf install python3-gobject python3-cairo gtk4 tesseract` |
| Ubuntu / Debian | `sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-4.0 python3-cairo tesseract-ocr` |
| Arch | `sudo pacman -S python-gobject python-cairo gtk4 tesseract tesseract-data-eng` |
| openSUSE | `sudo zypper install python3-gobject python3-gobject-cairo python3-cairo typelib-1_0-Gtk-4_0 tesseract-ocr tesseract-ocr-traineddata-english` |

Requires Python 3.8+, GTK 4.6+ and PyGObject.

Optional extras:
- `tesseract` is only needed for OCR. Add language packs (for example
  `tesseract-langpack-deu`) for other languages.
- WebP images need `webp-pixbuf-loader`. PNG and JPEG work out of the box.

### 2. Get the code

```bash
git clone https://github.com/byanurag/Shuttermark.git
cd Shuttermark
```

You can now run it directly with `python3 shuttermark.py`, or install it.

### 3. Install for your user

```bash
install -Dm755 shuttermark.py ~/.local/bin/shuttermark
install -Dm644 shuttermark.desktop ~/.local/share/applications/shuttermark.desktop
install -Dm644 shuttermark.svg ~/.local/share/icons/hicolor/scalable/apps/shuttermark.svg
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

<details>
<summary>System-wide install</summary>

```bash
sudo install -Dm755 shuttermark.py /usr/local/bin/shuttermark
sudo install -Dm644 shuttermark.desktop /usr/local/share/applications/shuttermark.desktop
sudo install -Dm644 shuttermark.svg /usr/local/share/icons/hicolor/scalable/apps/shuttermark.svg
```

</details>

<details>
<summary>Uninstall</summary>

```bash
rm ~/.local/bin/shuttermark \
   ~/.local/share/applications/shuttermark.desktop \
   ~/.local/share/icons/hicolor/scalable/apps/shuttermark.svg
rm -r ~/.config/shuttermark   # optional: remove saved settings
```

</details>

## Usage

Start it from the app grid, or from a terminal:

```bash
shuttermark                         # open the editor
shuttermark ~/Pictures/example.png  # open an image
```

You can also right-click an image in Files and choose
**Open With → Shuttermark**.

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
