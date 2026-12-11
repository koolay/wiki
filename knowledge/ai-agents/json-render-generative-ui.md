---
title: "json-render：用组件目录与流式 JSON 生成交互式 AI UI"
date: 2026-12-11
summary: "Vercel Labs 的 json-render 将模型输出编译成声明式 UI Spec，由宿主应用提供组件、状态和动作实现。本文拆解 Catalog、Registry、SpecStream 和安全边界，并给出 React 与 AI SDK 接入示例。"
status: published
tags:
  - ai-agents
  - generative-ui
  - react
  - streaming
  - schema-driven-ui
keywords:
  - json-render
  - JSON Render
  - Generative UI
  - 生成式界面
  - AI UI 生成
  - SpecStream
  - JSONL
  - JSON Patch
  - "Catalog / Registry / Spec"
  - Vercel AI SDK
  - "useUIStream"
applies_to:
  - "为 AI 助手生成内嵌卡片、表格和图表"
  - "按用户意图组织仪表盘、筛选器和动态表单"
  - "复用现有设计系统并控制模型可调用的界面动作"
source:
  - url: "https://github.com/vercel-labs/json-render"
    type: article
  - url: "https://json-render.dev/docs"
    type: article
  - url: "https://github.com/vercel-labs/json-render/releases/tag/v0.24.0"
    type: article
related:
  - "ai-agents/needle-local-tool-calling.md"
  - "design-principles/separation-of-concerns.md"
---

## 背景

同一个数据助手接到「看看本周营收」和「比较两个地区的退货率」时，前者适合指标卡和趋势图，后者适合并列表格和地区筛选器。固定页面可以让模型填数据，生成式 UI 进一步让模型按请求选择组件、布局、数据绑定和交互。Vercel Labs 的 json-render 用 JSON 表达这些选择，由宿主应用的代码渲染接口并执行动作。应用负责调用模型，可以使用 Vercel AI SDK，也可以直接接入已有的模型流。本文以 Apache-2.0 开源项目的 `v0.24.0` 为基准，示例使用 React。[项目仓库](https://github.com/vercel-labs/json-render) · [v0.24.0 发布说明](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0)

## 核心思想

### 从组件声明到屏幕

| 概念 | 职责 | React 中的入口 |
| --- | --- | --- |
| Schema | 定义 Spec 与 Catalog 的结构，例如节点如何引用子节点、事件放在哪一层 | `@json-render/react/schema`，或用 `defineSchema()` 自定义 |
| Catalog | 列出模型可以选择的组件、属性类型、插槽、事件、动作与说明 | `defineCatalog(schema, …)`，再用 `catalog.prompt()` 生成系统提示词 |
| Spec | 描述某个界面的实例，可由模型生成、手写、保存或回放 | `{ root, elements, state? }` |
| Registry | 将组件名映射到宿主实现，接收解析后的 `props`、`children`、`slots` 和 `emit` | `defineRegistry(catalog, …)` |
| Renderer | 从根节点遍历，求值状态和可见性，解析事件，调用 Registry 中的组件 | `JSONUIProvider` 提供状态及动作上下文，`Renderer` 渲染 Spec |

React Spec 的 `root` 是入口节点 ID，`elements` 是以 ID 为键的扁平映射。每个节点包含 `type`、`props` 和 `children`，叶子节点用 `children: []`。默认子节点用 ID 数组表达，命名插槽用节点级 `slots`。这种结构让增量生成能直接寻址 `/elements/summary/props/title`，也让多轮编辑保留未变节点的 ID。渲染归属由 Registry 确定，同一个 `Metric` 可在 Web 渲染成卡片，在移动端渲染成原生视图，前提是各端实现了兼容的 Catalog 和 Spec 语义。[Specs](https://json-render.dev/docs/specs) · [Catalog](https://json-render.dev/docs/catalog) · [Registry](https://json-render.dev/docs/registry)

### 状态与交互

- **绑定。** `{ "$state": "/filters/region" }` 从状态读取值，`$bindState` 为输入组件提供读写路径。自定义 React 组件可通过 `useBoundProp(props.value, bindings?.value)` 接上该路径。`spec.state` 可承载初始数据，但 React 的 `initialState` 用于初始化 Provider。持续合并流式状态或与宿主共享状态时，可接入受控 `StateStore` 并明确哪些路径由谁更新。[Data Binding](https://json-render.dev/docs/data-binding) · [React API](https://json-render.dev/docs/api/react)
- **展示逻辑。** `visible` 控制可见性。`repeat` 从状态数组重复渲染子模板，用 `$item` 读取当前项、`$index` 读取索引、`$bindItem` 写回当前项。`$cond` 和 `$template` 可表达条件值和字符串拼接，`$computed` 可调用宿主注册的计算函数。[Visibility](https://json-render.dev/docs/visibility) · [Computed Values](https://json-render.dev/docs/computed-values)
- **动作。** 组件 `emit("press")` 后，Renderer 读取节点级 `on.press`，解析动作参数并交给运行时。`setState` 等内置动作可更新本地界面，业务动作由宿主注册处理函数。`watch` 可在某个状态路径变化后动作，例如国家变更后刷新城市选项。对 React 而言，watch 在初次渲染时记录基线，后续按值或引用变化触发。业务动作参数即使通过表达式生成，处理函数也应校验求值后的实际参数。[Watchers](https://json-render.dev/docs/watchers) · [React API](https://json-render.dev/docs/api/react)

### 流式生成与聊天集成

SpecStream 把界面变化写成 JSONL，每行是一条采用 JSON Pointer 路径的 JSON Patch 操作。网络 chunk 可以在一行中间断开，解析器先缓存字符，再应用完整的补丁。根节点就绪后，Renderer 可先展示当前能解析的分支，随后补齐其他节点。底层接受 `add`、`replace`、`remove`、`move`、`copy` 和 `test`，对部分操作采用适配流式构建的行为，例如 `replace` 的目标可以尚未存在。保存补丁供回放时，要一起保存生成起点并保持顺序。流结束后再验证最终 Spec 的完整性。[Streaming](https://json-render.dev/docs/streaming) · [v0.24.0 补丁实现](https://github.com/vercel-labs/json-render/blob/v0.24.0/packages/core/src/types.ts)

| 模式 | 请求与渲染链路 | 适合的场景 |
| --- | --- | --- |
| Standalone | `catalog.prompt()` → `streamText()` → 文本流中的 JSONL → `useUIStream()` → `Renderer` | 仪表盘、表单、页面搭建器 |
| Inline | `catalog.prompt({ mode: "inline" })` → AI SDK 消息流 → `pipeJsonRender()` 将补丁转成 `data-spec` part → `useJsonRenderMessage()` | 聊天回答内嵌交互卡片，可与正文和工具调用同属一条消息 |

Inline 可以只返回文字。需要保留正文、工具和界面的出现顺序时，按 `message.parts` 顺序渲染，在第一条 `data-spec` 的位置挂载累计得到的 Spec，后续补丁继续更新同一个界面。聚合后的 `text` 和 `spec` 适合把一条消息统一排成「正文在上、界面在下」。官方 Chat 示例先由 `ToolLoopAgent` 获取天气、GitHub 或行情数据，再生成表格、图表等 UI，展示了数据获取和界面编排如何配合。[Generation Modes](https://json-render.dev/docs/generation-modes) · [AI SDK Integration](https://json-render.dev/docs/ai-sdk) · [官方 Chat 示例](https://github.com/vercel-labs/json-render/tree/v0.24.0/examples/chat)

## 实践要点

1. **先定义业务组件。** 从 `MetricCard`、`TimeSeriesChart`、`RegionSelect` 这类可复用组件开始，为属性写明范围、单位、无数据态和适用场景。用 `z.enum()` 限制图表类型或布局尺寸，为组件提供少量典型组合。Catalog 越大，系统提示词越长，相似组件也越难选择。已有设计系统可通过 Registry 复用，Web 项目也可参考 `@json-render/shadcn`。[Catalog](https://json-render.dev/docs/catalog) · [shadcn/ui 集成](https://json-render.dev/docs/api/shadcn)
2. **区分事实、布局和草稿。** 权威数据由后端或已授权工具查询，模型负责选择以何种界面呈现。把真实指标与用户草稿放到宿主管理的状态路径。多轮编辑时，React `useUIStream` 可通过 `send(prompt, { previousSpec })` 从上一份 Spec 开始，服务端需读请求中的 `currentSpec` 并给模型同一份基线。单独保留用户已改的字段，避免重新生成布局覆盖输入。[v0.24.0 `useUIStream` 实现](https://github.com/vercel-labs/json-render/blob/v0.24.0/packages/react/src/hooks.ts) · [Data Binding](https://json-render.dev/docs/data-binding)
3. **对最终 Spec 做两层验证。** `catalog.validate()` 检查 Spec 的 Catalog 合约，例如组件名与静态 props。`validateSpec()` 检查根节点、悬空的子节点或插槽引用、`repeat` 配置等问题。宿主应另外约束子树是否无环、组件组合是否符合业务规则，并在表达式求值后校验实际 props 和动作参数。表单输入校验可用于字段和表单级错误反馈。[v0.24.0 Catalog 校验实现](https://github.com/vercel-labs/json-render/blob/v0.24.0/packages/core/src/schema.ts) · [v0.24.0 Spec 校验实现](https://github.com/vercel-labs/json-render/blob/v0.24.0/packages/core/src/spec-validator.ts) · [表单 Validation](https://json-render.dev/docs/validation)
4. **为生成过程定义可见结果。** 流式预览优先显示可用的只读内容，最终 Spec 校验通过后再开放提交等业务动作。处理根节点缺失、生成超时、主动取消、请求被替换以及终态校验失败，保留上一份有效 Spec 或固定界面作为回退。用代表性请求和固定补丁回放，测量首个可见组件耗时、最终 Spec 合格率、绑定正确率与任务完成率。对保存的 Spec 附带 Catalog 版本，组件改名或属性变更时明确兼容期与迁移规则。[Streaming](https://json-render.dev/docs/streaming) · [Devtools](https://json-render.dev/docs/devtools)

## 代码示例

在已有的 Next.js React 应用中安装 `npm install @json-render/core@0.24.0 @json-render/react@0.24.0 zod@4 ai@6`。该版本的 React 渲染器支持 React 18 和 19，示例用 React 19。`AI_MODEL` 设为 AI SDK 能解析的模型 ID，使用 Gateway 字符串 ID 时配置相应的 `AI_GATEWAY_API_KEY`。该预览由宿主提供初始状态，按钮更新本地 `/showDetails` 来展开说明。[v0.24.0 发布说明](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0)

**`lib/catalog.ts`**

```ts
import { defineCatalog } from "@json-render/core";
import { schema } from "@json-render/react/schema";
import { z } from "zod";

export const catalog = defineCatalog(schema, {
  components: {
    Panel: {
      props: z.object({ title: z.string() }),
      slots: ["default"],
      description: "Groups a short report and its controls",
    },
    Text: { props: z.object({ content: z.string() }) },
    Button: {
      props: z.object({ label: z.string() }),
      events: ["press"],
    },
  },
  actions: {},
});
```

**`app/api/generate/route.ts`**

```ts
import { streamText } from "ai";
import { z } from "zod";
import { catalog } from "../../../lib/catalog";

const requestSchema = z.object({ prompt: z.string().trim().min(1).max(2000) });

export async function POST(req: Request) {
  const input = requestSchema.safeParse(await req.json().catch(() => null));
  if (!input.success) return new Response("Invalid prompt", { status: 400 });

  const model = process.env.AI_MODEL;
  if (!model) return new Response("AI model is not configured", { status: 503 });

  return streamText({
    model,
    system: catalog.prompt({
      customRules: [
        "Use Panel as the root. The host initializes /showDetails to false.",
        "Only use setState to write a boolean to /showDetails on Button press.",
      ],
    }),
    prompt: input.data.prompt,
    abortSignal: req.signal,
  }).toTextStreamResponse();
}
```

**`app/page.tsx`**

```tsx
"use client";

import { defineRegistry, JSONUIProvider, Renderer, useUIStream } from "@json-render/react";
import { catalog } from "../lib/catalog";

const { registry } = defineRegistry(catalog, {
  components: {
    Panel: ({ props, children }) => (
      <section><h2>{props.title}</h2>{children}</section>
    ),
    Text: ({ props }) => <p>{props.content}</p>,
    Button: ({ props, emit, loading }) => (
      <button type="button" disabled={loading} onClick={() => emit("press")}>
        {props.label}
      </button>
    ),
  },
});

export default function Page() {
  const { spec, isStreaming, error, send } = useUIStream({ api: "/api/generate" });

  return (
    <main>
      <button type="button" disabled={isStreaming} onClick={() => void send(
        "生成一张周报预览卡片，写明是演示数据，并用按钮展开说明。",
      )}>
        生成周报卡片
      </button>
      {isStreaming && <p role="status">正在生成</p>}
      {error && <p role="alert">生成失败，请重试。</p>}
      <JSONUIProvider registry={registry} initialState={{ showDetails: false }}>
        <Renderer spec={spec} registry={registry} loading={isStreaming} />
      </JSONUIProvider>
    </main>
  );
}
```

以下是符合该 Catalog 的一组响应。即使没有模型凭据，也可以把这四行传给 `compileSpecStream<Spec>(jsonl)`，用 `catalog.validate(spec)` 和 `validateSpec(spec)` 检查，再将 Spec 交给示例中的 Provider 和 Renderer。此示例展示协议和接线，接入真实业务时应在送入运行时前检查补丁和预览能力，并在接受终态前实施前述校验。[Quick Start](https://json-render.dev/docs/quick-start) · [Core API](https://json-render.dev/docs/api/core)

```jsonl
{"op":"add","path":"/root","value":"report"}
{"op":"add","path":"/elements/report","value":{"type":"Panel","props":{"title":"周报预览"},"children":["show","details"]}}
{"op":"add","path":"/elements/show","value":{"type":"Button","props":{"label":"查看说明"},"children":[],"on":{"press":{"action":"setState","params":{"statePath":"/showDetails","value":true}}}}}
{"op":"add","path":"/elements/details","value":{"type":"Text","props":{"content":"这是演示数据，实际指标由业务系统提供。"},"children":[],"visible":{"$state":"/showDetails","eq":true}}}
```

## 权衡与反模式

- **提示词约束与运行时约束。** `catalog.prompt()` 为模型提供输出约定，文本流仍可能包含未知组件、缺失节点和不合理的绑定。应用应限制补丁数量、深度、节点数、重复项及可写路径，并为可用的标题、链接、图片源等属性定义规则。`catalog.jsonSchema()` 可用于支持结构化输出的模型，严格模式对 `elements` 这类动态键映射存在表达限制，采用前应验证模型 API 和所用结构是否兼容。[Catalog](https://json-render.dev/docs/catalog) · [v0.24.0 JSON Schema 选项](https://github.com/vercel-labs/json-render/blob/v0.24.0/packages/core/src/schema.ts)
- **UI 动作与业务权限。** `visible`、按钮禁用与确认弹窗用于界面交互，后端负责根据当前用户、租户、资源和状态重新授权。让业务 handler 接受窄参数并调用指定 API，高影响写入用宿主控制的确认、幂等键和审计。`watch` 会在状态变化时自动触发，宜用于本地联动或只读刷新。对生成区域限制可读写状态，凭据和内部授权字段留在服务端。[Watchers](https://json-render.dev/docs/watchers) · [v0.24.0 React 动作实现](https://github.com/vercel-labs/json-render/blob/v0.24.0/packages/react/src/contexts/actions.tsx)
- **生成成本与适用场景。** 聊天中的图表、不同查询组合成的仪表盘和临时筛选器，通常值得按需编排。流程固定、需要严格布局或交互规则的界面可采用固定组件，由模型提取筛选参数或生成解读。输出目标也影响选型，Web、移动端、邮件、PDF、终端和聊天卡片有各自的组件能力。`v0.24.0` 还提供 `evaluateStaticSpec` 与多个 `/server` 入口，适合用已知状态生成静态视图；客户端交互仍由目标运行时处理。[Renderers](https://json-render.dev/docs/renderers) · [v0.24.0 发布说明](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0)

## 参考

- [GitHub 仓库](https://github.com/vercel-labs/json-render) · [Playground](https://json-render.dev/playground) · [官方示例](https://json-render.dev/examples)
- [Schema](https://json-render.dev/docs/schemas) · [Spec](https://json-render.dev/docs/specs) · [Catalog](https://json-render.dev/docs/catalog) · [Registry](https://json-render.dev/docs/registry)
- [SpecStream](https://json-render.dev/docs/streaming) · [AI SDK 集成](https://json-render.dev/docs/ai-sdk) · [RFC 6902 JSON Patch](https://www.rfc-editor.org/rfc/rfc6902)
- [v0.24.0 源码](https://github.com/vercel-labs/json-render/tree/v0.24.0) · [React API](https://json-render.dev/docs/api/react) · [Core API](https://json-render.dev/docs/api/core)
