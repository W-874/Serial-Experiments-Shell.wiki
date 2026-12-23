<!-- SES Wiki | scripts/wiki.py | sha256=c5e0294ff5af66d2a03baa7f836ebe942ba32a6041efdb6107b180ca7af01076 | Modules.md -->
# Modules

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules-zh-CN) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [Configuration](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration) · [CLI and IPC](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC)

Start with the [clock and calendar](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml) for a small bar, [standalone panels](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/standalone.toml) to keep your current bar, or the [daily desktop](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml) to try the full shell. The last example enables clipboard history, notifications, the tray and wallpaper. Check who already provides those roles before starting it.

## Find a module

Use the ID in `[modules]`. **Default** describes the configuration before checking the backend, devices and permissions. **Panel** gives the argument to `ses open` or `ses toggle`. **Topic** gives the argument to `ses get` or `ses subscribe`. A dash means that interface is absent.

| Guide and ID | Default | Entry point | Panel | Topic |
|---|---|---|---|---|
| [Launcher](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher) and [desktop actions](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher#desktop-actions) · `launcher` | On | Left | `launcher` | — |
| [Workspaces](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar#workspaces) · `workspaces` | On | Left | — | — |
| [Window title](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar#window-title) · `window-title` | On | Left | — | — |
| [Clock](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar#clock) and [hub](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#hub) · `clock` | On | Center | `clock` or `hub` | — |
| [Calendar](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#calendar) · `calendar` | On | Hub | `calendar` | — |
| [Media and MPRIS](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media) · `media` | On | Hub | `media` | `media` |
| [Notifications](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications), [history](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications#notification-history) and [do not disturb](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications#do-not-disturb-and-popup-timing) · `notifications` | Off | Hub and popups | `notifications` | `notifications` |
| [Bluetooth](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios#bluetooth) · `bluetooth` | On | Right | `bluetooth` | `bluetooth` |
| [Network](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios#network) · `network` | On | Right | `network` | `network` |
| [Audio](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio) and [per-app volume](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio#per-application-volume) · `audio` | On | Right | `audio` | `audio` |
| [Microphone](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio#microphone) · `microphone` | On | Control center | `microphone` | `microphone` |
| [Brightness](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power#brightness) · `brightness` | On | Right | `brightness` | `brightness` |
| [Battery](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power#battery) · `battery` | On | Right | `battery` | `battery` |
| [Power profiles](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power#power-profiles) · `power-profiles` | Off | Battery panel | `power-profiles` | `power-profiles` |
| [Control center](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#control-center) · `control-center` | On | Right | `control-center` | — |
| [Session menu](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session#session-menu) · `power` | On | Right | `power` or `session` | `session` |
| [Lock request](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session#lock-requests) · `lock` | On | Control center and session menu | `lock` | — |
| [Display hint](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#display-and-keyboard-hints) · `display` | On | Control center | — | — |
| [Keyboard hint](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#display-and-keyboard-hints) · `keyboard` | On | Control center | — | — |
| [Night light simulation](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#night-light-simulation) · `night-light` | On, mock only | Control center and brightness panel | — | — |
| [Nearby demo](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels#nearby-demo) · `nearby` | Extension off | Control center if enabled | `nearby` | — |
| [System tray](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray) · `tray` | Off | Right or control center | `tray` | `tray` |
| [Clipboard history](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard) and [privacy](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard#clipboard-privacy) · `clipboard` | Off | Right or control center | `clipboard` | — |
| [On-screen display](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays#on-screen-display) · `osd` | Off | Level changes | — | — |
| [Wallpaper](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays#wallpaper) · `wallpaper` | Off | Background layer | — | — |

The [bar](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar#arrange-the-bar) has its own `[bar]` table. [Multiple outputs](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays) use named `[outputs]` entries. The [hub and control center](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) serve different purposes. Click the time for your calendar, player and notifications. Use the control center for device controls and shortcuts.

## Show, hide or disable

- Removing `audio` from `bar.right` leaves its panel available. Automatic collection can put it in the control center. Excluding it there still permits `ses open audio`.
- Setting `modules.audio = false` disables that module everywhere. `microphone` has its own switch, even though the two share a sound server.
- Setting `bar.enable = false` keeps independent panels and enabled background roles. A hidden icon does not stop clipboard collection or release a notification service name.
- A module can be idle until an output, panel, OSD or IPC client needs it. Check `ses stats` for the running instance and see the [configuration guide](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration) for file selection and reload rules.

Each TOML block is valid as a separate file. When combining examples, merge keys into existing tables and keep any required asset settings. When trying an unfamiliar setup, use a spare Wayland session. `--mock` simulates devices but still creates real Wayland surfaces. `--read-only` limits native actions but can still display private titles, wallpaper and level changes.
