<!-- SES Wiki | scripts/wiki.py | sha256=fe58889aa630d281b8893698d75299e9a40a00ed1a73432b992e27c8e1a8cb9a | Gallery.md -->
# Gallery

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery-zh-CN) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [Configuration examples](https://github.com/W-874/Serial-Experiments-Shell/wiki/Cookbook) · [All themes](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes)

## The bar on Sway

This is the default layout at 26 pixels. The calendar opens under the clock. On this desktop there's one workspace, no battery and no adjustable backlight.

![Default bar with a calendar and an empty area for the active window title](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-calendar.png)

The [minimal configuration](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/minimal.toml) keeps the workspace list, clock and audio. A laptop with a battery would show its charge here too.

![A single workspace on the left, time in the center and volume on the right](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-minimal.png)

Here the [full layout](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar) uses `height = 32` and `preset = "catppuccin-mocha"`.

![A taller bar with Catppuccin Mocha colors](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-full.png)

Both displays use `tokyo-night`. The one on the right overrides the [bar settings](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays) to show just the time at the original height.

![Two outputs side by side, a full bar on the left and a clock on the right](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-outputs.png)

## More layouts

The four views above use the system clock and real device readings in a separate, read-only Sway session. The [clock-only example](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml) below also uses system time. For the remaining examples we used sample data to avoid publishing personal information. The full bar uses Mock with a fixed clock, the panel shots use private services and sample applications, and the color previews are offline renders. See [image and font credits](https://github.com/W-874/Serial-Experiments-Shell/blob/main/THIRD_PARTY_NOTICES.md).

![The time centered in an otherwise empty black bar](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clock.png)

The [full example](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/full.toml) shows where a window title, a second workspace and battery charge fit.

![Two workspaces and a window title to the left of the clock, with device and session controls on the right](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/full-bar.png)

## Launcher and input methods

A notification and a volume indicator can appear while you type in the [launcher](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher). The [daily configuration](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml) puts volume changes at the bottom of the screen.

![Launcher at left, notification at top right and volume at the bottom](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/desktop.png)

The underlined pinyin is still being composed. Results change when the input method commits the character.

| Typing `lan` | After choosing `蓝` |
| --- | --- |
| ![An underlined search term above five apps](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-preedit.png) | ![Two matching applications, 蓝图 and 蓝天笔记](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-commit.png) |

## System controls

This [control center](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) pins the microphone, clipboard and lock buttons. The dimmed lock is unavailable in this session.

![Pinned controls including a dim lock](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/controls.png)

The [audio panel](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio) has separate sliders for the output and each playing application.

![Second output and microphone selected, with output at 38% and Studio at 22%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/audio.png)

Two [Wi-Fi networks](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios) have the same name. The padlock identifies the secured one.

![Two Studio networks, one secured and one open, and a third secured network](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/network.png)

Check marks identify connected Bluetooth devices. The keyboard and headphones also report their battery levels.

![Keyboard at 62%, headphones at 79% and a disconnected phone](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/bluetooth.png)

[Power profiles](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power) appear below the charge level when enabled and available.

![Battery charging at 66% and Balanced selected between Power Saver and Performance](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/battery.png)

## Calendar and notifications

Click the clock to see [playback controls](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media), recent notifications and the calendar together.

![Player above a notification on the left, month view on the right](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/media.png)

Applications can offer actions in a [notification](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications).

![A completed download with a View button and a close button](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/notification.png)

## Tray, clipboard and volume

A [system tray](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray) menu comes from the application. Its contents can change while it's open.

![A More submenu, a checked notifications option and an unavailable item](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/tray.png)

Search [clipboard history](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard) from the box above the list. The same panel has controls to pause collection and clear the list.

![Clipboard search with a selected note about photos](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clipboard.png)

This [volume indicator](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays) appears just below the bar.

![Speaker and segmented meter showing 63%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/osd.png)

## Dark and light themes

The same panel in the default `ses` colors and `catppuccin-latte`.

![Black panels, light text and blue highlights](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/ses.png)

![Pale panels, dark text and purple highlights](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/catppuccin-latte.png)

[Compare all ten presets](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes) · [Customize and export colors](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes)
