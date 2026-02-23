# 03 — Agent loop（消息/事件流与 LLM 边界）

这部分描述 `pi-agent-core` 的核心约束：**Agent 内部一直用 `AgentMessage[]`，只在调用 LLM 前转换**。

术语对齐与快速查阅：见 [06-glossary.md](06-glossary.md)。

## 为什么要区分 AgentMessage 与 LLM Message？

- `AgentMessage` 可以承载 UI/应用自定义消息类型（例如带附件、系统通知等）
- 但 LLM provider 通常只接受有限 role（典型为 `user` / `assistant` / `toolResult`）

因此必须在 LLM 边界进行过滤/转换。

## 关键链路（实现级）

核心实现文件：
- `packages/agent/src/agent-loop.ts`

在 `streamAssistantResponse()` 中：

1. （可选）`transformContext(messages)`：`AgentMessage[] → AgentMessage[]`
   - 用于裁剪、注入上下文、压缩等
2. （必选）`convertToLlm(messages)`：`AgentMessage[] → Message[]`
   - 过滤掉 UI-only / custom roles，转换成 provider 可接受结构
3. 调用 `pi-ai` 的 stream（默认 `streamSimple`），把 stream event 转成 `AgentEvent` 的 `message_update`

## 事件流对 UI 的意义

`AgentEvent` 事件序列（简化）：

- `agent_start`
- `turn_start`
- `message_start` / `message_end`（user）
- `message_start`（assistant partial）
- `message_update`（text/toolcall/thinking 的 delta）× N
- `message_end`（assistant final）
- （如果有 tool call）
  - `tool_execution_start` → `tool_execution_update`* → `tool_execution_end`
  - toolResult message start/end
  - 然后进入下一 turn
- `turn_end`
- `agent_end`

更详细的说明可对照：
- `packages/agent/README.md`

## coding-agent 的对接点

`packages/coding-agent` 并不改写 agent loop；它通过 `AgentSession` 订阅事件并：

- 在 interactive 模式下把 `message_update` 渲染为增量 UI
- 在 print/json 模式下把事件序列输出为文本或 JSONL
- 在 rpc 模式下以协议形式转发事件与响应

相关：
- `packages/coding-agent/src/core/agent-session.ts`
- `packages/coding-agent/src/modes/print-mode.ts`
- `packages/coding-agent/src/modes/rpc/rpc-mode.ts`
