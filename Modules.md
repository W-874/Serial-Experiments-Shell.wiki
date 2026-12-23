<!-- SES Wiki | scripts/wiki.py | sha256=f9d92468435382aea0cf2e2149edb66cb8d45379a4ab95ede482f09e83eede9d | Modules.md -->
# Features and modules

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules-zh-CN) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [Bar layout](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar) · [Panel controls](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) · [Shortcuts](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors)

Start with the [default bar](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery), a [clock and calendar](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml) or [panels alongside another bar](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/standalone.toml).

Use the **module ID** under `[modules]` in [config.toml](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration). For example, `audio = false` turns off playback controls everywhere. To keep the panel on a shortcut, leave audio enabled and remove it from `bar.right`.

The **panel** column gives the names for `ses open` and `ses toggle`. **Topic** lists the names you can use with `ses get` and `ses subscribe`. A dash means there's no separate command of that kind.

## Enabled by default

What you see depends on the compositor, available devices and the space on each display. Click the time to open the hub. The control center gathers shortcuts that don't fit on the bar.

| Feature | Module ID | Where to find it | Panel | Topic |
| --- | --- | --- | --- | --- |
| [Application launcher](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher) | `launcher` | Left | `launcher` | — |
| [Workspaces](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar) | `workspaces` | Left | — | — |
| [Window title](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar) | `window-title` | Left | — | — |
| [Clock and hub](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) | `clock` | Center | `clock` or `hub` | — |
| [Calendar](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) | `calendar` | Hub | `calendar` | — |
| [Media player](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media) | `media` | Hub | `media` | `media` |
| [Bluetooth](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios) | `bluetooth` | Right | `bluetooth` | `bluetooth` |
| [Network](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios) | `network` | Right | `network` | `network` |
| [Volume and playback streams](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio) | `audio` | Right | `audio` | `audio` |
| [Microphone](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio) | `microphone` | Control center | `microphone` | `microphone` |
| [Backlight](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power) | `brightness` | Right | `brightness` | `brightness` |
| [Battery](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power) | `battery` | Right | `battery` | `battery` |
| [Control center](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) | `control-center` | Right | `control-center` | — |
| [Session menu](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session) | `power` | Right | `power` or `session` | `session` |
| [Lock screen](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session) | `lock` | Session menu and control center | `lock` | — |
| [Display settings hint](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) | `display` | Control center | — | — |
| [Keyboard settings hint](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) | `keyboard` | Control center | — | — |

## Optional features

The [daily desktop example](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml) brings several of these together. If another program already handles notifications, the clipboard or the desktop background, pick the parts you want from the individual guides. Turning off the bar leaves enabled services running.

| Feature | Module ID | Where to find it | Panel | Topic |
| --- | --- | --- | --- | --- |
| [Notifications and history](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications) | `notifications` | Hub and popups | `notifications` | `notifications` |
| [System tray](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray) | `tray` | Right or control center | `tray` | `tray` |
| [Clipboard history](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard) | `clipboard` | Right or control center | `clipboard` | — |
| [Power profiles](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power) | `power-profiles` | Battery panel | `power-profiles` | `power-profiles` |
| [Wallpaper](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays) | `wallpaper` | Desktop background | — | — |
| [On-screen display](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays) | `osd` | Volume or brightness change | — | — |

[Choosing what runs in the background](https://github.com/W-874/Serial-Experiments-Shell/wiki/Cookbook) · [All configuration fields](https://github.com/W-874/Serial-Experiments-Shell/wiki/Fields) · [Command line](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC)
