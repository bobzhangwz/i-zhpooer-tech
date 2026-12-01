---
title: "diffnav 使用指南：带文件树的 Git Diff TUI"
summary: "基于 delta 的 Git diff 终端分页器，以类 GitHub 文件树组织变更，支持并排/统一视图、文件搜索、主题切换和 Watch 自动刷新。"
date: "2026-11-28T23:05:14.659Z"
updated: "2026-11-28T23:05:14.659Z"
tags: ["git","diff","tui","cli"]
slug: "diffnav"
---
# diffnav 使用指南：带文件树的 Git Diff TUI

> diffnav 是基于 delta 的 Git diff 终端分页器。它在 diff 内容旁提供类似 GitHub 的文件树，适合审阅跨文件变更、Pull Request 和持续变化的工作区。

## 核心结论

- **文件树 + diff**：先按目录和文件定位，再查看具体修改，不必在很长的纯文本 diff 中反复搜索。
- **基于 delta**：底层使用 delta 渲染 diff，并支持切换到用户自己的 delta 主题配置。
- **两种视图**：支持 side-by-side（并排）和 unified（统一）视图，可用参数、配置或快捷键切换。
- **Watch 自动刷新**：周期性重新执行 diff 命令，适合边修改代码边观察变更。
- **可接入 Git 与 GitHub CLI**：既能查看本地 `git diff`，也能阅读 `gh pr diff` 输出。
- **开源协议**：MIT。

## 适合哪些场景

- 一次提交或分支变更涉及很多文件，需要清晰的文件树导航。
- 审阅 PR 时希望在终端获得接近 GitHub Files changed 的阅读体验。
- 想在并排视图和统一视图之间快速切换。
- 开发过程中持续观察未暂存、已暂存或相对某分支的变更。
- 已经使用 delta，但还想要文件树、搜索、主题选择等 TUI 能力。

diffnav 是查看工具，不代替 Git 本身，也不会因为浏览 diff 而自动暂存、提交或修改代码。

## 安装

### Homebrew

```bash
brew install diffnav
```

也可以从作者的 tap 安装：

```bash
brew install dlvhdr/formulae/diffnav
```

### Go

需要本机已有可用的 Go 环境：

```bash
git clone https://github.com/dlvhdr/diffnav.git
cd diffnav
go install .
```

确保 Go 的安装 bin 目录已加入 `PATH`，然后验证：

```bash
diffnav --help
```

### Nerd Font 图标

默认图标样式使用 Nerd Fonts。若终端出现方框、问号或图标错位：

1. 从 [Nerd Fonts](https://www.nerdfonts.com/) 安装字体。
2. 在终端设置中选择该字体。
3. 或改用 `unicode` / `ascii` 图标样式。

Homebrew 安装字体的命令格式为：

```bash
brew install --cask font-<字体名>-nerd-font
```

不想安装字体时，直接在界面按 `i` 循环切换图标样式，或在配置中设置 `icons: ascii`。

## 最快上手

在 Git 仓库中查看未暂存变更：

```bash
git diff | diffnav
```

查看已暂存变更：

```bash
git diff --cached | diffnav
```

查看当前分支相对 `main` 的变更：

```bash
git diff main... | diffnav
```

进入界面后：

1. 用 `j` / `k` 在节点间移动。
2. 用 `n` / `p` 切换到下一个或上一个文件。
3. 按 `e` 显示或隐藏文件树。
4. 按 `s` 在并排与统一视图间切换。
5. 按 `q` 退出。

## 查看 GitHub Pull Request

已安装并登录 GitHub CLI 时，可将 PR diff 交给 diffnav：

```bash
# 在对应 GitHub 仓库中，将 123 换成 PR 编号
gh pr diff 123 | diffnav
```

也支持传入完整 PR URL：

```bash
gh pr diff https://github.com/OWNER/REPO/pull/123 | diffnav
```

这里的 PR 内容由 `gh` 获取，diffnav 负责本地展示；可用权限和可见范围取决于你的 GitHub CLI 登录状态。

## 并排与统一视图

强制使用并排视图：

```bash
git diff | diffnav --side-by-side
# 简写
git diff | diffnav -s
```

强制使用统一视图：

```bash
git diff | diffnav --unified
# 简写
git diff | diffnav -u
```

在已经打开的界面中按 `s`，无需退出即可切换。

## Watch 模式：持续观察变更

### 每 2 秒查看未暂存变更

```bash
diffnav --watch
# 或
diffnav -w
```

`--watch` 默认定期重新执行 `git diff`。

### 每 5 秒查看已暂存变更

```bash
diffnav --watch-cmd "git diff --cached" --watch-interval 5s
```

`--watch-cmd` 本身就会启用 Watch，不必再额外添加 `--watch`。

### 持续查看相对分支的变化

```bash
diffnav --watch-cmd "git diff main..."
```

只把自己信任的命令交给 `--watch-cmd`，因为它会被周期性执行。频率越高，Git 命令和界面刷新带来的开销也越大。

## 设置为 Git 的全局 diff pager

先检查是否已有自定义 pager，并记录原值：

```bash
git config --global --get pager.diff
```

设置 diffnav：

```bash
git config --global pager.diff diffnav
```

之后正常执行：

```bash
git diff
```

Git 会使用 diffnav 展示 diff。

如果之前没有设置该项，可恢复默认行为：

```bash
git config --global --unset pager.diff
```

如果之前使用的是 delta 或其他 pager，应恢复先前记录的值，而不是直接删除。

## 配置文件

官方 README 给出的配置查找顺序为：

1. `$DIFFNAV_CONFIG_DIR/config.yml`（设置了环境变量时）。
2. `$XDG_CONFIG_HOME/diffnav/config.yml`（设置时，官方标注为 macOS）。
3. `~/.config/diffnav/config.yml`（macOS 和 Linux）。
4. 操作系统配置目录，例如 macOS 的 `~/Library/Application Support/diffnav/config.yml`。

一个基础配置示例：

```yaml
ui:
  # 启动时显示文件树
  showFileTree: true

  # 文件树宽度，默认 26
  fileTreeWidth: 30

  # 搜索面板宽度，默认 50
  searchTreeWidth: 60

  # true 为并排，false 为统一视图
  sideBySide: true

  # -1 展开所有目录，0 全部折叠，1 展开第一层
  startFoldersOpenDepth: 1

  # 默认主题为 tokyo_night
  theme: tokyo_night

  # 无 Nerd Font 时可改为 ascii 或 unicode
  icons: nerd-fonts-status
```

### 常用配置项

| 配置 | 默认值 | 用途 |
| --- | --- | --- |
| `ui.hideHeader` | `false` | 隐藏顶部 DIFFNAV 标头 |
| `ui.hideFooter` | `false` | 隐藏底部快捷键帮助 |
| `ui.showFileTree` | `true` | 启动时是否显示文件树 |
| `ui.fileTreeWidth` | `26` | 文件树宽度 |
| `ui.searchTreeWidth` | `50` | 搜索面板宽度 |
| `ui.icons` | `nerd-fonts-status` | 图标样式 |
| `ui.colorFileNames` | `true` | 按 Git 状态为文件名着色 |
| `ui.showDiffStats` | `true` | 显示文件增删行数 |
| `ui.sideBySide` | `true` | 默认使用并排视图 |
| `ui.startFoldersOpenDepth` | `-1` | 启动时目录展开层级 |
| `ui.theme` | `tokyo_night` | UI 主题 ID |
| `ui.useUserDeltaTheme` | `false` | diff 部分使用用户自己的 delta 配置 |

在界面中按 `T` 打开主题选择器，主题 ID 会显示在主题名称下方。

### 使用自己的 delta 主题

```yaml
ui:
  theme: tokyo_night
  useUserDeltaTheme: true
```

此设置让 diff 内容使用你的 delta 配置，界面其他部分仍采用 diffnav 选择的主题。

## 图标样式

| 样式 | 说明 |
| --- | --- |
| `nerd-fonts-status` | 按变更类型显示 Git 状态图标 |
| `nerd-fonts-simple` | 通用文件图标并按变更类型着色 |
| `nerd-fonts-filetype` | 按文件类型显示语言图标 |
| `nerd-fonts-full` | 同时显示状态和文件类型图标 |
| `unicode` | 使用 Unicode 符号 |
| `ascii` | 使用纯 ASCII 字符，适合最简终端环境 |

## 常用快捷键

| 按键 | 功能 |
| --- | --- |
| `j` | 下一个节点 |
| `k` | 上一个节点 |
| `n` | 下一个文件 |
| `p` / `N` | 上一个文件 |
| `Ctrl-d` | diff 向下滚动半页 |
| `Ctrl-u` | diff 向上滚动半页 |
| `Ctrl-e` | diff 向下滚动一行 |
| `Ctrl-y` | diff 向上滚动一行 |
| `e` | 显示或隐藏文件树 |
| `t` | 搜索并跳转到文件 |
| `y` | 复制文件路径 |
| `i` | 循环切换图标样式 |
| `o` | 使用 `$EDITOR` 打开文件 |
| `s` | 切换并排/统一视图 |
| `Tab` | 在窗格之间切换焦点 |
| `T` | 打开主题选择器 |
| `q` | 退出 |

使用 `o` 前确保 `$EDITOR` 已设置，例如：

```bash
export EDITOR=vim
```

可将对应设置写入自己的 shell 配置文件。

## 推荐工作流

### 提交前自检

```bash
git diff | diffnav
git diff --cached | diffnav
```

先用文件树确认变更范围，再逐个文件检查，最后才执行暂存和提交。

### 审阅 PR

```bash
gh pr diff 123 | diffnav
```

按 `t` 搜索目标文件，按 `s` 选择更适合当前改动的视图，按 `o` 在编辑器中打开本地文件。

### 边开发边检查

```bash
diffnav --watch
```

需要同时看暂存区时，另用：

```bash
diffnav --watch-cmd "git diff --cached" --watch-interval 5s
```

## 常见问题

### 没有内容或立即退出

确认当前位于 Git 仓库，并且输入命令确实有 diff：

```bash
git status
git diff --stat
```

使用管道时，diffnav 依赖上游命令输出。空 diff 自然没有可浏览内容。

### 图标显示异常

安装并选择 Nerd Font，或按 `i` 切换至 `unicode` / `ascii`。

### `o` 没有打开编辑器

检查 `$EDITOR` 是否存在且可执行：

```bash
printf '%s\n' "$EDITOR"
```

### 设置全局 pager 后想恢复

如果只是新设置了 diffnav：

```bash
git config --global --unset pager.diff
```

若原配置已存在，恢复之前记录的值。

### 如何确认当前版本支持的完整参数

```bash
diffnav --help
```

以实际安装版本的输出和对应版本 README 为准。

## 与单独使用 delta 的区别

- **delta**：重点是把 diff 文本渲染得更清晰，适合传统分页输出。
- **diffnav**：利用 delta 的 diff 渲染，同时加入文件树、文件搜索、窗格焦点、主题选择、快捷键和 Watch 模式。

如果只需要高亮 diff，delta 已经很合适；如果经常审阅多文件变更，diffnav 的导航层更有价值。

## 参考来源

- [diffnav 官方 GitHub 仓库](https://github.com/dlvhdr/diffnav)
- [官方 README：安装、Watch、配置与快捷键](https://github.com/dlvhdr/diffnav#installation)
- [delta 官方仓库](https://github.com/dandavison/delta)
- [GitHub CLI](https://cli.github.com/)
- [Nerd Fonts](https://www.nerdfonts.com/)
- [MIT 许可证](https://github.com/dlvhdr/diffnav/blob/main/LICENSE.txt)

---

收录日期：2026-11-28  
最近核验：2026-11-28  
内容依据：diffnav 官方主分支 README。命令、默认值和配置项请以实际安装版本的 `diffnav --help` 与对应版本文档为准。
