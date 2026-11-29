# RGB + Display Widget

A small [Quickshell](https://quickshell.org) (QML) panel for controlling my PC's RGB lighting and the screen on my
TRYX Panorama SE cooler on Linux.

<p align="center">
  <img src="docs/images/lighting.png" alt="Lighting tab" width="300">
  &nbsp;&nbsp;
  <img src="docs/images/display.png" alt="Display tab" width="300">
</p>

## Why I made it

I wanted an easier way to use [OpenRGB](https://openrgb.org) and my TRYX display from a QML widget in my bar. It's built for my own machine, so it may need changes to work on yours.

## What it does

- **Lighting:** set colour, brightness and mode for all devices or one at a time.
- **Presets:** save the whole lighting setup and switch back with one click. **White** is there by default.
- **Restore at login:** brings back the last lighting I used.
- **Display:** play videos, GIFs and images on the cooler. Anything dropped into `~/Videos/tryx-display/` shows up
  in the widget.

## How it works

```
QML panel (qml/) ──▶ backend/rgb-ctl    ──▶ openrgb
                 ──▶ backend/tryx-ctl   ──▶ reed-tpse ──▶ cooler
                 ──▶ backend/tryx-sync  ──▶ ffmpeg + adb (drop folder)
```

The panel only runs these scripts, so they also work from a terminal. Settings and presets are saved in
`~/.config/rgb-display-widget/`.

## Setup

Needs Quickshell, OpenRGB, `adb`, `ffmpeg` and `python3`, plus `git`, `cmake` and a C++ compiler to build
[reed-tpse](https://github.com/fadli0029/reed-tpse). Your user must be in the `uucp` (or `dialout`) group to reach the
cooler.

```sh
./install.sh reed-tpse                # build the display driver, with the fixes in patches/
./install.sh                          # link the scripts and check dependencies
./install.sh autostart                # restore lighting at login
./install.sh serpantinum --enable     # add the button to the Serpantinum bar, then: serpantinum reload
```

To try it in its own window: `quickshell -p qml/shell.qml`

## Handy commands

```sh
rgb-ctl apply all Static FF8800 -     # device, mode, colour, brightness ("-" = skip)
rgb-ctl preset save "Night"           # also: list, apply, delete, rename
rgb-ctl restore                       # reapply the last lighting
tryx-ctl state                        # what's on the cooler
```

## Good to know

- Lighting changes take a few seconds. Running the optional `systemd/openrgb-server.service` makes them faster.
- Only lighting set through this widget or `rgb-ctl` is remembered.
- Brightness works by dimming the colour, so animated effects ignore it.
- Split-screen on the cooler doesn't work yet; see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Credits

Built on [OpenRGB](https://openrgb.org) and [reed-tpse](https://github.com/fadli0029/reed-tpse) by fadli0029 (MIT).
Not affiliated with TRYX. The cooler's protocol is reverse-engineered, so use it at your own risk.
