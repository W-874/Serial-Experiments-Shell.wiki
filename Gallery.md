<!-- SES Wiki | scripts/wiki.py | sha256=ad2145b15515bd288b066f4f912e2eb9aa65c7d6bfa21e2d732591f2e95c8c7c | Gallery.md -->
# SES gallery

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery-zh-CN) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [Installation](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation) · [Modules](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules)

These screenshots show SES running on [isolated Sway displays](https://github.com/W-874/Serial-Experiments-Shell/blob/main/scripts/headless.py) with a solid background. Device readings, network names, apps, notifications and clipboard entries are synthetic. The full bar uses `--mock`. The other live views use the native backend with private services or virtual devices where needed. The palette previews are offline renders.

See the [third-party notices](https://github.com/W-874/Serial-Experiments-Shell/blob/main/THIRD_PARTY_NOTICES.md) for font and icon credits, including the NixOS logo used for the launcher.

[Bars](#two-bar-layouts) · [Daily desktop](#daily-desktop) · [Chinese input](#chinese-input-in-the-launcher) · [Controls](#control-center) · [Wi-Fi and Bluetooth](#wi-fi-and-bluetooth) · [Media](#media-history-and-calendar) · [Clipboard](#clipboard-history) · [Palettes](#palette-comparison)

## Two bar layouts

The [clock example](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml) leaves the sides empty. The time comes from the system clock.

![A black bar with just the time centered above a blue-gray background](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clock.png)

The [full bar](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/full.toml) adds the launcher, workspaces, window title, device indicators and session controls. Here the mock backend supplies the two workspaces, title and device values. The clock is fixed.

![Two workspace indicators and the title Desktop on the left, time in the middle and Bluetooth, Wi-Fi, audio, brightness, battery, control center and power on the right](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/full-bar.png)

See [bar layout and desktop information](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar) for the compositor support needed to show your own workspaces and window titles.

## Daily desktop

The [daily configuration](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml) enables the tray, notifications, clipboard history and wallpaper. The [isolated desktop session](https://github.com/W-874/Serial-Experiments-Shell/blob/main/scripts/desktop/test_daily.py) keeps the launcher focused while a notification offers an action and a volume change appears at the bottom.

![Launcher with Calendar, Files, Notes and Viewer on the left, file delivery notification on the right and volume at 42% below](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/desktop.png)

## Chinese input in the launcher

The [launcher](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher) underlines the pinyin while a [scripted Wayland input method](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/test-ime.rs) is composing a character. All five apps stay visible until the input method commits `蓝`. Read-only mode allows searching but prevents launching an app.

| Composing `lan` | Committed `蓝` |
| --- | --- |
| ![Underlined pinyin lan above all five application entries](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-preedit.png) | ![The committed character 蓝 filters the list to 蓝图 and 蓝天笔记](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-commit.png) |

## Control center

The [control center](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) in the daily configuration pins the microphone, clipboard and lock controls. Lock is unavailable in this session.

![A row with microphone and clipboard controls and a dimmed lock icon](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/controls.png)

## Audio and microphone

A private PulseAudio server supplies two outputs, two microphones and a playback stream. The [audio panel](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio) shows the stream and output volumes separately.

![Audio panel with the second output and microphone selected, output at 38% and the Studio stream at 22%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/audio.png)

## Wi-Fi and Bluetooth

The [network and Bluetooth panels](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios) use [simulated NetworkManager and BlueZ services](https://github.com/W-874/Serial-Experiments-Shell/blob/main/scripts/devices/test_radios.py) on a private bus. The two Studio rows show how an open network and a secured network can share a name.

![Wi-Fi panel with a locked Studio network at 70%, an open Studio network at 91% and a third secured network at 65%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/network.png)

Check marks identify the connected Bluetooth devices. Here both report a battery level. No physical device was paired for this capture.

![Bluetooth panel with a connected keyboard at 62% battery, connected headphones at 79% and a disconnected phone](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/bluetooth.png)

## Battery and power profiles

[Power profiles](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power) appear below the battery status when enabled and available.

![Battery charging at 66% with Balanced selected between Power Saver and Performance](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/battery.png)

## Media, history and calendar

Click the clock to see the [media player](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media) alongside the calendar and notification history. The example player supplies synthetic track information over MPRIS.

![Hub with playback controls and a progress bar above one notification on the left and a monthly calendar on the right](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/media.png)

## Tray menu

The [tray](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray) displays the menu supplied by the application.

![Tray menu with a More submenu, a checked notifications option and an unavailable item](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/tray.png)

## Notifications

An application can include an action in a [notification popup](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications).

![Download complete notification in the upper right with a View action and a close button](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/notification.png)

## Clipboard history

The [clipboard panel](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard) shows one example note copied inside the isolated session.

![Clipboard search field, privacy and clear controls, and a selected example note about organizing photos](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clipboard.png)

## Volume indicator

The [on-screen display](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays) appears near the top in this configuration. The daily desktop above places it near the bottom.

![Volume indicator centered below the bar with a speaker icon, a segmented meter and 63%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/osd.png)

## Palette comparison

SES rendered the same mock hub twice on a 960 × 352 canvas with a fixed clock. Compare the default `ses` preset with `catppuccin-latte`.

![Default SES palette with black panels, light text and blue highlights](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/ses.png)

![Catppuccin Latte palette with pale panels, dark text and purple highlights](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/catppuccin-latte.png)

[Browse all ten palettes](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes) or [customize and export colors](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes).
