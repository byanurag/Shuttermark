<img src="shuttermark.svg" width="96" alt="Shuttermark logo"/>

# Shuttermark

A focused screenshot and markup tool for Linux, built for GNOME on
Wayland (Fedora, Ubuntu, Arch, and other recent GNOME setups). See
[Compatibility](#compatibility) for other desktops.

## Screenshots

![Shuttermark window](screenshots/window.png)

## What it does

- Captures an interactive region via the XDG desktop screenshot
  portal, with a `gnome-screenshot -a` fallback where still available
- Opens existing PNG/JPEG/WebP images for annotation
- Draws freehand strokes, arrows, rectangles, ellipses, text, true
  pixelation and translucent highlights
- The **Select** tool (the default) moves marks by dragging the body,
  resizes via the square handles, and deletes with `Del` or the
  **Delete** button; `Ctrl+Z` undoes
- Right-drag moves a mark in any tool; hold `Shift` while drawing to
  start a new shape on top of an old one instead of moving it
- Drag the square handles around a selection to resize it (text
  scales its font size); the cursor shows the drag direction
- Clicking an OCR highlight with Select removes just that box
  (`Clear marks` removes everything)
- Arrow keys nudge the selection (`Shift` for bigger steps), `Tab`
  cycles through marks, `Ctrl+D` duplicates the selection
- Runs local OCR with Tesseract and places word-level highlight boxes
  over recognised text
- Copies a rendered PNG to the clipboard (`image/png`) or exports a PNG
- Keeps everything local; there is no upload or account

## Install

Fedora:
```bash
sudo dnf install python3-gobject python3-cairo gtk4 tesseract
```

Ubuntu / Debian:
```bash
sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-4.0 python3-cairo tesseract-ocr
```

Arch:
```bash
sudo pacman -S python-gobject python-cairo gtk4 tesseract tesseract-data-eng
```

openSUSE:
```bash
sudo zypper install python3-gobject python3-gobject-cairo python3-cairo typelib-1_0-Gtk-4_0 tesseract-ocr tesseract-ocr-traineddata-english
```

`tesseract` is only needed for OCR (add language packs such as
`tesseract-langpack-deu` when required). `gnome-screenshot` is only a
fallback on older sessions. Opening WebP images needs the WebP
image loader (`webp-pixbuf-loader` on most distros); PNG and JPEG
work out of the box.

Get the code:

```bash
git clone https://github.com/byanurag/Shuttermark.git
cd Shuttermark
```

You can run it straight from the checkout with `python3 shuttermark.py`,
or install it for your user:

```bash
install -Dm755 shuttermark.py ~/.local/bin/shuttermark
install -Dm644 shuttermark.desktop ~/.local/share/applications/shuttermark.desktop
install -Dm644 shuttermark.svg ~/.local/share/icons/hicolor/scalable/apps/shuttermark.svg
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

System-wide:

```bash
sudo install -Dm755 shuttermark.py /usr/local/bin/shuttermark
sudo install -Dm644 shuttermark.desktop /usr/local/share/applications/shuttermark.desktop
sudo install -Dm644 shuttermark.svg /usr/local/share/icons/hicolor/scalable/apps/shuttermark.svg
```

To uninstall (per-user install):

```bash
rm ~/.local/bin/shuttermark \
   ~/.local/share/applications/shuttermark.desktop \
   ~/.local/share/icons/hicolor/scalable/apps/shuttermark.svg
rm -r ~/.config/shuttermark   # optional: remove saved settings
```

## Run

```bash
shuttermark
```

Use **Capture region** to start. GNOME controls the selection overlay, which is
important on Wayland. Shortcuts: `Ctrl+S` save, `Ctrl+C` copy,
`Ctrl+Z` undo, `Ctrl+D` duplicate, `Del` delete selection,
arrows nudge, `Tab` cycles marks, `Esc` deselect, `F9` toggles the sidebar.

Text labels use the **Text size** control, render above busy
backgrounds with a soft shadow, and support multiple lines. Click an
existing label with the Text tool — or double-click it with Select —
to edit it.

Images open zoomed to fit so the whole screenshot is visible
(annotations still export at full resolution) and stay fitted when
you resize the window — until you zoom manually. Use **+ / −** or
`Ctrl+=` / `Ctrl+-` to zoom, the **Fit** button or `Ctrl+0` to fit
again.


You can also open any image directly (PNG, JPEG, or WebP):

```bash
shuttermark ~/Pictures/example.png
```

or right-click an image in Files → **Open With → Shuttermark**.

## Auto-open screenshots

While Shuttermark is open and **Auto-open screenshots** is ticked
(the default), it watches your Pictures folder (`~/Pictures`, or its
translated name such as `~/Bilder`) and its `Screenshots` subfolder.
New images in `Screenshots`, such as those made with GNOME's `PrtSc`
key, are loaded for annotation, as are files named `Screenshot*`
directly in Pictures. Untick it to
stop. Nothing is watched when the app is closed.

## Appearance

The **Appearance** menu in the sidebar follows your GNOME theme by
default (**System**). Pick **Light** or **Dark** to override it; the
choice is remembered in `~/.config/shuttermark/settings.ini`.

## Save location

The **Save location** button in the sidebar shows where exports go
(`~/Pictures` to start). Click it to pick another folder — the export
dialog opens there next time, and whichever folder you last export to
becomes the new default.

## Privacy

- No network access, telemetry, accounts or uploads
- OCR runs locally through the `tesseract` command; the temporary
  image it reads is deleted immediately afterwards
- The only file Shuttermark writes on its own is
  `~/.config/shuttermark/settings.ini` (theme and save folder)
- Use **Pixelate** rather than **Highlight** to hide secrets:
  pixelation replaces the pixels in the exported PNG, while a
  highlight is translucent and leaves the text readable

## Notes on Wayland

The app deliberately does not use `xwd`, ImageMagick display grabbing, or
other X11 assumptions. It captures through the XDG screenshot portal,
which hands the region selection to the compositor. A small
`gnome-screenshot` fallback remains for older setups.

## Compatibility

Needs Python 3.8+, GTK 4.6+ and PyGObject. Opening, annotating, OCR,
copying and exporting work on any Linux desktop; how capture behaves
depends on the desktop's screenshot portal:

| Desktop | Capture |
| --- | --- |
| GNOME 42+ (Wayland or X11) | Region selection, fully supported |
| KDE Plasma | Works through Plasma's own screenshot dialog |
| Sway, Hyprland and other wlroots compositors | Captures the whole screen (these portals have no region picker); crop isn't built in, so annotate as is |
| Cinnamon, MATE, Xfce (X11) | Works only if `gnome-screenshot` is installed; otherwise open existing images |

Developed on Fedora; Ubuntu 22.04+, Debian 12+ and Arch ship new
enough GTK and PyGObject versions. macOS and Windows are not supported.

## License

GPL-3.0-or-later (`SPDX-License-Identifier: GPL-3.0-or-later`), see `LICENSE`.

## Contributing

Bug reports and small pull requests welcome. Check with
`python3 -m py_compile shuttermark.py` before submitting. By
contributing you agree your changes will be released under
the same GPL-3.0-or-later license.
