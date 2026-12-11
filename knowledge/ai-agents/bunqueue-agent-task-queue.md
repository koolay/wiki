---
title: "bunqueue：为 AI Agent 提供持久化任务队列与工作流"
date: 2026-12-11
summary: "bunqueue 是面向 Bun 的任务队列与工作流引擎。本文拆解 Agent 任务的投递、租约、重试、死信、人工审批、MCP 和模型限流，并给出 SQLite 队列和跨进程恢复审批的可运行示例。"
status: published
tags:
  - ai-agents
  - task-queue
  - durable-execution
  - bun
  - mcp
keywords:
  - bunqueue
  - agent task queue
  - job queue
  - Agent 任务队列
  - SQLite WAL
  - PostgreSQL multi-broker
  - workflow engine
  - saga
  - DLQ
  - idempotency
  - human approval
  - token rate limiting
applies_to:
  - "将 Agent 的耗时工作移出 HTTP 请求并后台执行"
  - "为模型调用和工具执行配置限流、重试、进度与死信处理"
  - "让多步 Agent 在进程重启后恢复并等待人工审批"
  - "为 Agent 开放受控的 MCP 任务调度和观察入口"
source:
  - url: "https://github.com/egeominotti/bunqueue"
    type: article
  - url: "https://bunqueue.dev/guide/ai-gpu-queues/"
    type: article
  - url: "https://bunqueue.dev/guide/workflow/"
    type: article
related:
  - "ai-agents/loop-engineering.md"
  - "ai-agents/kubernetes-agent-substrate.md"
  - "ai-agents/needle-local-tool-calling.md"
---

## 背景

用户提交一份长文档，让 Agent 提取要点、核对信息并生成报告。模型请求可能遇到限流，用户可能刷新页面，Worker 也可能在处理期间被重启。把这段工作留在 HTTP 请求里，应用就得同时解决运行状态、失败恢复和前端重连。任务队列让入口先保存任务并返回 ID，由 Worker 按并发和限速规则领取。需要等多个步骤、处理外部副作用或等待人工审核时，再用持久化工作流保存执行进度。

bunqueue 是一个 MIT 许可的 Bun 任务队列，提供内存或 SQLite 单节点引擎、PostgreSQL 多 broker、BullMQ 风格的 SDK、定时调度、工作流和 MCP。模型、提示词、工具实现以及权限策略由应用提供。本文的示例固定在 npm 可安装的 `2.9.27`，并参考 GitHub `v2.9.28` 源码。后者换用了内置 MessagePack 编解码器，调整了 SQLite 与 PostgreSQL 的存储版本。升级时应核对发布说明与现有数据库迁移方案。[项目仓库](https://github.com/egeominotti/bunqueue) · [v2.9.27](https://github.com/egeominotti/bunqueue/releases/tag/v2.9.27) · [v2.9.28](https://github.com/egeominotti/bunqueue/releases/tag/v2.9.28)

## 核心思想

### 从提交到完成

```text
用户 / API / Agent / Cron
           │ 提交任务并取得 jobId
           ▼
        Queue ── 领取任务与租约 ──▶ Worker ──▶ 模型 / 工具 / 业务 API
           ▲                          │
           └──── ACK、结果、进度，或失败回报 ────┘
                         │
                   延迟重试或死信
```

`Queue.add(name, data, options)` 提交一项工作，`Worker` 为固定队列注册处理函数。任务可能先等待、延迟或等待子任务，领取后进入 `active`。处理函数成功返回后，Worker 确认完成并记录结果。异常按 `attempts` 和退避策略重试，达到终止条件后通常进入死信队列（DLQ），具体也受 `removeOnFail` 等保留选项影响。`QueueEvents` 和查询 API 用于观察状态，Cron 则把周期触发转换为新任务。消费者处理花多久与生产者是否仍在线相互独立。[Job Lifecycle](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/features/job-lifecycle.md) · [Cron](https://bunqueue.dev/guide/cron/)

领取任务后，Worker 依赖锁、租约和心跳维持处理权。Worker 退出、丢失租约或触发超时后，任务可能被其他 Worker 重新领取。租约令牌约束旧执行者的 ACK 或 FAIL 提交。典型的重复窗口是外部 API 已成功，但 Worker 在队列收到完成确认前崩溃。因此应用应按 **至少一次执行** 设计。用稳定业务操作 ID 在下游做幂等，并能查询「请求可能已成功」的状态。`jobId` 主要解决队列侧重复投递，在 bunqueue 中终态 ID 可以被复用，长期去重记录应放在业务存储。[Worker 可靠性](https://bunqueue.dev/guide/worker/reliability/) · [入队幂等](https://bunqueue.dev/guide/queue/deduplication/) · [Job Lifecycle](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/features/job-lifecycle.md)

### 选择运行拓扑和编排原语

| 拓扑 | 执行和持久化 | 适用范围 |
| --- | --- | --- |
| Embedded 内存 | Queue 和 Worker 在同一个 Bun 进程，默认以内存保存任务 | 开发、测试、可丢弃的调度 |
| Embedded SQLite | 相同进程使用 `dataPath`，内存优先队列处理热路径，SQLite WAL 保存状态 | 单进程 Agent 服务、桌面或边缘任务 |
| 独立 SQLite broker | 一个 broker 持有数据库，客户端经 TCP 或 HTTP 访问，Worker 可单独扩缩容 | 多进程或多语言接入，队列持久化集中在单个节点 |
| PostgreSQL 多 broker | PostgreSQL 事务负责入队与领取，使用 `FOR UPDATE SKIP LOCKED`、数据库时钟和带令牌的租约协调多个 broker | broker 多副本与故障接管，数据库单独承担 HA 和备份 |

SQLite 的默认写入会先进入缓冲区。在持久化模式中，关键入队操作设置 `durable: true`，可在返回前提交 SQLite，规避 bunqueue 进程崩溃时尚未刷入数据库的窗口。SQLite 的 `synchronous=NORMAL`、主机掉电、磁盘损坏和备份恢复是不同故障层级。活跃的 SQLite 文件只交给一个 owner，跨进程共享队列应通过 broker；PostgreSQL 模式则让多个 broker 共享数据库中的任务、租约和协调状态。独立服务默认 TCP `6789`、HTTP `6790`。Bun 进程可用 `bunqueue/client`，其他运行时可用 Node.js 或 Deno 的 `bunqueue-client` 以及 Python、Go、Rust SDK，具体能力以各语言的矩阵为准。[架构](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/architecture.md) · [部署](https://bunqueue.dev/guide/deployment/) · [SDK](https://bunqueue.dev/guide/sdks/) · [PostgreSQL 多 broker](https://bunqueue.dev/examples/postgres-multibroker/)

| 原语 | 能持久化或协调什么 | Agent 场景 |
| --- | --- | --- |
| `Queue` + `Worker` | 独立任务、重试、限流及结果 | 一次分类、一次向量化、一次文档提取 |
| `FlowProducer` | 父子任务依赖、子任务结果和失败传播规则 | 多份文档并行提取，父任务汇总子任务结果 |
| `Workflow` + `Engine` | 步骤结果、分支、循环、暂停、信号及 Saga 补偿 | 多轮代理、人工审核、跨外部系统的可恢复操作 |

把一轮模型推理或一次工具调用作为一个独立 checkpoint。模型步骤记录结构化意图，宿主步骤校验工具名、参数、当前资源与授权后执行。`.waitFor()` 将执行停在持久化的 `waiting` 状态，释放 Worker 槽位；审批服务写入对应信号后继续。Saga 为已产生的可逆副作用提供 `compensate` 处理函数，按工作流约定回退，补偿失败也需要单独处置。已提交的步骤结果用于恢复，崩溃时尚未提交的步骤仍可能重放。官方还提供 `bunqueue/agents`，可用独立 SQLite journal 保存 Provider session ID、进度和外部操作结果，通过 `runAgentEffect` 处理结果不确定的调用。应用负责向 Provider 恢复会话、传递取消，以及对不确定的副作用做查询与对账。[FlowProducer](https://bunqueue.dev/guide/flow/) · [Workflow Engine](https://bunqueue.dev/guide/workflow/) · [Durable AI Agents](https://bunqueue.dev/guide/workflow/ai-agents/) · [Agent SDK 集成源码说明](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/features/agent-integrations.md)

## 实践要点

1. **建立业务任务契约。** 提交时绑定 `tenantId`、`requestId`、任务类型、输入制品引用和版本。创建业务任务、通过 outbox 发布队列任务、处理 `jobId` 回写是不同环节，避免业务记录成功但队列未接收的空档。敏感文档、上下文和大型结果放在受控存储中，由任务传递引用。客户端通过自己的任务 API 取状态和结果，访问前校验归属。将用户可见状态、审批与审计保留在业务存储，独立于队列的清理和结果保留策略。[Queue API](https://bunqueue.dev/guide/queue/) · [Job Lifecycle](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/features/job-lifecycle.md)
2. **限制模型负载和重试。** Worker `concurrency` 限制单进程同时执行量，队列级限制管理总并发或总速率，Job Group 可为租户设置分组额度。为模型任务估算输入与输出 token，在 `queue.setGlobalRateLimitAsync(maxTokens, 60_000)` 下用 `weight` 计入预算。它是按估算值准入，仍需记录真实用量，并处理 `429` 与服务商独立的 RPM、TPM 上限。超出整个桶额度的任务可在桶恢复后独占执行，硬上限应在入口另行校验。暂态故障才重试，永久失败直接终止，DLQ 重放前判断副作用和现行权限。[AI、LLM 与 GPU 队列](https://bunqueue.dev/guide/ai-gpu-queues/) · [Rate Limiting](https://bunqueue.dev/guide/rate-limiting/) · [DLQ](https://bunqueue.dev/guide/dlq/)
3. **让路由与实时输出各有契约。** 根据模型、GPU 或区域标注任务和 Worker。Worker 声明的 `tags` 必须全部包含在任务标签中。备用池用 `minWaitMs` 和 `minWaiting` 在等待时间、积压数量达到条件时领取任务。Worker 用 `job.stream()` 发送进度或 token，服务端可通过 `/jobs/:id/stream` 提供 SSE 并按序号有限回放。区分流式预览和完成结果，客户端重连按游标去重，遇到回放缺口时重新读取业务状态。一次重试可能产生新的模型输出，应用需要标明执行尝试并定义前端是否重置预览。[AI、LLM 与 GPU 队列](https://bunqueue.dev/guide/ai-gpu-queues/) · [Job Streaming](https://bunqueue.dev/guide/streaming/)
4. **分开 Agent 管理队列和 Agent 执行任务。** `bunqueue-mcp` 可通过 stdio 或 Streamable HTTP 提供提交、查询、调度、DLQ 和运维操作。默认 embedded MCP 使用自己的进程内队列，要与业务 Worker 共用任务池，配置 `BUNQUEUE_MODE=tcp` 和目标 broker。应用可以给 Agent 一个只允许提交指定任务、读取本人状态的工具入口。共享运维接入按需选择 `BUNQUEUE_MCP_TOOLSETS`、启用 `BUNQUEUE_MCP_CONFIRM=destructive` 并使用独立授权和审批；HTTP handler 由 MCP 进程负责消费和调用 URL，配置权应留给可信操作者。已有业务执行器可继续用 Worker。[MCP Server](https://bunqueue.dev/guide/mcp/) · [安全配置](https://bunqueue.dev/security/)
5. **验证恢复路径。** 冒烟测试应覆盖入队后进程退出、处理期间断连、外部 API 成功后 ACK 失败、重复审批、DLQ 重放和迁移期间旧版本任务恢复。工作流用 `engine.start` 的 `idempotencyKey` 去重启动请求，用稳定的 `ctx.idempotencyKey` 标识某个外部步骤，向下游传递 `ctx.signal` 并用超时约束请求。工作流定义升级时保留正在执行的旧 revision。运行时观察等待时长、队列深度、stalled 数量、重试与死信、租约和存储健康、模型限流以及审批等待时长。[Workflow Durability](https://bunqueue.dev/guide/workflow/durability/) · [Monitoring](https://bunqueue.dev/guide/monitoring/) · [部署](https://bunqueue.dev/guide/deployment/)

## 代码示例

在单独目录使用 Bun 1.4 或以上版本，执行 `bun add bunqueue@2.9.27`。两个示例使用各自的 SQLite 文件和本地数据，可直接试用。

### 任务队列里的模型步骤

下面用字符串处理模拟文档分析，并在第一次尝试注入临时失败。真实 HTTP 接口通常提交后立即返回 `job.id`，示例等待完成以便在命令行观察自动重试和最终结果。保存为 `agent-job.ts` 后运行 `bun agent-job.ts`。

```ts
import { Queue, Worker, shutdownManager } from 'bunqueue/client';

type Task = { requestId: string; text: string };

const storage = { embedded: true, dataPath: './agent-jobs.sqlite' };
const queue = new Queue<Task>('agent-analysis', storage);
const worker = new Worker<Task>('agent-analysis', async (job) => {
  console.log('attempt', (job.attemptsMade ?? 0) + 1);
  if (!job.attemptsMade) throw new Error('Simulated temporary model failure');

  const summary = job.data.text.split('。')[0] ?? '';
  await job.stream({ phase: 'summarized' }, { event: 'progress' });
  return { requestId: job.data.requestId, summary };
}, { ...storage, concurrency: 2 });

worker.on('error', (error) => console.error(error));

try {
  const requestId = 'report-42';
  const job = await queue.add('summarize', {
    requestId,
    text: '本周完成季度对账。下周开始复核。',
  }, {
    jobId: requestId,
    durable: true,
    attempts: 3,
    backoff: { type: 'exponential', delay: 100 },
  });

  const result = await job.waitUntilFinished(undefined, 10_000);
  const replay = await queue.getJobStream(job.id, { afterSeq: 0 });
  console.log('result', result, 'stream', replay);
} finally {
  await worker.close();
  await queue.close();
  shutdownManager();
}
```

### 可跨重启的人工审批

下面模拟报告发布流程。第一个进程保存草稿并等到 `waiting`，然后退出。第二次启动用原 `runId` 提交审批信号，从已保存的草稿继续。这里的批准发生在本地命令行，真实服务应让经授权的人或服务提交该信号，并核对审批对应的草稿版本。示例最终仅返回批准的草稿，没有对外发布操作。[Workflow Quick Start](https://bunqueue.dev/guide/workflow/quickstart/) · [Human Approval Gates](https://bunqueue.dev/guide/workflow/approval/)

```ts
import { shutdownManager } from 'bunqueue/client';
import { Engine, NonRetryableError, Workflow } from 'bunqueue/workflow';

const review = new Workflow<{ requestId: string }>('review-report', { revision: 1 })
  .step('draft', async ({ input }) => {
    return { text: `报告 ${input.requestId}：本周完成季度对账。` };
  })
  .waitFor('reviewed', { timeout: 3_600_000 })
  .step('finalize', async ({ steps, signals }) => {
    if (signals.reviewed !== 'approved') throw new NonRetryableError('Review rejected');
    return steps.draft;
  });

const [command, value] = Bun.argv.slice(2);
if (!value || !['start', 'approve', 'reject'].includes(command ?? '')) {
  throw new Error('Use start <requestId>, approve <runId>, or reject <runId>');
}

const engine = new Engine({ embedded: true, dataPath: './agent-review.sqlite', autoStart: false });
engine.register(review);

try {
  await engine.ready();
  await engine.recover();

  if (command === 'start') {
    const run = await engine.start('review-report', { requestId: value }, {
      idempotencyKey: `review:${value}`,
    });
    let state = (await engine.getExecutionAsync(run.id))?.state;
    for (let checks = 0; checks < 200 && state === 'running'; checks += 1) {
      await Bun.sleep(25);
      state = (await engine.getExecutionAsync(run.id))?.state;
    }
    if (state !== 'waiting') throw new Error(`Expected waiting, got ${state}`);
    console.log(run.id);
  } else {
    await engine.signal(value, 'reviewed', command === 'approve' ? 'approved' : 'rejected');
    const result = await engine.waitForCompletion(value, { timeoutMs: 10_000 });
    console.log(result.state, result.steps.finalize?.result ?? result.failureReason);
  }
} finally {
  await engine.close();
  shutdownManager();
}
```

保存为 `agent-review.ts`。先运行 `bun agent-review.ts start report-42`，拿到 ID 后运行 `bun agent-review.ts approve <runId>`，可看到 `completed` 和第一步保存的草稿。也可以用新请求 ID 创建另一条执行，使用 `reject <runId>` 验证拒绝路径。

### 从 Agent 通过 MCP 提交任务

本地演练时，从已安装 `bunqueue@2.9.27` 的目录启动 `bun run bunqueue start --host 127.0.0.1 --data-path ./agent-broker.sqlite`。让业务 Worker 使用 `{ embedded: false, connection: { host: '127.0.0.1', port: 6789 } }` 连接同一个 broker，并持续等待任务。给 MCP 进程安装可选依赖 `bun add @modelcontextprotocol/sdk`，在该目录运行下面的命令。正式部署可通过 `BUNQUEUE_TOKEN` 配置 broker 认证，并在宿主工具层限制队列、任务类型和租户范围。[MCP Server](https://bunqueue.dev/guide/mcp/) · [部署](https://bunqueue.dev/guide/deployment/)

```bash
BUNQUEUE_MODE=tcp BUNQUEUE_HOST=127.0.0.1 BUNQUEUE_PORT=6789 \
  BUNQUEUE_MCP_TOOLSETS=jobs bun run bunqueue-mcp
```

MCP 客户端通过 stdio 连接该进程。它可以调用 `bunqueue_add_job`，传入 `queue: "agent-analysis"`、`name: "summarize"`、`data` 和可选的 `jobId`、`durable`、`attempts`。拿到实际返回的 ID 后，用 `bunqueue_observe_job` 读取 `state`、`terminal`、`resultAvailable` 等字段；`timeoutMs: 0` 可取当前快照。`jobs` 是一个工具组，适合控制暴露面。应用级授权还应约束 Agent 能写入和读取哪些任务。[MCP 工具实现](https://github.com/egeominotti/bunqueue/blob/v2.9.28/src/mcp/tools/jobTools.ts) · [观察工具实现](https://github.com/egeominotti/bunqueue/blob/v2.9.28/src/mcp/tools/observationTools.ts)

## 权衡与反模式

- **把消费者故障和副作用故障分开。** 心跳、租约与重试可以恢复任务。在「外部写入成功、结果未记录」时，继续调用需基于下游幂等和业务状态核对。确定性副作用 ID 对整个业务步骤保持一致。工作流持久化应保护数据留存与审批边界，补偿只覆盖已经建模且可撤销的操作。[Workflow Durability](https://bunqueue.dev/guide/workflow/durability/) · [Saga Rollback](https://bunqueue.dev/guide/workflow/rollback/)
- **让队列管理权限匹配工作职责。** 业务 Agent 通常只需提交固定任务或读取指定租户的结果。暂停队列、重放死信、管理 Webhook 和发送审批信号各自有不同影响，授权范围应分别收敛。MCP 确认保护的是配置中的特定工具调用，业务侧仍需验证身份、任务归属和批准内容。敏感数据应避免进入 payload、进度流、日志或审计摘要。[MCP Server](https://bunqueue.dev/guide/mcp/) · [安全配置](https://bunqueue.dev/security/)
- **按目标故障域选型。** 单写入者的 SQLite 简化部署，主机或卷故障后的恢复取决于备份与恢复流程。PostgreSQL 多 broker 解决 broker 冗余和协调，同时引入数据库、连接池、迁移和容量运维。已有 BullMQ/Redis 体系时，可按实际使用的 API、SDK 行为和故障演练评估迁移。看基准时区分内存批量入队、SQLite 持久化、TCP 往返和 Worker 端到端处理。模型任务更容易受上游并发额度、供应商延迟和 token 成本影响，压测用代表性 payload 与失败率。[部署](https://bunqueue.dev/guide/deployment/) · [SQLite S3 备份](https://bunqueue.dev/guide/backup/) · [基准与方法](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/features/benchmarks.md)

## 参考

- [GitHub 仓库](https://github.com/egeominotti/bunqueue) · [核心架构](https://github.com/egeominotti/bunqueue/blob/v2.9.28/docs/architecture.md) · [v2.9.28 变更细节](https://bunqueue.dev/blog/bunqueue-v2-9-28/)
- [Quick Start](https://bunqueue.dev/guide/quickstart/) · [Queue](https://bunqueue.dev/guide/queue/) · [Worker](https://bunqueue.dev/guide/worker/) · [FlowProducer](https://bunqueue.dev/guide/flow/)
- [AI、LLM 与 GPU 队列](https://bunqueue.dev/guide/ai-gpu-queues/) · [Workflow Engine](https://bunqueue.dev/guide/workflow/) · [Agent SDK 集成](https://bunqueue.dev/guide/workflow/agent-sdks/) · [MCP Server](https://bunqueue.dev/guide/mcp/)
