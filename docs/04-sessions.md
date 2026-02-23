# 04 — Sessions（JSONL、树分支、compaction）

`pi-coding-agent` 的 session 是一个 JSONL 文件：每行一个 entry。关键特性是**树结构**：每条 entry 带 `id` 与 `parentId`，支持在同一文件中分支。

术语对齐与快速查阅：见 [06-glossary.md](06-glossary.md)。

实现：`packages/coding-agent/src/core/session-manager.ts`

## 宏观理解

### Session 是什么

- **会话的工程化载体**：不仅是“聊天记录”，还是运行时日志与状态（模型、thinking level、压缩摘要、书签等）的持久化。
- **可回放/可分支**：通过 `id/parentId` 的树结构保存历史，允许从过去某个节点继续（不破坏原分支）。

### Session 和对话的关系

- **对话是 Session 的一个视图**：当前进行中的“对话上下文”对应 session 树上 **root → 当前 leaf** 的那条路径。
- 同一个 session 文件可以有多个分支（通过 `/tree` 导航到历史节点再继续追加）。
- 真正发给 LLM 的上下文不是“文件里全部消息”，而是根据当前 leaf 路径构建出来的一组 messages（见 `buildSessionContext()`）。

### /tree 与 /fork 的区别（直觉版）

- `/tree`：在**同一个 session 文件**里移动 leaf，继续对话会长出新分支。
- `/fork`：把某条路径抽成**新的 session 文件**继续（新文件 header 的 `parentSession` 指向来源）。

### 路径会无限长吗？

- 存储上：root→leaf 路径理论上可持续增长（受磁盘/文件大小等物理限制）。
- 运行上：真正的约束来自模型的 context window。
- 通过 **compaction** 控制“发给 LLM 的有效上下文长度”：写入 `compaction` entry（摘要 + `firstKeptEntryId`），构建上下文时先插入摘要，再拼接保留段与后续消息。

## 文件结构

- header：`type: "session"`，带 `id`、`timestamp`、`cwd` 等
- entries：多种类型（message/model/thinking/compaction/label/custom…）

常见 entry 类型：

- `message`：保存 `AgentMessage`
- `model_change` / `thinking_level_change`
- `compaction`：压缩摘要 + 保留范围标识
- `branch_summary`：分支摘要
- `label`：书签
- `session_info`：会话显示名
- `custom`：extensions 用于持久化自身状态（不进入 LLM context）
- `custom_message`：extensions 注入到 LLM context 的消息（可设置 display）

## /tree 与 /fork 的基础

- `/tree`：通过读取 session tree，允许在历史节点上继续（切换分支）
- `/fork`：创建一个新 session 文件，从当前分支复制到某个节点

slash command 名称表：`packages/coding-agent/src/core/slash-commands.ts`
具体行为在 `AgentSession` 中编排：`packages/coding-agent/src/core/agent-session.ts`

## Compaction（上下文压缩）

`AgentSession` 内部有：

- 手动 compaction（/compact）
- 自动 compaction（阈值/溢出恢复）

相关代码模块：
- `packages/coding-agent/src/core/compaction/*`
- `packages/coding-agent/src/core/agent-session.ts`

（本章后续会补：触发条件、entry 写入策略、扩展 hook 如何介入 compaction。）
