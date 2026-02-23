# 01 — Repo map（包结构与边界）

## 这是一个什么仓库？

`pi-mono` 是一个 npm workspaces monorepo，用来构建：

- 多 provider 的 LLM 统一流式 API（工具调用优先）
- 在其上运行的 stateful agent runtime（事件流 + 工具执行）
- 两种主要前端形态：终端 CLI（TUI）与 Web UI

入口概览：

- 根目录脚本/工作流：`package.json`、`README.md`
- 代码在 `packages/*`

## 核心包

### `packages/ai` — `@mariozechner/pi-ai`

- 统一 provider 的 streaming event（text/toolcall/thinking/usage/stop）
- 统一工具调用（function calling）
- 模型发现/选择、token/成本统计

阅读入口：
- `packages/ai/README.md`
- `packages/ai/src/stream.ts`
- `packages/ai/src/env-api-keys.ts`（有意使用 lazy node imports，用于 browser/Vite 兼容）

### `packages/agent` — `@mariozechner/pi-agent-core`

- agent loop：保持 `AgentMessage[]`，只在 LLM 边界转换
- 提供 `AgentEvent` 事件流（UI 可直接渲染）

阅读入口：
- `packages/agent/README.md`
- `packages/agent/src/agent-loop.ts`

### `packages/coding-agent` — `@mariozechner/pi-coding-agent`

- “pi” 交互式 coding harness（TUI），也支持 `--print` / `--mode json` / `--mode rpc`
- 扩展点：extensions / skills / prompt templates / themes / packages

阅读入口：
- `packages/coding-agent/README.md`
- `packages/coding-agent/src/main.ts`
- `packages/coding-agent/src/core/agent-session.ts`

### `packages/tui` — `@mariozechner/pi-tui`

- 终端 UI 框架：差分渲染、overlay、IME 友好输入

阅读入口：
- `packages/tui/README.md`
- `packages/tui/src/keybindings.ts`

### `packages/web-ui` — `@mariozechner/pi-web-ui`

- Web components + Tailwind v4 的 chat UI
- 底层同样接 `pi-agent-core` 与 `pi-ai`

阅读入口：
- `packages/web-ui/README.md`

## 周边包

- `packages/mom`：Slack bot，把 agent 能力接入 Slack（含沙箱、工作目录、memory/skills）
- `packages/pods`：GPU pod + vLLM 部署/管理工具，提供 OpenAI-compatible endpoint 并含简易 agent 便于验证

## 根目录开发脚本（只列事实）

- `npm run build`：按依赖顺序 build 各包（见根 `package.json` 的串行 cd）
- `npm run check`：Biome + `tsgo --noEmit` + web-ui check（根 README 说明它依赖 build 产物）
- `./test.sh`：清理各 provider API key，设置 `PI_NO_LOCAL_LLM=1`，然后跑 `npm test`
- `./pi-test.sh`：从源码启动 coding-agent（可 `--no-env` 清理 API key）
