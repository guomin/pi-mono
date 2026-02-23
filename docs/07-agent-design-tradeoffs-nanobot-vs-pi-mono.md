# Agent 设计取舍对比：nanobot vs pi-mono（参考笔记）

> 来源：<https://zhuanlan.zhihu.com/p/2007047649933693864>
>
> 整理日期：2026-02-23
>
> 说明：本文是对原文的“摘要/提炼”，用于在本仓库内留作设计参考；不复刻原文段落与代码。

## 一句话摘要

这篇文章用两个真实项目做对比，核心结论可以压缩成一句话：

- **你的用户在不在屏幕前**，决定了 agent loop 的“交互语义”（是否需要可打断、是否需要流式、是否需要内置安全刹车/反思提示）。

在“用户在线盯着 UI 的交互式场景”里，pi-mono 的设计更偏向：**可流式观测、可插话打断、同一份历史同时服务 UI 与 LLM**。
在“异步/无人值守场景”里，nanobot 的设计更偏向：**最小 ReAct 循环 + 明确的迭代上限 + 反思提示 + 内置记忆与安全护栏**。

## 1) Agent Loop：单层 ReAct vs 双层（steering + follow-up）

### nanobot：单层循环（ReAct + 反思提示）

- 控制流直观：用户消息 → 调 LLM → 若有 tool calls 则执行 → 回灌 tool results → 再调 LLM…直至没有 tool call。
- 通常会设置 `max_iterations` 之类的上限作为刹车。
- 工具执行之后注入“反思提示”（reflect prompt），促使模型停一下评估现状，避免机械式连续调工具。

这种循环在**异步/消息机器人**（Telegram/Slack 等）里非常“划算”：实现简单、调试方便、行为确定。

### pi-mono：双层循环区分两类用户消息

文章把 pi-mono 的 loop 抽象为两层：

- **Steering（打断/纠偏）**：agent 正在执行工具时到达的用户输入。
  - 语义是“现在方向不对/有新要求，别再执行剩余工具调用了”。
  - 典型实现点：每执行完一个工具，就检查是否有待处理 steering 消息；如有则标记剩余 tool call 为跳过，并尽快回到 LLM。
- **Follow-up（追加）**：agent 即将停止时到达的用户输入。
  - 语义是“这一轮先收尾，再开始新一轮”。

在 pi-mono 里，“两层循环”不是为了复杂而复杂，而是为了把两种语义写进控制流里，避免用一堆 flag 把状态缠成意大利面。

**在本仓库的代码锚点：**

- `packages/agent/src/agent-loop.ts`：loop 的核心实现（steering / follow-up 相关的队列与检查点）。
- 同主题的仓库文档：`docs/03-agent-loop.md`。

## 2) 消息模型：直接使用 LLM 消息 vs “应用消息”与“LLM 消息”分层

### nanobot：消息即 LLM 消息

- 消息结构直接使用 provider/LLM 侧能理解的格式（OpenAI 风格角色与 tool message）。
- 优点：少一层抽象，序列化/调试简单。
- 代价：当 UI 需要额外状态（附件元数据、artifact 状态、操作记录等）时，会逼迫你：
  - 要么把 UI 信息也塞给 LLM（浪费 token、可能干扰推理、甚至触发格式不兼容），
  - 要么 UI 自己从 toolCall/toolResult 里“反推”状态（实现复杂、恢复成本高）。

### pi-mono：`AgentMessage[]` →（可选）`transformContext` →（必选）`convertToLlm` → `Message[]`

文章强调 pi-mono 的一个关键边界：

- 内部长期持有的是 **`AgentMessage[]`**（可以含 UI 专用消息/自定义消息）。
- 调 LLM 前：
  - 可选 **`transformContext(messages)`**：在“应用消息层”裁剪/注入（仍保留自定义类型的表达能力）。
  - 必选 **`convertToLlm(messages)`**：把消息转换/过滤成 **LLM 能理解的 `Message[]` 子集**。

这使得“同一份历史”可以同时服务两个消费者：

- **UI**：需要完整的消息记录来恢复界面状态（例如 artifact、附件、操作轨迹）。
- **LLM**：只需要能推理所需的最小子集（user/assistant/toolResult）。

**在本仓库的代码锚点：**

- `packages/agent/src/agent-loop.ts`：调用 LLM 前的边界流程。
- `packages/agent/src/types.ts`（或相邻类型定义）：`AgentMessage` / `Message` 相关类型。
- `docs/03-agent-loop.md` 里也有“LLM 边界”小节。

## 3) Streaming：体验优化 vs 额外复杂度

文章把 streaming 的取舍归因到“用户是否在屏幕前”：

- 用户在线：
  - streaming 能显著提升可感知速度；
  - 也为“打断/纠偏”提供更好的交互窗口（你能看到它正在往哪里走）。
- 用户不在线：
  - streaming 价值小，反而会把实现复杂度带进一个不需要的场景。

pi-mono 以事件流为中心组织 assistant 响应（text/toolcall/thinking/usage/stop），这在交互 UI 和 TUI 里都很自然。

## 4) 记忆与安全：SDK 是否应该“自带政策”

文章的对比点还包括：

- nanobot 更倾向在框架内置“长期助手”能力（例如记忆文件、历史、危险命令过滤、迭代上限等）。
- pi-mono 更倾向把这些策略交给宿主应用（SDK 提供扩展点，但不替宿主做决定）。

这不是“谁更好”，而是产品定位不同：

- **做一个立即可用的个人助手**，内置记忆/安全很有价值。
- **做一个可被不同宿主复用的 agent runtime**，内置策略可能反而变成限制。

从 pi-mono 的视角看，这些能力通常可以用现有扩展点构建：

- 记忆：通过 `transformContext` 注入“长期记忆摘要/检索结果”。
- 安全：在工具层做策略校验，或在宿主层为特定工具加许可流程。
- 迭代上限：在宿主配置或 loop config 层加 guard（适配无人值守模式）。

## 5) 对 pi-mono 的可复用启发（落到“我们可以怎么用”）

把文章观点转化成对本仓库的行动项，最实用的是这些：

- 如果要支持“无人值守/批处理”场景：
  - 考虑引入 **可配置的迭代上限**（或预算上限：tool call 数、token、wall time）。
  - 评估“反思提示”的价值：它更像一种“无人纠偏时的软护栏”。
- 如果要增强 UI 会话恢复：
  - 优先用 `AgentMessage` 承载 UI 专用状态，再在 `convertToLlm` 里过滤，避免把 UI 噪音推给 LLM。
- 如果要做“记忆系统”：
  - 尽量放在宿主层或 `transformContext` 里，以“可插拔”的方式存在；不要把持久化策略写死在 agent-core。

## 6) 一套简单的决策问题（写 agent 前先自问）

- 用户是否实时在线？
- 是否需要“执行中打断/纠偏”？是否需要“刚结束时追加”？两者是否要区分语义？
- UI 是否需要会话恢复？是否需要在历史里存 UI 专用信息？
- 你的“消息历史”会被哪些消费者读取（LLM、UI、日志、回放/评估）？它们需要的是同一份数据，还是不同投影？
- 是否需要内置 guard（迭代上限/预算/危险操作策略），还是可以依赖人类在环？

## 相关仓库文档入口

- `docs/03-agent-loop.md`：agent loop 与 LLM 边界
- `docs/04-sessions.md`：session JSONL/tree、compaction、/tree 与 /fork
- `docs/06-glossary.md`：术语对齐（AgentMessage / Message / tool call 等）
