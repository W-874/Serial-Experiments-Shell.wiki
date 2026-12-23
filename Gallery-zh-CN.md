<!-- SES Wiki | scripts/wiki.py | sha256=d7670a79fde6bac11a0ceaa9b59bf10a0cfb0ae3c0392ce057d1a18457a38fc2 | Gallery-zh-CN.md -->
# 截图

[English](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery) · [手册首页](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home-zh-CN) · [配置示例](https://github.com/W-874/Serial-Experiments-Shell/wiki/Cookbook-zh-CN) · [全部预设配色](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes-zh-CN)

## Sway 上的顶栏

默认顶栏高 26 像素。点击时钟，日历会在下方展开。这台电脑只有一个工作区，没有电池，也没有可以调节的背光。

![默认顶栏和日历，当前没有活动窗口，标题位置留空](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-calendar.png)

换成[精简配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/minimal.toml)后，顶栏只显示工作区、时间和音量。有电池的笔记本还会显示电量。

![左侧是工作区，中间是时间，右侧是音量](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-minimal.png)

保留[完整布局](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar-zh-CN)，将高度改为 `height = 32`，配色改为 `preset = "catppuccin-mocha"`。

![增高后的顶栏使用 Catppuccin Mocha 配色](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-full.png)

两台显示器都用 `tokyo-night` 配色。右屏有[单独的顶栏设置](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays-zh-CN)，高度保持 26 像素，只显示时钟。

![并排的两个屏幕，左屏显示完整顶栏，右屏只显示时钟](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/live-outputs.png)

## 其他布局

上面四张图截自独立的 Sway 会话，SES 以只读模式运行，时间和设备读数来自实际系统。下方的[纯时钟示例](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml)也使用系统时间。其余图片为了避免泄露个人信息，使用了示例数据。完整顶栏使用 Mock 和固定时间，面板来自独立运行的服务和示例应用，配色预览由离屏渲染生成。图标和字体的来源见[第三方声明](https://github.com/W-874/Serial-Experiments-Shell/blob/main/THIRD_PARTY_NOTICES.md)。

![黑色顶栏上只显示居中的时间](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clock.png)

[完整配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/full.toml)展示了窗口标题、第二个工作区和电量的位置。

![左侧有两个工作区和窗口标题，中间是时间，右侧有设备和会话按钮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/full-bar.png)

## 应用启动器与输入法

在[应用启动器](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher-zh-CN)里搜索时，通知和音量提示可以同时出现。[日用配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml)把音量提示放在屏幕下方。

![左侧为应用启动器，右上角有通知，底部显示音量](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/desktop.png)

带下划线的拼音还在输入法里。选中汉字后，应用列表才会按这个字筛选。

| 输入 `lan` | 选中「蓝」 |
| --- | --- |
| ![拼音下方有下划线，列表中有五个应用](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-preedit.png) | ![列表中只剩蓝图和蓝天笔记](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/ime-commit.png) |

## 系统控制

这个[控制中心](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN)固定了麦克风、剪贴板和锁屏按钮。锁屏在当前会话不可用，图标呈灰色。

![固定按钮中锁屏图标呈灰色](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/controls.png)

在[音量面板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio-zh-CN)里，可以分别调节输出音量和各应用的播放音量。

![选中第二个输出设备和麦克风，总音量为 38%，Studio 为 22%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/audio.png)

这里有两个同名的 [Wi-Fi 网络](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios-zh-CN)。带锁的那个需要认证。

![两个名为 Studio 的网络，一个加密，一个开放，另有第三个加密网络](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/network.png)

蓝牙设备旁的勾表示已连接。键盘和耳机还提供了电量信息。

![键盘电量 62%，耳机电量 79%，手机未连接](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/bluetooth.png)

开启[电源模式](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN)后，支持这项功能的机器会在电量下方列出可选模式。

![电池正在充电，电量为 66%，节能、均衡和性能三个模式中选中了均衡](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/battery.png)

## 日历与通知

点击时钟，可以在日历旁边看到[播放控件](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media-zh-CN)和最近的通知。

![左侧是播放器和一条通知，右侧是月历](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/media.png)

应用可以在[通知](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications-zh-CN)里提供操作按钮。

![下载完成通知带有查看和关闭按钮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/notification.png)

## 系统托盘、剪贴板与音量提示

[系统托盘](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray-zh-CN)的菜单由应用提供，打开期间也能更新。

![菜单包含更多子菜单、已勾选的通知选项和一个不可用的选项](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/tray.png)

在列表上方搜索[剪贴板历史](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard-zh-CN)，还可以在这里暂停记录或清空列表。

![剪贴板搜索框和一条选中的照片整理笔记](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/clipboard.png)

这套配置把[音量提示](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays-zh-CN)放在顶栏下方。

![扬声器图标旁的分段音量条显示 63%](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/osd.png)

## 深浅配色

同一个面板，分别使用默认的 `ses` 和浅色的 `catppuccin-latte`。

![黑色面板、浅色文字和蓝色高亮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/ses.png)

![浅色面板、深色文字和紫色高亮](https://raw.githubusercontent.com/W-874/Serial-Experiments-Shell/main/assets/screenshots/themes/catppuccin-latte.png)

[对比十套预设配色](https://github.com/W-874/Serial-Experiments-Shell/wiki/Palettes-zh-CN) · [修改和导出配色](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes-zh-CN)
