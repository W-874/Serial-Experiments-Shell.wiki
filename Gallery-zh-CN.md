<!-- SES Wiki | scripts/wiki.py | sha256=547eda325a5de1fb1ad9b93cade0c98d57ab8c60542b10ab9941f07a2986ebb9 | Gallery-zh-CN.md -->
# SES 截图

[English](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery) · [手册](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home-zh-CN) · [安装](https://github.com/W-874/Serial-Experiments-Shell/wiki/Installation-zh-CN) · [模块](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules-zh-CN)

截图来自 SES 在[隔离的 Sway 会话](https://github.com/W-874/Serial-Experiments-Shell/blob/main/scripts/headless.py)中的实际运行画面，背景为纯色。设备读数、网络名称、应用、通知和剪贴板内容均为模拟数据。完整顶栏使用 `--mock`。其余运行截图使用原生后端，按需接入私有服务或虚拟设备。调色板预览由 SES 离线渲染。

字体和图标的来源见[第三方声明](https://github.com/W-874/Serial-Experiments-Shell/blob/main/THIRD_PARTY_NOTICES.md)，其中包括启动器使用的 NixOS 标志。

[顶栏](#两种顶栏布局) · [日用桌面](#日用桌面) · [中文输入](#在启动器中输入中文) · [控制中心](#控制中心) · [Wi-Fi 与蓝牙](#wi-fi-与蓝牙) · [媒体](#媒体通知历史与日历) · [剪贴板](#剪贴板历史) · [调色板](#调色板对比)

## 两种顶栏布局

[纯时钟配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml)将顶栏两侧留空，时间来自系统时钟。

![蓝灰色背景上方的黑色顶栏只显示居中的时间](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clock.png)

[完整顶栏](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/full.toml)加入了启动器、工作区、窗口标题、设备状态和会话控制。图中的两个工作区、标题和设备读数来自模拟后端，时钟使用固定时间。

![顶栏左侧有两个工作区指示器和标题 Desktop，中间显示时间，右侧依次显示蓝牙、Wi-Fi、音量、亮度、电池、控制中心和电源按钮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/full-bar.png)

要显示自己桌面上的工作区和窗口标题，请先查看[顶栏布局与桌面信息](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar-zh-CN)中对合成器的要求。

## 日用桌面

[日用配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml)启用了托盘、通知、剪贴板历史和壁纸。在这个[隔离桌面会话](https://github.com/W-874/Serial-Experiments-Shell/blob/main/scripts/desktop/test_daily.py)中，带操作按钮的通知和底部音量提示同时出现，键盘焦点仍留在启动器。

![左侧启动器列出日历、文件、笔记和图片查看器，右上角提示文件已送达，底部显示音量 42%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/desktop.png)

## 在启动器中输入中文

[启动器](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher-zh-CN)用下划线标出正在输入的拼音。在[由脚本控制的 Wayland 输入法](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/test-ime.rs)提交汉字 `蓝` 之前，列表会保留全部五个应用。只读模式下可以搜索，但无法启动应用。

| 预编辑 `lan` | 提交 `蓝` |
| --- | --- |
| ![拼音 lan 下方带有下划线，列表保留全部五个应用](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-preedit.png) | ![提交汉字蓝后，列表中只剩蓝图和蓝天笔记](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-commit.png) |

## 控制中心

日用配置将麦克风、剪贴板和锁屏按钮固定在[控制中心](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN)。当前会话中无法使用锁屏功能。

![麦克风、剪贴板和灰色的锁屏图标排成一行](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/controls.png)

## 音频与麦克风

私有 PulseAudio 服务器提供两个输出设备、两个麦克风和一个播放流。[音频面板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio-zh-CN)分别显示播放流音量和输出音量。

![音频面板中选中了第二个输出设备和第二个麦克风，输出音量为 38%，Studio 播放流音量为 22%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/audio.png)

## Wi-Fi 与蓝牙

图中的[网络和蓝牙面板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios-zh-CN)通过私有总线连接到 [NetworkManager 和 BlueZ 模拟服务](https://github.com/W-874/Serial-Experiments-Shell/blob/main/scripts/devices/test_radios.py)。两个名为 Studio 的网络中，一个开放，另一个加密。

![Wi-Fi 列表中，两个名为 Studio 的网络分别为加密网络和开放网络，信号强度为 70% 和 91%，第三个加密网络的信号强度为 65%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/network.png)

蓝牙设备旁的对勾表示已连接。图中两个已连接的设备都上报了电量。截图时没有与真实设备配对。

![蓝牙面板中，已连接的键盘和耳机剩余电量分别为 62% 和 79%，手机未连接](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/bluetooth.png)

## 电池与电源模式

启用[电源模式](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN)且服务可用时，模式列表会显示在电池状态下方。

![电池正在充电，电量为 66%，节能、平衡和性能三种模式中选中了平衡](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/battery.png)

## 媒体、通知历史与日历

点击时钟即可同时查看[媒体播放器](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media-zh-CN)、日历和通知历史。示例播放器通过 MPRIS 提供模拟曲目信息。

![信息中心左侧有播放按钮、进度条和一条历史通知，右侧是月历](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/media.png)

## 托盘菜单

[托盘](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray-zh-CN)显示应用提供的菜单。

![托盘菜单包含 More 子菜单、已勾选的通知选项和一个不可用的菜单项](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/tray.png)

## 通知

应用可以在[通知弹窗](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications-zh-CN)中提供操作按钮。

![右上角的下载完成通知带有查看和关闭按钮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/notification.png)

## 剪贴板历史

[剪贴板面板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard-zh-CN)显示在隔离会话中复制的一条示例笔记。

![剪贴板搜索框旁有隐私模式和清空按钮，下方选中了与整理照片有关的示例笔记](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clipboard.png)

## 音量提示

这份配置将[屏幕提示（OSD）](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays-zh-CN)放在屏幕上方。前面的日用桌面示例则将它放在底部。

![顶栏下方居中的音量提示包含扬声器图标、分段音量条和 63% 的读数](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/osd.png)

## 调色板对比

SES 在 960 × 352 画布上以固定时间和相同的模拟数据绘制信息中心。下图依次使用默认的 `ses` 和 `catppuccin-latte` 预设。

![默认 SES 调色板使用黑色面板、浅色文字和蓝色高亮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/ses.png)

![Catppuccin Latte 调色板使用浅色面板、深色文字和紫色高亮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/catppuccin-latte.png)

[查看全部十套调色板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes-zh-CN)或了解如何[自定义并导出颜色](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes-zh-CN)。
