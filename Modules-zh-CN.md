<!-- SES Wiki | scripts/wiki.py | sha256=3d6bd594ed5875790b4992fff1ce44057cb5a21f8e09467172e1bef547f8aea9 | Modules-zh-CN.md -->
# 功能与模块索引

[English](https://github.com/W-874/Serial-Experiments-Shell/wiki/Modules) · [手册首页](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home-zh-CN) · [顶栏布局](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar-zh-CN) · [面板操作](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) · [快捷键](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors-zh-CN)

可以从[默认顶栏](https://github.com/W-874/Serial-Experiments-Shell/wiki/Gallery-zh-CN)开始，或只用[时钟和日历](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/configs/clock.toml)。已有顶栏时，可以只用[独立面板](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/standalone.toml)。

在 [config.toml](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration-zh-CN) 的 `[modules]` 下按**模块名**开关功能。例如，`audio = false` 会停用所有播放音量控件。如果还想用快捷键打开音量面板，只从 `bar.right` 删掉 `"audio"`，保留模块。

**面板**列的名称用于 `ses open` 和 `ses toggle`，**订阅主题**列的名称用于 `ses get` 和 `ses subscribe`。横线表示没有对应的独立命令。

## 默认开启

实际能看到哪些内容，取决于合成器、设备和各屏幕上的可用空间。点击时间打开信息中心。顶栏上放不下的按钮，一般能在控制中心找到。

| 功能 | 模块名 | 入口 | 面板 | 订阅主题 |
| --- | --- | --- | --- | --- |
| [应用启动器](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher-zh-CN) | `launcher` | 左侧 | `launcher` | — |
| [工作区](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar-zh-CN) | `workspaces` | 左侧 | — | — |
| [窗口标题](https://github.com/W-874/Serial-Experiments-Shell/wiki/Bar-zh-CN) | `window-title` | 左侧 | — | — |
| [时钟与信息中心](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) | `clock` | 中间 | `clock` 或 `hub` | — |
| [日历](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) | `calendar` | 信息中心 | `calendar` | — |
| [媒体播放](https://github.com/W-874/Serial-Experiments-Shell/wiki/Media-zh-CN) | `media` | 信息中心 | `media` | `media` |
| [蓝牙](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios-zh-CN) | `bluetooth` | 右侧 | `bluetooth` | `bluetooth` |
| [网络](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios-zh-CN) | `network` | 右侧 | `network` | `network` |
| [音量与应用音频](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio-zh-CN) | `audio` | 右侧 | `audio` | `audio` |
| [麦克风](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio-zh-CN) | `microphone` | 控制中心 | `microphone` | `microphone` |
| [背光亮度](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN) | `brightness` | 右侧 | `brightness` | `brightness` |
| [电池](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN) | `battery` | 右侧 | `battery` | `battery` |
| [控制中心](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) | `control-center` | 右侧 | `control-center` | — |
| [会话菜单](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session-zh-CN) | `power` | 右侧 | `power` 或 `session` | `session` |
| [锁屏](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session-zh-CN) | `lock` | 会话菜单与控制中心 | `lock` | — |
| [显示器设置提示](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) | `display` | 控制中心 | — | — |
| [键盘布局提示](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN) | `keyboard` | 控制中心 | — | — |

## 按需开启

[日用配置](https://github.com/W-874/Serial-Experiments-Shell/blob/main/examples/daily.toml)组合了下列多项功能。如果已有程序负责通知、剪贴板或壁纸，可以从各篇指南里挑选需要的设置。关闭顶栏后，已经启用的后台服务仍会运行。

| 功能 | 模块名 | 入口 | 面板 | 订阅主题 |
| --- | --- | --- | --- | --- |
| [通知与历史记录](https://github.com/W-874/Serial-Experiments-Shell/wiki/Notifications-zh-CN) | `notifications` | 信息中心与弹窗 | `notifications` | `notifications` |
| [系统托盘](https://github.com/W-874/Serial-Experiments-Shell/wiki/Tray-zh-CN) | `tray` | 右侧或控制中心 | `tray` | `tray` |
| [剪贴板历史](https://github.com/W-874/Serial-Experiments-Shell/wiki/Clipboard-zh-CN) | `clipboard` | 右侧或控制中心 | `clipboard` | — |
| [电源模式](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN) | `power-profiles` | 电池面板 | `power-profiles` | `power-profiles` |
| [壁纸](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays-zh-CN) | `wallpaper` | 桌面背景 | — | — |
| [屏幕提示](https://github.com/W-874/Serial-Experiments-Shell/wiki/Displays-zh-CN) | `osd` | 音量或亮度改变时 | — | — |

[选择后台功能](https://github.com/W-874/Serial-Experiments-Shell/wiki/Cookbook-zh-CN) · [全部配置字段](https://github.com/W-874/Serial-Experiments-Shell/wiki/Fields-zh-CN) · [命令行](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC-zh-CN)
