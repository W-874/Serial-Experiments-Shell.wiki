<!-- SES Wiki | scripts/wiki.py | sha256=fb323234fe1b29364f9d9fdb77e23e229bca07e8c87f793f593a945bfec5bf0a | CLI-and-IPC.md -->
# Command line

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC-zh-CN) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [Keyboard shortcuts](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors) · [IPC and scripts](https://github.com/W-874/Serial-Experiments-Shell/wiki/IPC) · [Theme commands](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes)

To put the launcher on a shortcut, bind `ses toggle launcher` in your compositor. To open the sound panel from a terminal on the same Wayland display, use `ses open audio`. The commands here work in sh, Bash, zsh and fish.

## Start and stop SES

| Command | When to use it |
| --- | --- |
| `ses daemon` | Start SES in the foreground. Leave this terminal open |
| `ses daemon --config FILE` | Pick a different configuration for this run |
| `ses daemon --read-only` | Inspect live readings without making changes to devices |
| `ses check-config` | Find the [selected configuration](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration#file-locations) and check it without starting SES |
| `ses check-config --config FILE` | Check an existing file, including active wallpaper and cover images |
| `ses reload` | Reread the same file, for instance after replacing a picture |
| `ses stats` | Find display names, the active panel, service availability and resource use |
| `ses quit` | Exit SES on this display. Other applications keep running |

One instance can run on each display. Use `--config` and `--read-only` together if needed. The latter lasts until exit. You can search applications, view panels and display a bar, wallpaper or on-screen indicators. Launching programs, switching workspaces, controlling devices and running the clipboard, notification or tray services are blocked. See [using SES alongside another shell](https://github.com/W-874/Serial-Experiments-Shell/wiki/Migration).

`check-config` prints `OK` and the path. A missing default file selects built-in settings. An explicit file must exist. This check can't tell whether your session provides the required fonts, protocols or devices. The daemon watches the selected path and keeps its last working settings on an invalid edit. An explicit reload needs a file. Restart to change paths or arguments. Exiting leaves [autostart](https://github.com/W-874/Serial-Experiments-Shell/wiki/Autostart) in place.

## Open a panel

```sh
ses open audio
ses toggle hub
ses close
```

`open` leaves a panel open if it is already there. `toggle` closes the same top-level panel on the same screen. If the target screen changes, the panel opens there instead. Opening another panel replaces the current one across all screens. `close` dismisses nested pages too. It can't undo an action already sent.

To select a monitor, append `--output` and the exact name from `ses stats`, as in `ses open calendar --output DP-1`. Without it, SES uses the focused screen when known, then the first one.

| Panel name | What opens |
| --- | --- |
| `launcher` | [Applications](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher) |
| `clock` or `hub`, `calendar`, `media` | [Clock panel](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels), calendar or media controls |
| `control-center` | Quick settings and collected buttons |
| `audio`, `microphone` | [Sound devices](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio) |
| `network`, `bluetooth` | [Connections and devices](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios) |
| `battery`, `brightness`, `power-profiles` | [Battery, screen brightness and power mode](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power) |
| `power` or `session`, `lock` | [Session actions](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session) or a lock confirmation |
| `notifications`, `clipboard`, `tray` | Notification history, clipboard history or application menus |

Enable `notifications`, `clipboard`, `tray` and `power-profiles` individually under `[modules]` before using them. The clock panel needs at least one available section. The lock action needs an external locker. Check the spelling for `invalid-panel`, the configuration for `disabled` and the device or service for `unavailable`. With `no-output` or `output-unavailable`, check the display name and connection.

## Bind a hardware key

A command such as `ses key mute` affects the current device. Run only the action you want.

| Key after `ses key` | Effect |
| --- | --- |
| `volume-up`, `volume-down` | Change output volume by five percentage points, from 0 to the lower of 100% and `services.volumeLimit` |
| `mute`, `mic-mute` | Toggle mute for the default output or microphone |
| `brightness-up`, `brightness-down` | Change a writable backlight by five points within 5–100% |
| `play-pause`, `previous`, `next` | Ask the current player for a supported action |

Writes require a working service and permission. Check the current state after a timeout before pressing again. [Compositor examples](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors) show where to put these bindings.

## Read a value or follow changes

```sh
ses get audio --json
ses subscribe battery --json
```

`get` prints a single reading. `subscribe` stays open and prints each new value on its own line. Ctrl+C stops that client. Both work for enabled services even when their buttons are hidden. See [topics, fields and an example Python script](https://github.com/W-874/Serial-Experiments-Shell/wiki/IPC). `--json` is optional for these commands and `key`. The other control commands already return JSON and reject this flag.

## Inspect colors, help and version

`ses theme list` prints preset names. Try `ses theme show --preset tokyo-night` for a TOML fragment or `ses theme export --preset material-3 --format css` for CSS. See [fonts, colors and export](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes) and `ses theme --help`.

`ses`, `ses help`, `ses -h` and `ses --help` list commands. `ses --version` and `ses -V` identify the client executable. Pass arguments separately and preserve case. In the current source tree, `ses daemon --help` lists startup flags. The v0.1.0 tag lists them in the general help. [Developer options](https://github.com/W-874/Serial-Experiments-Shell/wiki/Testing) have a separate guide.
