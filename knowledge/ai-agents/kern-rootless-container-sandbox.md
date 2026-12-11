---
title: "kern：无守护进程的 rootless 容器运行时与 Agent 沙箱"
date: 2026-12-11
summary: "kern 用单个 Rust 静态二进制运行 OCI 容器，并为 Agent 提供一次性代码执行、持久会话和 Chromium 沙箱。本文拆解 Linux 隔离、网络与资源默认值、SDK/MCP、Docker 兼容范围及多租户选型边界。"
status: published
tags:
  - ai-agents
  - containers
  - rootless
  - sandboxing
  - rust
  - mcp
keywords:
  - getkern
  - kern-sandbox
  - kern-mcp
  - kern browser
  - Agent 代码执行
  - 无守护进程
  - rootless container runtime
  - OCI image
  - Docker Compose
  - seccomp
  - cgroup v2
  - egress allowlist
  - Chromium CDP
applies_to:
  - "在本地或 CI 中隔离运行构建步骤、生成代码和工具调用"
  - "为 Agent 选择一次性容器、可持续会话或受控浏览器"
  - "评估从 Docker Compose 和 Testcontainers 迁移到无守护进程运行时"
  - "核验容器的网络、挂载、凭据和资源上限"
source:
  - url: "https://github.com/getkern/kern"
    type: article
  - url: "https://github.com/getkern/kern/releases/tag/v0.63.0"
    type: article
related:
  - "ai-agents/nono-kernel-agent-sandbox.md"
  - "ai-agents/smolvm-portable-microvm.md"
  - "ai-agents/celln-tool-leasing-isolation.md"
  - "ai-agents/kubernetes-agent-substrate.md"
---

## 背景

编程 Agent 写出一段脚本后，下一步可能就是执行它。直接在宿主 shell 执行，脚本就能接触当前用户可访问的文件、凭据和网络服务。kern 把执行环境改成按需启动的 OCI 容器，并把同一个运行时用于本地服务、CI、代码解释器和浏览器。项目用 Rust 编写，按 Apache-2.0 发布，核心是单个静态二进制，启动普通容器无需常驻管理进程。本文以 2026-12-11 查到的正式版 **kern v0.63.0**、Python 与 Node SDK **0.5.0** 为准。 [项目说明](https://github.com/getkern/kern/blob/v0.63.0/README.md) · [发布说明](https://github.com/getkern/kern/releases/tag/v0.63.0)

## 核心思想

### 一个 box 如何隔离进程

kern 把容器称为 **box**。`kern run IMAGE COMMAND` 使用 Docker 风格的入口，`kern box NAME --image IMAGE -- COMMAND` 显式给它命名，也能从已有 rootfs 启动。旧版 `kern run` 曾用于给宿主进程限额，v0.61.0 起改为启动容器。运行时用 Linux 的 user、PID、mount、network、UTS 和 IPC namespace 划定进程能看见的资源。User namespace 将容器里的 root 映射到宿主上的非特权身份。镜像层共享只读，普通容器可用独立的可写 overlay，`pivot_root` 将进程切换到容器根目录。运行程序前收紧 capabilities 和 seccomp，并以最小设备集合构造 `/dev`。内存与任务数由 cgroup v2 约束，前提是宿主交出了对应控制器。 [CLI 实现](https://github.com/getkern/kern/blob/v0.63.0/crates/kern-cli/src/cli.rs) · [隔离实现](https://github.com/getkern/kern/blob/v0.63.0/crates/kern-isolation/src/real.rs) · [资源控制](https://github.com/getkern/kern/blob/v0.63.0/docs/RESOURCES.md)

### 四种入口及其网络默认值

| 入口 | 典型用途 | v0.63.0 的网络默认值 |
|---|---|---|
| `kern run` / `kern box` | 运行镜像、开发服务、CI 步骤 | 独立网络命名空间，有 `pasta` 时走 NAT，可访问公网和局域网 |
| `kern sandbox run` / Python / Node SDK | 执行代码片段、读写约定的工作区 | 仅容器自己的回环接口。SDK 的 `network=True` 会共享运行时宿主的网络及其回环服务 |
| `kern-mcp` | 通过本地 stdio 给 MCP 客户端提供代码执行和工作区文件工具 | 默认关闭出站网络 |
| `kern browser` | 在容器内运行 Chromium，通过 CDP 驱动 | 默认可联网，可显式指定 `--network none` 或 `--egress-allow` |

`--security-profile untrusted` 为普通容器启用 seccomp allowlist、丢弃所有 capabilities、只读根文件系统和 `no-new-privileges`。它保留原有网络配置，离线执行要同时显式设置 `--network none`。SDK 的 `egress_allow` 则让隔离网络经受控 HTTP 代理访问指定目的地。 [安全模型与默认值](https://github.com/getkern/kern/blob/v0.63.0/SECURITY.md) · [出站代理](https://github.com/getkern/kern/blob/v0.63.0/docs/EGRESS.md)

## 实践要点

### 先确认宿主能提供哪些隔离

- **平台和依赖。** Linux x86_64 与 aarch64 原生运行。Windows 通过 WSL2，macOS 官方安装器使用 Lima，在 Linux VM 内运行同一个二进制。macOS 上的 CLI、Python SDK 和 MCP 可经本机转发命令使用，Node SDK 文档以 Linux 为运行环境。Linux 要允许非特权 user namespace，Ubuntu 23.10 起可能需要管理员为 `kern` 加载 AppArmor 配置。镜像切换到其他 UID 时检查 `uidmap` 与 subordinate UID/GID，NAT 检查 `pasta`。先运行 `kern doctor`，再用 `kern inspect` 核验运行中的 box。 [安装指南](https://github.com/getkern/kern/blob/v0.63.0/docs/INSTALL.md) · [运行时指南](https://github.com/getkern/kern/blob/v0.63.0/README.md)
- **显式配置资源。** CLI 可设 `--memory`、`--memory-swap-max`、`--pids-limit`、`--cpus` 和有大小限制的 `--tmpfs`。未显式设置内存时，普通 box 的预算可达宿主内存。SDK 默认 512 MiB、无 swap，并为执行设置 30 秒超时。cgroup 委派缺失时，CLI 可能警告后继续。需要强制内存和任务数上限时使用 `--require-limits` 或 SDK 的 `require_limits=True`，CPU 和 CPU 亲和性仍取决于控制器委派。工作区另设 `workspace_max_bytes`，它由监督进程检查，短时写入可以越过阈值。 [资源控制](https://github.com/getkern/kern/blob/v0.63.0/docs/RESOURCES.md) · [Python SDK](https://github.com/getkern/kern/blob/v0.63.0/bindings/python/README.md)
- **核验生效值。** v0.63.0 的 `--show-config` 在合并 `untrusted` 预设之前就会返回，按该预设启动时仍可能显示 `read_only: false`。检查启动时打印的实际安全配置，并用 `kern inspect --json` 查看各资源上限的生效字段。实测中，Colima 的 Ubuntu 24.04 来宾机能运行 `kern doctor` 和配置预览，AppArmor 拒绝非特权 UID 映射，容器示例未完成端到端执行。 [启动实现](https://github.com/getkern/kern/blob/v0.63.0/crates/kern-cli/src/commands/start.rs) · [资源诊断](https://github.com/getkern/kern/blob/v0.63.0/docs/RESOURCES.md)

### 按需要选择代码和浏览器的生命周期

- **一次一 box。** `run_code()` 默认每次创建并回收容器，适合独立的测试、计算和脚本。`Sandbox()` 可以让每次新执行继续读写同一个 `/workspace`，通过 `write_file()` 和 `read_file()` 交付文件。需要保留 Python 变量时，可用 `sb.kernel()` 复用同一个解释器。用 `setup=` 在单独联网步骤准备依赖，后续离线执行时只读复用安装结果。 [Python SDK](https://github.com/getkern/kern/blob/v0.63.0/bindings/python/README.md) · [Node SDK](https://github.com/getkern/kern/blob/v0.63.0/bindings/node/README.md)
- **根据结构化结果分流。** 读取 `stdout`、`stderr`、`exit_code` 和 `fault`。超时与内存上限触发都可能得到退出码 137，`fault.type` 可区分 `timeout` 和 `oom`。普通用户代码异常可能只有非零退出码。参数或挂载被拒时，调用方还要处理 SDK 异常。MCP 默认让文件跨调用保留，变量随 box 消失，`KERN_MCP_KERNEL=1` 可使用常驻解释器。SDK 的执行记录默认保留代码和输出至重启，可按数据要求用 `Sandbox(transcripts=False)` 关闭。 [Python SDK 的结果与历史](https://github.com/getkern/kern/blob/v0.63.0/bindings/python/README.md) · [MCP 配置](https://github.com/getkern/kern/blob/v0.63.0/docs/MCP.md)
- **浏览器有自己的权限和状态。** v0.63.0 新增 `kern browser`，外层是 kern 容器，Chromium 的 renderer 仍使用 Chromium 自己的沙箱。Playwright、Puppeteer 可接入本机回环上的 CDP。`--desktop` 提供有密码的交互和只读页面，`--desktop-ttl` 可让页面链接过期。用 `--profile` 时，Cookie 和登录态随命名卷保留，同一 profile 一次只允许一个写入者。`--profile-readonly` 从已有 profile 复制，退出时丢弃变更。将 CDP 地址和可交互桌面链接视为浏览器控制权限，按任务或身份管理 profile。 [浏览器手册](https://github.com/getkern/kern/blob/v0.63.0/docs/BROWSER.md) · [v0.63.0 发布说明](https://github.com/getkern/kern/releases/tag/v0.63.0)

### 迁移已有镜像和 Compose 项目

kern 提供 `pull`、`build`、`commit`、`push`、`save` 和 `load`，可直接读取 Dockerfile 与 Compose YAML，支持多架构镜像与 digest 引用。`kern compose config` 可先校验并查看已知差异，再用实际服务验证 `up`、健康检查、端口、网络和挂载。`kern compat docker` 可为命令及其子进程提供 Docker CLI 转译与用户级套接字，供部分 Testcontainers、Dev Containers 和 Docker API 客户端使用。依赖 buildx/BuildKit 后端、默认 `/var/run/docker.sock` 或 Swarm 的部署要逐项验证，其中 Swarm 超出单机运行时的范围。 [Docker 兼容矩阵](https://github.com/getkern/kern/blob/v0.63.0/docs/DOCKER-COMPAT.md)

## 代码示例

先把镜像拉进本地缓存，再在离线、只读且带资源上限的临时容器里执行一条命令。镜像拉取由宿主执行，`--network none` 约束的是容器内的程序。

```bash
kern doctor
kern pull alpine:3.19
kern run --rm --pull never --security-profile untrusted --network none \
  --memory 128m --memory-swap-max 0 --pids-limit 64 --require-limits \
  alpine:3.19 echo 'hello from kern'
```

在已配置运行时的机器上安装 `kern-sandbox==0.5.0`。下面的 SDK 示例只交付一个输入文件，回收前只读取约定的输出文件。

```python
from kern_sandbox import Sandbox

with Sandbox(timeout_s=10, memory_mb=256, require_limits=True) as sandbox:
    sandbox.write_file("numbers.txt", "1\n2\n3\n")
    result = sandbox.run_code("""
from pathlib import Path

numbers = Path('numbers.txt').read_text().splitlines()
Path('total.txt').write_text(str(sum(map(int, numbers))))
""")
    if result.fault is not None or result.exit_code != 0:
        raise RuntimeError(result.fault or result.stderr)
    print(sandbox.read_file("total.txt").decode())  # 6
```

支持 `mcpServers` 配置的本地客户端可以通过 `uvx` 启动固定版本的 MCP 服务。运行时就绪后，客户端可调用 `run_code`、`write_file`、`read_file` 和 `list_files`。 [MCP 工具与安装](https://github.com/getkern/kern/blob/v0.63.0/docs/MCP.md)

```json
{
  "mcpServers": {
    "kern": {
      "command": "uvx",
      "args": ["--from", "kern-sandbox==0.5.0", "kern-mcp"]
    }
  }
}
```

## 权衡与反模式

- **无守护进程的成本模型。** 空闲时无需保活容器管理进程，实际成本仍包括镜像缓存、容器启动、解释器初始化、代理、预热池或平台 VM。上游在 Linux 的历史基准中，用已缓存镜像、关网络、执行 `/bin/true`，`kern box --image` 的 34 轮测试给出最快一轮 3.6 ms、各轮中位数 4.05 ms。首次拉镜像、初始化 Python 依赖或启动浏览器要单独计量。选型时对齐缓存、网络和资源上限，用自己的任务测首调、热调用和并发。 [基准方法与数据](https://github.com/getkern/kern/blob/v0.63.0/docs/BENCHMARKS.md)
- **权限以实际授予为准。** 只读根文件系统仍允许向显式授予的可写挂载写入。即使关掉出站网络，挂入宿主 Unix socket 也可能让任务间接调用外部服务。避免把个人主目录、原始云凭据和容器运行时套接字交给生成代码。域名代理对常规出站访问有约束，共享 CDN 和允许目标提供的转发服务仍限制其隔离强度。 [安全边界](https://github.com/getkern/kern/blob/v0.63.0/SECURITY.md) · [出站代理的限制](https://github.com/getkern/kern/blob/v0.63.0/docs/EGRESS.md)
- **按信任级别选择执行边界。** 每个 box 共享运行它的 Linux 内核，macOS 或 WSL2 上的外层 VM 也由多个 box 共用。kern 适合第一方或半可信工作负载，例如自己的 Agent、构建和 CI。面对主动对抗的陌生租户，上游建议用独立 guest kernel 的 microVM，或评估 gVisor。nono 适合在已有主机环境中按能力限制工具，kern 适合需要 OCI 文件系统和每次调用新容器的场景，smolvm 则把独立 guest kernel 作为工作负载边界。 [kern 威胁模型](https://github.com/getkern/kern/blob/v0.63.0/SECURITY.md) · [nono](https://github.com/nolabs-ai/nono) · [smolvm](https://github.com/smol-machines/smolvm)

## 参考

- 项目入口与版本记录。 [GitHub 仓库](https://github.com/getkern/kern) · [v0.63.0](https://github.com/getkern/kern/releases/tag/v0.63.0)
- 容器隔离与可用资源。 [隔离源码](https://github.com/getkern/kern/tree/v0.63.0/crates/kern-isolation) · [资源文档](https://github.com/getkern/kern/blob/v0.63.0/docs/RESOURCES.md) · [安全模型](https://github.com/getkern/kern/blob/v0.63.0/SECURITY.md)
- Agent 集成和本地部署。 [安装](https://github.com/getkern/kern/blob/v0.63.0/docs/INSTALL.md) · [Python](https://github.com/getkern/kern/blob/v0.63.0/bindings/python/README.md) · [Node](https://github.com/getkern/kern/blob/v0.63.0/bindings/node/README.md) · [MCP](https://github.com/getkern/kern/blob/v0.63.0/docs/MCP.md) · [浏览器](https://github.com/getkern/kern/blob/v0.63.0/docs/BROWSER.md)
