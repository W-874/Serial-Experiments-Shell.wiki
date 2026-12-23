<!-- SES Wiki | scripts/wiki.py | sha256=a43e6bdef3a718826aa13536d51583e9b9ccc3de6ca263c4f6b2f37f42aee3ba | Home.md -->
# Serial Experiments Shell

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home-zh-CN) · [Install](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation) · [Quick start](https://github.com/W-874/Serial-Experiments-Shell/wiki/First-session) · [Configuration](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration) · [All fields](https://github.com/W-874/Serial-Experiments-Shell/wiki/Fields)

SES is a modular Wayland desktop shell. The bar shows your workspaces, active window and system controls. Click the clock for the calendar and media controls, or open a panel from a compositor shortcut. You can keep the panels even if you use another bar.

![The default bar and calendar on Sway](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-calendar.png)

[Gallery](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery) · [Themes](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes) · [Supported desktops and common questions](https://github.com/W-874/Serial-Experiments-Shell/wiki/Overview)

## Try it

[Install SES](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation), then run `ses daemon` from a terminal in niri, Sway or another Wayland session with layer-shell. Click the clock. Press Esc to close the panel.

With Nix flakes you can launch SES straight from GitHub.

```sh
nix run github:W-874/Serial-Experiments-Shell/v0.1.0 -- daemon
```

The [quick start](https://github.com/W-874/Serial-Experiments-Shell/wiki/First-session) covers the first configuration change and how to quit. If you already have a shell, see [keeping Waybar, DMS or Noctalia](https://github.com/W-874/Serial-Experiments-Shell/wiki/Migration).

## Set up your desktop

- **Layout** — [Edit config.toml](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration), [arrange the bar](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar), [choose panels](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels) and [configure multiple monitors](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays).
- **Daily use** — [Browse features](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules), [set up autostart](https://github.com/W-874/Serial-Experiments-Shell/wiki/Autostart), [add shortcuts](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors) or [use NixOS and Home Manager](https://github.com/W-874/Serial-Experiments-Shell/wiki/Nix).
- **Customization** — [Ready-to-use configurations](https://github.com/W-874/Serial-Experiments-Shell/wiki/Cookbook), [fonts and colors](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes), [TOML reference](https://github.com/W-874/Serial-Experiments-Shell/wiki/Fields).
- **Automation** — [Command line](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC), [IPC and scripts](https://github.com/W-874/Serial-Experiments-Shell/wiki/IPC), [environment variables](https://github.com/W-874/Serial-Experiments-Shell/wiki/Environment).

## Help and project information

[Fix a problem](https://github.com/W-874/Serial-Experiments-Shell/wiki/Troubleshooting) · [Privacy](https://github.com/W-874/Serial-Experiments-Shell/wiki/Security) · [Glossary](https://github.com/W-874/Serial-Experiments-Shell/wiki/Glossary) · [Development](https://github.com/W-874/Serial-Experiments-Shell/wiki/Development) · [Changelog](https://github.com/W-874/Serial-Experiments-Shell/wiki/Changelog) · [License and credits](https://github.com/W-874/Serial-Experiments-Shell/wiki/Provenance)

This manual follows `main`. The [v0.1.0 manual](https://github.com/W-874/Serial-Experiments-Shell/tree/v0.1.0/manual) documents the tagged release.
