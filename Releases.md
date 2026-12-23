<!-- SES Wiki | scripts/wiki.py | sha256=77018ea24ebe24f2ea15cea9a0cec639cc0a3e3c73a50ee5ec14e1ba7d69b90b | Releases.md -->
# Releases and upgrades

[简体中文](https://github.com/W-874/Serial-Experiments-Shell/wiki/Releases-zh-CN) · [Manual](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [Changelog](https://github.com/W-874/Serial-Experiments-Shell/wiki/Changelog) · [Install](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation) · [Credits](https://github.com/W-874/Serial-Experiments-Shell/wiki/Provenance)

SES publishes source archives and Nix flake references. The first release is `v0.1.0`. It contains no prebuilt executables, vendored crates, system libraries, fonts or icon themes. Both [Cargo packages](https://github.com/W-874/Serial-Experiments-Shell/blob/main/Cargo.toml) have `publish = false`.

## Upgrade a source installation

Keep the previous binary, startup command, TOML and local images. Look up the path with `command -v ses` and read the [changes](https://github.com/W-874/Serial-Experiments-Shell/wiki/Changelog). Build in a new checkout or extracted source archive. The shell commands here work in sh, Bash, zsh and fish.

```sh
cargo build --release --locked
./target/release/ses --version
./target/release/ses check-config --config examples/standalone.toml
```

Try the new executable against your own file before changing the startup command. Use your actual configuration path if it differs.

```sh
./target/release/ses --version
./target/release/ses check-config --config ~/.config/ses/config.toml
```

Stop the old daemon with `ses quit` or its user service and start the new one. To roll back, stop the new process and restore the previous executable and settings together.

## Upgrade a flake

To build a pinned package by itself, use an unused `result` path.

```sh
nix build github:W-874/Serial-Experiments-Shell/v0.1.0
./result/bin/ses --version
```

In a system or home flake, change the tag and run `nix flake update ses`. Build with `nixos-rebuild build` or `home-manager build` before switching. A native builder runs `ses check-config`. To go back, select the previous generation or restore both flake files and rebuild. See [Nix updates](https://github.com/W-874/Serial-Experiments-Shell/wiki/Nix).

## Compatibility during 0.x

Tags follow `vMAJOR.MINOR.PATCH`. Patch versions in `0.1.x` cover fixes, documentation and compatible dependency updates. Minor versions may add features or change defaults. Any breaking change comes with migration instructions in the changelog.

| Interface | `0.1.x` expectation | Deprecation practice |
|---|---|---|
| TOML configuration | Valid configs keep parsing. Unknown keys are rejected strictly. | Deprecated keys (such as flat `[theme]` colors superseded by `[theme.palette]`) stay documented and accepted across at least one minor cycle before removal. |
| NixOS & Home Manager modules | `programs.ses` options and generated TOML stay compatible within `0.1.x`. | Option renames or removals are announced in the changelog with before/after examples. |
| CLI & local IPC (`v1`) | Documented subcommands, flags and JSON v1 fields stay backwards-compatible. Additive fields may appear. | Protocol changes bump the versioned socket/schema rather than silently breaking clients. |
| Theme export (`v1`) | JSON `v: 1` role names and template variables stay stable in `0.1.x`. | New roles or formats are additive. Breaking changes require a new export schema version. |

Most labels in v0.1.0 are in Simplified Chinese. External monitors have no DDC/CI control. Keep a trusted locker and authorization agents. Testing on headless Sway and nested niri on x86-64 leaves Hyprland, River, AArch64 hardware, physical sleep cycles and many wireless devices unverified. Before 1.0 the project needs sustained desktop use across machines and stable configuration, CLI, IPC and service behavior. Broader protocol coverage, localization and measured performance improvements remain areas for work.

## For maintainers

Align `Cargo.toml`, `Cargo.lock`, the [example flakes](https://github.com/W-874/Serial-Experiments-Shell/tree/main/examples/nix), CLI version and both changelogs. Run the [build and packaging checks](https://github.com/W-874/Serial-Experiments-Shell/wiki/Development) from a clean checkout, including Rust, docs, Wiki, palettes, theme applications, isolated desktop and visual tests. Merge with a regular merge commit and verify Actions on `main`.

Publish the [Wiki](https://github.com/W-874/Serial-Experiments-Shell/wiki/Wiki-maintenance), create an annotated tag at the verified commit and publish bilingual release notes. Rebuild the published archive in a clean directory, confirm the version and configuration check, and evaluate consumers with `--published`. Include the [GPL-3.0-or-later license](https://github.com/W-874/Serial-Experiments-Shell/blob/main/LICENSE), [third-party notices](https://github.com/W-874/Serial-Experiments-Shell/blob/main/THIRD_PARTY_NOTICES.md) and palette credits available through `ses theme licenses`.
