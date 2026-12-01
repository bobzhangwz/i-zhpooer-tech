---
title: "npkill 使用指南：清理 node_modules、构建产物与开发缓存"
summary: "交互式开发磁盘清理 CLI，扫描 node_modules、构建产物、虚拟环境和缓存，支持多语言 Profile、风险提示、批量选择、Dry Run 与 JSON 自动化。"
date: "2026-11-29T22:15:07.833Z"
updated: "2026-11-29T22:15:07.833Z"
tags: ["nodejs","cli","cleaner","disk-cleanup","tui","typescript"]
slug: "npkill"
---
# npkill 使用指南：清理 node_modules、构建产物与开发缓存

> npkill 是一个交互式磁盘清理 CLI，用来查找并删除 `node_modules`、构建产物、虚拟环境和开发缓存。它会显示目录大小、项目最近修改时间和潜在风险，帮助你决定哪些开发残留可以清理。

## 核心结论

- **从当前目录开始扫描**：直接运行 `npx npkill`，默认使用 `node` Profile，搜索范围不再只有 `node_modules`。
- **不止面向 Node.js**：npkill 1.0 提供 20 个内置 Profile，覆盖 Python、Rust、Java、PHP、.NET、游戏引擎等开发生态。
- **交互式选择删除**：通过 TUI 查看大小、修改时间和详情，可逐项或批量选择；扫描结果只是候选，不代表一定可以删除。
- **支持自动化**：`--json` 输出完整结果，`--json-stream` 逐行输出；非交互删除需要显式使用 `--delete-all`、`--targets` 和 `-y`。
- **先用 Dry Run**：`--dry-run` 可以模拟删除，适合第一次使用及验证自动化条件。
- **运行环境与许可证**：当前包要求 Node.js 20.19.0 或更高版本；MIT 许可证。

## 适合哪些场景

- 清理多个旧项目中积累的巨大 `node_modules`。
- 查找 `.next`、`.nuxt`、`.turbo`、`dist`、`.venv`、`__pycache__`、`target` 等开发残留。
- 按目录大小或项目最近修改时间安排清理优先级。
- 在受限的项目目录中，通过明确目标和排除规则做批量清理。
- 先生成 JSON 空间报告，再由脚本或人工筛选。

不适合不加检查地清理生产环境、正在运行的应用、唯一构建产物或含重要本地状态的目录。npkill 找的是“可能可清理的目录”，不是“已确认无用的目录”。

## 运行与安装

### 不安装，直接运行

```bash
npx npkill@latest
```

首次运行时，`npx` 会下载 npm 包。需要可复现环境时，可固定版本：

```bash
npx npkill@1.0.0 --version
```

### 本地或全局安装

```bash
# 项目中使用
npm install --save-dev npkill
npx npkill

# 或全局安装
npm install --global npkill
npkill --version
```

当前 `package.json` 声明：

```text
Node.js >= 20.19.0
```

如果使用旧版 Node.js，应先升级运行时，而不是假设旧教程中的 npkill 版本仍能直接工作。

## 最小可用示例

先进入一个专门存放项目的目录，只查找 `node_modules`，并启用模拟模式：

```bash
cd ~/projects
npx npkill@latest --targets node_modules --dry-run
```

扫描后：

1. 用 `↑` / `↓` 或 `k` / `j` 移动。
2. 按 `→` 查看目录详情，按 `←` 返回。
3. 按 `/` 过滤路径，支持正则表达式。
4. 普通模式下，`Space` 或 `Del` 会删除当前目录；因为这里启用了 `--dry-run`，操作只会模拟，不会真正删除。
5. 按 `q` 或 `Ctrl+C` 退出。

确认结果符合预期后，才考虑去掉 `--dry-run`。建议第一次只处理一个明确不再需要、且能重新安装依赖的项目。

## 默认行为：1.0 版不只寻找 node_modules

直接运行：

```bash
npx npkill
```

默认启用 `node` Profile。除 `node_modules` 外，它还可能查找符合条件的 `.next`、`.nuxt`、`.svelte-kit`、`.angular`、`.nx`、`.turbo`、`.vite`、`coverage` 等目录。

如果想像旧版本一样只处理 `node_modules`：

```bash
npx npkill --targets node_modules
```

`--targets` 会关闭 Profile 机制，只按指定目录名搜索，因此不能和 `--profiles` 同时使用。

## Profile：按开发生态清理

### 列出和选择 Profile

```bash
# 列出当前版本可用的 Profile
npx npkill --profiles

# 只扫描 Python 相关残留
npx npkill --profiles python

# 同时扫描 Node.js 和 Python
npx npkill --profiles node,python

# 使用全部内置 Profile；范围很大，需格外谨慎
npx npkill --profiles all
```

部分常见 Profile：

| Profile | 目标示例 | 识别条件示例 |
| --- | --- | --- |
| `node` | `node_modules`、`.next`、`.turbo`、`coverage` | 有些按名称匹配，有些要求附近存在 `package.json`、`turbo.json` 等 |
| `python` | `__pycache__`、`.pytest_cache`、`.venv` | `.venv` 需包含 `pyvenv.cfg` 等识别信息 |
| `rust` | `target` | 旁边存在 `Cargo.toml` |
| `java` | `target`、`build`、`.gradle` | 根据 Maven 或 Gradle 项目文件识别 |
| `php` | `vendor` | 旁边存在 `composer.json`，并包含 `autoload.php` |
| `dotnet` | `obj` | 包含 `project.assets.json` |
| `unity` | `Library` | 旁边存在 `Assets` 和 `ProjectSettings` |
| `godot` | `.import`、`.godot` | 旁边存在 `project.godot` |
| `dart` | `.dart_tool`、`build` | 旁边存在 `pubspec.yaml` |
| `terraform` | `.terraform` | 旁边存在 `.terraform.lock.hcl` |

“智能目标”能降低误报，例如通用的 `target` 或 `build` 只有在满足项目条件时才出现，但条件匹配仍不等于内容可以安全删除。

内置 Profile 的目标可能随版本变化。自动化或团队流程如需稳定范围，应固定 npkill 版本，或在 `.npkillrc` 中定义自己的 Profile。

## 常用扫描命令

| 目的 | 命令 | 说明 |
| --- | --- | --- |
| 扫描指定目录 | `npx npkill -d ~/projects` | 比从用户主目录全盘扫描更容易控制范围 |
| 从用户主目录扫描 | `npx npkill -f` | 范围大，耗时长，结果也更需要审查 |
| 按大小排序 | `npx npkill -s size` | 也可按 `path` 或 `age` 排序 |
| 只看 90 天未修改的项目 | `npx npkill --older-than 90` | 是项目活动时间启发式判断，不代表项目已废弃 |
| 搜索多个明确目录名 | `npx npkill -t "dist,.cache,.next"` | 关闭 Profile，只按给定名称查找 |
| 排除指定目录 | `npx npkill -E "important-project,production"` | 跳过匹配目录及其内容 |
| 跳过大小和时间计算 | `npx npkill --no-stats` | 等价于 `--no-size --no-age`，可加快扫描 |
| 隐藏扫描错误 | `npx npkill --hide-errors` | 只隐藏显示，不会修复权限或 I/O 问题 |

### 排除规则的写法

`--exclude` 使用逗号分隔多个模式：

| 模式 | 匹配范围 |
| --- | --- |
| `name` | 任意深度的同名目录 |
| `./name` | 扫描根目录正下方的目录 |
| `parent/name` | 相对于扫描根目录的指定路径 |
| `**/parent/name` | 任意深度下的指定相对路径 |
| `/absolute/path` | 精确匹配绝对路径 |

示例：

```bash
npx npkill -d ~/projects -t node_modules \
  --exclude "./important-project,**/legacy/keep-me"
```

在 Unix Shell 中应给模式加引号，避免通配符被 Shell 提前展开。普通 `*` 和 `?` 不会被当作任意通配符使用；官方仅将 `**/` 定义为跨层级通配形式。

### 敏感结果与默认忽略目录

```bash
# 显示默认隐藏的敏感结果
npx npkill --include-sensitive

# 连默认跳过的 .git、.nvm 等目录也进入搜索
npx npkill --no-ignore-default
```

这两个选项都会扩大风险范围。敏感结果默认隐藏；带警告的目录可能正被系统应用依赖。没有显示 `riskAnalysis` 或警告，也不构成“安全删除”的保证。

## TUI 操作与批量选择

### 普通模式

| 按键 | 操作 |
| --- | --- |
| `↑` / `k`、`↓` / `j` | 上下移动 |
| `PgUp` / `PgDn` | 翻页 |
| `Home` / `End` | 第一条 / 最后一条 |
| `→` / `l` | 查看结果详情 |
| `←` / `h` | 返回上一面板 |
| `Space` / `Del` | 删除当前目录；Dry Run 下仅模拟 |
| `o` | 在文件管理器中打开父目录 |
| `/` | 按名称或路径过滤，支持正则 |
| `t` | 进入多选模式 |
| `e` | 查看错误 |
| `q` / `Ctrl+C` | 退出 |

### 多选模式

1. 按 `t` 进入多选。
2. 按 `Space` 切换当前项的选中状态。
3. 按 `a` 切换全选或取消全选。
4. 按 `v` 开始范围选择，再移动光标扩大范围。
5. 按 `Enter` 删除所有选中项；Dry Run 下仅模拟。
6. 按 `t` 可取消选择并返回普通模式。

批量操作前，应先通过 `/` 缩小结果，并检查是否包含正在使用、无法重建或带有本地状态的项目。

## 配置文件 `.npkillrc`

npkill 按以下顺序使用第一份找到的配置：

1. `--config` 指定的文件；
2. 当前目录的 `./.npkillrc`；
3. 用户主目录的 `~/.npkillrc`。

配置使用 JSON。以下示例限定扫描根目录、排除重要项目、默认按大小排序，并开启 Dry Run：

```json
{
  "rootDir": "/absolute/path/to/projects",
  "exclude": ["important-project", "production-app"],
  "sortBy": "size",
  "sizeUnit": "auto",
  "includeSensitiveResults": false,
  "dryRun": true,
  "defaultProfiles": ["node", "webdev"],
  "profiles": {
    "webdev": {
      "description": "Frontend build artifacts",
      "targets": ["dist", ".next", ".nuxt", ".output"]
    }
  }
}
```

使用自定义 Profile：

```bash
npx npkill --profiles webdev
```

注意：

- `rootDir` 必须是绝对路径，`~` 不会自动展开。
- `defaultProfiles` 不能为空；未传 `-p` 或 `-t` 时使用。
- 同名自定义 Profile 会覆盖内置 Profile；`all` 是保留名称。
- 目标可以是目录名，也可以带 `nextTo` 或 `contains` 条件；同一目标的多个规则是“任一满足”关系。
- 配置每次启动都会校验，未知字段或错误类型会导致退出，而不是悄悄忽略。
- 优先级为：配置文件 < CLI 参数 < TUI 选项面板中的临时修改。

示例中的 `dryRun: true` 是保守起点。确认范围和流程后是否需要关闭，应由你明确决定；CLI 参数也可能覆盖配置默认值。

指定独立配置：

```bash
npx npkill --config /absolute/path/to/npkill-config.json
```

通过 `--config` 显式给出的文件必须存在。

## JSON 输出与只读空间报告

### 输出完整结果

```bash
npx npkill -d ~/projects -t node_modules --json > npkill-results.json
```

没有 `--delete-all` 时，这条命令用于扫描和输出，不执行批量删除。

使用 `jq` 找出估算大小超过 100 MiB 的结果：

```bash
npx npkill -d ~/projects -t node_modules --json \
  | jq -r '.results[] | select(.size != null and .size > 104857600) | .path'
```

### 流式 JSON Lines

```bash
npx npkill -d ~/projects --json-stream \
  > npkill-results.jsonl 2> npkill-errors.jsonl
```

`--json-stream` 每行输出一个结果，不等扫描全部结束。它没有最终汇总行；没有匹配结果时，标准输出为空。应等待进程退出，才能确认流已结束。

### 字段含义

| 字段 | 含义 |
| --- | --- |
| `version` | JSON 输出结构版本，不是 npm 包版本 |
| `path` | 找到的目录绝对路径 |
| `size` | 估算磁盘占用，单位为字节；不保证等于实际可释放空间 |
| `projectModificationTime` | 项目活动时间的启发式估计，毫秒时间戳，不是目标目录自身的修改时间 |
| `riskAnalysis` | 可选风险提示；缺失不代表安全 |
| `deletion` | 使用 `--delete-all` 时出现的真实或模拟删除结果 |

使用 `--no-size`、`--no-age` 或 `--no-stats` 后，对应统计值可能为 `null`。JSON 结果不保证顺序，消费方如需排序应自行处理；错误以 JSON 写到 stderr，脚本应分别保存 stdout 和 stderr。

## 非交互批量删除：先报告，再模拟，最后才执行

### 第一步：只生成候选报告

```bash
npx npkill -d /absolute/path/to/projects \
  --targets node_modules --older-than 90 --json \
  > candidates.json 2> scan-errors.json
```

先人工检查路径、项目状态和风险提示。`--older-than` 只筛选项目最近修改时间，不足以证明目录无用。

### 第二步：模拟同样的批量删除

```bash
npx npkill -d /absolute/path/to/projects \
  --targets node_modules --older-than 90 \
  --delete-all -y --dry-run --json \
  > dry-run.json 2> dry-run-errors.json
```

Dry Run 中报告的删除成功，不代表真实删除一定成功；权限、占用和文件系统错误仍需考虑。

### 第三步：明确确认后才真实执行

```bash
npx npkill -d /absolute/path/to/projects \
  --targets node_modules --older-than 90 \
  --delete-all -y --json \
  > deletion-results.json 2> deletion-errors.json
```

**这一步会真实删除所有符合筛选条件的结果，不再显示交互确认界面。** 不要把示例原样用于生产目录、用户主目录或尚未审查的范围。

规则要点：

- `--delete-all`（短选项 `-D`）必须与 `--targets` 一起使用，不能只靠 Profile 自动全删。
- `-y` 跳过警告；在 JSON 非交互删除中与 `-D` 配合。
- `--older-than` 和 `--exclude` 会在删除前应用，但不能替代人工验证。
- 任一删除失败时，错误会写到 stderr，最终以退出码 `1` 表示失败。
- 应按不可恢复操作对待，提前准备备份；不要把它当作“移动到回收站”的功能。

## 注意事项与限制

- **候选不等于安全**：官方明确说明，npkill 不负责替你决定什么可以删除。尤其是系统应用附带的 `node_modules`，删掉可能直接破坏应用。
- **可重建不等于无成本**：重新安装依赖需要正确的 lockfile、包管理器、网络、私有 Registry 权限和时间；本地修改或未发布依赖可能无法恢复。
- **构建目录可能含唯一产物**：不要假设所有 `dist`、`build`、`target` 都能随时重建。
- **缓存可能包含本地状态**：例如官方 Profile 文档提醒，Godot 的相关目录可能包含编辑器状态和导出凭据；Unity 删除 `Library` 后会重新导入资源；Terraform 清理后所选 workspace 可能回到默认值。
- **最近修改时间只是启发式**：它统计的是目标父目录及子目录中观察到的文件活动，并会跳过部分常见目录；不能据此断定项目无人使用。
- **扫描错误不能被忽略成成功**：`--hide-errors` 只隐藏错误显示。自动化应检查 stderr 和退出码，而不是仅检查是否生成了 JSON 文件。
- **优先缩小范围**：明确 `-d`、`-t` 和 `--exclude`，先 Dry Run；不要轻易使用 `-f`、`--include-sensitive` 或 `--no-ignore-default`。
- **版本差异明显**：1.0 将 `--target` 改为 `--targets`，调整敏感结果选项和排序名称，并要求 `--delete-all` 明确搭配 `--targets`。旧教程中的命令应先用 `--help` 核对。

## 参考来源

- [npkill 官方网站](https://npkill.js.org/)
- [GitHub 仓库与 README](https://github.com/voidcosmos/npkill)
- [命令与快捷键](https://npkill.js.org/docs/commands)
- [Profiles 与目标识别规则](https://npkill.js.org/docs/profiles)
- [`.npkillrc` 配置说明](https://npkill.js.org/docs/npkillrc)
- [JSON 输出结构](https://github.com/voidcosmos/npkill/blob/main/docs/json-output.md)
- [v1.0.0 Release Notes](https://github.com/voidcosmos/npkill/releases/tag/v1.0.0)
- [npm 包](https://www.npmjs.com/package/npkill)

---

收录日期：2026-11-29  
最近核验：2026-11-29（核验时最新 Release 为 v1.0.0）
