---
title: "RustNet 使用指南：终端实时网络监控与进程归属"
summary: "RustNet 中文实践指南：实时查看 TCP、UDP、QUIC 连接、进程归属、应用协议、带宽和连接质量，并支持过滤、JSON 快照及 PCAP 导出。"
date: "2026-11-29T00:13:02.236Z"
updated: "2026-11-29T00:13:12.280Z"
tags: ["networking","rust","terminal","monitoring"]
slug: "rustnet"
---
# RustNet：把每条网络连接，追到具体进程

RustNet 是一个可在 SSH 中使用的终端网络监控工具，实时展示 TCP、UDP、QUIC 连接，并在可获取时显示其所属进程。它把进程、远端地址、应用协议、流量和连接质量放进同一个视图，支持 Linux、macOS、Windows 和 FreeBSD。

![RustNet 实时连接概览](assets/overview.png)

> 本文依据 RustNet 官方 v1.7.0 文档整理。不同版本请运行 `rustnet --version` 和 `rustnet --help`，并查阅对应 tag 的文档。

## 它适合解决什么问题

当你的问题是“**哪个程序正在连谁、跑了多少流量、这条连接是否健康**”，RustNet 很合适：

- **开发调试**：按进程名或 SNI 过滤，查看本地端口、远端地址、协议状态和上下行速率。
- **服务器排查**：在 SSH 会话中观察异常外联，将连接定位到应用或任务。
- **性能分析**：按总带宽、RTT 或健康状态排序，同时查看 TCP 重传、乱序包和快速重传等信号。
- **深入取证**：先在终端锁定接口和流量，再保存 PCAP 或带尽力而为注释的 PCAPNG，交给 Wireshark 分析。

它不是所有网络工具的替代品：只想看一次 socket 快照时，`ss` 更轻；需要完整逐包解码时，仍应使用 Wireshark。

## 安装与权限

RustNet 使用 libpcap / Npcap 抓包。普通用户能否直接运行取决于平台与权限配置；“能抓包”和“能把包归到进程”是两套能力。

### Ubuntu 22.04+：推荐 PPA

安装后优先授予细粒度 capabilities，而不是长期使用完整 root 运行。以下权限适用于现代 Linux 5.8+，分别对应抓包和 eBPF 进程检测：

```bash
sudo add-apt-repository ppa:domcyrus/rustnet
sudo apt update && sudo apt install rustnet
sudo setcap 'cap_net_raw,cap_bpf,cap_perfmon+eip' /usr/bin/rustnet
getcap /usr/bin/rustnet
rustnet
```

只需基础抓包和 procfs 回退时，可仅授予 `cap_net_raw+eip`。其他发行版可使用 Arch pacman、Fedora COPR、Homebrew 或 Releases 中的静态二进制。

### macOS

Homebrew 最省事。PKTAP 进程元数据需要 sudo；配置 BPF 访问后也可免 sudo 运行，但进程检测会回退到 `lsof`：

```bash
brew install rustnet
sudo rustnet
```

### Windows

先单独安装 Npcap，再安装 RustNet。v1.7.0 支持 Npcap 默认设置：

```powershell
winget install --id domcyrus.RustNet --exact --source winget
rustnet.exe
```

抓包是否需要 Administrator 取决于 Npcap 安装选项；ETW 进程归属的权限与 Npcap 权限相互独立。

### 源码或 Cargo

Cargo 包名是 `rustnet-monitor`，安装后的二进制仍叫 `rustnet`：

```bash
cargo install rustnet-monitor

# 从源码构建
git clone https://github.com/domcyrus/rustnet.git
cd rustnet
cargo build --release
```

Linux 源码构建需要 `libpcap-dev`、`libelf-dev`、Clang/LLVM 等依赖；完整列表见官方安装指南。

## 启动与接口选择

```bash
rustnet                         # 默认接口
rustnet -i eth0                 # 指定以太网接口
rustnet -i any                  # Linux：监控所有接口
rustnet --show-localhost        # 包含 localhost 连接
rustnet --theme tokyo-night     # 切换配色
rustnet --no-dpi                # 禁用深度包检测
```

localhost 连接默认被过滤。指定不存在的接口时，程序会报错并列出可选项。高流量或低配置环境可提高刷新间隔，例如 `rustnet -r 2000`。

## 四个动作完成大多数排查

| 按键 | 作用 |
| --- | --- |
| `/` | 实时过滤连接 |
| `Enter` | 查看所选连接详情 |
| `a` | 按进程分组 |
| `Space` | 展开或折叠分组 |
| `s` | 循环切换排序列 |
| `S` | 反转排序方向 |
| `t` | 显示或隐藏历史连接 |
| `r` | 重置分组、排序、过滤和历史视图 |
| `d` | 切换主机名与 IP 显示 |
| `1`–`5` | 切换主要标签页 |
| `h` | 当前页面的帮助浮层 |
| `q` | 退出，需二次确认 |

**找带宽大户**：按 `s` 直到出现 `Bandwidth Total ↓`，顶部就是上下行合计带宽最高的连接。按 `a` 分组后，可从进程维度查看聚合流量。

**理解 `<unknown>`**：它不一定代表异常。短寿命进程、系统流量、受限进程或抓包启动前的连接都可能无法归属；先看概览中的实际 Process Detection 后端。

## 过滤：TUI 与自动化共用一套语法

TUI 中按 `/` 输入条件；无界面模式通过 `--filter` 复用同一套语法。多个条件用空格连接，表示 AND：

```text
process:firefox
port:443
dport:22 app:openssh
proto:tcp state:established
sni:api.example.com
process:/chrom(e|ium)/
```

`port:443` 是精确匹配；要匹配包含 443 的端口，写 `port:/443/`。常用关键字还包括 `src:`、`dst:`、`sport:`、`dport:`、`pid:`、`service:`、`app:`、`state:` 和 `proto:`。

### 在抓包入口使用 BPF

```bash
rustnet -f "tcp port 443"
rustnet -f "udp port 53"
rustnet -f "host 192.168.1.1"
rustnet -f "not port 22"
```

BPF 在内核侧减少进入 RustNet 的包，效率更高；连接过滤只改变显示或快照内容。macOS 上 BPF 与 PKTAP 不兼容，指定 BPF 后会回退到普通接口抓包，进程检测也会受到影响。

> TCP 状态追踪最可靠。UDP、QUIC、SSH 的状态来自数据包检测，尤其是加密 QUIC 握手，不能把所有状态都当作完整协议栈事实。

## 无界面模式：接入脚本与监控

脚本、管道和定时任务必须显式使用 `--headless`。默认 JSONL 每行是一份带版本号的完整快照；也可只在停止时输出一份最终 JSON：

```bash
rustnet --headless > snapshots.jsonl
rustnet --headless --duration 60 --output json > final.json
rustnet --headless --filter 'process:curl app:https'
```

当前输出 `schema_version` 为 1。消费方应按版本解析、容忍新增字段，并根据 `runtime.snapshot_generation` 检测被替换的旧快照。

**快照不是逐包日志，也不是完整会话历史。** 短连接可能在两次快照之间出现并消失；不要把快照中的累计计数跨行相加。高频率、长时运行前，应评估 CPU、内存与存储开销。

## PCAP、PCAPNG 与 JSON 日志

需要逐包证据时，单独保存 PCAP：

```bash
umask 077
rustnet --headless -i eth0 --duration 60 \
  --pcap-export capture.pcap > snapshots.jsonl
```

PCAP 会附带 `capture.pcap.connections.jsonl` 连接元数据。也可直接生成带尽力而为注释的 PCAPNG：

```bash
rustnet -i eth0 --pcapng-export capture.pcapng
```

PCAPNG 注释可包含进程、DPI/SNI 和 GeoIP，但归因不保证完整；高负载下，带注释文件也可能缺少部分数据包。stdout、JSON 日志、PCAP 和 sidecar 文件必须使用不同路径，避免 shell 重定向提前截断输出。

连接事件还可单独记录为 JSONL：

```bash
rustnet --json-log connections.jsonl
```

## 各平台的进程归属

| 平台 | 抓包与进程检测 | 实用建议 |
| --- | --- | --- |
| Linux | `CAP_NET_RAW` 抓包；eBPF + procfs 或仅 procfs 归属 | 现代内核优先 setcap，不为 eBPF 随意授予宽泛的 `CAP_SYS_ADMIN` |
| macOS | sudo + PKTAP，或 BPF 权限 + lsof 回退 | 普通 BPF 抓包权限不代表仍可使用 PKTAP |
| Windows | Npcap 抓包；ETW + IP Helper 或 IP Helper 回退 | 以概览页显示的实际模式为准 |
| FreeBSD | BPF 抓包；sockstat 归属 | root 启动后默认降权；跨用户归属时再评估 `--no-uid-drop` |

RustNet 使用只读、非混杂抓包，不修改或注入流量。初始化后会剥离 capabilities、执行 UID/GID 降权，并在支持的平台上启用 Landlock、Seatbelt 等沙箱。`--sandbox-strict` 可要求完整沙箱生效，否则退出。

除非明确理解代价，否则不要使用 `--no-sandbox` 或 `--no-uid-drop`。

## 隐私与输出保护

- 没有遥测、云服务或远程 API；GeoIP 查询使用本地数据库。
- 反向 DNS 默认开启，可能向系统解析器发送 PTR 查询；`--no-resolve-dns` 可关闭。
- 日志和抓包可能包含 IP、主机名、SNI、DNS、进程名与数据包内容。
- 使用可信、私有的输出目录，设置 `umask 077`，分享前脱敏。
- 日志默认关闭；只在排障时使用 `--log-level debug` 等级别。

## 常见问题

### 权限被拒绝

Linux 执行 `getcap $(which rustnet)`；macOS 检查 `access_bpf` 组与 `/dev/bpf*` 权限。组变更后要重新登录。

### eBPF 没生效

看状态栏是否显示 `Process Detection: procfs`。常见原因包括 nosuid 挂载、`perf_event_paranoid`、AppArmor、内核 BTF / kprobe 缺失或容器 bounding capabilities。RustNet 会自动回退到 procfs，不要因为回退就直接授予完整 root。

### 找不到合适接口

用 `ip link show` 或 `ifconfig` 找到名称，再通过 `rustnet -i eth0` 显式指定；确认接口已启动并拥有 IP 地址。

### 图表乱码或终端很卡

换用支持 Unicode Braille 的字体。iTerm2 尤其要为非 ASCII 文本配置 Nerd Font；也可使用 WezTerm、Ghostty 或 kitty。

```bash
rustnet --version
rustnet --help
rustnet --log-level debug
```

## 推荐上手路径

1. **第一次**：默认接口启动，按 `a` 分组，再按总带宽排序。
2. **排障时**：组合接口、BPF 与连接过滤，先减少噪声，再看详情。
3. **需要证据**：设定明确时长的 headless 采样，快照与 PCAP 分开保存，并检查丢包和导出错误计数。

## 官方资料

- [项目仓库](https://github.com/domcyrus/rustnet)
- [v1.7.0 安装指南](https://github.com/domcyrus/rustnet/blob/v1.7.0/INSTALL.zh-CN.md)
- [v1.7.0 使用指南](https://github.com/domcyrus/rustnet/blob/v1.7.0/USAGE.zh-CN.md)
- [v1.7.0 安全说明](https://github.com/domcyrus/rustnet/blob/v1.7.0/SECURITY.zh-CN.md)
