---
title: "just 使用指南：用 justfile 管理项目命令"
summary: "跨平台项目命令运行器，用 justfile 保存开发、测试、构建和部署任务，支持依赖、参数、变量、.env、模块、Shell 补全和交互式选择。"
date: "2026-11-28T23:22:53.113Z"
updated: "2026-11-28T23:22:53.113Z"
tags: ["cli","task-runner","rust","cross-platform"]
slug: "just"
---
# just 使用指南：用 justfile 管理项目命令

> just 是跨平台命令运行器，把项目的安装、开发、测试、构建和部署命令保存为 `justfile` 中的“配方（recipe）”。它由 Rust 编写，语法受 Make 启发，但定位是命令运行器，而不是完整构建系统。

## 核心结论

- **把项目命令集中到一个文件**：新成员不必翻找文档或 shell 历史，运行 `just --list` 就能看到任务。
- **不是 Make 的简单别名**：just 不根据目标文件新旧决定是否跳过配方，也不需要 `.PHONY`。
- **支持依赖和参数**：可以组合任务、传入参数、设置默认值，并在运行前报告未知配方和循环依赖。
- **跨平台**：支持 Linux、macOS、Windows 及其他合理 Unix 环境；默认需要可用的 `sh`，也可配置 PowerShell、cmd 或其他 Shell。
- **适合多种语言**：项目本身不必使用 Rust；配方可以调用任何命令，也可用 Python、Node.js 等 Shebang 编写。
- **支持 `.env`、模块与补全**：适合从个人小项目逐步扩展到团队任务入口。
- **许可证**：CC0-1.0 公共领域奉献及后备许可。

## 适合哪些场景

- 将 `install`、`dev`、`test`、`lint`、`build`、`deploy` 等命令统一为短任务名。
- 封装带长参数、容易记错的构建或运维命令。
- 让测试依赖构建、让发布依赖检查，明确任务执行顺序。
- 为跨语言项目提供统一入口，而不是分别记忆不同包管理器的命令。
- 把常用命令和项目操作说明一起提交到版本库。

just 会直接执行你定义的系统命令，不负责依赖安装、文件增量编译或服务健康检查；这些仍由配方中调用的工具完成。

## 安装

### 常见安装方式

| 环境或包管理器 | 命令 |
| --- | --- |
| Homebrew | `brew install just` |
| Rust / Cargo | `cargo install just` |
| Windows / Scoop | `scoop install just` |
| Windows / WinGet | `winget install --id Casey.Just --exact` |
| Fedora | `dnf install just` |
| Arch Linux | `pacman -S just` |
| Alpine Linux | `apk add just` |
| Conda | `conda install -c conda-forge just` |
| pipx | `pipx install rust-just` |
| npm | `npm install -g rust-just` |

官方当前文档还列出了 Debian 13、Ubuntu 24.04 及衍生环境的 `apt install just`。其他系统版本应先确认仓库中是否提供该包。

Linux、macOS 和 Windows 的预编译二进制可从官方 Releases 获取。安装后验证：

```bash
just --version
just --help
```

### Windows 的 Shell 要求

Windows 上默认仍使用 `sh`，它可来自 Git for Windows、GitHub Desktop 或 Cygwin，并且必须能从当前 Shell 的 `PATH` 找到。

不想安装 `sh` 时，可在 `justfile` 中使用 PowerShell：

```just
set windows-shell := ["powershell.exe", "-NoLogo", "-Command"]

hello:
  Write-Host "Hello from just"
```

也可通过命令行临时指定：

```powershell
just --shell powershell.exe --shell-arg -c hello
```

## 第一个 justfile

在项目根目录创建名为 `justfile` 的文件：

```just
# 不带参数运行 just 时，默认执行第一个配方
default:
  @just --list

# 输出欢迎信息
hello:
  @echo "Hello from just"

# 一个模拟检查任务
check:
  @echo "Running project checks"
```

运行：

```bash
just
just hello
just check
```

这里：

- `just` 不带参数时执行第一个配方，即 `default`。
- `@just --list` 和 `@echo` 前的 `@` 表示不回显命令本身，只显示命令输出。
- 配方名称后的缩进行是要执行的命令。建议直接使用空格并遵循项目现有格式。

`just` 会从当前目录向父目录查找 `justfile`，所以通常可以在项目子目录直接运行。查找不区分大小写，也支持隐藏的 `.justfile`。

## 配方依赖

```just
default: check

build:
  @echo "Building…"

test: build
  @echo "Testing…"

check: test
  @echo "All checks passed"
```

运行：

```bash
just check
```

依赖会先于当前配方执行，因此顺序为：

```text
Building…
Testing…
All checks passed
```

也可以一次指定多个配方：

```bash
just build test
```

在同一次调用中，相同参数的同一个配方通常只执行一次。循环依赖会在命令运行前被报告。

## 配方参数

### 必填参数

```just
greet name:
  @echo "Hello, {{name}}"
```

```bash
just greet Jimmy
```

### 默认参数

```just
test target="all":
  @echo "Testing {{target}}"
```

```bash
just test
just test server
```

### 可变参数

```just
echo-files +files:
  @printf '%s\n' {{files}}
```

`+files` 要求至少一个参数；`*files` 允许零个或多个参数。

### 参数与引号

`{{参数}}` 是文本替换，调用时 shell 中的引号不会自动保留到最终命令。包含空格或特殊字符的参数应谨慎处理：

```just
show message:
  @printf '%s\n' '{{message}}'
```

但如果值本身包含单引号，简单包一层单引号仍不够。更稳妥的方案视场景使用位置参数或导出参数：

```just
show $message:
  @printf '%s\n' "$message"
```

处理文件名、用户输入和远程数据时，不要省略参数校验和引用。

## 变量与插值

```just
project := "demo"
version := "0.1.0"

show:
  @echo "{{project}} {{version}}"
```

运行：

```bash
just show
```

可通过 `just --evaluate` 查看变量求值结果：

```bash
just --evaluate
```

常用内置函数包括：

- `env_var("NAME")`：读取必须存在的环境变量。
- `env_var_or_default("NAME", "default")`：读取环境变量并提供默认值。
- `justfile()`：当前 justfile 路径。
- `justfile_directory()`：justfile 所在目录。
- `invocation_directory()`：调用 just 时所在目录。
- `os()` / `os_family()`：操作系统信息。
- `arch()`：处理器架构。
- `sha256_file(path)`：计算文件 SHA-256。

需要操作当前 justfile 相对路径时，优先考虑 `justfile_directory()`，不要假设命令总是在调用目录执行。

## 加载 `.env`

假设 `.env` 内容为：

```dotenv
APP_HOST=127.0.0.1
APP_PORT=3000
```

在 `justfile` 中启用：

```just
set dotenv-load

serve:
  @echo "Serving on $APP_HOST:$APP_PORT"
  ./server --host "$APP_HOST" --port "$APP_PORT"
```

`.env` 中加载的是环境变量，所以在配方和反引号中使用 `$APP_HOST` 这样的 shell 环境变量形式。

如果没有找到 `.env`，默认可以不报错；要求文件必须存在时使用：

```just
set dotenv-required
```

不要把密码、Token 或生产凭据提交到版本库，也不要让配方回显敏感环境变量。

## 使用 Bash、Python 或 Node.js

### 设置整份文件的 Shell

```just
set shell := ["bash", "-uc"]

paths:
  echo "$HOME"
```

### Shebang 配方

普通行式配方的命令行可能由 Shell 分别执行。需要多行控制结构或另一种语言时，可使用 Shebang：

```just
hello-python:
  #!/usr/bin/env python3
  print("Hello from Python")
```

```just
hello-node:
  #!/usr/bin/env node
  console.log("Hello from Node.js")
```

Shebang 配方默认安静执行，不逐行回显整段脚本。

## 常用命令

```bash
# 运行默认配方
just

# 按字母顺序列出配方
just --list

# 简洁列出配方名称
just --summary

# 查看某个配方定义
just --show check

# 查看变量
just --evaluate

# 查看完整命令行帮助
just --help
```

### 文档注释

紧贴配方的注释会显示在 `just --list` 中：

```just
# 构建项目
build:
  ./scripts/build.sh

# 运行全部检查
check:
  ./scripts/check.sh
```

以 `_` 开头的配方，以及带 `[private]` 属性的配方，默认不会出现在列表里，适合作为内部辅助任务。

## 交互式选择配方

```bash
just --choose
```

默认选择器是 `fzf`，需要它已安装。可通过环境变量或参数指定其他选择器：

```bash
just --chooser "fzf --exact" --choose
```

也可以让默认配方打开选择器：

```just
default:
  @just --choose
```

需要参数的配方不会在选择器中列出；私有配方和别名也会被忽略。

## 模块与跨文件组织

大型项目可以把配方拆到多个文件：

- `import` 引入其他 justfile 内容。
- `mod` 声明模块。
- 使用 `模块名::配方名` 调用模块内任务，例如 `frontend::test`。

拆分时注意模块路径、工作目录和变量作用域，先用 `just --list`、`just --summary` 和 `just --evaluate` 验证结构，再接入 CI 或发布流程。具体语法以当前版本官方手册的 Imports 与 Modules 章节为准。

## 文件变化时自动重跑

just 本身专注命令运行，可配合 `watchexec`：

```bash
watchexec just test
```

这表示文件变化时重新执行 `just test`。需要限定目录、扩展名或忽略规则时，再使用 `watchexec` 自己的参数。

## Shell 补全

just 可生成主流 Shell 的补全脚本，例如：

```bash
just --completions bash > just.bash
just --completions zsh > just.zsh
just --completions fish > just.fish
just --completions powershell > just.ps1
```

请按所用 Shell 的文档安装到对应补全目录。通过 Homebrew 安装时，部分补全可能已经随包安装。

## just 与 Make 的区别

| 维度 | just | Make |
| --- | --- | --- |
| 主要定位 | 项目命令运行器 | 构建系统与依赖构建工具 |
| 目标文件影响 | 配方按命令任务处理 | 可能因目标文件“已是最新”而跳过 |
| `.PHONY` | 不需要 | 常用于声明伪目标 |
| 错误信息 | 强调具体、有上下文的错误 | 取决于 Make 实现和规则 |
| 参数 | 原生支持配方参数与默认值 | 通常通过变量等方式组织 |
| 环境文件 | 内置 `.env` 加载设置 | 通常自行编写规则或借助 Shell |
| 适用重点 | 开发任务、常用命令、工作流入口 | 文件构建图和增量构建 |

如果核心需求是根据源文件时间戳进行增量编译，Make 或其他构建系统仍可能更合适；如果只是让团队可靠地运行项目命令，just 更直接。

## 安全与实践建议

- **运行之前先读 justfile**：它可能包含删除文件、部署、修改系统或访问网络的命令。
- 对第三方项目先运行 `just --list` 和 `just --show 配方名`，不要盲目执行默认配方。
- 发布、部署、清理等危险任务使用明确名称，避免让 `just` 的默认动作产生破坏。
- 对插值参数正确引用，尤其是文件名、空格、通配符和用户可控输入。
- 将 `.env` 中的秘密排除出版本库，不在日志或命令回显中输出敏感值。
- 在 CI 中固定必要工具版本，并先验证配方名称和工作目录。

## 参考来源

- [Terminal Trove：just 原始收录页](https://terminaltrove.com/just/)
- [just 官方网站](https://just.systems/)
- [官方中文用户指南](https://just.systems/man/zh/)
- [官方英文用户指南（最新发布版）](https://just.systems/man/en/)
- [casey/just GitHub 仓库](https://github.com/casey/just)
- [官方 Releases 与预编译二进制](https://github.com/casey/just/releases)
- [CC0-1.0 许可证](https://github.com/casey/just/blob/master/LICENSE)

---

收录日期：2026-11-28  
最近核验：2026-11-28  
内容依据：用户提供的 Terminal Trove 页面，以及 just 官方网站、官方手册和主分支 README。网站手册对应当前发布版，GitHub 主分支可能包含尚未发布的能力。
