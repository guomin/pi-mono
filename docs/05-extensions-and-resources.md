# 05 — Extensions 与资源加载（skills/prompts/themes/packages）

`pi-coding-agent` 强调“可扩展而不 fork 内核”。扩展体系主要由以下部分组成：

- **Extensions**：TypeScript 模块，可注册工具/命令/快捷键/UI 组件/事件 handler
- **Skills**：按 Agent Skills 标准组织的能力包（通常是文档 + 脚本/程序）
- **Prompt templates**：可复用 prompt 片段
- **Themes**：TUI 主题
- **Packages**：把上述资源打包成可安装/可更新的 source（npm/git/path…）

## 资源加载与设置

设置/资源的聚合由 `SettingsManager` + `ResourceLoader` 管：

- settings：全局 `~/.pi/agent/settings.json` + 项目 `.pi/settings.json`
- system prompt：`.pi/SYSTEM.md`（替换）与 `APPEND_SYSTEM.md`（追加）
- resources（skills/prompts/themes/extensions/context files）：由 `DefaultResourceLoader` 统一发现并加载

实现入口：
- `packages/coding-agent/src/core/settings-manager.ts`
- `packages/coding-agent/src/core/resource-loader.ts`
- `packages/coding-agent/src/core/sdk.ts`（创建并 `resourceLoader.reload()`）

## AgentSession 是“扩展运行时”的汇聚点

`AgentSession` 在所有 mode 中共享，并承担：

- 把 built-in tools 与 extension tools 组合（以及允许扩展 wrap/override）
- 在 turn 边界触发 extension hooks（例如在 tool 执行前后、compact/fork/tree/switch 前后）
- 提供 UI context（interactive/rpc 里可交互；print 模式是无 UI 的 context）

实现入口：
- `packages/coding-agent/src/core/agent-session.ts`
- `packages/coding-agent/src/core/extensions/*`

## 内置工具与工具集

内置工具定义与集合在：
- `packages/coding-agent/src/core/tools/*`
- `packages/coding-agent/src/core/tools/index.ts`

默认启用：`read,bash,edit,write`。

## package 子命令（install/remove/update/list）

`main.ts` 内置处理：

- `pi install <source> [-l]`
- `pi remove <source> [-l]`
- `pi update [source]`
- `pi list`

实现入口：
- `packages/coding-agent/src/main.ts`
- `packages/coding-agent/src/core/package-manager.ts`

（本章后续可以补：source 格式、pin/filtered 包的语义、以及资源冲突/优先级规则。）
