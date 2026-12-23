<!-- SES Wiki | scripts/wiki.py | sha256=a2bf553434d311a988fee0398d12b794805e9d4f100b73a5473182a257418ad2 | CLI-and-IPC-zh-CN.md -->
# 命令行

[English](https://github.com/W-874/Serial-Experiments-Shell/wiki/CLI-and-IPC) · [手册首页](https://github.com/W-874/Serial-Experiments-Shell/wiki/Home-zh-CN) · [快捷键](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors-zh-CN) · [IPC 与脚本](https://github.com/W-874/Serial-Experiments-Shell/wiki/IPC-zh-CN) · [主题命令](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes-zh-CN)

想用快捷键打开启动器，可以在合成器中绑定 `ses toggle launcher`。想从终端打开音量面板，在同一个 Wayland 会话里运行 `ses open audio` 即可。本页命令适用于 sh、Bash、zsh 和 fish。

## 启动和退出

| 命令 | 用途 |
| --- | --- |
| `ses daemon` | 在前台启动 SES，运行期间保留这个终端 |
| `ses daemon --config FILE` | 这次启动使用指定配置 |
| `ses daemon --read-only` | 查看真实读数，禁止操作设备 |
| `ses check-config` | 查找并检查[当前选中的配置](https://github.com/W-874/Serial-Experiments-Shell/wiki/Configuration-zh-CN#配置文件位置)，无需启动 SES |
| `ses check-config --config FILE` | 检查指定文件，包括正在使用的壁纸和封面图片 |
| `ses reload` | 重新读取同一个文件，例如只替换了图片时 |
| `ses stats` | 查看屏幕名称、当前面板、服务状态和资源占用 |
| `ses quit` | 退出当前显示上的 SES，其他应用继续运行 |

同一个 Wayland 显示只能运行一个实例。`--config` 和 `--read-only` 可以一起用。只读限制持续到退出，期间仍能搜索应用、查看面板，显示顶栏、壁纸和屏幕提示。启动程序、切换工作区、操作设备，以及剪贴板、通知和托盘服务都会停用。详见[和其他桌面 Shell 共用](https://github.com/W-874/Serial-Experiments-Shell/wiki/Migration-zh-CN)。

`check-config` 检查通过时会输出 `OK` 和路径。默认文件不存在时使用内置设置，显式指定的文件必须存在。这条命令无法判断当前会话是否具备所需的字体、协议或设备。SES 会监听选定路径，配置写错时保留上一次可用的设置。手动重载需要文件已经存在。换路径或启动参数需要重启。退出后原有的[自动启动](https://github.com/W-874/Serial-Experiments-Shell/wiki/Autostart-zh-CN)设置仍然有效。

## 打开面板

```sh
ses open audio
ses toggle hub
ses close
```

`open` 遇到已经打开的面板会保持原样。在同一块屏幕上对同一个顶层面板再次执行 `toggle` 就能关闭它。目标屏幕变了，面板就会在新屏幕上打开。所有屏幕共用一个面板，打开另一个面板会替换当前面板。`close` 会连同子页面一起关闭，已经发出去的操作无法撤回。

想指定屏幕，在命令后面加 `--output` 和 `ses stats` 列出的完整名称，例如 `ses open calendar --output DP-1`。省略时优先使用有焦点的屏幕，无法判断时用第一块。

| 面板名 | 打开的内容 |
| --- | --- |
| `launcher` | [应用启动器](https://github.com/W-874/Serial-Experiments-Shell/wiki/Launcher-zh-CN) |
| `clock` 或 `hub`、`calendar`、`media` | [时钟面板](https://github.com/W-874/Serial-Experiments-Shell/wiki/Panels-zh-CN)、日历或媒体控制 |
| `control-center` | 快捷设置和收纳的按钮 |
| `audio`、`microphone` | [音频设备](https://github.com/W-874/Serial-Experiments-Shell/wiki/Audio-zh-CN) |
| `network`、`bluetooth` | [网络连接和蓝牙设备](https://github.com/W-874/Serial-Experiments-Shell/wiki/Radios-zh-CN) |
| `battery`、`brightness`、`power-profiles` | [电池、屏幕亮度和电源模式](https://github.com/W-874/Serial-Experiments-Shell/wiki/Power-zh-CN) |
| `power` 或 `session`、`lock` | [会话操作](https://github.com/W-874/Serial-Experiments-Shell/wiki/Session-zh-CN)或锁屏确认 |
| `notifications`、`clipboard`、`tray` | 通知历史、剪贴板历史或应用菜单 |

`notifications`、`clipboard`、`tray` 和 `power-profiles` 要先在 `[modules]` 下分别开启。时钟面板至少需要一项可用的内容，锁屏需要外部锁屏程序。遇到 `invalid-panel` 时看面板名有没有拼错，`disabled` 看配置，`unavailable` 看设备或服务。`no-output` 和 `output-unavailable` 与屏幕连接或名称有关。

## 绑定硬件按键

`ses key mute` 这样的命令会直接操作当前设备。按需选择一条即可。

| `ses key` 后面的按键名 | 效果 |
| --- | --- |
| `volume-up`、`volume-down` | 每次调节五个百分点，最低 0，上限取 100% 和 `services.volumeLimit` 中较低的值 |
| `mute`、`mic-mute` | 切换默认输出或麦克风的静音状态 |
| `brightness-up`、`brightness-down` | 在 5–100% 范围内调节可写背光，每次五个百分点 |
| `play-pause`、`previous`、`next` | 请求当前播放器执行支持的操作 |

调节设备需要相应服务和权限。命令超时后，先看看操作是否已经生效，再决定要不要重试。快捷键写在哪里，见[合成器示例](https://github.com/W-874/Serial-Experiments-Shell/wiki/Compositors-zh-CN)。

## 查看读数或订阅变化

```sh
ses get audio --json
ses subscribe battery --json
```

`get` 输出一次读数。`subscribe` 持续运行，每次变化输出一行。按 Ctrl+C 停止订阅。已启用的服务即使没有放在顶栏也可以查询。详见[订阅主题、字段和 Python 示例](https://github.com/W-874/Serial-Experiments-Shell/wiki/IPC-zh-CN)。这两条命令和 `key` 都可以省略 `--json`。其他控制命令本来就输出 JSON，不接受这个选项。

## 配色、帮助和版本

`ses theme list` 列出预设名称。`ses theme show --preset tokyo-night` 输出一段 TOML，`ses theme export --preset material-3 --format css` 导出 CSS。详见[字体、颜色和导出](https://github.com/W-874/Serial-Experiments-Shell/wiki/Themes-zh-CN)或 `ses theme --help`。

`ses`、`ses help`、`ses -h` 和 `ses --help` 都会列出命令。`ses --version` 和 `ses -V` 显示客户端版本。参数分别传入，注意大小写。当前源码版可以用 `ses daemon --help` 查看启动参数，v0.1.0 标签版则列在总帮助中。[开发选项](https://github.com/W-874/Serial-Experiments-Shell/wiki/Testing-zh-CN)另有说明。
