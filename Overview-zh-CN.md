<!-- SES Wiki | scripts/wiki.py | sha256=a3164121e0130634f055db0fe2596642a87e6aa357a3c2b270642dcd5f7ac338 | Overview-zh-CN.md -->
# SES 是什么

[English](https://github.com/W-874/Serial-Experiments-Shell/wiki/Overview) · [手册首页](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home-zh-CN) · [安装](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation-zh-CN) · [截图库](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery-zh-CN) · [术语表](https://github.com/W-874/Serial-Experiments-Shell/wiki/Glossary-zh-CN)

Serial Experiments Shell 是用 Rust 编写的 Wayland 桌面 Shell。一个 `ses daemon` 进程就能在多块屏幕上显示顶栏和面板。布局可以直接写在 TOML 里，也可以用 [Nix](https://github.com/W-874/Serial-Experiments-Shell/wiki/Nix-zh-CN) 生成。

喜欢简单的桌面，可以让顶栏只显示[时钟，点击后展开日历](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml)。[笔记本布局](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/laptop.toml)还会显示电量和亮度。也可以[保留现有顶栏](https://github.com/W-874/Serial-Experiments-Shell/wiki/Migration-zh-CN)，给 `ses toggle launcher` 绑一个快捷键。

## 常见问题

### 支持哪些合成器？

SES 运行在支持 layer-shell 的 Wayland 合成器上。目前测试最多的是 x86-64 Linux 上的 Sway 和 niri。窗口布局、工作区分配、显示器设置和全局快捷键仍由合成器负责。能否显示工作区和窗口标题，取决于[合成器提供的接口](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors-zh-CN)。

其他发行版也能用 SES，可以直接启动，无需 systemd 用户服务。[会话菜单](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session-zh-CN)、背光调节和某些应用启动方式另有依赖。原有的锁屏器和认证代理可以继续使用。

### 能只用面板，不用顶栏吗？

可以。在 `[bar]` 下设置 `enable = false`，启动 SES 后运行 `ses toggle audio` 或 `ses toggle hub`。彻底关闭某项功能用[模块开关](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration-zh-CN)。通知、系统托盘、剪贴板历史、壁纸、屏幕提示和电源模式默认关闭。

### 原来写的 Waybar 或 Quickshell 配置还能用吗？

可以参照原来的布局重新写一份 TOML，合成器中的快捷键也可以沿用。SES 提供一组[内置模块](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules-zh-CN)，每个模块的操作方式已经确定。Waybar 的 JSONC、CSS 控件和 QML 组件无法直接载入。自定义菜单和脚本可以继续独立运行。

### 只想看看界面，怎样避免误操作？

用 `ses daemon --read-only` 启动。顶栏显示实时读数，可以浏览面板、搜索应用，但不能修改设备、启动应用、切换工作区或执行会话操作。[只用面板的示例](https://github.com/W-874/Serial-Experiments-Shell/wiki/First-session-zh-CN#保留-waybar)还会隐藏顶栏。

### 台式机上的太阳图标为什么是灰色的？

灰色表示读不到亮度，常见原因是系统没有提供内核背光设备。SES 暂不支持通过 DDC/CI [调节外接显示器亮度](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN)。想隐藏图标，在 `[modules]` 里设置 `brightness = false`，或参考[台式机布局](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/workstation.toml)。系统明确报告没有电池时，电池图标会自动隐藏。

### 可以启动两个实例吗？

同一个 Wayland 显示连接上的所有屏幕共用一个 SES 进程。另一个独立的显示连接可以运行自己的实例，但两边可能共用会话总线、通知服务、系统托盘和应用启动历史。多会话的设置见[自启动](https://github.com/W-874/Serial-Experiments-Shell/wiki/Autostart-zh-CN)。

### 资源占用怎么样？

SES 用 CPU 绘制界面，平时等待事件。时钟每分钟更新一次，正在播放的媒体面板可能每秒更新一次。大尺寸壁纸和额外的屏幕会增加内存开销。内存有限时，可以先用[低内存配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/low-memory.toml)。

### SES 会保存或上传哪些信息？

SES 没有遥测，也不会自动检查更新。[应用启动记录](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher-zh-CN)可以保存在磁盘上。剪贴板和通知历史开启后只保留在内存中。如果音频服务配置在远端，SES 会连接该服务。启动的其他应用也可能自行联网。详见[隐私说明](https://github.com/W-874/Serial-Experiments-Shell/wiki/Security-zh-CN)。
