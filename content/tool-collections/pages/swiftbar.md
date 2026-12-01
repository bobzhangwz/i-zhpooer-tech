---
title: "SwiftBar 使用指南：用脚本定制 macOS 菜单栏"
summary: "开源 macOS 菜单栏定制工具，可将 Shell、Python 等脚本输出变成菜单栏信息和下拉操作，兼容 BitBar/xbar 插件并支持定时刷新、快捷指令与 URL Scheme。"
date: "2026-11-28T08:54:32.385Z"
updated: "2026-11-28T08:54:32.385Z"
tags: ["macos","menu-bar","automation","open-source"]
slug: "swiftbar"
---
# SwiftBar 使用指南：用脚本定制 macOS 菜单栏

> SwiftBar 是开源的 macOS 菜单栏定制工具。它执行 Shell、Python 等脚本，把标准输出渲染成菜单栏标题、下拉菜单和可点击动作，让少量脚本就能变成常驻的小工具。

## 核心结论

- **脚本就是插件**：一个可执行脚本、一段规定格式的输出，就能显示时间、状态、待办、构建结果或任何你想看到的信息。
- **兼容 BitBar/xbar 生态**：插件 API 沿用 BitBar/xbar，已有插件通常可以直接复用。
- **刷新方式灵活**：通过文件名设置秒、分钟、小时或天级刷新，也可用 Cron 表达式、URL Scheme 或点击菜单触发。
- **不只是显示文字**：支持 SF Symbols、颜色、图片、快捷键、网页链接、后台脚本、快捷指令和流式输出。
- **运行环境**：官方当前 README 标注支持 macOS Monterey 12 及更高版本。
- **开源协议**：MIT。

## 适合哪些场景

- 在菜单栏显示天气、汇率、服务器状态、CI 构建结果或业务指标。
- 将常用 Shell 命令封装成一点即用的菜单动作。
- 快速制作轻量监控面板，而不必开发完整的 macOS 应用。
- 把 macOS“快捷指令”输出放到菜单栏。
- 复用 BitBar/xbar 社区插件。

SwiftBar 不是自动化脚本语言本身；它负责定时执行插件并把结果呈现在菜单栏。实际数据获取和业务逻辑由你的脚本完成。

## 安装

### Homebrew

```bash
brew install swiftbar
```

### GitHub Releases

从官方 Releases 下载最新构建：

```text
https://github.com/swiftbar/SwiftBar/releases
```

### 从源码构建

1. 克隆或下载仓库。
2. 打开 `SwiftBar.xcodeproj`。
3. 在 Xcode 中运行项目。

首次启动时，SwiftBar 会要求选择 **Plugin Folder（插件目录）**。

## 五分钟做出第一个插件

### 1. 创建插件目录

```bash
mkdir -p "$HOME/SwiftBarPlugins"
```

在 SwiftBar 设置中将此目录选为 Plugin Folder。

### 2. 创建脚本

新建文件：

```text
~/SwiftBarPlugins/hello.1m.sh
```

内容如下：

```bash
#!/bin/bash

# <xbar.title>Hello SwiftBar</xbar.title>
# <xbar.version>1.0</xbar.version>
# <xbar.desc>一个最小 SwiftBar 示例</xbar.desc>

echo "👋 Hello"
echo "---"
echo "现在时间：$(date '+%H:%M')"
echo "立即刷新 | refresh=true"
echo "打开 SwiftBar 官网 | href=https://swiftbar.app"
```

### 3. 赋予执行权限

```bash
chmod +x "$HOME/SwiftBarPlugins/hello.1m.sh"
```

SwiftBar 检测到新插件时会自动尝试赋予执行权限并运行，但手动设置权限更便于你在终端提前测试：

```bash
"$HOME/SwiftBarPlugins/hello.1m.sh"
```

正常输出类似：

```text
👋 Hello
---
现在时间：16:30
立即刷新 | refresh=true
打开 SwiftBar 官网 | href=https://swiftbar.app
```

其中：

- `👋 Hello` 是菜单栏标题。
- 第一条 `---` 之后是下拉菜单内容。
- `refresh=true` 让点击该项时重新执行插件。
- `href=...` 让点击该项时打开链接。
- 文件名里的 `1m` 表示每分钟刷新一次。

## 插件文件名与刷新周期

推荐命名格式：

```text
{name}.{time}.{ext}
```

例如：

```text
date.1m.sh
weather.30m.py
server.10s.sh
backup.1d.py
```

支持的时间后缀：

| 后缀 | 含义 | 示例 |
| --- | --- | --- |
| `ms` | 毫秒 | `1ms` |
| `s` | 秒 | `10s` |
| `m` | 分钟 | `5m` |
| `h` | 小时 | `1h` |
| `d` | 天 | `1d` |

刷新周期可以省略。不要为了“看起来实时”就使用极短间隔；涉及网络请求或高成本命令时，应选择合理周期，避免频繁请求和额外资源消耗。

插件初次排列顺序不固定。可按住 **Command** 拖动菜单栏图标调整位置；文件名改变后，可能需要重新排列。

## 输出格式：标题与菜单

SwiftBar 将插件输出分成两部分：

```text
菜单栏标题
---
下拉菜单第一项
下拉菜单第二项
---
分隔线后的项目
```

- 第一条 `---` 之前是 Header，用于菜单栏标题。
- 第一条 `---` 之后是 Body，用于下拉菜单。
- 后续的 `---` 作为菜单分隔线。
- Header 有多行时，标题会轮换显示。

每个项目可以使用以下格式附加参数：

```text
项目标题 | 参数1=值 参数2=值
```

例如：

```bash
echo "构建成功 | color=green"
echo "---"
echo "查看详情 | href=https://example.com"
echo "重新检查 | refresh=true"
```

## 常用显示与动作参数

| 参数 | 用途 | 示例 |
| --- | --- | --- |
| `color` | 设置文字颜色 | `color=#FF6600` |
| `font` | 设置字体 | `font=Menlo` |
| `size` | 设置字号 | `size=14` |
| `length` | 限制显示长度 | `length=30` |
| `tooltip` | 设置悬浮提示 | `tooltip=完整状态信息` |
| `sfimage` | 使用 SF Symbol 图片 | `sfimage=checkmark.circle` |
| `image` | 使用 Base64 图片 | `image=...` |
| `dropdown` | Header 项是否出现在下拉菜单 | `dropdown=false` |
| `href` | 点击后打开 URL | `href=https://swiftbar.app` |
| `refresh` | 点击后重新执行插件 | `refresh=true` |
| `bash` | 点击后执行指定脚本 | `bash=/absolute/path/task.sh` |
| `terminal` | 是否打开终端执行 `bash` 动作 | `terminal=false` |
| `shortcut` | 设置菜单或动作快捷键 | `shortcut=CMD+OPTION+T` |

浅色与深色外观需要不同颜色或图片时，可使用官方支持的 `light_color,dark_color` 和 `light_image,dark_image` 形式。

## 点击菜单执行另一个脚本

假设动作脚本位于插件目录之外的 `~/SwiftBarActions/rebuild.sh`，避免 SwiftBar 把动作脚本本身也当成菜单插件：

```bash
#!/bin/bash

printf '%s\n' \
  "任务状态" \
  "---" \
  "执行重建 | bash=$HOME/SwiftBarActions/rebuild.sh terminal=true"
```

注意：

- 官方要求 `bash` 参数使用可执行文件的绝对路径。
- `terminal=true` 会打开终端，便于查看交互过程和日志。
- `terminal=false` 在后台运行。
- 如果路径或参数包含空格，应先在终端验证完整输出和解析结果，不要盲目拼接未经验证的字符串。

## 插件目录规则

SwiftBar 会尝试导入 Plugin Folder 中的文件：

- 隐藏目录会被忽略。
- 嵌套目录会被遍历，包括符号链接。
- 可用 `.swiftbarignore` 排除不希望导入的文件。
- 可通过在目录名前加 `.`，或执行 `chflags hidden <目录>` 隐藏目录。

建议将真正需要加载的插件与临时文件、测试数据、虚拟环境分开，避免 SwiftBar 把无关文件当成插件执行。

## SwiftBar 提供的环境变量

插件运行时可以读取：

| 变量 | 内容 |
| --- | --- |
| `SWIFTBAR` | 在 SwiftBar 中运行时为 `1` |
| `SWIFTBAR_VERSION` | SwiftBar 版本 |
| `SWIFTBAR_BUILD` | SwiftBar build 号 |
| `SWIFTBAR_PLUGINS_PATH` | 当前 Plugin Folder |
| `SWIFTBAR_PLUGIN_PATH` | 当前插件路径 |
| `SWIFTBAR_PLUGIN_CACHE_PATH` | 当前插件独立缓存目录 |
| `SWIFTBAR_PLUGIN_DATA_PATH` | 当前插件独立数据目录 |
| `SWIFTBAR_PLUGIN_REFRESH_REASON` | 本次刷新原因 |
| `SWIFTBAR_LAUNCH_TIME` | SwiftBar 启动时间 |
| `OS_APPEARANCE` | 当前系统外观，Light 或 Dark |
| `OS_VERSION_MAJOR` 等 | macOS 版本拆分字段 |
| `OS_LAST_SLEEP_TIME` / `OS_LAST_WAKE_TIME` | 最近睡眠或唤醒时间（若已记录） |

缓存和持久化数据优先放在插件对应目录中，不要散落写入系统路径。

## 使用 Cron 定时刷新

除了文件名周期，还可以通过元数据设置 Cron：

```bash
# <swiftbar.schedule>0 9 * * 1-5</swiftbar.schedule>
```

多个计划使用 `|` 分隔：

```bash
# <swiftbar.schedule>0 9 * * 1-5|0 18 * * 1-5</swiftbar.schedule>
```

如果希望打开菜单前立即刷新：

```bash
# <swiftbar.refreshOnOpen>true</swiftbar.refreshOnOpen>
```

## 标准、快捷指令、临时与流式插件

### Standard：默认类型

脚本执行、输出、退出，是最常用的类型：

- 退出码 `0` 且标准输出非空：根据输出构建菜单。
- 退出码 `0` 且标准输出为空：不显示菜单栏项目。
- 退出码 `1`：菜单栏显示错误。

标准插件可通过文件名或 Cron 元数据定期执行。

### Shortcuts：macOS 快捷指令

让“快捷指令”输出符合 SwiftBar 的文本格式，再在 SwiftBar 设置的 Shortcuts Plugin 区域选择它。此类型提供图形化的刷新计划配置。

### Ephemeral：临时菜单栏项目

通过快捷指令动作或 `swiftbar://setephemeralplugin` URL Scheme 按需创建，适合通知或临时状态。可通过 `exitafter` 设置自动退出秒数。

### Streamable：持续事件流

适用于 WebSocket、持续系统指标等长连接场景。插件进程持续运行，每输出一次 `~~~`，SwiftBar 就重置并更新菜单项目：

```bash
#!/bin/bash
# <swiftbar.type>streamable</swiftbar.type>

echo "第一次状态"
sleep 3
echo "~~~"
echo "更新后的状态"
```

只有真正需要持续事件流时才使用 Streamable；普通定时查询使用标准插件更简单。

## 用 URL Scheme 控制插件

刷新所有插件：

```bash
open -g 'swiftbar://refreshallplugins'
```

按插件文件名刷新：

```bash
open -g 'swiftbar://refreshplugin?plugin=hello.1m.sh'
```

其他官方端点包括：

- `enableplugin`：启用插件。
- `disableplugin`：禁用插件。
- `toggleplugin`：切换启用状态。
- `addplugin`：从 URL 添加插件。
- `notify`：发送通知。
- `setephemeralplugin`：设置临时插件。

使用 `open` 时加 `-g` 可以避免切换当前前台应用。相比可能重复的显示名称，优先使用插件文件名作为唯一 ID。

## 排错

### 菜单栏出现 ⚠️

点击下拉菜单中的 Error 查看详情，也可通过 macOS Console.app 查看 SwiftBar 日志。

### 先在终端执行插件

```bash
/path/to/plugin.1m.sh
echo $?
```

检查：

1. 是否有执行权限。
2. Shebang 和依赖解释器是否存在。
3. 是否把菜单输出写到 STDOUT。
4. 是否把错误与诊断信息写到 STDERR。
5. 退出码是否符合预期。
6. 第一条 `---` 和 `|` 参数格式是否正确。

### 修改脚本后没有更新

点击插件的刷新项，或执行：

```bash
open -g 'swiftbar://refreshallplugins'
```

同时检查文件名中的刷新周期是否比预期更长。

### 插件没有被加载

检查它是否位于隐藏目录、是否被 `.swiftbarignore` 排除，以及是否确实位于当前 Plugin Folder 或其被遍历的子目录中。

## 安全建议

- **插件是可执行代码，不是普通文本。** 安装第三方插件前检查脚本、依赖和网络请求。
- 不要把 API Token、Cookie 或密码直接写进公开插件仓库。
- 不要让菜单标题、日志或链接查询参数泄露敏感信息。
- 谨慎使用 `swiftbar://addplugin?src=...`，只添加可信来源的插件。
- 给脚本输入、远程 API 响应和文件路径做必要校验，尤其是包含删除、重启或部署动作的插件。
- 优先使用最小权限和合理的刷新周期。

## SwiftBar 与 Mole 的区别

两者都可以归入 macOS 工具，但用途不同：

- **SwiftBar**：将脚本输出变成菜单栏信息和动作，核心是定制与自动化。
- **Mole**：清理、卸载、磁盘分析、系统维护和状态监控，核心是系统清理。

SwiftBar 也可以调用自己的维护脚本，但它本身不是专门的系统清理工具。

## 参考来源

- [SwiftBar 官方网站](https://swiftbar.app/)
- [GitHub 官方仓库与完整插件 API](https://github.com/swiftbar/SwiftBar)
- [官方 Releases](https://github.com/swiftbar/SwiftBar/releases)
- [BitBar 插件仓库](https://github.com/matryer/bitbar-plugins)
- [SwiftBar 插件仓库讨论](https://github.com/swiftbar/swiftbar-plugins/issues/1)
- [MIT 许可证](https://github.com/swiftbar/SwiftBar/blob/main/LICENSE)

---

收录日期：2026-11-28  
最近核验：2026-11-28  
内容依据：SwiftBar 官方网站与官方 GitHub README。插件行为以当前版本、完整官方 API 和实际脚本测试结果为准。
