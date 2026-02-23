# 02 — CLI runtime（pi-coding-agent）

本章只描述 `pi` CLI 在代码里“如何启动/运行”，不涉及产品使用说明（那部分在 `packages/coding-agent/README.md`）。

## 入口与模式

- CLI 入口非常薄：`packages/coding-agent/src/cli.ts` → `main()`
- 主入口：`packages/coding-agent/src/main.ts`

`main.ts` 最终会走三种模式之一：

- **Interactive（默认）**：TUI 交互界面
- **Print**：`--print/-p` 单次执行并退出；支持 `--mode text|json`
- **RPC**：`--mode rpc`，stdin/stdout JSON 协议，便于进程集成

对应实现：
- interactive：`packages/coding-agent/src/modes/interactive/interactive-mode.ts`
- print：`packages/coding-agent/src/modes/print-mode.ts`
- rpc：`packages/coding-agent/src/modes/rpc/rpc-mode.ts`

## createAgentSession：把“运行时”组装成一个 Session

`packages/coding-agent/src/core/sdk.ts:createAgentSession()` 是核心组装点：

- Settings：`SettingsManager`（global + project）
- Auth：`AuthStorage`（`auth.json`），Model registry：`ModelRegistry`
- Resources：`DefaultResourceLoader`（skills/prompts/themes/context files…）
- Session：`SessionManager`（JSONL session 文件）
- Agent：来自 `@mariozechner/pi-agent-core`，并配置 `convertToLlm`（必要边界）

## Session 如何在启动时被选择/创建

`packages/coding-agent/src/main.ts` 会先根据 CLI flags 选择/创建 `SessionManager`，然后把它传给 `createAgentSession()`：

- `--no-session`：使用 `SessionManager.inMemory()`（不落盘）
- `--session <path|id前缀>`：解析后 `SessionManager.open(...)`
  - 如果匹配到别的项目目录下的 session，会提示是否 `forkFrom(...)` 到当前目录
- `--continue/-c`：`SessionManager.continueRecent(...)`（继续当前项目最近一次 session）
- `--resume/-r`：弹出 picker 选一个 session，再 `SessionManager.open(...)`
- `--session-dir <dir>`：指定 session 存储目录；若未 `--continue/--resume`，会在该目录下创建新 session

如果以上都没指定，`main.ts` 会把 `sessionManager` 留空，SDK 在 `createAgentSession()` 内部走默认创建逻辑（`SessionManager.create(cwd)`）。

默认工具集合（可用 flags 覆盖）：
- 默认 active：`read,bash,edit,write`
- 全量：`read,bash,edit,write,grep,find,ls`
见：`packages/coding-agent/src/core/tools/index.ts`

## 事件与 UI

`InteractiveMode` 不实现 agent 逻辑，它主要做：

- 订阅 `AgentSession` 事件 → 渲染消息、streaming delta、tool 执行进度
- 处理输入（editor）、快捷键（KeybindingsManager）、overlay（model selector/tree selector…）

关键抽象：
- `AgentSession`：跨模式共享（interactive/print/rpc 都用它）
  - 位置：`packages/coding-agent/src/core/agent-session.ts`

## Keybindings 的约定

Keybindings 是可配置的；不要在业务逻辑里硬编码 `matchesKey(..., "ctrl+x")`。

默认值位置：
- 编辑器级：`packages/tui/src/keybindings.ts` (`DEFAULT_EDITOR_KEYBINDINGS`)
- 应用级：`packages/coding-agent/src/core/keybindings.ts` (`DEFAULT_APP_KEYBINDINGS`)

## Slash commands（内置命令）

内置 slash commands 列表在：
- `packages/coding-agent/src/core/slash-commands.ts`

（例如：`/tree`、`/fork`、`/compact`、`/login`、`/model` 等）
