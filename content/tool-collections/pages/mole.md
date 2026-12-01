---
title: "Mole 使用指南：清理、卸载与磁盘分析"
summary: "免费开源的系统清理 CLI，集深度清理、应用卸载、磁盘分析、系统维护和状态监控于一体，主要命令为 mo。"
date: "2026-11-28T06:16:34.707Z"
updated: "2026-11-28T07:25:39.075Z"
tags: ["macos","cli","cleaner","open-source"]
slug: "mole"
---
# Mole 使用指南：清理、卸载与磁盘分析

> Mole 是免费开源的系统清理命令行工具，实际命令为 `mo`。它把深度清理、应用卸载、系统维护、磁盘分析和实时状态监控整合到一个终端入口中。

## 核心结论

- **不只是清理缓存**：还能卸载应用及残留、查找大文件、清理项目构建产物和旧安装包。
- **主仓库的成熟工作流以 macOS 为主**：要求 macOS 12 或更高版本，支持 Intel 与 Apple Silicon；Windows 和 Linux 有各自分支与安装入口。
- **先预览，再执行**：涉及删除或修改的命令优先搭配 `--dry-run`，不要第一次就直接清理。
- **CLI 与原生 App 是两回事**：`brew install mole` 安装的是开源 CLI；Mole for Mac 是单独下载的闭源图形应用。
- **开源协议**：CLI 使用 GPL-3.0；修改并分发时需要遵守相同协议及项目的商标说明。

## 适合哪些场景

- Mac 磁盘空间紧张，希望定位缓存、日志和卸载残留。
- 想彻底卸载应用，同时处理 LaunchAgents、偏好设置及可确认归属的残留文件。
- 开发者需要批量查找 `node_modules`、`target`、`dist` 等可重建产物。
- 想在终端中交互式浏览磁盘占用，或实时查看 CPU、内存、磁盘与网络状态。
- 希望用 JSON 或 NDJSON 将磁盘、状态与清理历史接入自己的脚本。

如果只需要图形界面、逐项点击确认和风扇控制等能力，应查看单独的 Mole for Mac，而不是只安装 CLI。

## 安装

### macOS：Homebrew

```bash
brew install mole
mo --version
```

### macOS：官方安装脚本

Homebrew 不再支持当前 macOS 版本时，可使用官方脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/tw93/mole/main/install.sh | bash
```

脚本默认安装到 `/usr/local/bin`，可能要求管理员密码。若希望以后更新时不必写入系统目录，可安装到用户目录：

```bash
mkdir -p "$HOME/.local/bin"
curl -fsSL https://raw.githubusercontent.com/tw93/mole/main/install.sh | bash -s -- --prefix "$HOME/.local/bin"
export PATH="$HOME/.local/bin:$PATH"
```

将最后一行加入 `~/.zshrc` 或对应 shell 配置文件，确保新终端也能找到 `mo`。

### Windows 与 Linux

主 README 提供独立分支入口：

**Windows CLI：**

```powershell
iwr -useb https://raw.githubusercontent.com/tw93/Mole/windows/quick-install.ps1 | iex
```

**Linux CLI：**

```bash
curl -fsSL https://raw.githubusercontent.com/tw93/Mole/linux/install.sh | bash
```

不同平台分支的功能与命令可能不同，执行前应阅读对应分支的 README，而不要直接套用所有 macOS 示例。

## 第一次使用：安全的上手顺序

先打开交互式菜单，了解可用功能：

```bash
mo
```

以深度清理为例，推荐按下面顺序操作：

```bash
# 1. 只预览候选内容，不执行清理
mo clean --dry-run

# 2. 需要排错时，查看更详细的诊断信息
mo clean --dry-run --debug

# 3. 确认候选内容后才真正执行
mo clean

# 4. 查看操作历史
mo history
```

**注意：`mo clean` 是永久删除，不经过废纸篓，而且默认会清空用户废纸篓 `~/.Trash`。** 如需保留废纸篓内容，先运行 `mo clean --whitelist`，在其中保护 Trash。

## 常用命令速查

| 目的 | 命令 | 说明 |
| --- | --- | --- |
| 打开交互菜单 | `mo` | 适合初次探索 |
| 深度清理 | `mo clean` | 清理缓存、日志、临时文件和卸载残留 |
| 卸载应用 | `mo uninstall` | 移除应用及可确认归属的相关文件 |
| 系统维护 | `mo optimize` | 刷新 DNS、QuickLook、图标缓存及支持的系统数据库 |
| 磁盘分析 | `mo analyze` | 交互式浏览目录、大文件与空间占用 |
| 状态监控 | `mo status` | 查看 CPU、内存、磁盘 I/O、网络、电源与进程 |
| 项目产物清理 | `mo purge` | 查找并清理可重新构建的项目产物 |
| 安装包清理 | `mo installer` | 查找 DMG、PKG、ISO、XIP、安装器 ZIP 等文件 |
| Apple Silicon 应用瘦身 | `mo slim` | 移除所选通用应用中的 Intel 代码 |
| 查看历史 | `mo history` | 查看清理操作记录 |
| 配置补全 | `mo completion` | 设置 shell Tab 补全 |
| 更新 | `mo update` | 更新当前安装 |
| 查看帮助 | `mo --help` | 以当前版本的内置帮助为准 |

`mo analyze` 也可以写成 `mo analyse`。

## 按任务使用

### 1. 清理系统与应用残留

```bash
mo clean --dry-run
mo clean
```

`clean` 会处理已知可安全删除的缓存、日志、临时文件、开发工具缓存和已卸载应用残留。具体项目取决于机器环境；无法确认安全或当前不适合处理的项目会跳过或拒绝。

保护不希望清理的缓存或废纸篓：

```bash
mo clean --whitelist
```

白名单保存在 `~/.config/mole/whitelist`。白名单文件无法读取时，相关清理会停止，而不是忽略白名单继续执行。

### 2. 卸载应用但保留个人数据

```bash
mo uninstall --dry-run
mo uninstall --keep-data
```

- 默认会处理应用自身标识对应的容器、设置等数据；按名称匹配到的其他个人数据默认保留。
- `--keep-data` 用于保留全部个人数据。
- 在交互预览中可按 `D` 逐项选择数据路径。
- 默认删除会移入废纸篓；`--permanent` 会跳过废纸篓，应谨慎使用。
- 如果应用早已被手工删除，只想去掉遗留文件，应改用 `mo clean`。

### 3. 找出磁盘空间被谁占用

```bash
mo analyze
mo analyze /Volumes
mo analyze ~/Documents
```

默认概览不包含外置磁盘；`mo analyze /Volumes` 或指定挂载路径可单独分析。交互界面支持方向键、Vim 风格导航、过滤、多选和 Finder 预览。确认删除时，分析器默认将项目移入废纸篓。

需要脚本处理时，使用 JSON：

```bash
mo analyze --json ~/Documents
mo analyze --json ~/Documents > disk-report.json
```

自动化时不要只看退出码：结果和条目中的 `scan_status` 可能为 `complete`、`partial` 或 `unavailable`。部分扫描仍可能返回成功退出码；`unavailable` 对应的大小为 0 也不代表目录为空。

### 4. 清理开发项目的构建产物

```bash
mo purge --dry-run
mo purge
```

`purge` 会按项目归类 `node_modules`、`target`、`.build`、`build`、`dist` 等可重建产物。最近 7 天有活动或无法确认活动时间的项目默认不选中。

指定扫描位置：

```bash
mo purge --paths
```

也可在 `~/.config/mole/purge_paths` 中每行填写一个目录。配置后只扫描这些位置；扫描深度为配置根目录下六层，更深的项目应添加更近的根目录。

**`purge` 是永久删除。** 它针对可重建产物，不删除 worktree 本身；含部署密钥、嵌套 Git 仓库或 Git 追踪文件的目录会受到保护，但仍应先检查预览。

### 5. 清理下载后忘记删除的安装包

```bash
mo installer --dry-run
mo installer
```

支持查找 DMG、PKG、MPKG、ISO、XIP 和安装器 ZIP，并在清理前列出大小与来源。扫描失败或超时时不会基于不完整列表继续清理。

**`installer` 同样是永久删除。** 对还可能需要重新安装的软件，先确认安装包可以从官方渠道再次取得。

### 6. 实时查看系统状态

```bash
mo status
```

退出交互看板按 `q`。用于脚本时：

```bash
# 单次 JSON 快照
mo status --json

# 每 2 秒输出一条 NDJSON
mo status --watch --interval 2s

# 直接通过管道提取健康评分；管道输出会自动切换为 JSON
mo status | jq '.health_score'
```

`status` 是只读监控。部分指标采集失败时仍可能输出其他指标并以 0 退出，因此自动化程序还应检查所需字段是否存在，并读取 stderr 中的错误信息。

### 7. 在 Apple Silicon 上给通用应用瘦身

```bash
mo slim --dry-run
mo slim
```

`slim` 只处理用户拥有、使用 Developer ID 签名且符合要求的应用。它先在副本上操作，副本保留 Apple Silicon 代码并通过签名与 Gatekeeper 检查后才替换原应用；原应用移入废纸篓。

App Store 应用、Apple 应用、设为通过 Rosetta 打开的应用、其他用户拥有的应用和正在运行的应用不会被处理。应用以后更新时，Intel 代码可能重新出现。

## 系统维护与保护规则

预览或执行维护：

```bash
mo optimize --dry-run
mo optimize
```

排除特定维护项或路径：

```bash
mo optimize --whitelist
```

日常运行**不要主动加 `sudo`**。Mole 只在确实需要修改系统级内容时请求管理员权限。

## 历史、更新与卸载

```bash
mo history
mo history --json
mo update
mo remove
```

默认操作日志位于：

```text
~/Library/Logs/mole/operations.log
```

如需禁用操作日志，可设置 `MO_NO_OPLOG=1`。`mo remove` 会从系统移除 Mole，本身也属于删除操作，执行前应确认路径与预览。

通过脚本安装时，`mo update --nightly` 会更新到尚未正式发布的主分支构建，只适合愿意承担开发版不稳定性的用户。主 README 特别说明：旧别名 `latest` 也指向主分支，并不表示“最新稳定版”。

## 常见问题

### 命令是 `mole` 还是 `mo`？

主要命令是 `mo`。安装完成后可用 `mo --version` 和 `mo --help` 验证。

### `brew install mole` 会安装图形界面吗？

不会。它只安装开源 CLI。原生 Mole for Mac 需要从项目官网单独获取。

### `clean`、`purge` 和 `installer` 有什么区别？

- `clean`：系统、应用、浏览器、开发缓存及卸载残留。
- `purge`：代码项目中可重新生成的构建产物。
- `installer`：下载目录、桌面及支持位置中的安装包。

三者都会永久删除所确认的项目，不经过废纸篓，务必先使用对应的 `--dry-run`。

### 遇到超时是否应立即调大超时参数？

不应该盲目调整。只有 Mole 明确报告某一步超时时，才根据官方 README 调整对应环境变量。例如慢速磁盘扫描可尝试：

```bash
MOLE_TIMEOUT_HINT_SCAN_SEC=60 MOLE_TIMEOUT_MEDIUM_PROBE_SEC=15 mo clean
```

## 安全清单

在执行任何实际清理前，确认以下事项：

1. 已用对应命令的 `--dry-run` 查看候选项目。
2. 知道该命令是移入废纸篓还是永久删除。
3. 已通过白名单保护需要保留的缓存、路径或废纸篓。
4. 没有直接以 `sudo` 启动 Mole。
5. 重要数据已有独立备份；内置保护不能替代备份。
6. 使用 Homebrew、官方 GitHub 仓库或 mole.fit 提供的分发渠道。

## 参考来源

- [GitHub 官方仓库](https://github.com/tw93/Mole)
- [官方中文 README](https://github.com/tw93/Mole/blob/main/README_CN.md)
- [官方安全策略](https://github.com/tw93/Mole/blob/main/SECURITY.md)
- [官方安全审计说明](https://github.com/tw93/Mole/blob/main/SECURITY_AUDIT.md)
- [Mole 官网与原生 App](https://mole.fit/)
- [Windows CLI 分支](https://github.com/tw93/Mole/tree/windows)
- [Linux CLI 分支](https://github.com/tw93/Mole/tree/linux)
- [GPL-3.0 许可证](https://github.com/tw93/Mole/blob/main/LICENSE)

---

收录日期：2026-11-28  
最近核验：2026-11-28  
内容依据：Mole 官方主分支 README、中文 README 与安全策略。具体行为请以所安装版本的 `mo --help` 和对应平台文档为准。
