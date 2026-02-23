# Copilot instructions for pi-mono

## Repo map (big picture)

- Monorepo (npm workspaces) under `packages/*` (see root `package.json`).
- Core stack:
  - `packages/ai` (`@mariozechner/pi-ai`): unified multi-provider LLM streaming API, tool calling, model discovery.
  - `packages/agent` (`@mariozechner/pi-agent-core`): stateful agent loop + tool execution, built on `pi-ai`.
  - Frontends: `packages/coding-agent` (interactive TUI CLI) and `packages/web-ui` (web components).
- Other apps: `packages/mom` (Slack bot delegating to an agent) and `packages/pods` (GPU pod + vLLM deployment CLI).

## Agent/runtime data flow (important boundary)

- The agent loop keeps `AgentMessage[]` end-to-end and only converts at the LLM boundary.
  - Optional `transformContext(messages)` → `AgentMessage[]` (prune/inject/compact)
  - Required `convertToLlm(messages)` → `Message[]` (strip UI-only/custom roles)
- Reference implementation: `packages/agent/src/agent-loop.ts` (`streamAssistantResponse`).
- UI typically renders streamed `AgentEvent`s; `message_update` wraps `pi-ai` stream events (`text_delta`, `toolcall_delta`, `thinking_delta`, …).

## Tools, schemas, and provider quirks

- `pi-ai` models are **tool-calling only** (agentic workflows depend on function calling).
- Tool schemas use TypeBox + AJV; for Google API compatibility prefer `StringEnum(...)` over `Type.Enum` (see `packages/ai/README.md`).

## Keybindings (do not hardcode)

- Do not write hardcoded checks like `matchesKey(data, "ctrl+x")` in app logic.
- All keybindings must be configurable; add/adjust defaults in:
  - `packages/tui/src/keybindings.ts` (`DEFAULT_EDITOR_KEYBINDINGS`)
  - `packages/coding-agent/src/core/keybindings.ts` (`DEFAULT_APP_KEYBINDINGS`)

## Local dev workflows

- Node `>=20` (root `package.json`).
- Build/check:
  - `npm run build` builds packages in dependency order.
  - `npm run check` runs Biome + `tsgo --noEmit` (+ `packages/web-ui` check). Root README notes check expects build artifacts.
- Testing without provider credentials:
  - `./test.sh` unsets API keys and sets `PI_NO_LOCAL_LLM=1`, then runs `npm test`.
- Running the coding agent from source:
  - `./pi-test.sh` runs `npx tsx packages/coding-agent/src/cli.ts`.
  - `./pi-test.sh --no-env` unsets API keys before launching.

## Project-specific coding rules (from AGENTS.md / CONTRIBUTING.md)

- Avoid `any` unless truly necessary; prefer real types from dependencies.
- Avoid inline/dynamic imports for *types*; do not “simplify” `packages/ai/src/env-api-keys.ts` — its lazy Node imports are intentional for browser/Vite builds.
- PR hygiene: you must understand and be able to explain your changes (see `CONTRIBUTING.md`).
- Do not edit `packages/*/CHANGELOG.md` unless explicitly requested by a maintainer (see `CONTRIBUTING.md`).

## Agent execution safety (this workspace)

- After code changes, run `npm run check` (get full output; fix errors/warnings/infos).
- If `npm run check` fails due to missing build artifacts (e.g. missing `.d.ts`), ask before running `npm run build` (root README notes build first).
- Never run `npm run dev`, `npm run build`, or `npm test` unless the user explicitly asks (see `AGENTS.md`).
- Read every file you modify in full before editing; use the repo’s tooling (no `cat`/`sed` for reading).