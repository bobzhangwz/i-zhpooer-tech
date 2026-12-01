---
title: "CodeGraph 使用指南：为 AI 编程 Agent 建立本地代码知识图谱"
summary: "为 AI 编程 Agent 建立本地代码知识图谱，通过 CLI 与 MCP 查询源码、调用链、影响范围和受影响测试，支持自动同步与多语言框架。"
date: "2026-11-28T23:54:42.812Z"
updated: "2026-11-28T23:54:42.812Z"
tags: ["ai","mcp","code-graph","cli","rust"]
slug: "codegraph"
---
# CodeGraph 使用指南：为 AI 编程 Agent 建立本地代码知识图谱

> CodeGraph 将代码库预先解析为符号、调用、导入、继承和框架路由等关系组成的本地知识图谱，再通过 CLI 和 MCP 提供给 AI 编程 Agent。目标是减少逐文件搜索和重复读取，让 Agent 更快获得相关源码、调用路径与修改影响范围。

## 核心结论

- **面向 AI 编程 Agent**：可连接 Claude Code、Cursor、Codex CLI、Gemini CLI、OpenCode、GitHub Copilot 等多种客户端。
- **本地代码图谱**：源码图存储在项目内的 SQLite 数据库 `.codegraph/codegraph.db`，不需要代码索引云服务或模型 API Key。
- **不只搜索名称**：可查询调用者、被调用者、实现关系、循环导入和符号修改的影响范围。
- **一个主要 MCP 工具**：默认向 Agent 展示 `codegraph_explore`，一次返回相关源码、调用路径和影响摘要。
- **自动增量同步**：MCP 服务运行时使用系统文件事件监听变更，并在重新连接时补同步离线期间的修改。
- **跨语言与框架**：覆盖 TypeScript、JavaScript、Python、Go、Rust、Java、C/C++、Swift、Kotlin、Vue、Svelte 等，并识别多种 Web 框架路由。
- **注意网络行为**：代码图本地保存，但匿名使用统计在安装器中默认开启，另有每日最多一次的版本检查；两者都可关闭。
- **许可证**：MIT。

## 它解决什么问题

没有预索引时，Agent 往往需要反复执行文件搜索、文本搜索和读取，才能逐步拼出：

1. 某个函数在哪里定义；
2. 谁调用了它；
3. 它又调用了哪些模块；
4. 修改它可能影响哪些代码和测试。

CodeGraph 将这些结构提前写入图数据库。Agent 或开发者可以直接提出“这个请求如何到达数据库”“修改这个函数会影响什么”等问题，而不必每次从零爬行整个仓库。

它提供的是**静态分析与检索增强**，并不能保证理解所有运行时行为。反射、动态依赖注入、运行时生成代码和高度动态的调用仍可能需要阅读源码、运行测试或结合运行时信息。

## 安装

CodeGraph 发布 Windows、macOS、Linux 的 x64 与 ARM64 自包含构建，捆绑 Node.js 运行时，不要求系统另外安装 Node，也不需要在本地编译原生模块。

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh
```

### Windows PowerShell

```powershell
irm https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.ps1 | iex
```

远程脚本会直接执行。企业环境或安全敏感环境应先下载、审阅脚本，或改用 npm 包和带构建证明的 Release 产物。

### 使用 npm

```bash
npm i -g @colbymchenry/codegraph
```

官方说明该方式同样使用捆绑运行时，可运行在已有 Node.js 的环境。

安装器会把 `codegraph` 放入 `PATH`，但不会改变当前已打开终端的命令解析状态。安装后打开一个新终端，再检查：

```bash
codegraph version
codegraph help
```

## 标准接入流程

安装 CLI、配置 Agent、初始化项目是三个不同步骤。

### 1. 配置 Agent

```bash
codegraph install
```

交互安装器会检测可用的 Agent，并询问：

- 为哪些 Agent 写入 MCP 配置；
- 配置应用到全局还是当前项目；
- 是否安装 CLI 到 `PATH`；
- 是否启用匿名使用统计。

它可能修改 Agent 的 MCP 配置、说明文件中的 CodeGraph 标记区块，以及部分客户端的自动允许权限。**只安装 CLI 并不会自动完成这些连接。**

常用非交互方式：

```bash
# 自动检测 Agent，使用全局配置
codegraph install --yes

# 只配置指定 Agent
codegraph install --target=cursor,claude --yes

# 自动检测，但仅写入当前项目配置
codegraph install --target=auto --location=local

# 跳过自动允许权限配置
codegraph install --yes --no-permissions
```

在写入之前，可先打印某个客户端的配置片段：

```bash
codegraph install --print-config codex
codegraph install --print-config copilot-vscode
```

如果只想让安装器连接 Agent、同时为当前项目建图：

```bash
codegraph install --yes --init
```

### 2. 重启 Agent

完成配置后重启对应 CLI、IDE 或 Agent，让它重新加载 MCP 服务。通常不需要手工长期运行 `codegraph serve --mcp`，客户端会根据配置启动它。

### 3. 初始化每个项目

```bash
cd your-project
codegraph init
```

这一步会创建项目级 `.codegraph/` 目录，并立即构建完整图。全局配置一次 Agent 后，不必在每个项目重复 `codegraph install`，但每个需要图谱的项目都要初始化。

如需让 `.codegraph/` 保持 Git 本地状态，可使用：

```bash
codegraph init --local-only
```

## 日常使用

### 查看状态与统计

```bash
codegraph status
codegraph status --json
```

`status` 可显示图统计、待同步文件、索引版本和 SQLite 日志模式等信息。`--strict` 适合脚本将异常状态转换为更明确的结果。

### 搜索符号

```bash
codegraph query "createUser"
codegraph query "createUser" --kind function --limit 10
codegraph query "createUser" --json
```

`query` 偏名称与全文查找；如果要同时得到源码和调用关系，优先考虑 `explore`。

### 一次获取相关源码与调用路径

```bash
codegraph explore "How does a login request reach the database?"
codegraph explore "Who calls createUser?"
codegraph explore "src/auth.ts"
```

`explore` 与默认 MCP 工具 `codegraph_explore` 使用相同形式的输出，可返回相关符号原文、按文件分组的结果、调用路径和影响范围摘要。

### 按任务描述收集上下文

```bash
codegraph context "Add password reset by email"
codegraph context "Refactor request retry handling" --format markdown
codegraph context "Refactor request retry handling" --format json
```

`context` 面向任务描述组织相关符号、关系和代码，适合需要把结果交给其他脚本或 Agent 的场景。

### 查看单个符号或文件

```bash
codegraph node "createUser"
codegraph node "src/auth.ts"
```

符号查询返回源码及调用者等信息；文件查询返回带行号的内容。

### 调用关系与影响分析

```bash
codegraph callers "createUser"
codegraph callees "createUser"
codegraph impact "createUser"
codegraph impact "createUser" --depth 3
codegraph implementations "UserRepository"
```

- `callers`：谁调用了这个函数或方法。
- `callees`：这个函数或方法调用了什么。
- `impact`：修改符号时可能受影响的代码。
- `implementations`：哪些类型实现或扩展了目标类型。

### 浏览文件结构

```bash
codegraph files --format tree
codegraph files --format flat
codegraph files --format grouped --max-depth 3
codegraph files --format package --json
```

可用 `--filter` 筛选，并通过 `--tests` 或 `--no-tests` 控制测试文件。

## 查找受影响测试

`affected` 会沿导入依赖关系追踪变更文件，寻找可能受影响的测试：

```bash
codegraph affected src/utils.ts src/api.ts

git diff --name-only | codegraph affected --stdin

codegraph affected src/auth.ts --filter "e2e/*"
```

常用参数：

| 参数 | 作用 |
| --- | --- |
| `--stdin` | 从标准输入读取变更文件列表 |
| `--depth <n>` | 设置依赖遍历最大深度，默认 5 |
| `--filter <glob>` | 指定哪些文件算测试，默认自动识别常见测试命名和目录 |
| `--quiet` | 只输出文件路径 |
| `--json` | 输出 JSON |
| `--cross-tier` | 额外追踪 HTTP 路由、队列任务、事件处理等跨进程关系 |

简单的 CI 或 Git Hook 示例：

```bash
#!/usr/bin/env bash
set -euo pipefail

mapfile -t affected < <(git diff --name-only HEAD | codegraph affected --stdin --quiet)
if ((${#affected[@]})); then
  npx vitest run "${affected[@]}"
fi
```

这段示例使用 Bash 数组，避免把测试文件列表不经拆分检查地拼进命令。`affected` 是筛选辅助，不应默认替代完整测试；涉及构建配置、运行时环境或静态图无法识别的动态关系时，仍应运行完整测试。

## 自动同步与手工同步

MCP 服务启动后，CodeGraph 使用 FSEvents、inotify 或 ReadDirectoryChangesW 等系统事件监听项目：

```text
文件创建 / 修改 / 删除
  → 文件监听器收到事件
  → 默认约 2 秒防抖
  → 增量更新图谱
  → 后续查询使用新索引
```

如果 Agent 未运行期间发生过 `git pull` 或外部编辑器修改，MCP 下次连接时会先根据文件大小、修改时间和内容哈希补同步。

需要手工同步的典型情况：

- 沙箱或配置禁用了 watcher / daemon；
- 在 Agent 会话之外编写脚本，希望查询前主动同步；
- 自动同步出现异常。

```bash
codegraph sync
```

升级 CodeGraph 后，如果 `status` 或 Agent 提示项目索引来自旧版本，应完整重建：

```bash
codegraph upgrade --check
codegraph upgrade
codegraph status
codegraph index
```

默认防抖并不意味着所有推导关系都在同一时刻完成重建。某些框架合成边受单独的重建间隔控制；对刚修改的关键代码，应结合 `status`、工具的陈旧提示和当前源码判断。

## MCP 工具

默认只向 Agent 列出一个主要工具：

| 工具 | 用途 |
| --- | --- |
| `codegraph_explore` | 回答代码结构、流程、调用者、文件或符号读取等问题，一次返回相关源码、调用路径与影响摘要 |

其他能力仍可通过 CLI 使用。`codegraph_node`、`codegraph_search`、`codegraph_callers`、`codegraph_callees`、`codegraph_impact`、`codegraph_files`、`codegraph_status` 等 MCP 工具默认不列出，但可通过服务环境变量重新启用：

```bash
CODEGRAPH_MCP_TOOLS=explore,node,search,callers
```

即使 MCP 服务启动目录本身没有索引，也可通过工具参数 `projectPath` 查询另一个已经初始化的项目。未初始化的路径不应被当作已有图谱使用。

## 索引范围与配置

默认情况下通常不需要配置文件。CodeGraph 会：

- 跳过 `node_modules`、`vendor`、`dist`、`build`、`target`、`.venv`、`Pods`、`.next` 等依赖、构建和缓存目录；
- 遵循 Git 与非 Git 项目中的 `.gitignore`，包括嵌套规则；
- 跳过大于 4 MB 的文件，并可在 `status` 中显示因大小被排除的源码文件。

### 排除已提交目录

已提交到 Git 的目录不能仅靠普通 `.gitignore` 规则移除。在项目根目录创建 `codegraph.json`：

```json
{
  "exclude": ["static/", "**/vendor/**"]
}
```

`exclude` 会同时作用于完整索引、增量同步和 watcher。

### 强制包含被 Git 忽略的真实源码

```json
{
  "include": ["Tools/", "Local/typescript/"]
}
```

显式 `exclude` 优先于 `include`；内置排除的 `node_modules`、`dist`、`.git` 等不能借此恢复。

### 保留索引但降低排序优先级

```json
{
  "deprioritize": ["optional-skills/", "scripts/"]
}
```

这些文件仍可被搜索，但不会因通用名称精确匹配而压过主要业务代码。它是排序设置，不是排除过滤器。

### 自定义扩展名

```json
{
  "extensions": {
    ".dota_lua": "lua",
    ".tpl": "php",
    ".h": "cpp"
  }
}
```

值必须是受支持的语言 ID。修改映射后重新构建：

```bash
codegraph index
```

该文件可提交到仓库，与团队共享扩展名和目录规则。

## 语言与框架支持

官方当前列出的语言包括：

- TypeScript、JavaScript、ArkTS；
- Python、Go、Rust、Java、Kotlin、Scala；
- C、C++、Objective-C、C#、Visual Basic .NET；
- PHP、Ruby、Swift、Dart、Lua、Luau、R、Erlang；
- Vue、Svelte、Astro、Razor / Blazor、Liquid；
- Metal、CUDA、Solidity、Terraform / OpenTofu、Nix；
- CFML、COBOL、Pascal / Delphi 等。

不同语言的结构提取深度并不完全相同，例如官方将 Objective-C 标为部分支持。应结合具体语言、扩展名和框架确认，而不是只看语言总数。

框架感知能力包括：

- Django、Flask、FastAPI、Express、NestJS、Laravel、Rails、Spring 等路由到处理器的连接；
- Next.js、React Router、Vue Router / Nuxt、SvelteKit、Angular 等路由与导航关系；
- Swift 与 Objective-C 桥接；
- React Native Legacy Bridge、TurboModules、Fabric / Paper 和 Expo Modules；
- Tauri 前端与 Rust 核心之间的部分调用和事件关系。

这些是静态分析能力，动态生成且无法确定的路由或调用可能保持未解析，而不是被猜测连接。

## 隐私、遥测与版本检查

需要区分两件事：

1. **代码图谱本地存储**：官方说明源码、文件路径、符号和查询不进入遥测，图数据保存在本地 SQLite。
2. **匿名使用统计和更新检查会产生网络请求**：交互安装器中的统计开关默认开启；MCP 服务还会后台检查新版本。

遥测文档列出的统计包括随机机器 ID、CodeGraph 版本、操作系统与架构、Node 主版本、CI 标记、命令使用次数、索引语言、粗粒度文件数量和耗时桶等。官方声明不收集源码、项目路径、符号名、查询、用户名、主机名或 IP。

关闭所有匿名使用统计：

```bash
codegraph telemetry off
```

也可按进程或 CI 环境设置：

```bash
export CODEGRAPH_TELEMETRY=0
# 或
export DO_NOT_TRACK=1
```

只关闭某个 MCP 服务条目的遥测，可在其服务参数中加入：

```text
serve --mcp --no-telemetry
```

查看当前状态：

```bash
codegraph telemetry status
```

`DO_NOT_TRACK=1` 还会禁用更新检查。若只想禁用更新检查：

```bash
export CODEGRAPH_NO_UPDATE_CHECK=1
```

处理私有或受监管代码时，应在安装前明确选择遥测设置，并按组织政策检查 MCP 配置和后台网络行为。

## 发布产物验证

官方当前发布流程提供：

- npm trusted publishing 与 provenance attestations；
- GitHub Release 包、`SHA256SUMS` 和构建 attestations；
- 对捆绑 Node.js 运行时进行官方 SHA-256 校验。

npm 安装后可检查签名：

```bash
npm audit signatures
```

验证下载的 Release 包示例：

```bash
gh attestation verify codegraph-darwin-arm64.tar.gz -R colbymchenry/codegraph
```

文件名应与实际平台和下载产物一致。官方说明 2026 年 7 月之前的旧发布不具备这套证明。

## 卸载与清理

只移除 Agent 配置，保留 CLI：

```bash
codegraph uninstall --keep-cli
```

从某个项目移除 CodeGraph 及其索引：

```bash
cd your-project
codegraph uninit
```

完整卸载 Agent 配置和检测到的 CLI：

```bash
codegraph uninstall
```

卸载命令默认会展示将删除的内容；`--yes` 可非交互执行，自动化之前应先核对范围。项目索引与 Agent 配置是不同清理对象。

## 常见问题

### 提示 CodeGraph not initialized

进入项目根目录执行：

```bash
codegraph init
codegraph status
```

### 修改后找不到新符号

等待自动同步的防抖窗口，然后检查：

```bash
codegraph status
codegraph sync
```

同时确认语言受支持、文件未超过大小限制，且没有被 `.gitignore`、默认目录规则或 `codegraph.json` 排除。

### MCP 无法连接

确认项目已初始化、配置中的 `codegraph` 路径可执行，并重启 Agent。仍失败时重新运行：

```bash
codegraph install
```

### SQLite 出现 database is locked

先升级旧版本，再检查：

```bash
codegraph status
```

如果 Journal 不是 `wal`，网络盘或 WSL2 的 `/mnt` 文件系统可能无法正确启用 WAL。优先将项目和 `.codegraph/` 放在本地磁盘。

### Windows 与 WSL 共用 checkout

不要让 Windows 与 WSL 共用同一个 `.codegraph/` 锁和 SQLite 索引。官方支持通过 `.codegraph-wsl/` 或 `CODEGRAPH_DIR` 为 WSL 单独设置索引目录，具体迁移步骤以当前故障排除文档为准。

### 索引过慢

确认大型依赖和构建目录已排除；可使用：

```bash
codegraph index --quiet
```

超大仓库还要关注本地磁盘、可用内存和 SQLite WAL 文件增长，不要仅依据官方其他仓库的基准时间估算。

## 如何理解官方性能数据

官方基准报告 CodeGraph 能减少工具调用、处理 Token 和回答时间，但这些数字来自项目自己的特定仓库、模型、问题与测试框架，并非所有项目的保证。

同一 README 也明确指出：在其多轮会话测量中，CodeGraph 返回的密集检索内容可能让会话结束时仍驻留的上下文更多。因此“处理 Token 更少”和“上下文窗口占用更少”不是同一件事。长会话、小上下文窗口或只需回答一个局部问题时，应在自己的代码库和 Agent 上实测。

## 参考来源

- [CodeGraph GitHub 仓库](https://github.com/colbymchenry/codegraph)
- [官方文档与网站](https://colbymchenry.github.io/codegraph/)
- [官方 README 与 CLI 参考](https://github.com/colbymchenry/codegraph#cli-reference)
- [项目索引指南](https://colbymchenry.github.io/codegraph/guides/indexing/)
- [Telemetry 完整字段与关闭方法](https://github.com/colbymchenry/codegraph/blob/main/TELEMETRY.md)
- [支持语言详情](https://github.com/colbymchenry/codegraph#supported-languages)
- [故障排除](https://github.com/colbymchenry/codegraph#troubleshooting)

---

收录时间：2026-11-28。功能与配置以 CodeGraph 当前官方文档为准。
