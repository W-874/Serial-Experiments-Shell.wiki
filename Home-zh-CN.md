<!-- SES Wiki | scripts/wiki.py | sha256=75332d621ce3580bdcc90552d72d457582a34e5ed8450f35a30a5e125c8da010 | Home-zh-CN.md -->
# Serial Experiments Shell

[English](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home) · [安装](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation-zh-CN) · [快速开始](https://github.com/W-874/Serial-Experiments-Shell/wiki/First-session-zh-CN) · [配置手册](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration-zh-CN) · [全部字段](https://github.com/W-874/Serial-Experiments-Shell/wiki/Fields-zh-CN)

SES 是一个模块化的 Wayland 桌面 Shell。顶栏显示工作区、当前窗口和常用的系统控件。点击时钟可以查看日历、控制媒体播放。习惯用别的顶栏也没关系，SES 的面板可以单独用快捷键打开。

![Sway 上的默认顶栏与日历](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-calendar.png)

[截图库](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery-zh-CN) · [内置配色](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes-zh-CN) · [桌面兼容性与常见问题](https://github.com/W-874/Serial-Experiments-Shell/wiki/Overview-zh-CN)

## 试一试

[安装 SES](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation-zh-CN) 后，在 niri、Sway 等支持 layer-shell 的 Wayland 桌面里打开终端，运行 `ses daemon`。点击顶栏时钟打开日历，按 Esc 关闭。

使用启用了 flakes 的 Nix，可以直接从 GitHub 运行。

```sh
nix run github:W-874/Serial-Experiments-Shell/v0.1.0 -- daemon
```

[快速开始](https://github.com/W-874/Serial-Experiments-Shell/wiki/First-session-zh-CN)介绍如何修改第一项配置和退出 SES。桌面上已有顶栏的用户可以直接看[保留 Waybar、DMS 或 Noctalia](https://github.com/W-874/Serial-Experiments-Shell/wiki/Migration-zh-CN)。

## 配置桌面

- [编辑 config.toml](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration-zh-CN) · [调整顶栏布局](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar-zh-CN) · [使用面板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) · [设置多显示器](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays-zh-CN)
- [查找功能](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules-zh-CN) · [设置自启动](https://github.com/W-874/Serial-Experiments-Shell/wiki/Autostart-zh-CN) · [绑定快捷键](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors-zh-CN) · [使用 NixOS 和 Home Manager](https://github.com/W-874/Serial-Experiments-Shell/wiki/Nix-zh-CN)
- [直接套用配置示例](https://github.com/W-874/Serial-Experiments-Shell/wiki/Cookbook-zh-CN) · [更换字体和配色](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes-zh-CN) · [查阅 TOML 字段](https://github.com/W-874/Serial-Experiments-Shell/wiki/Fields-zh-CN)
- [命令行](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC-zh-CN) · [IPC 与脚本](https://github.com/W-874/Serial-Experiments-Shell/wiki/IPC-zh-CN) · [环境变量](https://github.com/W-874/Serial-Experiments-Shell/wiki/Environment-zh-CN)

## 帮助与项目资料

[故障排查](https://github.com/W-874/Serial-Experiments-Shell/wiki/Troubleshooting-zh-CN) · [隐私](https://github.com/W-874/Serial-Experiments-Shell/wiki/Security-zh-CN) · [中英文术语表](https://github.com/W-874/Serial-Experiments-Shell/wiki/Glossary-zh-CN) · [开发指南](https://github.com/W-874/Serial-Experiments-Shell/wiki/Development-zh-CN) · [更新日志](https://github.com/W-874/Serial-Experiments-Shell/wiki/Changelog-zh-CN) · [许可与署名](https://github.com/W-874/Serial-Experiments-Shell/wiki/Provenance-zh-CN)

本手册随 `main` 更新。首个发布版的文档见 [v0.1.0 手册](https://github.com/W-874/Serial-Experiments-Shell/blob/v0.1.0/manual/README.zh-CN.md)。
