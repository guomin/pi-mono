# 06 — Glossary（术语表）

本术语表只收录本仓库里“高频、易混淆、且在代码中有明确实现”的概念。每条包含：一句定义 + 主要入口文件。

## Agent / LLM 边界

- **AgentMessage**：agent 内部使用的消息类型（可通过声明合并扩展自定义 role/结构），贯穿整个 agent loop。
  - 入口：`packages/agent/README.md`；`packages/agent/src/types.ts`
- **Message（LLM Message）**：发送到 LLM provider 的消息类型（通常只包含 `user`/`assistant`/`toolResult`）。
  - 入口：`packages/agent/src/agent-loop.ts`（LLM 边界处构造）；`packages/ai/README.md`
- **transformContext(messages)**：可选的上下文变换：`AgentMessage[] → AgentMessage[]`（裁剪/注入/压缩）。
  - 入口：`packages/agent/src/agent-loop.ts`
- **convertToLlm(messages)**：必选的转换：`AgentMessage[] → Message[]`，过滤 UI-only/custom role。
  - 入口：`packages/agent/src/agent-loop.ts`；coding-agent 侧封装见 `packages/coding-agent/src/core/sdk.ts`

## 事件流（Event stream）

- **AgentEvent**：agent 对外发出的事件类型（UI 用于增量渲染与状态更新）。
  - 入口：`packages/agent/README.md`；`packages/agent/src/types.ts`
- **message_update**：assistant 流式输出的增量事件，内部携带 `pi-ai` 的 stream event（如 `text_delta`/`toolcall_delta`/`thinking_delta`）。
  - 入口：`packages/agent/src/agent-loop.ts`
- **turn**：一个“LLM 调用 +（可能的）工具执行”的单元；工具执行后会进入下一 turn 让模型读取 toolResult 继续。
  - 入口：`packages/agent/README.md`

## 工具调用（Tool calling）

- **Tool / toolCall / toolResult**：LLM 发起工具调用（toolCall），宿主执行后写回 toolResult，模型再基于结果继续。
  - 入口：`packages/ai/README.md`（工具与事件）；`packages/agent/src/agent-loop.ts`（执行与事件）
- **TypeBox + AJV**：工具参数 schema 与校验方案。
  - 入口：`packages/ai/README.md`
- **StringEnum（Google 兼容）**：为 Google API 兼容性，枚举参数优先用 `StringEnum(...)` 而不是 `Type.Enum`。
  - 入口：`packages/ai/README.md`

## coding-agent（CLI）运行时

- **AgentSession**：coding-agent 的核心抽象，跨 interactive/print/rpc 三种模式共享；负责订阅事件、会话落盘、工具编排、compaction/retry、extensions 绑定。
  - 入口：`packages/coding-agent/src/core/agent-session.ts`
- **interactive / print / rpc**：CLI 的三种运行模式。
  - 入口：`packages/coding-agent/src/main.ts`；实现分别在 `packages/coding-agent/src/modes/*`
- **Built-in tools**：CLI 内置工具集合；默认启用 `read,bash,edit,write`。
  - 入口：`packages/coding-agent/src/core/tools/index.ts`
- **Slash commands**：交互模式输入 `/` 触发的内置命令（如 `/tree`、`/fork`、`/compact`、`/login`）。
  - 入口：`packages/coding-agent/src/core/slash-commands.ts`

## Session（持久化）

- **Session（JSONL）**：会话存为 JSONL 文件；entry 带 `id/parentId`，形成树，支持分支。
  - 入口：`packages/coding-agent/src/core/session-manager.ts`
- **Entry（session entry）**：JSONL 中的单条记录；除了 `message` 外还有 `model_change`、`thinking_level_change`、`compaction` 等。
  - 入口：`packages/coding-agent/src/core/session-manager.ts`
- **/tree**：在同一个 session 文件的树上回到历史节点并从那里继续（切换分支）。
  - 入口：命令表 `packages/coding-agent/src/core/slash-commands.ts`；行为编排见 `packages/coding-agent/src/core/agent-session.ts`
- **/fork**：从当前分支复制一段历史，创建一个新的 session 文件继续。
  - 入口：同上
- **Compaction**：上下文压缩（手动/自动），保留最近消息，摘要更早内容，以避免 context overflow。
  - 入口：`packages/coding-agent/src/core/compaction/*`；`packages/coding-agent/src/core/agent-session.ts`

## 扩展与资源

- **Extensions**：TypeScript 模块扩展点，可注册工具/命令/快捷键/UI。
  - 入口：`packages/coding-agent/README.md`（概念）；实现见 `packages/coding-agent/src/core/extensions/*`
- **Skills**：按 Agent Skills 标准组织的能力包（通常是文档 + 脚本）。
  - 入口：`packages/coding-agent/README.md`
- **ResourceLoader / SettingsManager**：统一发现并加载 skills/prompts/themes/extensions/context files，并合并全局/项目 settings。
  - 入口：`packages/coding-agent/src/core/resource-loader.ts`；`packages/coding-agent/src/core/settings-manager.ts`；组装点 `packages/coding-agent/src/core/sdk.ts`

## Provider / Auth

- **AuthStorage / auth.json**：OAuth/token/key 的存储抽象（coding-agent 使用）。
  - 入口：`packages/coding-agent/src/core/auth-storage.ts`；组装点 `packages/coding-agent/src/core/sdk.ts`
- **getEnvApiKey(provider)**：从环境变量判断是否具备某 provider 的认证（含 Vertex/Bedrock 特殊逻辑）；注意这里的 lazy node imports 是有意为之（浏览器构建兼容）。
  - 入口：`packages/ai/src/env-api-keys.ts`
