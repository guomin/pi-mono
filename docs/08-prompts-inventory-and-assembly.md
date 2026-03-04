# Prompts 盘点与组装链路（对话整理 2026-02-24）

## Prompt 消息类型与结构总览

在 pi-mono 体系中，prompt 相关消息分为三类：

### 1. system prompt
- 作用：设定 LLM 的角色、能力、行为边界和环境约束。
- 特点：每轮对话动态拼接，包含 memory、skills、环境、事件等，内容随上下文实时变化。
- 变量名常见：systemPrompt。

### 2. 历史消息（messages/history）
- 作用：承载对话历史，提供上下文记忆，保证多轮推理连贯。
- 特点：每轮累积追加，内容原样保留（除自动压缩外），通常为 messages、session.messages 等变量。
- 结构：user/assistant/tool/toolResult 等消息对象数组。

### 3. 当前消息（user prompt）
- 作用：本轮用户输入，是 LLM 需要响应的最新指令或问题。
- 特点：带时间戳、用户名、文本、附件等，仅本轮有效，拼接在历史消息之后。
- 变量名常见：userMessage、newUserMessage。

三者共同组成 LLM 的完整输入序列，保证对话的上下文、角色和即时性。

这篇文档整理了一次围绕“本项目有哪些 prompt、它们如何被加载与组装、以及最终 effective system prompt 长什么样”的对话结论。

（本页包含附录，用于导出/复现 system prompt。）

目标是把 prompt 相关资产从“散落在各包里的字符串/模板”变成可定位、可解释、可演进的工程知识。

## 1. 需求回放（对话目标）

- 找出仓库中所有与 prompt 相关的资产（system prompt、prompt templates、compaction/summarization prompts、tool descriptions 等）。
- 解释它们分别用于什么场景、由谁加载、在运行时怎么拼接。
- 给出一个“effective system prompt”的具体示例，说明模型最终看到的内容结构。

## 2. Prompt 资产清单（按类别）

### 2.1 coding-agent：system prompt 生成

- System prompt builder：
  - `packages/coding-agent/src/core/system-prompt.ts`
  - 作用：根据可用工具集合（selected tools）生成默认 system prompt；附加 project context files；（如果有）附加 skills；最后附加时间与 cwd。

- Project context files 的发现/加载：
  - `packages/coding-agent/src/core/resource-loader.ts`
  - 规则：
    - 会从两个来源加载 context files：
      1) global agent dir（默认 `~/.pi/agent/`）
      2) 从当前 `cwd` 一路向上遍历到文件系统根目录
    - 每个目录只会加载一个文件：候选为 `AGENTS.md` 与 `CLAUDE.md`，按数组顺序优先选 `AGENTS.md`。
    - 最终会按“从上到下（祖先目录在前）”的顺序拼接。

- 本仓库现状（以仓库根目录为 cwd）：
  - 根目录同时有 `AGENTS.md` 与 `CLAUDE.md`。
  - 按加载规则，根目录只会注入 `AGENTS.md`，不会注入 `CLAUDE.md`。

### 2.2 coding-agent：prompt templates（斜杠命令）

- Loader/expander：
  - `packages/coding-agent/src/core/prompt-templates.ts`
  - 作用：从 global + project `.pi/prompts/` + 显式路径载入模板，并支持 `/name args...` 形式扩展。

- 本仓库项目级模板（project-local）：
  - `.pi/prompts/pr.md`：PR review 模板（含强制输出段落结构）。
  - `.pi/prompts/is.md`：issue 分析模板（强调“不要实现，除非用户要求”）。
  - `.pi/prompts/cl.md`：changelog 审计模板（跨包重复/新增特性段落指导）。

### 2.3 coding-agent：compaction / summarization prompts

- 位置：`packages/coding-agent/src/core/compaction/*`
- 作用：将长会话压缩为结构化 summary（含严格输出格式），支持初次总结、增量更新、分支摘要等。

### 2.4 web-ui：tool descriptions / demo system prompt

- 位置：`packages/web-ui/src/prompts/prompts.ts`
- 内容：给浏览器侧工具（JS REPL、Artifacts、Extract document 等）提供 description/prompt 文本。
- 另：`packages/web-ui/example/src/main.ts` 有 demo 用的硬编码 systemPrompt（示例性质）。

### 2.5 mom：Slack bot system prompt

- 位置：`packages/mom/src/agent.ts`
- 作用：构造一个更“运行时环境感知”的 system prompt（Slack 格式约束、事件/记忆约定、工作区说明等）。

### 2.6 pods：prompt（code navigation）

- 位置：`packages/pods/src/commands/prompt.ts`
- 作用：面向代码导航/检索的 system prompt；命令当前为 stub（会抛 Not implemented）。

## 3. 运行时组装链路（coding-agent 视角）

这次对话里最重要的结论不是“有哪些 prompt”，而是“它们如何进入模型上下文”。

在 coding-agent 中可把链路简化为：

1. **ResourceLoader** 负责发现与加载资源：extensions / skills / prompts / themes / context files / system prompt override。
   - `DefaultResourceLoader.reload()` 会填充：
     - `agentsFiles`（context files）
     - `systemPrompt`（可选：来自 `.pi/SYSTEM.md` 或 CLI 参数或用户文件内容）
     - `appendSystemPrompt`（可选：来自 `.pi/APPEND_SYSTEM.md` 或 CLI 参数或用户文件内容）

2. **System prompt 构建**
   - `buildSystemPrompt()`（`packages/coding-agent/src/core/system-prompt.ts`）
   - 输入：
     - `customPrompt`（如果存在则替换默认 prompt）
     - `appendSystemPrompt`（无论 custom 或默认都会 append）
     - `contextFiles`（被附加到 `# Project Context` 段落）
     - `skills`（仅当 read 工具可用时附加）
     - `cwd` 与时间戳（永远放在最后两行）

> 注：本次对话里，我们确认本仓库没有 `.pi/SYSTEM.md` / `.pi/APPEND_SYSTEM.md`，因此有效 system prompt 走“默认 prompt + Project Context(AGENTS.md) + 时间/cwd”。

## 4. effective system prompt 示例（本仓库根目录）

以下示例用于说明结构与拼接位置；其中日期时间为运行时生成。

- selectedTools：默认 `read, bash, edit, write`
- appendSystemPrompt：无（仓库内未发现 `.pi/APPEND_SYSTEM.md`）
- customPrompt：无（仓库内未发现 `.pi/SYSTEM.md`）
- Project Context：注入 `AGENTS.md`（而非 `CLAUDE.md`）

```text
You are an expert coding assistant operating inside pi, a coding agent harness. You help users by reading files, executing commands, editing code, and writing new files.

Available tools:
- read: Read file contents
- bash: Execute bash commands (ls, grep, find, etc.)
- edit: Make surgical edits to files (find exact text and replace)
- write: Create or overwrite files

...

# Project Context

Project-specific instructions and guidelines:

## C:\Users\owner\projects\pi-mono\AGENTS.md

<AGENTS.md 内容原样插入>

Current date and time: <generated>
Current working directory: C:\Users\owner\projects\pi-mono
```

## 5. 对 prompt 体系的工程性观察（可行动）

- Prompt 分布很广：coding-agent（默认/模板/压缩）+ web-ui（工具描述）+ mom/pods（特化 system prompt）。排查问题时先判断“是哪条链路把文本塞进上下文”。
- `.pi/prompts/*.md` 更像“用户输入侧的宏模板”，而 `system-prompt.ts` 是“运行时框架约束”。两者关注点不同，但会叠加。
- `AGENTS.md` 在本仓库会被默认注入到 `# Project Context`，它本质上是工程规则集合；因此在 prompt 设计时要注意避免与 system prompt 的工具/读写规则冲突。

## 6. 后续可选工作

- 如果需要“完全展开版 effective system prompt”（包含完整 AGENTS.md、以及 global agent dir 的 context file），可以在确定实际运行环境后再导出（因为 `~/.pi/agent/` 是用户机差异项）。
- 如果要做 prompt 资产的长期治理：建议在 docs 里补一个“prompt 资产地图”小节，把每类 prompt 的入口函数与加载顺序固定下来，减少后续排障成本。

## 附录 A：如何在真实运行时导出 effective system prompt

附录 B 展示的是“按默认逻辑展开后的文本形态”。如果你希望在真实运行时把 prompt**导出到文件**（尽量包含：skills、global context、以及每回合 extension 的修改），可以用下面两种方法。

### 方式 1：不启动 TUI，离线导出 base system prompt（推荐做基线对比）

目标：复现 `AgentSession._rebuildSystemPrompt()` 的核心拼接逻辑，得到“base system prompt”（不包含每回合 extension 的动态修改）。

在仓库根目录运行一次性脚本（输出到 stdout，可重定向到文件）：

    npx tsx -e "import { DefaultResourceLoader } from './packages/coding-agent/src/core/resource-loader.ts';
    import { buildSystemPrompt } from './packages/coding-agent/src/core/system-prompt.ts';

    const cwd = process.cwd();
    const loader = new DefaultResourceLoader({
      cwd,
      // 为了稳定输出，通常关掉 themes/prompts/extensions；skills 是否加载取决于你是否想要带上。
      noThemes: true,
      noPromptTemplates: true,
      noExtensions: true,
    });

    await loader.reload();

    const loaderAppend = loader.getAppendSystemPrompt();
    const appendSystemPrompt = loaderAppend.length > 0 ? loaderAppend.join('\\n\\n') : undefined;

    const prompt = buildSystemPrompt({
      cwd,
      selectedTools: ['read', 'bash', 'edit', 'write'],
      customPrompt: loader.getSystemPrompt(),
      appendSystemPrompt,
      contextFiles: loader.getAgentsFiles().agentsFiles,
      skills: loader.getSkills().skills,
    });

    process.stdout.write(prompt);" > .pi-system-prompt.base.txt

说明：

- 这份输出用于“基线/对比”，因为它绕开了 interactive 模式下 extension 对 system prompt 的 per-turn 修改。
- 如果你希望把 extension/skills 也纳入离线导出，可以调整 `DefaultResourceLoader` 的 `noExtensions/noSkills/...` 参数（但输出确定性会受本机配置影响）。

### 方式 2：启动 pi，导出真正的 effective system prompt（含 extension per-turn 修改）

目标：导出扩展上下文里 `ExtensionContext.getSystemPrompt()` 返回的**当前 effective system prompt**。

在 coding-agent 的扩展 API 中，`ExtensionContext` 明确提供：

- `getSystemPrompt(): string`（"Get the current effective system prompt."），见 `packages/coding-agent/src/core/extensions/types.ts`

做法：写一个临时扩展命令，把 `ctx.getSystemPrompt()` 写到文件。

1) 新建文件：`.pi/extensions/dump-system-prompt.ts`

    import { writeFileSync } from 'node:fs';
    import { join } from 'node:path';

    export default function (pi: any) {
      pi.registerCommand('dump-system-prompt', async (_args: string, ctx: any) => {
        const outPath = join(ctx.cwd, '.pi-system-prompt.effective.txt');
        writeFileSync(outPath, ctx.getSystemPrompt(), 'utf-8');
        ctx.ui.notify(`Wrote effective system prompt to ${outPath}`, 'info');
      });
    }

2) 启动 coding-agent（例如用仓库脚本）：

    ./pi-test.sh

3) 在交互里执行：

    /dump-system-prompt

4) 得到输出文件：`.pi-system-prompt.effective.txt`

说明：

- 这是“最贴近真实”的导出，因为它拿到的是**当前回合**的 effective system prompt（已经包含 extension 可能做的变换）。
- 上面的扩展代码用到了 `any`（只用于临时导出，避免引入编译依赖）；如果要长期保留，建议按 `packages/coding-agent/src/core/extensions/types.ts` 补齐类型。

## 附录 B：完全展开版 effective system prompt（示例）

这份示例按 `packages/coding-agent/src/core/system-prompt.ts` 的默认逻辑展开，假设：

- `selectedTools` 采用默认：`read, bash, edit, write`
- 本仓库未提供 `.pi/SYSTEM.md` / `.pi/APPEND_SYSTEM.md`（因此走默认 prompt，且无 append）
- 未加载任何 skills（如果实际加载了 skills，会在 `# Project Context` 后面再追加一段 skills 文本）

关于 global agent dir 的 context file：默认目录是 `~/.pi/agent/`（Windows 上约等于 `C:\Users\<you>\.pi\agent\`），但在这台机器上未发现 `C:\Users\owner\.pi`，因此本示例只有仓库的 `AGENTS.md` 被注入。

````text
You are an expert coding assistant operating inside pi, a coding agent harness. You help users by reading files, executing commands, editing code, and writing new files.

Available tools:
- read: Read file contents
- bash: Execute bash commands (ls, grep, find, etc.)
- edit: Make surgical edits to files (find exact text and replace)
- write: Create or overwrite files

In addition to the tools above, you may have access to other custom tools depending on the project.

Guidelines:
- Use bash for file operations like ls, rg, find
- Use read to examine files before editing. You must use this tool instead of cat or sed.
- Use edit for precise changes (old text must match exactly)
- Use write only for new files or complete rewrites
- When summarizing your actions, output plain text directly - do NOT use cat or bash to display what you did
- Be concise in your responses
- Show file paths clearly when working with files

Pi documentation (read only when the user asks about pi itself, its SDK, extensions, themes, skills, or TUI):
- Main documentation: C:\Users\owner\projects\pi-mono\packages\coding-agent\README.md
- Additional docs: C:\Users\owner\projects\pi-mono\packages\coding-agent\docs
- Examples: C:\Users\owner\projects\pi-mono\packages\coding-agent\examples (extensions, custom tools, SDK)
- When asked about: extensions (docs/extensions.md, examples/extensions/), themes (docs/themes.md), skills (docs/skills.md), prompt templates (docs/prompt-templates.md), TUI components (docs/tui.md), keybindings (docs/keybindings.md), SDK integrations (docs/sdk.md), custom providers (docs/custom-provider.md), adding models (docs/models.md), pi packages (docs/packages.md)
- When working on pi topics, read the docs and examples, and follow .md cross-references before implementing
- Always read pi .md files completely and follow links to related docs (e.g., tui.md for TUI API details)

# Project Context

Project-specific instructions and guidelines:

## C:\Users\owner\projects\pi-mono\AGENTS.md

# Development Rules

## First Message
If the user did not give you a concrete task in their first message,
read README.md, then ask which module(s) to work on. Based on the answer, read the relevant README.md files in parallel.
- packages/ai/README.md
- packages/tui/README.md
- packages/agent/README.md
- packages/coding-agent/README.md
- packages/mom/README.md
- packages/pods/README.md
- packages/web-ui/README.md

## Code Quality
- No `any` types unless absolutely necessary
- Check node_modules for external API type definitions instead of guessing
- **NEVER use inline imports** - no `await import("./foo.js")`, no `import("pkg").Type` in type positions, no dynamic imports for types. Always use standard top-level imports.
- NEVER remove or downgrade code to fix type errors from outdated dependencies; upgrade the dependency instead
- Always ask before removing functionality or code that appears to be intentional
- Never hardcode key checks with, eg. `matchesKey(keyData, "ctrl+x")`. All keybindings must be configurable. Add default to matching object (`DEFAULT_EDITOR_KEYBINDINGS` or `DEFAULT_APP_KEYBINDINGS`)

## Commands
- After code changes (not documentation changes): `npm run check` (get full output, no tail). Fix all errors, warnings, and infos before committing.
- Note: `npm run check` does not run tests.
- NEVER run: `npm run dev`, `npm run build`, `npm test`
- Only run specific tests if user instructs: `npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts`
- Run tests from the package root, not the repo root.
- When writing tests, run them, identify issues in either the test or implementation, and iterate until fixed.
- NEVER commit unless user asks

## GitHub Issues
When reading issues:
- Always read all comments on the issue
- Use this command to get everything in one call:
  ```bash
  gh issue view <number> --json title,body,comments,labels,state
  ```

When creating issues:
- Add `pkg:*` labels to indicate which package(s) the issue affects
  - Available labels: `pkg:agent`, `pkg:ai`, `pkg:coding-agent`, `pkg:mom`, `pkg:pods`, `pkg:tui`, `pkg:web-ui`
- If an issue spans multiple packages, add all relevant labels

When closing issues via commit:
- Include `fixes #<number>` or `closes #<number>` in the commit message
- This automatically closes the issue when the commit is merged

## PR Workflow
- Analyze PRs without pulling locally first
- If the user approves: create a feature branch, pull PR, rebase on main, apply adjustments, commit, merge into main, push, close PR, and leave a comment in the user's tone
- You never open PRs yourself. We work in feature branches until everything is according to the user's requirements, then merge into main, and push.

## Tools
- GitHub CLI for issues/PRs
- Add package labels to issues/PRs: pkg:agent, pkg:ai, pkg:coding-agent, pkg:mom, pkg:pods, pkg:tui, pkg:web-ui

## Testing pi Interactive Mode with tmux

To test pi's TUI in a controlled terminal environment:

```bash
# Create tmux session with specific dimensions
tmux new-session -d -s pi-test -x 80 -y 24

# Start pi from source
tmux send-keys -t pi-test "cd /Users/badlogic/workspaces/pi-mono && ./pi-test.sh" Enter

# Wait for startup, then capture output
sleep 3 && tmux capture-pane -t pi-test -p

# Send input
tmux send-keys -t pi-test "your prompt here" Enter

# Send special keys
tmux send-keys -t pi-test Escape
tmux send-keys -t pi-test C-o  # ctrl+o

# Cleanup
tmux kill-session -t pi-test
```

## Style
- Keep answers short and concise
- No emojis in commits, issues, PR comments, or code
- No fluff or cheerful filler text
- Technical prose only, be kind but direct (e.g., "Thanks @user" not "Thanks so much @user!")

## Changelog
Location: `packages/*/CHANGELOG.md` (each package has its own)

### Format
Use these sections under `## [Unreleased]`:
- `### Breaking Changes` - API changes requiring migration
- `### Added` - New features
- `### Changed` - Changes to existing functionality
- `### Fixed` - Bug fixes
- `### Removed` - Removed features

### Rules
- Before adding entries, read the full `[Unreleased]` section to see which subsections already exist
- New entries ALWAYS go under `## [Unreleased]` section
- Append to existing subsections (e.g., `### Fixed`), do not create duplicates
- NEVER modify already-released version sections (e.g., `## [0.12.2]`)
- Each version section is immutable once released

### Attribution
- **Internal changes (from issues)**: `Fixed foo bar ([#123](https://github.com/badlogic/pi-mono/issues/123))`
- **External contributions**: `Added feature X ([#456](https://github.com/badlogic/pi-mono/pull/456) by [@username](https://github.com/username))`

## Adding a New LLM Provider (packages/ai)

Adding a new provider requires changes across multiple files:

### 1. Core Types (`packages/ai/src/types.ts`)
- Add API identifier to `Api` type union (e.g., `"bedrock-converse-stream"`)
- Create options interface extending `StreamOptions`
- Add mapping to `ApiOptionsMap`
- Add provider name to `KnownProvider` type union

### 2. Provider Implementation (`packages/ai/src/providers/`)
Create provider file exporting:
- `stream<Provider>()` function returning `AssistantMessageEventStream`
- Message/tool conversion functions
- Response parsing emitting standardized events (`text`, `tool_call`, `thinking`, `usage`, `stop`)

### 3. Stream Integration (`packages/ai/src/stream.ts`)
- Import provider's stream function and options type
- Add credential detection in `getEnvApiKey()`
- Add case in `mapOptionsForApi()` for `SimpleStreamOptions` mapping
- Add provider to `streamFunctions` map

### 4. Model Generation (`packages/ai/scripts/generate-models.ts`)
- Add logic to fetch/parse models from provider source
- Map to standardized `Model` interface

### 5. Tests (`packages/ai/test/`)
Add provider to: `stream.test.ts`, `tokens.test.ts`, `abort.test.ts`, `empty.test.ts`, `context-overflow.test.ts`, `image-limits.test.ts`, `unicode-surrogate.test.ts`, `tool-call-without-result.test.ts`, `image-tool-result.test.ts`, `total-tokens.test.ts`, `cross-provider-handoff.test.ts`.

For `cross-provider-handoff.test.ts`, add at least one provider/model pair. If the provider exposes multiple model families (for example GPT and Claude), add at least one pair per family.

For non-standard auth, create utility (e.g., `bedrock-utils.ts`) with credential detection.

### 6. Coding Agent (`packages/coding-agent/`)
- `src/core/model-resolver.ts`: Add default model ID to `DEFAULT_MODELS`
- `src/cli/args.ts`: Add env var documentation
- `README.md`: Add provider setup instructions

### 7. Documentation
- `packages/ai/README.md`: Add to providers table, document options/auth, add env vars
- `packages/ai/CHANGELOG.md`: Add entry under `## [Unreleased]`

## Releasing

**Lockstep versioning**: All packages always share the same version number. Every release updates all packages together.

**Version semantics** (no major releases):
- `patch`: Bug fixes and new features
- `minor`: API breaking changes

### Steps

1. **Update CHANGELOGs**: Ensure all changes since last release are documented in the `[Unreleased]` section of each affected package's CHANGELOG.md

2. **Run release script**:
   ```bash
   npm run release:patch    # Fixes and additions
   npm run release:minor    # API breaking changes
   ```

The script handles: version bump, CHANGELOG finalization, commit, tag, publish, and adding new `[Unreleased]` sections.

## **CRITICAL** Tool Usage Rules **CRITICAL**
- NEVER use sed/cat to read a file or a range of a file. Always use the read tool (use offset + limit for ranged reads).
- You MUST read every file you modify in full before editing.

## **CRITICAL** Git Rules for Parallel Agents **CRITICAL**

Multiple agents may work on different files in the same worktree simultaneously. You MUST follow these rules:

### Committing
- **ONLY commit files YOU changed in THIS session**
- ALWAYS include `fixes #<number>` or `closes #<number>` in the commit message when there is a related issue or PR
- NEVER use `git add -A` or `git add .` - these sweep up changes from other agents' uncommitted work
- ALWAYS use `git add <specific-file-paths>` listing only files you modified
- Before committing, run `git status` and verify you are only staging YOUR files
- Track which files you created/modified/deleted during the session

### Forbidden Git Operations
These commands can destroy other agents' work:
- `git reset --hard` - destroys uncommitted changes
- `git checkout .` - destroys uncommitted changes
- `git clean -fd` - deletes untracked files
- `git stash` - stashes ALL changes including other agents' work
- `git add -A` / `git add .` - stages other agents' uncommitted work
- `git commit --no-verify` - bypasses required checks and is never allowed

### Safe Workflow
```bash
# 1. Check status first
git status

# 2. Add ONLY your specific files
git add packages/ai/src/providers/transform-messages.ts
git add packages/ai/CHANGELOG.md

# 3. Commit
git commit -m "fix(ai): description"

# 4. Push (pull --rebase if needed, but NEVER reset/checkout)
git pull --rebase && git push
```

### If Rebase Conflicts Occur
- Resolve conflicts in YOUR files only
- If conflict is in a file you didn't modify, abort and ask the user
- NEVER force push

Current date and time: <generated at runtime; toLocaleString("en-US", ...)>
Current working directory: C:\Users\owner\projects\pi-mono
````
