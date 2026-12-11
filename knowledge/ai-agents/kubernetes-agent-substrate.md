---
title: "在 Kubernetes 上运行 AI Agent，一个 Pod 还缺什么"
date: 2026-12-11
summary: "以一次编程 Agent 的会话为例，拆解 Kubernetes、Agent Substrate、kagent 和 agentgateway 如何分担计算调度、会话恢复、代码隔离、网络控制和用户授权。"
status: published
tags:
  - ai-agents
  - kubernetes
  - sandbox
  - workload-identity
  - egress
keywords:
  - Agent Substrate
  - kagent
  - agentgateway
  - Actor
  - ActorTemplate
  - WorkerPool
  - session lifecycle
  - temporal multiplexing
  - snapshot restore
  - gVisor
  - microVM
  - EgressPolicy
  - SPIFFE
  - OAuth 2.0 Token Exchange
  - 委托授权
applies_to:
  - "在 Kubernetes 上托管需要等待人工审批和跨 Worker 恢复的编程 Agent"
  - "为能执行脚本并访问外部 API 的多租户 Agent 设计隔离、出站控制和用户授权"
  - "比较按任务创建 Job 或沙箱与复用常驻 Worker 池的资源成本和恢复时延"
source:
  - url: "https://generativeprogrammer.com/p/where-kubernetes-falls-short-for"
    type: article
  - url: "https://ate.dev/docs/concepts/architecture/"
    type: article
  - url: "https://kagent.dev/docs/kagent/latest/about/substrate-runtime/suspend-and-resume/"
    type: article
  - url: "https://ate.dev/docs/security/identity/"
    type: article
related:
  - "ai-agents/nono-kernel-agent-sandbox.md"
  - "ai-agents/smolvm-portable-microvm.md"
  - "ai-agents/scion-multi-agent-orchestration.md"
---

## 背景

下午两点，你让编程 Agent 修一个测试。它检出仓库，改了几行代码，跑完测试，留下一条消息问你能不能推送。等你四点回来点批准时，Agent 要接着用两点留下的改动，还要确认你现在有权把这份改动推到目标分支。中间这两个小时，会话一直存在，运行脚本的进程却可以退场。

这个例子里有几条不同的时间线。会话从第一条消息持续到任务结束，计算资源只在处理消息、运行工具时忙碌，推送权限的有效期又由审批和授权策略决定。把这几条时间线都绑在同一个 Pod 上，通常意味着进程得等两小时，或者应用得自己补上状态恢复和重新授权的逻辑。Bilgin Ibryam 在 2026 年 11 月的文章里讨论了四类压力。等待时间长会拉低资源利用率，运行时生成的代码需要隔离，随任务变化的外联需要管控，代表用户操作则需要单独授权。 [原文](https://generativeprogrammer.com/p/where-kubernetes-falls-short-for)

Kubernetes 已经有不少可以直接利用的能力。短任务可以交给 Job，持久卷可以保存工作区，`RuntimeClass` 可以指定集群已配置的沙箱运行时，`NetworkPolicy` 可以在网络插件支持的条件下限制 Pod 间和集群外的部分流量。会话何时能安全停下、恢复时要读哪些数据、某次推送由谁授权，仍由运行时和应用共同决定。 [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) · [Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) · [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/) · [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

## 核心思想

### 把会话从 Worker Pod 上解开

kagent 用 **Session** 表示用户正在进行的一次会话，在自己的 API 和数据库里追踪它。**Actor** 是执行这次会话的沙箱化工作负载，由 Substrate 按 `ActorTemplate` 创建，可以挂起和恢复。**Worker** 是预先启动的 Pod，隶属一个 `WorkerPool`，给活跃的 Actor 提供执行容量。Kubernetes 负责 Worker 的调度和生命周期，Substrate 在就绪的 Worker 上放置和恢复 Actor。挂起后的 Actor 释放所占容量，随后可在池中另一个有空余容量且兼容的 Worker 上恢复。Actor 的高频状态由 Substrate 的控制面另行跟踪，恢复时可省去为每次唤醒创建和调度新 Pod 的过程。 [Agent Substrate 架构](https://ate.dev/docs/concepts/architecture/) · [kagent 中的 Agent Substrate 架构](https://kagent.dev/docs/kagent/latest/about/architecture/agent-substrate/)

这就是**时间复用**。如果 1,000 个同规格会话在一个观察窗口内平均各有 5% 的时间需要本地执行，那么平均并发相当于约 50 个活跃会话。评审刚结束时，很多用户可能同时点批准，池子仍要按峰值、任务规格和可接受的排队时间来配。原文的「最高可达 95% 空闲」可以用来理解这笔账，实际容量要从自己的会话事件和资源曲线推算。 [原文](https://generativeprogrammer.com/p/where-kubernetes-falls-short-for) · [Worker 容量与放置](https://kagent.dev/docs/kagent/latest/about/architecture/agent-substrate/#actor-placement)

### 挂起前先弄清楚，什么状态需要回来

Substrate 的快照有三个累积层级。`VOLUMES` 保存指定持久目录，`ROOTFS` 还保存容器可写根文件系统的变更，`MEMORY` 进一步捕获进程树和内存。内存恢复受沙箱运行时版本约束，兼容容量不足时可能退回到文件系统快照并重新启动容器。连接还有自己的生命周期，例如挂起会关闭已有连接，客户端需要重连。Substrate 的异步挂起可在本地检查点落盘后返回，再向对象存储上传。节点在上传完成前故障，刚保存的进度可能丢失。需要以远端落盘作为承诺时，应等待持久快照完成。 [快照范围与持久化](https://ate.dev/docs/concepts/architecture/) · [挂起与连接](https://ate.dev/docs/guides/egress-traffic/)

kagent 1.0 的会话就是一个具体例子。它使用 `Data` 快照范围，保留 `/data` 持久卷，恢复时从镜像启动新容器再读回持久数据。Agent 运行器把继续一轮对话所需的状态写到卷里，包括待回答的问题或待完成的审批。当任务结束，或进入等待人类的 `INPUT_REQUIRED`、`AUTH_REQUIRED` 状态时，kagent 会在这一轮的边界触发持久挂起。下一条消息到来后，入口在 Actor 恢复期间暂候，再把请求交给它。模型流式生成或本地测试仍在执行时，能否暂停要看应用能否保存进度和处理重连。 [kagent 挂起与恢复](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/suspend-and-resume/) · [请求暂候机制](https://ate.dev/docs/concepts/request-parking/)

回到修测试的例子，工作区、待推送的提交、目标分支、审批状态，以及远程测试的任务 ID，都需要落到恢复后还能读取的可信位置。文件可以在沙箱持久卷里，审批和外部动作的记录更适合放在应用控制的存储中。只要远程测试运行在独立的服务上，而且应用能够关联回调或重新查询，Agent 就可以在它结束前释放本地执行容量。

### 代码能做什么，由沙箱和工具权限决定

编程 Agent 会在运行时生成脚本、安装依赖，并执行仓库里的构建和测试逻辑。运行时对这些代码应采用相同的权限边界，无论代码来自模型、仓库还是依赖。Substrate 提供两类 Actor 沙箱。gVisor 用用户态内核处理应用的系统调用，缩小应用直接接触宿主内核的面。microVM 用独立的 guest kernel 和虚拟化边界，Substrate 的实现基于 Cloud Hypervisor。两者的系统调用兼容性、启动和快照开销、节点要求各有差异，可用同一套真实的仓库检出、依赖安装和构建测试流程来比较。 [Substrate 沙箱类型](https://ate.dev/docs/reference/sandbox-classes/) · [gVisor 安全模型](https://gvisor.dev/docs/architecture_guide/intro/)

两个 Actor 可以使用同一个 Worker 池，隔离的对象仍是每个 Actor。给它多挂一个目录、多开放一个工具或者注入一个可读的密钥，都会扩大任务代码能触及的范围。工作区和临时产物应按会话隔开，宿主目录、容器运行时套接字和平台凭证应留在任务代码的权限之外。平台还要负责运行时升级、工作区清理，以及 CPU、内存和磁盘预算。把沙箱视作一条需要验证和维护的边界，才能评估共享节点是否适合承载不同信任级别的任务。 [Agent Substrate 威胁模型](https://ate.dev/docs/security/threat-model/)

### 外联要分别回答「发到哪」「发什么」「允许做什么」

同一条网络请求至少有三道判断。**目的地**由网络策略和出站网关约束。Substrate 以经过认证的 Actor 身份匹配出站策略，对 DNS 查询与连接实施默认拒绝，规则按需放行。**内容**需要单独处理。即使允许调用某家模型，Prompt 也可能带上整个私有文件、个人信息或密钥。要做文件范围限制、脱敏或数据防泄漏（DLP），应在构造请求时或能读到内容的代理上执行。TLS 透传下，网关只能按连接级信息做决策。**业务操作**由目标 API 鉴权，仓库允许读取某项目，推送到受保护分支还要经过自己的权限和分支规则。 [Substrate 出站控制](https://ate.dev/docs/guides/egress-traffic/) · [agentgateway 内容防护](https://agentgateway.dev/docs/kubernetes/latest/documentation/llm/guardrails/overview/)

凭证可以留在受信任的网关。以 Substrate 的请求头替换为例，Agent 发出带占位值的 HTTP 请求，网关在策略允许且能够读取请求头时，把占位值替换为实际的 API Key 或 Token。模型供应商密钥可以集中轮换。对于同一个域名下既能读取又能写入的 API，可用受信任的工具代理把操作约束到具体资源和动作，例如只允许查询指定仓库的测试结果。此时 Pod 层的网络限制、Actor 层的出站规则和后端的业务鉴权各管一段。 [Substrate 出站凭证注入](https://ate.dev/docs/guides/egress-credential-injection/) · [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

### 允许哪次推送，要同时看 Actor 和用户

假设两个人分别在独立会话里说「推送这份修改」。只读用户的会话可以读代码和查看测试，拥有目标分支写权限的用户还需要满足应用的审批要求，才可以触发推送。验权时要区分三层身份。Kubernetes `ServiceAccount` 可识别调用集群 API 的工作负载。Substrate 为 Actor 提供短期 SPIFFE X.509 身份，并可按需签发 Actor JWT，让工作负载能在换 Worker 后延续自己的逻辑身份。用户的委托则由应用认证用户、核对审批和当前权限，再通过目标系统信任的身份服务或工具代理落实。 [Kubernetes ServiceAccount](https://kubernetes.io/docs/concepts/security/service-accounts/) · [Substrate 身份概览](https://ate.dev/docs/security/identity/) · [SPIFFE 概念](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/)

如果身份提供方和目标服务支持，可以用 OAuth 2.0 Token Exchange 获取面向目标 API、权限收窄且短时有效的令牌。RFC 8693 描述了 `subject_token`、可选的 `actor_token`，以及 JWT 里表达实际执行方的 `act` 声明。实际能签出哪些权限，由身份提供方的策略和目标 API 的授权规则决定。Substrate 出站网关已经能用 **Actor JWT** 去交换外部凭证，这类工作负载联邦使用的是 Actor 自身的身份。涉及「这个 Actor 代表这位用户」的原生 On-Behalf-Of（OBO）流程，官方仍列为设计事项。部署时应明确由哪个应用组件建立、校验和记录这条用户授权链。 [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html) · [Substrate Token Exchange](https://ate.dev/docs/guides/egress-credential-injection/#token-exchange) · [原生 OBO 设计议题](https://github.com/agent-substrate/substrate/issues/3715)

### 四个组件，沿一次请求各管一段

| 组件 | 在这次修测试中负责的事 |
| --- | --- |
| Kubernetes | 调度 Worker Pod，提供节点资源和集群运行基础。 |
| Agent Substrate | 提供通用执行环境，按模板运行 Actor，管理沙箱、快照、恢复、Actor 身份和网络策略。 |
| kagent | 提供 Agent 和 Session 抽象，把 Agent 的配置与执行环境编译为运行定义，由会话中的运行器处理提示词、模型和工具调用。 |
| agentgateway | 在完成相应配置后，代理模型、MCP 工具和 A2A 等流量，执行该路径上的认证、路由和内容策略。 |

从用户侧看，消息先进 kagent，再由 Substrate 将它交给 Actor。Actor 内的运行器需要模型时，可以把 agentgateway 配作模型端点。另一个部署选择是让 agentgateway 直接承担 Substrate 的出站策略执行，官方教程提供了 Envoy 和 agentgateway 两种数据面。设计拓扑时画清楚哪一个代理执行 Actor 出站策略，哪一个处理模型请求，以及携带上游凭证的流量经过哪里。 [kagent 1.0 发布说明](https://kagent.dev/docs/kagent/latest/reference/release-notes/1.0/) · [kagent 的 agentgateway 模型端点](https://kagent.dev/docs/kagent/latest/setup/model-providers/byo-agentgateway/) · [Substrate 可插拔出站网络](https://ate.dev/docs/tutorials/egress/) · [agentgateway 功能](https://agentgateway.dev/docs/standalone/latest/documentation/about/introduction/)

项目版本和基金会成熟度也各有含义。Agent Substrate 在 2026 年 11 月达到 1.0，CNCF 项目页将其列为 Sandbox 阶段。本文的会话行为以 kagent 1.0 系列文档为准。自托管时，控制面、数据库、快照存储、网关和 Worker 池都是要一起考虑的运行依赖。 [Google Cloud 发布说明](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf) · [CNCF 项目页](https://www.cncf.io/projects/agent-substrate/)

## 实践要点

1. **先找出可以安全停下的地方。** 记录本地执行、模型流式响应、远程任务和人工审批各占多少时间。优先在整轮结束、审批请求已持久化、远程任务 ID 已保存等可恢复边界释放算力。记录对话仍在等待的时长，也记录沙箱实际被占用的时长，两组数字一起看才知道复用能省多少。
2. **给外部写操作设立可重试边界。** 审批绑定到仓库、分支、提交 SHA 和操作，并带上期限。恢复后重新检查当前权限和目标分支状态。推送超时可能发生在仓库已经接受写入之后，重试前应查询远端状态，用稳定的操作 ID 关联请求、审批和结果。对同一会话可能同时到达的消息和回调，在应用层按版本或操作 ID 去重。
3. **分别验证隔离、出站和用户委托。** 验收时检查两个会话的工作区是否隔开，未批准目的地是否被拒绝，允许的模型地址是否还会拦截测试用的敏感内容，以及只读用户和审批到期的会话是否都无法推送。用测试数据验证凭证是否只出现在预期代理和后端，再确认审计可以从仓库侧的操作追到 Session、Actor、用户、审批记录和最终结果。
4. **把快照和容量一起纳入观测。** 跟踪每池活跃 Actor、空闲容量、排队时长、恢复时延的 p95/p99、快照体积、上传失败，以及本地与跨节点恢复的差异。压测时用真实仓库和突发到达的审批消息，并演练 Worker 丢失和对象存储超时。链路日志用同一个操作 ID 关联，令牌、Prompt 和私有代码按最小必要原则采集。 [Substrate 可观测性](https://ate.dev/docs/guides/observability/)
5. **检查用户入口实际在哪一层验身份。** kagent 1.0 的 Helm Chart 将控制器认证模式默认为 `insecure`，浏览器登录和控制器认证是两个边界。如果选择 `trusted-proxy`，让上游代理验证每个令牌，并限制控制器只接收来自这条可信路径的请求。会话访问和配置写入也要落实各自的授权，最后由仓库检查这一次推送。 [kagent 控制器认证与授权](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/identity/)

## 代码示例

下面是应用侧的伪代码。审批记录和执行结果由应用保存，沙箱恢复后读取工作区并通过受信任的执行器请求推送。

```text
等待审批(session, repo, branch, commit, expected_head):
    intent = 持久化推送意图(session.id, repo, branch, commit, expected_head)
    保存工作区和下一步所需的会话状态()
    通知用户审批(intent.id)
    在可恢复的边界持久挂起()

收到批准事件(event):
    approval, intent = 读取并校验审批事件(event)
    串行处理同一个 intent.id 的执行与重试
    如果已经记录成功:
        返回已记录结果
    如果有结果未知的历史尝试:
        按 intent 核查远端变更和审计记录
        如果确认已成功:
            记录并返回结果
        如果仍无法确认:
            保持待核查
    校验审批期限、审批授权以及用户当前的目标分支写权限
    记录本次执行尝试
    由执行器获取短期凭证，按 expected_head 将 branch 更新为 commit
    持久化结果，记录 session、actor、用户、审批和操作 ID
```

如果目标分支在等待期间已经变化，执行器应通过后端支持的条件更新或并发检查发现冲突，再由应用要求重新评审新的变更。快照可以找回本地文件，已经发生的远程推送则要依据目标系统的操作结果处理。

## 权衡与反模式

- **每个会话长期占一个 Pod。** 如果会话量小、任务连续消耗 CPU，或每个任务有独立节点、设备和网络的要求，这种模型便于定位资源归属，且省去快照与恢复路径。会话量大、空闲时间长且可在明确边界恢复时，共享 Worker 池才更容易收回闲置资源。
- **只需要启动一次性任务，也引入完整的会话运行时。** 批量、可重跑的任务可以先用 Kubernetes Job，把结果放在外部存储。若主要需要一个可预热、有独立生命周期的 Kubernetes 沙箱，可对比 SIG 项目的 Agent Sandbox 和 `SandboxWarmPool`。如果最难的是频繁释放执行容量、跨 Worker 恢复，以及按 Actor 管理网络与身份，再评估 Substrate 的运行时模型。 [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) · [Kubernetes SIG Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox)
- **把快照保存范围开到最大。** 大体积工作区和内存镜像会增加存储、传输和恢复开销，还可能持久化敏感内容。优先测能否用小的持久卷和结构化任务记录恢复，确有必要时再捕获更多状态。为对象存储明确租户访问、加密、保留期限和删除规则。快照的访问权限应与它包含的会话数据相匹配。 [Substrate 快照与存储](https://ate.dev/docs/concepts/architecture/) · [Substrate 威胁模型](https://ate.dev/docs/security/threat-model/)
- **拿项目数字直接写容量承诺。** Google 的发布资料给出了小于 500 毫秒的恢复和 10 倍容器密度指标。用户从发出消息到收到响应，还要经历入口排队、状态读取、应用启动和模型首字延迟。用自己的任务规格、存储延迟和峰值到达率测这条链路，再按结果决定预热容量。 [Google Cloud 发布说明](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf)

回到下午四点的那个批准按钮。把它做成可靠的功能，意味着换一个 Worker 还能找到同一份改动，等待期间会话可以释放本地算力，审批到期或仓库权限变化会被重新检查，远端写入超时也有办法查明结果。Kubernetes 给这套系统提供算力和调度，Agent 平台需要让一次会话在它之上成立。

## 参考

- Bilgin Ibryam 于 2026 年 11 月 26 日发表的文章。 [Where Kubernetes falls short for AI agents](https://generativeprogrammer.com/p/where-kubernetes-falls-short-for)
- Agent Substrate 的控制面、Worker、快照、沙箱和身份文档。 [架构](https://ate.dev/docs/concepts/architecture/) · [沙箱类型](https://ate.dev/docs/reference/sandbox-classes/) · [身份概览](https://ate.dev/docs/security/identity/) · [CNCF 项目页](https://www.cncf.io/projects/agent-substrate/)
- kagent 1.0 的运行时和会话文档。 [版本说明](https://kagent.dev/docs/kagent/latest/reference/release-notes/1.0/) · [挂起与恢复](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/suspend-and-resume/) · [身份与会话 API](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/identity/)
- OAuth 令牌交换标准与 Agent 出站策略实现。 [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html) · [凭证注入](https://ate.dev/docs/guides/egress-credential-injection/) · [agentgateway 内容防护](https://agentgateway.dev/docs/kubernetes/latest/documentation/llm/guardrails/overview/)
