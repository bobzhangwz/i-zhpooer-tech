---
title: "Headroom：在 LLM 前压缩工具输出、日志与上下文"
summary: "Headroom 中文上手指南：本地压缩、代理与 Agent wrap、CCR 可逆检索、节省模式、隐私边界和真实基准。"
date: "2026-11-30T08:03:00.863Z"
updated: "2026-11-30T08:03:00.863Z"
tags: ["ai","llm","agents","context","compression","cost","python","typescript"]
slug: "headroom"
---
# Headroom：在 LLM 前压缩工具输出、日志与上下文

[Headroom](https://github.com/headroomlabs-ai/headroom) 是一层放在 Agent / 应用与模型提供商之间的**上下文优化层**：在请求送给 LLM 前，压缩工具输出、JSON、日志、文件与其他可安全处理的上下文，以减少输入 token、降低成本，并缓解上下文窗口压力。

它同时提供 Python 与 TypeScript SDK、本地 HTTP 代理、Coding Agent `wrap` 启动器和 MCP Server。最值得关注的不是某个固定的“节省 90%”宣传数字，而是三点：**按内容类型路由压缩、默认优先保护提示词缓存、通过 CCR 保留原文检索能力**。

## 目录

1. [定位：什么时候值得用](#1-定位什么时候值得用)
2. [工作原理：路由、压缩、透传与原文检索](#2-工作原理路由压缩透传与原文检索)
3. [安装与包名](#3-安装与包名)
4. [Python：直接调用 compress](#4-python直接调用-compress)
5. [Coding Agent 与零改代码代理](#5-coding-agent-与零改代码代理)
6. [TypeScript：SDK 仍需要本地代理](#6-typescriptsdk-仍需要本地代理)
7. [cache / token 模式与节省档位](#7-cache--token-模式与节省档位)
8. [CCR：可逆不等于永久保存](#8-ccr可逆不等于永久保存)
9. [如何验证真实收益](#9-如何验证真实收益)
10. [隐私、安全与运维边界](#10-隐私安全与运维边界)
11. [局限与选型建议](#11-局限与选型建议)

## 1. 定位：什么时候值得用

Headroom 最适合以下流量：

- 搜索结果、数据库行、API 响应等**大型 JSON 数组**；
- 构建、测试与运维日志中的重复行和冗余噪声；
- 多轮 Agent 会话中不断累积的工具结果；
- 搜索、diff、HTML、表格、配置文件等具有明确结构的内容；
- 无法修改源码，但能把模型 Base URL 指向本地代理的客户端。

以下场景通常收益较小：

- 很短的一次性对话；
- 已经高度压缩、信息密度很高的文本；
- 主要是精确代码阅读、审查或修复，且上下文不能省略；
- 提供商原生 compaction 已满足需求，同时不需要本地可逆检索或跨 Agent 记忆。

它不是一个新模型，也不是免费的模型额度；它是一个需要自行测量收益、验证答案质量并管理本地状态的中间层。

## 2. 工作原理：路由、压缩、透传与原文检索

当前文档描述的主路径可以简化为：

```text
Agent / 应用消息与工具结果
          │
          ▼
安全门控：保护消息、最近轮次、缓存前缀、最小尺寸
          │
          ▼
ContentRouter：识别 JSON、代码、日志、搜索、diff、HTML、表格、文本……
          │
          ├─ SmartCrusher：JSON / 数组
          ├─ LogCompressor / SearchCompressor / DiffCompressor 等
          ├─ CodeAwareCompressor：显式配置的 AST 感知代码压缩
          ├─ Kompress：符合条件的普通文本
          └─ Passthrough：无安全收益或内容不适合压缩时保留原文
          │
          ▼
压缩后的消息；代理流程可写 CCR 原文缓存并加入检索标记
          │
          ▼
原有 LLM Provider
```

关键组件：

| 组件 | 作用 |
|---|---|
| `ContentRouter` | 自动识别内容并选择压缩器，是主要压缩入口。 |
| `SmartCrusher` | 对数组和结构化数据做去重、采样、统计摘要，并保留异常与错误项。 |
| `Kompress` | 处理符合条件的普通文本；可运行本地 ONNX 路径，其他后端按需安装。 |
| `CacheAligner` | 当前文档将其描述为默认关闭、只检测动态前缀漂移的组件，不会重写消息。 |
| `CCR` | 将带检索标记的压缩内容原文缓存起来，需要时通过 `headroom_retrieve` 取回。 |

安全门控采用“失败则透传”的思路：无效 JSON、AST 解析失败、压缩后反而更大、缺少可选依赖等情况，应尽量返回原内容，而不是把错误直接抛给业务调用。不过，这不能替代自己的正确性测试。

## 3. 安装与包名

核验时最新 Release 为 **v0.45.0（2026-11-22）**，采用 Apache-2.0，项目包分类仍标记为 Beta。

### 包名不要写错

- PyPI 与 npm 分发名：`headroom-ai`；
- Python import 名：`headroom`；
- CLI 命令：`headroom`；
- PyPI 上单独名为 `headroom` 的分发是另一个项目。

### 推荐：独立安装 CLI

```bash
uv tool install --python 3.13 "headroom-ai[all]"
headroom --version
```

如果安装成功但 shell 找不到命令：

```bash
uv tool update-shell
```

### 按用途安装

```bash
# Python 核心库：compress()，无需代理
pip install headroom-ai

# 代理 / MCP / 本地 ONNX Kompress 路径
pip install "headroom-ai[proxy]"

# 显式加入 AST 代码压缩
pip install "headroom-ai[proxy,code]"

# TypeScript SDK，仅库，不包含 headroom CLI
npm install headroom-ai
```

`[all]` 是默认 CLI / Proxy 功能集合，**不是“所有可选功能”**。`ml`、`memory`、`langchain`、`agno`、`strands`、`evals` 等仍需单独安装；其中 PyTorch 相关 extra 在 Linux 上可能拉入较大的 CUDA 运行库。

版本注意：v0.45.0 的 `pyproject.toml` 明确写着 **Python `>=3.11`**，而安装网页仍有 Python 3.10+ 的旧表述。实际安装应以对应 Release 的包元数据为准；官方 `uv` 快速路径推荐 Python 3.13。TypeScript 包要求 Node.js 18+。

### Docker

```bash
docker pull ghcr.io/headroomlabs-ai/headroom:latest

docker run --rm \
  -p 127.0.0.1:8787:8787 \
  ghcr.io/headroomlabs-ai/headroom:latest \
  --host 0.0.0.0
```

这里容器内监听 `0.0.0.0`，但宿主机只发布到 `127.0.0.1`，不会直接暴露到局域网。

## 4. Python：直接调用 compress()

自己的应用已经构造好消息列表时，最简单的方式是在发送给模型前调用 `compress()`：

```python
import json
from headroom import compress

messages = [
    {"role": "system", "content": "You analyze search results."},
    {"role": "user", "content": "Search for Python tutorials."},
    {
        "role": "assistant",
        "content": None,
        "tool_calls": [{
            "id": "call_1",
            "type": "function",
            "function": {
                "name": "search",
                "arguments": '{"q":"python"}',
            },
        }],
    },
    {
        "role": "tool",
        "tool_call_id": "call_1",
        "content": json.dumps({
            "results": [
                {"title": f"Result {i}", "score": 500 - i}
                for i in range(500)
            ]
        }),
    },
    {"role": "user", "content": "What are the top 3 results?"},
]

result = compress(messages, model="gpt-4o")

print("Before:", result.tokens_before)
print("After:", result.tokens_after)
print("Saved:", result.tokens_saved)
print("Transforms:", result.transforms_applied)

# 将 result.messages 交给原来的模型客户端：
# response = client.chat.completions.create(
#     model="gpt-4o",
#     messages=result.messages,
# )
```

核心库的压缩在进程内执行，不需要模型 API Key，也不需要为了调用 `compress()` 下载模型。若还要关闭更新检查、模型或价格表下载等 Headroom 自身联网行为，可在进程启动前设置：

```bash
HEADROOM_OFFLINE=1 python your_script.py
```

默认主要压缩工具与助手消息；用户消息保持不动，除非显式传入 `compress_user_messages=True`。代理模式的默认策略与库模式并不完全相同，不能混用两套默认假设。

## 5. Coding Agent 与零改代码代理

### 用 wrap 启动支持的 Agent

```bash
headroom wrap claude
headroom wrap codex
headroom wrap opencode
```

`wrap` 会启动或复用本地代理，并为对应 Agent 配置路由。官方兼容列表还覆盖 Cursor、Aider、Copilot、Cline、Continue、Goose、OpenHands 等，但不同工具的配置方式并不一样；例如 Cursor 主要是启动代理并打印需要手动填写的 Base URL。

常用检查命令：

```bash
headroom doctor
headroom perf
headroom dashboard
```

`wrap` 启动的代理通常随该 Agent 会话结束，但这不意味着所有配置写入都是临时的。需要常驻部署时，官方提供 `headroom deploy` 与更细的 `headroom install apply`；这些命令可能写配置、服务或计划任务，受管机器上应先审查变更。

撤销某个工具的包装可按对应文档使用：

```bash
headroom unwrap claude
```

不要把 `unwrap` 当成完整的系统卸载：官方安全文档指出，完整清理仍可能涉及多个命令和状态文件。

### 直接使用 HTTP 代理

```bash
headroom proxy --port 8787
```

检查状态：

```bash
curl http://localhost:8787/health
curl http://localhost:8787/stats
```

让客户端改走代理：

```bash
# Anthropic 风格客户端
ANTHROPIC_BASE_URL=http://localhost:8787 claude

# OpenAI-compatible 客户端
OPENAI_BASE_URL=http://localhost:8787/v1 your-app
```

代理支持 Anthropic Messages、OpenAI Chat Completions / Responses 等路径，并可接 Bedrock、Vertex AI、OpenRouter 或其他兼容上游。换上游时，要同时核对目标 URL 与凭据归属，避免把某个提供商的 Key 发去默认上游。

## 6. TypeScript：SDK 仍需要本地代理

TypeScript 包不是独立的纯 JS 压缩器。它通过 HTTP 把消息发给运行完整 Python 压缩管线的 Headroom Proxy。

先启动代理：

```bash
pip install "headroom-ai[proxy]"
headroom proxy --port 8787
```

再安装 npm 包：

```bash
npm install headroom-ai
```

对现有 `messages` 做压缩：

```typescript
import { compress } from "headroom-ai";

const result = await compress(messages, {
  model: "gpt-4o",
  baseUrl: "http://localhost:8787",
});

console.log({
  before: result.tokensBefore,
  after: result.tokensAfter,
  saved: result.tokensSaved,
  transforms: result.transformsApplied,
});

// 将 result.messages 交回原来的模型客户端。
```

npm 包**不会**提供 `headroom` 命令；CLI 只来自 Python 包。除通用 `compress()` 外，SDK 还提供 OpenAI、Anthropic、Gemini 与 Vercel AI SDK 适配器。若代理不可达，TS `compress()` 的 `fallback` 默认开启，会回退到未压缩消息；对成本或上下文上限有硬约束时，应显式设计失败策略，而不是把回退当成压缩成功。

## 7. cache / token 模式与节省档位

### 两种核心模式

| 模式 | 重点 | 适用场景 |
|---|---|---|
| `cache` | 尽量冻结旧轮次与前缀，只压缩最新增量，保护 Provider KV Cache。 | Coding Agent、多轮会话、缓存价格重要的负载。 |
| `token` | 更积极地处理历史与文本，追求更高的原始 token 缩减。 | 成本优先、非编码、高重复度或可接受历史改写的负载。 |

当前代理默认是 `cache`，默认节省档位是 `coding`。这点很重要：**输入 token 减少不必然等于总费用同比下降**，如果为了压缩而频繁打破前缀缓存，缓存读取价格与延迟优势可能反而丢失。

```bash
# 显式选择模式
headroom proxy --mode cache
headroom proxy --mode token
```

### 内置 Savings Profiles

| Profile | 官方目标口径 | 模式与特点 |
|---|---|---|
| `coding`（默认） | 约 50% 的新增输入 token，动态结果 | `cache`；保护前缀，文件读取优先无损处理。 |
| `balanced` | 约 70% 的新增输入 token | `token`；较温和的结构压缩，保留最近轮次保护。 |
| `agent-90` | 约 90% 的新增输入 token | `token`；强制 Kompress、0.10 keep-ratio，非常激进。 |
| `general` | 约 60% 的新增输入 token，动态结果 | `token`；面向非编码对话。 |

这些百分比是**档位目标与特定口径**，不是对整段历史、总账单或任意工作负载的保证。先用默认 `coding` 验证，再考虑激进档位：

```bash
HEADROOM_SAVINGS_PROFILE=balanced headroom proxy --mode token

# 激进实验，不建议未评估质量就用于关键代码任务
HEADROOM_SAVINGS_PROFILE=agent-90 headroom proxy
```

直接调用代理时，模式优先级为：**CLI `--mode` > `HEADROOM_MODE` > 默认 `cache`**；profile 负责初始化整组压缩姿态，`wrap` 还可能为子进程预置环境变量。

### 常用保护开关

```bash
# 指定工具的输出不做有损压缩，名称用逗号分隔
HEADROOM_PROTECT_TOOL_RESULTS=database_query,read_schema \
  headroom proxy

# 只做格式原生、无损的紧凑化；不使用 CCR 标记与检索工具
headroom proxy --lossless

# 显式开启 AST 代码压缩，需要 code extra
headroom proxy --code-aware
```

`--lossless` 与 `--no-ccr` 不是同义词：前者限定无损紧凑化，后者主要关闭 CCR 标记和检索工具。库路径的代码压缩默认较保守；代理的代码策略有自己的配置，近期代码与分析 / 调试上下文还会受到额外保护，不能假设源码一定会或一定不会变化。

## 8. CCR：可逆不等于永久保存

CCR（Compress-Cache-Retrieve）的流程是：

1. 压缩工具输出；
2. 按 hash 保存原文，并在压缩文本中留下检索标记；
3. 注入或复用 `headroom_retrieve` 工具；
4. 模型需要完整细节时，通过对应代理 / 客户端路径取回原文。

在代理中，CCR 默认使用本地 SQLite，而不是只存进程内存。默认保留时间为 **1800 秒（30 分钟）**，长任务可以调整：

```bash
HEADROOM_CCR_TTL_SECONDS=7200 headroom proxy
```

但要明确三个边界：

- 缓存存在 TTL、容量与 LRU 驱逐，**不是永久档案**；
- 过期清理是访问时惰性触发，空闲代理上的过期原文不保证已从磁盘立即消失；
- 自动检索闭环依赖具体 Provider、流式路径和工具调用归属，混合工具调用等场景可能需要客户端参与。

如果不希望原文写入 SQLite，可改用进程内存：

```bash
HEADROOM_CCR_BACKEND=memory headroom proxy --port 8787
```

代价是失去重启后保留和跨 worker 共享；这只是改变 CCR 存储，不会自动清除其他运行日志、记忆或配置。

## 9. 如何验证真实收益

### 先看官方可复现基准，而不是宣传上限

当前 README 给出的四个默认 `compress()` 场景如下：

| 场景 | 压缩前 | 压缩后 | 节省 |
|---|---:|---:|---:|
| 100 条代码搜索结果 | 17,199 | 13,597 | 21% |
| SRE 故障排查 | 55,957 | 24,340 | 57% |
| 代码库探索 | 58,801 | 33,895 | 42% |
| GitHub Issue 分类 | 46,067 | 32,429 | 30% |

这些结果来自仓库内可复现的 seeded / offline harness：

```bash
uv run python benchmarks/index_proof_table.py --seed 20260902
```

重复 JSON 数组与日志在特定基准中可以超过 90%，但普通散文和已经稠密的输出可能几乎不压缩。不要把某个内容形状的上限当成整个 Agent 的平均收益。

### 对自己的流量做 A/B

1. 用真实且脱敏的消息样本运行 `compress()`，记录 `tokens_before`、`tokens_after` 与实际应用的变化。
2. 检查答案正确性，尤其是错误行、边界记录、代码细节和被采样掉的少数项。
3. 代理模式下分别测试优化与 `--no-optimize` 透传，比较总输入、缓存读取、输出、延迟和费用。
4. 用 `headroom doctor` 检查路由，用 `headroom perf` 观察性能，用 `/stats` 与 Dashboard 看真实累计值。
5. 分别评估 `cache` 与 `token`，不要只按压缩率选赢家。
6. 长会话中跟踪 CCR 检索次数；如果模型频繁取回原文，净收益可能低于表面压缩率。

TypeScript 可以在不调用 LLM 的情况下直接运行 `compress()` 或 `simulate()` 做预览；Python 的 `compress()` 本身也不会调用模型。真正需要测的是**任务成功率与总成本**，而不只是消息长度。

## 10. 隐私、安全与运维边界

### 本地压缩不等于内容不离开机器

Headroom 在本地完成压缩，不会把提示词或文件发给另一个“压缩云 API”；但代理随后仍会把**压缩后的请求**发给你配置的 LLM Provider。它本质上是一个本地 MITM Proxy，会以明文读取系统提示、对话、源码、工具参数和结果，并持有你交给它的 Provider 凭据。

### 匿名 Beacon 默认开启

本地统计与上传是两套开关：

- `HEADROOM_TELEMETRY`：本地进程内统计，默认关闭；
- `HEADROOM_BEACON`：向 Headroom Labs 上传匿名使用摘要，**默认开启、需要主动退出**。

官方称 Beacon 不包含提示词、回答、代码、工具结果或文件路径，但会包含 token 计数、压缩率、Provider / 模型标识、错误计数、系统与架构等。可用以下方式关闭：

```bash
HEADROOM_BEACON=off headroom proxy
# 或遵循通用约定：
DO_NOT_TRACK=1 headroom proxy
```

需要审计实际字段时，可使用 `headroom telemetry --show`。`HEADROOM_OFFLINE=1` 可关闭 Headroom 自身的 Beacon、更新检查和模型下载等联网行为；但在代理模式下，它**不会**阻止你主动配置的 LLM 上游请求，因此不能当作网络防火墙。

### 本地状态并未加密

官方安全文档明确说明，Headroom 写入的内容不加密。尤其要注意：

- CCR 原文默认在 `~/.headroom/ccr_store.db`，可能含源码、内部地址或客户数据；
- 启用 `--log-messages` 会把完整请求与响应内容写入日志；
- 记忆、设置、OAuth token 与其他状态可能分布在全局工作区和项目目录；
- 默认权限与 loopback 限制不能防止同一 OS 用户下的其他本地进程访问。

不要把它当作多租户隔离边界，也不建议直接部署在不可信的多人共享主机上。

### 网络暴露与配置修改

代理默认绑定 `127.0.0.1`。如需绑定非 loopback 地址，必须配置 `HEADROOM_PROXY_TOKEN`，调用方通过 `X-Headroom-Proxy-Token` 或 `Authorization: Bearer` 提供令牌；不要为了让容器或局域网可访问就无认证暴露。

`wrap` / `deploy` 可能修改 Agent 配置、MCP 注册、服务或项目指令文件。生产与受管设备上应先备份并审查 diff，再记录完整卸载与状态清理路径。

## 11. 局限与选型建议

- **收益高度依赖内容形状。** 重复 JSON、日志最明显；短消息、稠密文本、部分 RAG 与代码内容可能直接透传。
- **“Same answers”是目标，不是普遍证明。** 官方基准样本量有限，关键业务必须用成功率和回归测试验证。
- **可逆检索不是零风险。** TTL、容量驱逐、客户端工具调用能力和多轮流式行为都会影响能否及时取回原文。
- **缓存与 token 要一起算账。** 激进的 `token` 模式可能省输入，却损失 Provider Prefix Cache；默认 `cache` 的全请求压缩率又可能明显较低。
- **可选能力会带来依赖与资源成本。** ONNX、嵌入、图像、PyTorch、记忆与框架适配器并非全部默认包含；老 x86 CPU 缺少 AVX2 时部分 ONNX 功能会回退，Intel macOS 与较新 Python 组合也有额外限制。
- **文档页面存在版本漂移。** 当前网页对 Python 最低版本、部分代码压缩默认值等仍有不一致，落地时应以所安装 Release 的包元数据、`--help` 和实际生效配置为准。

**建议试用路径：**先用 Python `compress()` 或本地代理跑一批脱敏真实样本，从默认 `coding + cache` 开始；确认任务成功率、缓存命中与总成本都有改善后，再逐步启用 `token`、代码压缩、持久记忆或更激进的档位。

## 资源链接

- [GitHub 仓库](https://github.com/headroomlabs-ai/headroom)
- [官方文档](https://docs.headroomlabs.ai/docs)
- [Quickstart](https://docs.headroomlabs.ai/docs/quickstart)
- [安装与 Extras](https://docs.headroomlabs.ai/docs/installation)
- [Proxy 配置](https://docs.headroomlabs.ai/docs/proxy)
- [压缩原理](https://docs.headroomlabs.ai/docs/how-compression-works)
- [CCR 可逆检索](https://docs.headroomlabs.ai/docs/ccr)
- [基准与测试方法](https://docs.headroomlabs.ai/docs/benchmarks)
- [限制说明](https://docs.headroomlabs.ai/docs/limitations)
- [安全模型](https://docs.headroomlabs.ai/docs/security-model)
- [PyPI：headroom-ai](https://pypi.org/project/headroom-ai/)
- [npm：headroom-ai](https://www.npmjs.com/package/headroom-ai)
- [v0.45.0 Release](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.45.0)

