# pi-mono 文档（增量构建）

这个目录用于逐步沉淀对 `pi-mono` 的工程理解：从“这是什么”到“关键数据流/扩展点在哪里”，每篇文档都尽量指向对应源码入口，便于快速定位。

## 项目概览

`pi-mono` 是一个 TypeScript + npm workspaces 的 monorepo，用来构建“可工具调用（tool calling）的 LLM 能力”以及基于它的 agent runtime，并提供终端与 Web 两种主要交互形态。

### 核心分层（从底到上）

- **`packages/ai`（`@mariozechner/pi-ai`）**：多 provider 的统一流式 API（text/toolcall/thinking/usage/stop）、工具调用、模型发现与 token/成本统计。只纳入支持工具调用的模型。
- **`packages/agent`（`@mariozechner/pi-agent-core`）**：stateful agent loop + 工具执行 + 事件流。内部保持 `AgentMessage[]`，只在 LLM 边界转换（`transformContext` / `convertToLlm`）。
- **`packages/coding-agent`（`@mariozechner/pi-coding-agent`）**：交互式 coding harness（TUI），也支持单次输出与 RPC 集成。
	- **interactive**：默认 TUI
	- **print/json**：`--print/-p` 与 `--mode json`
	- **rpc**：`--mode rpc`，stdin/stdout JSON 协议
- **`packages/tui`（`@mariozechner/pi-tui`）**：TUI 框架（差分渲染、overlay、IME 友好输入），被 coding-agent 复用。
- **`packages/web-ui`（`@mariozechner/pi-web-ui`）**：Web components + Tailwind v4 的 chat UI，底层同样使用 `pi-agent-core` + `pi-ai`。

### 周边应用

- **`packages/mom`**：Slack bot，把 agent 能力接入 Slack（含沙箱与持久化工作目录）。
- **`packages/pods`**：GPU pod + vLLM 部署/管理 CLI，提供 OpenAI-compatible endpoint，并带简易 agent 便于验证。

### 关键入口（先看这些）

- coding-agent 启动与 mode 分发：`packages/coding-agent/src/main.ts`
- 跨 mode 的核心抽象：`packages/coding-agent/src/core/agent-session.ts`
- session JSONL/tree：`packages/coding-agent/src/core/session-manager.ts`
- agent loop 的 LLM 边界：`packages/agent/src/agent-loop.ts`
- provider env key 检测（含 browser/Vite 兼容约束）：`packages/ai/src/env-api-keys.ts`

### 常用仓库级工作流（事实记录）

- `npm run build`：按依赖顺序构建各包（根 `package.json` 串行执行）。
- `npm run check`：Biome + `tsgo --noEmit` + web-ui check（根 README 提到 check 依赖 build 产物）。
- `./test.sh`：清理各 provider API key，设置 `PI_NO_LOCAL_LLM=1`，再跑 `npm test`。
- `./pi-test.sh`：从源码启动 coding-agent（`--no-env` 会清理 API key）。

## 30 分钟读代码路线图

目标：在不跑代码的情况下，快速建立“CLI → Session → Agent → LLM → Tools → 存储”的心智模型。

- **0–5 分钟：CLI 入口与 mode 分发**
	- 打开 `packages/coding-agent/src/cli.ts` 与 `packages/coding-agent/src/main.ts`
	- 关注：interactive/print/rpc 三种模式是如何分流的；`--resume` / `--print` / `--mode` 的影响
- **5–12 分钟：AgentSession 是什么**
	- 打开 `packages/coding-agent/src/core/agent-session.ts`
	- 关注：它如何订阅 agent events、做会话持久化、编排 tool execution、处理 compaction/retry、以及绑定 extensions
- **12–18 分钟：Session 文件与树分支**
	- 打开 `packages/coding-agent/src/core/session-manager.ts`
	- 关注：JSONL entry 类型（message/model/thinking/compaction/custom/custom_message/label…）与 `id/parentId` 树结构
- **18–24 分钟：agent loop 的 LLM 边界**
	- 打开 `packages/agent/src/agent-loop.ts`
	- 关注：`transformContext`（可选）→ `convertToLlm`（必选）→ 调用 `pi-ai` stream → `message_update` 事件
- **24–30 分钟：工具与 provider 细节**
	- 打开 `packages/coding-agent/src/core/tools/index.ts`（默认工具集合与可用工具名）
	- 打开 `packages/ai/src/env-api-keys.ts`（env key 检测与 browser/Vite 兼容约束）

## 建议阅读顺序

1. [01-repo-map.md](01-repo-map.md) — 包结构与边界
2. [02-cli-runtime.md](02-cli-runtime.md) — `pi` CLI 如何启动与运行（interactive/print/rpc）
3. [03-agent-loop.md](03-agent-loop.md) — agent loop 的消息/事件流与 LLM 边界
4. [04-sessions.md](04-sessions.md) — session JSONL、树分支（/tree、/fork）、compaction
5. [05-extensions-and-resources.md](05-extensions-and-resources.md) — extensions/skills/prompts/themes 与资源加载
6. [06-glossary.md](06-glossary.md) — 术语表（概念对齐与快速查阅）
7. [07-agent-design-tradeoffs-nanobot-vs-pi-mono.md](07-agent-design-tradeoffs-nanobot-vs-pi-mono.md) — 参考：两个真实项目的 Agent 设计取舍对比
8. [08-prompts-inventory-and-assembly.md](08-prompts-inventory-and-assembly.md) — Prompts 盘点、组装链路与 effective system prompt 示例（对话整理）
9. [09-ai-package-architecture.md](09-ai-package-architecture.md) — `packages/ai` 多 provider 统一 API 架构（适配器模式 + 注册表模式）

## 约定

- 重点记录“代码里已经存在”的事实与模式，除非必要，不写愿景。
- 尽量引用具体文件路径与关键类型/函数名。
- 文档会持续迭代；欢迎在讨论中指出缺口，然后补充对应章节。
