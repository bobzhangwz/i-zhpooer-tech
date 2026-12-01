---
title: "sem 使用指南：函数级 Git Diff、影响分析与 MCP"
summary: "基于 Git 与 tree-sitter 的语义代码分析 CLI，将 Diff、历史和影响分析细化到函数、类等实体，并提供符号查询、受影响测试、项目检查、审查证书和 MCP 接口。"
date: "2026-11-29T14:19:19.304Z"
updated: "2026-11-29T14:19:19.304Z"
tags: ["git","semantic-diff","code-intelligence","mcp","rust","cli"]
slug: "sem"
---
# sem 使用指南：函数级 Git Diff、影响分析与 MCP

> sem 是一个基于 Git 和 tree-sitter 的开源代码分析 CLI。它把函数、类、方法、类型等视为“实体”，不仅回答哪些行变了，还能回答哪些函数变了、谁调用它、哪些测试可能受影响，以及一段提交范围需要重点审查什么。

## 核心结论

- **实体级语义 Diff**：可区分函数或类的新增、修改、删除、重命名和移动，并通过 AST 结构哈希识别仅格式或注释变化的改动。
- **不止是 Diff**：当前命令还覆盖符号查找、文本搜索、依赖与影响分析、受影响测试、项目检查、审查证书、依赖图和实体历史。
- **人与 Agent 都能用**：终端可输出彩色结果、纯文本、Markdown 或 JSON；`sem mcp` 可将核心能力作为 MCP 工具提供给编程 Agent。
- **默认可在本地使用**：普通 Git 仓库无需额外配置；首次查询会建立本地索引，缓存默认位于系统缓存目录，而不是项目工作树。
- **云服务是可选项**：登录本身不会上传仓库或发送查询；公开仓库和私有仓库分别有明确的启用与确认流程。
- **许可证**：MIT OR Apache-2.0。

## 适合哪些场景

- 审查提交时，希望先看到“哪些函数或类发生变化”，再深入具体行变更。
- 重构前，想查找定义、调用者、引用关系以及修改可能波及的实体。
- 修改后，想筛选静态依赖图中可能受影响的测试，辅助决定先运行哪些测试。
- 为 AI 编程 Agent 提供按需源码上下文，减少反复读取整个文件。
- 在 CI 或自动化脚本中，通过 JSON 获取结构化变更和影响报告。

它不能替代编译器、完整测试或人工审查。动态调用、反射、运行时依赖注入等关系可能无法被静态分析完整还原。

## 安装

### 官方安装脚本：macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/Ataraxy-Labs/sem/main/install.sh | sh
```

远程脚本会直接执行。安全敏感环境可先下载并审阅脚本，或改用 Release 二进制、包管理器及源码构建。

### Homebrew

```bash
brew install sem-cli
```

### Windows

```powershell
winget install AtaraxyLabs.sem
```

也可使用 Scoop：

```powershell
scoop install sem
```

### npm / Bun

npm 包是对应平台二进制的安装包装器，官方包声明需要 Node.js 20 或更高版本：

```bash
npm install --save-dev @ataraxy-labs/sem
npx sem --version
```

Bun 需要允许其 `postinstall` 脚本下载二进制：

```bash
bun add -d @ataraxy-labs/sem
bun pm trust @ataraxy-labs/sem
bunx sem --version
```

### Cargo

```bash
cargo install --locked sem-cli
```

`--locked` 很重要：官方 v0.30.1 发布说明指出，未锁定依赖曾导致 `cargo install sem-cli` 拉取不兼容依赖而构建失败。

安装后检查：

```bash
sem --version
sem --help
```

### 注意 `sem` 命令名冲突

GNU Parallel 也提供名为 `sem` 的命令。如果 `sem --version` 显示的不是本项目，需要调整 `PATH`、为 sem 设置明确的别名，或通过 `npx sem` / `bunx sem` 调用项目内的二进制。

## 最小可用示例

进入一个已有改动的 Git 仓库：

```bash
cd your-project
sem diff
```

输出会按函数、类、方法等实体组织改动，而不只是显示行号。继续查看暂存区、详细词级变更和 JSON：

```bash
sem diff --staged
sem diff -v
sem diff --format json
```

比较两个普通文件时不要求 Git 仓库：

```bash
sem diff before.py after.py
```

假设两个文件中都有 `authenticate_user`，而函数体增加了凭据检查，结果会将重点落在 `authenticate_user` 这个函数的修改上。具体终端排版可能随版本变化，应以实体变化是否符合预期为准，而不是逐字匹配演示输出。

## 日常命令速查

### 1. 查看语义变更

```bash
# 工作区改动
sem diff

# 暂存区改动
sem diff --staged

# 某个提交
sem diff --commit abc1234

# 最近 5 个提交到当前 HEAD
sem diff --from HEAD~5 --to HEAD

# 显示实体内联变更
sem diff -v

# 输出适合 PR 或报告的 Markdown
sem diff --format markdown

# 只分析指定扩展名
sem diff --file-exts .py .rs
```

`sem diff` 支持 `terminal`、`plain`、`json`、`markdown` 等格式。自动化场景建议使用明确的 `--format json`，不要解析为人类阅读设计的终端排版。

### 2. 找定义、调用者与上下文

以下示例中的 `parse_config` 和路径应替换为项目里的真实实体：

```bash
# 查找定义
sem find parse_config

# 一次查多个名称
sem find parse_config load_config

# 谁调用它
sem find parse_config --callers

# 它调用或引用了什么
sem find parse_config --refs

# 获取目标源码及调用上下文
sem find parse_config --context

# 限制上下文 Token 预算和关系跳数
sem find parse_config --context --budget 4000 --hops 1

# 列出文件或目录下的实体
sem find --in src/config.py

# 只在指定目录中查定义
sem find parse_config --in src/

# 按实体正文包含的文本查找
sem find --text "retry budget"
```

首次在仓库中执行相关查询会建立磁盘查询索引，后续查询可直接读取，无需长期运行守护进程。静态图无法确认的调用关系可能会被标记为不完整，而不是保证已经找全。

### 3. 搜索源码文本

```bash
sem grep "TODO"
sem grep -i todo src/
sem grep -e foo -e bar --json
```

`sem grep` 使用类似 `file:line:text` 的输出形式；有索引时可利用索引中的 trigram postings。

### 4. 分析修改影响与受影响测试

```bash
# 查看依赖、反向依赖及影响范围
sem impact authenticateUser

# 同名实体用文件路径消歧
sem impact authenticateUser --file src/auth.ts

# 只看直接依赖或直接依赖它的实体
sem impact authenticateUser --deps
sem impact authenticateUser --dependents

# 查找能够到达该实体的测试
sem impact authenticateUser --tests

# 根据当前未提交改动筛选测试
sem impact --diff HEAD --tests

# 对一个提交范围生成 JSON 影响报告
sem impact --diff main..HEAD --json
```

受影响测试适合确定优先运行范围，但“没有静态路径到达”不等于“运行时绝对不受影响”。涉及全局状态、动态路由、构建配置或外部系统时，仍应运行完整验证。

### 5. 运行项目检查

```bash
# 自动检测并运行项目已有的检查器
sem check

# 只运行指定类型
sem check --checkers ts,lint,tests

# 相对目标分支检查
sem check --base origin/main

# 输出验证证书 JSON
sem check --json
```

退出码含义：

| 退出码 | 含义 |
| --- | --- |
| `0` | 检查通过 |
| `1` | 检查失败 |
| `2` | 无法判断，或没有可运行的检查；**不表示通过** |

sem 会调用项目已有的编译器、类型检查器、Lint 或测试工具，并在能够证明结果等价时缩小重检范围。自定义检查可放在 `.sem/check.json`，例如：

```json
{
  "commands": [
    {
      "run": "make lint",
      "inputs": ["src/**"]
    }
  ]
}
```

因为该功能会执行项目命令，只应在可信仓库中使用，并先审查项目脚本与 `.sem/check.json`。

### 6. 生成提交审查证书

```bash
# 汇总实体变化、签名变化、未同步修改的调用方及受影响测试
sem certify main..HEAD

# 完整 JSON
sem certify main..HEAD --json

# 查看架构层面的依赖、数据路径、副作用和环路变化
sem certify main..HEAD --arch

# 输出独立 HTML 页面
sem certify main..HEAD --html > sem-review.html
```

证书用于组织审查重点，不是“代码正确”的证明，也不应被当作安全审计结论。

### 7. 查看依赖图和实体历史

```bash
# 实体调用与引用图
sem graph --json

# JS/TS workspace 的模块指标
sem graph --modules metrics

# 数据流及 source 到 sink 的路径
sem graph --dataflow

# 某个实体的历史
sem history authenticateUser

# 查看各版本间的内容差异
sem history authenticateUser -v

# 文件内每个实体最后由谁修改
sem history --blame src/auth.ts

# 不带实体名：查看近期热点和共同变化实体
sem history
```

## 接入 AI 编程 Agent（MCP）

sem 的 MCP 服务默认通过 stdin/stdout 运行，由客户端按需启动：

```json
{
  "mcpServers": {
    "sem": {
      "command": "sem",
      "args": ["mcp"]
    }
  }
}
```

如果 Agent 的环境找不到 `sem`，应在 `command` 中填写二进制的绝对路径。主要工具包括：

| MCP 工具 | 用途 |
| --- | --- |
| `sem_find` | 查定义、调用者、引用和按需上下文 |
| `sem_grep` | 搜索源码文本 |
| `sem_impact` | 查询依赖、反向依赖和受影响测试 |
| `sem_check` | 返回通过、失败或无法判断的检查结果 |
| `sem_certify` | 生成提交范围审查证书 |
| `sem_diff` | 比较引用或变更中的实体 |
| `sem_graph` | 查询实体、模块、数据流或系统图 |
| `sem_history` | 查询实体历史或文件级实体 blame |

`sem mcp` 与 CLI 在同一个二进制中，不需要另装一个 MCP 包。官方另提供 Streamable HTTP 预览，但默认 stdio 更适合普通本地 Agent；HTTP 模式应仅绑定回环地址并使用令牌，不应直接暴露到公网。

## 可选：让 `git diff` 默认使用 sem

```bash
sem config setup
```

这会配置 Git Diff 集成和 pre-commit hook；在 macOS / Linux 上还可能写入支持的编程 Agent 的会话 hook。它会修改用户级配置，团队环境或已有复杂 hook 的环境应先检查当前配置。

恢复正常 Git Diff 并移除相关会话 hook：

```bash
sem config unsetup
```

如果只想手动使用 sem，无需执行 `setup`。

## 旧命令名对照

用户提供的官网页面仍展示部分旧命令。当前 README 使用的新名称如下，旧名称暂时仍可使用：

| 旧写法 | 当前推荐写法 |
| --- | --- |
| `sem entities PATH` | `sem find --in PATH` |
| `sem context X` | `sem find X --context` |
| `sem log X` | `sem history X` |
| `sem blame FILE` | `sem history --blame FILE` |
| `sem setup` | `sem config setup` |
| `sem unsetup` | `sem config unsetup` |

项目迭代较快，若本文与安装版本的参数不同，以 `sem <verb> --help` 和对应 Release 文档为准。

## 语言支持

官方当前 README 列出了 TypeScript、JavaScript、Python、Go、Rust、Java、C、C++、C#、Ruby、PHP、Swift、Kotlin、Dart、Scala、Zig 等多种编程语言，也支持 JSON、YAML、TOML、CSV、Markdown 等结构化格式。不在实体提取支持范围内的文件会退回到基于块的 Diff。

非标准扩展名可在项目根目录的 `.semrc` 中映射：

```text
.xyz = cpp
.j = json
.mypy = python
```

sem 也会读取 `.gitattributes` 中的语言提示，并尝试根据 shebang、modeline 和源码结构识别无扩展名文件。不同语言可提取的实体类型并不完全相同，应以官方语言表和实际项目结果为准。

## 缓存、隐私与网络行为

### 本地缓存

实体缓存和查询索引默认放在操作系统的缓存目录，不污染 Git 工作树。可设置全局缓存根目录：

```bash
export SEM_CACHE_DIR=/path/to/cache
```

仓库内的同名覆盖配置会被忽略，以免检入的配置改变本机缓存位置。

### 遥测

官方说明默认模式只在本机记录命令名称计数，不上传；主动开启后才会上传计数。可检查或关闭：

```bash
sem config telemetry preview
sem config telemetry off
```

也可强制禁止记录：

```bash
export SEM_NO_TELEMETRY=1
# 或
export DO_NOT_TRACK=1
```

### 云服务

- `sem cloud login` 只处理登录，不会因此注册仓库、上传索引或发送查询。
- 公开仓库需通过 `sem cloud enable` 明确启用；私有仓库需通过更严格的 `sem cloud share` 确认。
- 私有仓库云端索引并非端到端加密，官方明确说明服务方技术上可以读取解析后的索引。
- 工作树有未提交改动、未授权、网络不可用或云端索引未就绪时，查询会回退到本地计算。

常用检查与控制：

```bash
# 查看账号、遥测和当前仓库的云状态；此命令离线读取
sem cloud status

# 预览将发送的请求，不实际发送
sem cloud preview

# 查看本地出站记录
sem cloud log

# 强制本地计算
export SEM_LOCAL=1

# 禁用云、遥测上传和更新检查
export SEM_NO_NETWORK=1

# 删除云端索引并清除本地授权状态
sem cloud forget
```

处理私有或受监管代码时，不应只凭“默认本地”推断所有操作都没有网络行为；应结合组织政策检查云授权、遥测和更新检查设置。

## 限制与使用建议

- **静态分析不等于运行时真相**：动态分发、反射、代码生成和隐式框架关系可能造成漏边；结果中的“不完整”提示需要保留给调用方或 Agent。
- **不要把受影响测试当作完整测试的永久替代品**：它适合缩短反馈回路，关键合并和发布仍应按项目策略运行完整验证。
- **谨慎执行 `sem check`**：它会运行项目已有或配置的命令，不可信仓库本身可能带来代码执行风险。
- **谨慎启用全局集成**：`sem config setup` 会改 Git 与 Agent 配置；不需要全局替换时直接运行 `sem diff` 即可。
- **官网性能数字不是普遍保证**：官方基准基于特定仓库、提交和测试方法，大型 monorepo 的首次建图成本应在自己的硬件与代码库上实测。
- **文档版本可能不同步**：官网、仓库 `main` 和已发布二进制可能处于不同迭代点；脚本应固定版本并用 `--help` 验证参数。

## 参考来源

- [sem 官方网站](https://ataraxy-labs.github.io/sem/)
- [GitHub 仓库与当前 README](https://github.com/Ataraxy-Labs/sem)
- [官方命令说明](https://ataraxy-labs.github.io/sem/details.html)
- [最新 Release](https://github.com/Ataraxy-Labs/sem/releases/latest)
- [Cloud 授权与数据边界](https://ataraxy-labs.github.io/sem/cloud-consent.html)
- [MCP HTTP 预览与安全边界](https://github.com/Ataraxy-Labs/sem/blob/main/docs/mcp-http.md)

---

收录日期：2026-11-29  
最近核验：2026-11-29（核验时 GitHub 最新 Release 为 v0.30.1）
