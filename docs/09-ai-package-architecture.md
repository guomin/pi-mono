# packages/ai 架构理解

## 概述

`packages/ai` (`@mariozechner/pi-ai`) 是一个多 provider 的统一流式 API 层，提供：
- 统一的 LLM 调用接口（支持 text/toolcall/thinking/usage/stop）
- 工具调用（function calling）能力
- 模型发现与 token/成本统计
- 只纳入支持工具调用的模型

## 核心设计模式

### 适配器模式 + 注册表模式

通过统一的接口抽象，将不同 AI providers 的差异性封装在各自的适配器中，通过注册表统一管理。

## 关键文件结构

```
packages/ai/src/
├── api-registry.ts          # Provider 注册表（核心）
├── types.ts                 # 统一的类型定义
├── providers/
│   ├── register-builtins.ts # 内置 providers 注册
│   ├── anthropic.ts         # Anthropic 适配器
│   ├── openai-completions.ts    # OpenAI Completions API 适配器
│   ├── openai-responses.ts      # OpenAI Responses API 适配器
│   ├── google.ts            # Google Gemini 适配器
│   ├── amazon-bedrock.ts    # AWS Bedrock 适配器
│   └── ...                  # 其他 providers
├── utils/
│   └── event-stream.ts      # 事件流实现
└── models.ts                # 模型定义与成本计算
```

## 核心类型系统

### API 类型标识

```typescript
export type KnownApi =
  | "openai-completions"      // OpenAI Completions API
  | "openai-responses"        // OpenAI Responses API
  | "azure-openai-responses"  // Azure OpenAI
  | "anthropic-messages"      // Anthropic Messages API
  | "google-generative-ai"    // Google Gemini
  | "google-vertex"           // Google Vertex AI
  | "bedrock-converse-stream"; // AWS Bedrock
```

### 统一的消息格式

```typescript
export type Message =
  | UserMessage        // 用户消息
  | AssistantMessage   // 助手消息
  | ToolResultMessage; // 工具执行结果

export interface UserMessage {
  role: "user";
  content: string | (TextContent | ImageContent)[];
  timestamp: number;
}

export interface AssistantMessage {
  role: "assistant";
  content: (TextContent | ThinkingContent | ToolCall)[];
  api: Api;
  provider: Provider;
  model: string;
  usage: Usage;
  stopReason: StopReason;
  errorMessage?: string;
  timestamp: number;
}
```

### 统一的流函数签名

所有 providers 必须实现相同的函数签名：

```typescript
export type StreamFunction<TApi extends Api, TOptions extends StreamOptions> = (
  model: Model<TApi>,
  context: Context,
  options?: TOptions,
) => AssistantMessageEventStream;
```

## Provider 注册机制

### 注册表核心（api-registry.ts）

```typescript
export interface ApiProvider<TApi extends Api, TOptions extends StreamOptions> {
  api: TApi;                                    // API 标识符
  stream: StreamFunction<TApi, TOptions>;       // 完整流式接口
  streamSimple: StreamFunction<TApi, SimpleStreamOptions>; // 简化接口
}

// 全局注册表
const apiProviderRegistry = new Map<string, RegisteredApiProvider>();

// 注册 provider
export function registerApiProvider<TApi extends Api, TOptions extends StreamOptions>(
  provider: ApiProvider<TApi, TOptions>,
  sourceId?: string,
): void {
  apiProviderRegistry.set(provider.api, {
    provider: {
      api: provider.api,
      stream: wrapStream(provider.api, provider.stream),
      streamSimple: wrapStreamSimple(provider.api, provider.streamSimple),
    },
    sourceId,
  });
}

// 获取 provider
export function getApiProvider(api: Api): ApiProviderInternal | undefined {
  return apiProviderRegistry.get(api)?.provider;
}
```

### 内置 Providers 注册（providers/register-builtins.ts）

```typescript
export function registerBuiltInApiProviders(): void {
  registerApiProvider({
    api: "anthropic-messages",
    stream: streamAnthropic,
    streamSimple: streamSimpleAnthropic,
  });

  registerApiProvider({
    api: "openai-completions",
    stream: streamOpenAICompletions,
    streamSimple: streamSimpleOpenAICompletions,
  });

  // ... 其他 providers
}
```

## 每个 Provider 的实现模式

### 标准实现结构

以 `anthropic.ts` 为例：

```typescript
export const streamAnthropic: StreamFunction<"anthropic-messages", StreamOptions> = (
  model: Model<"anthropic-messages">,
  context: Context,
  options?: StreamOptions,
): AssistantMessageEventStream => {
  const stream = new AssistantMessageEventStream();

  (async () => {
    const output: AssistantMessage = {
      role: "assistant",
      content: [],
      api: model.api,
      provider: model.provider,
      model: model.id,
      usage: { /* ... */ },
      stopReason: "stop",
      timestamp: Date.now(),
    };

    try {
      // 1. 创建 provider 特定的客户端
      const apiKey = options?.apiKey || getEnvApiKey(model.provider);
      const client = new Anthropic({ apiKey, baseURL: model.baseUrl });

      // 2. 转换统一的 context → provider 特定格式
      const params = buildParams(model, context, options);
      options?.onPayload?.(params);

      // 3. 调用 provider API
      const response = await client.messages.create(params);

      // 4. 发送 start 事件
      stream.push({ type: "start", partial: output });

      // 5. 转换 provider 特定响应 → 统一事件流
      for await (const chunk of response) {
        if (chunk.type === "content_block_delta") {
          stream.push({
            type: "text_delta",
            contentIndex: chunk.index,
            delta: chunk.delta.text,
            partial: output,
          });
        }
        // ... 处理其他事件类型
      }

      // 6. 发送 done 事件
      stream.push({ type: "done", reason: "stop", message: output });
    } catch (error) {
      // 7. 错误处理
      stream.push({ type: "error", reason: "error", error: output });
    }
  })();

  return stream;
};
```

### 消息转换层（transform-messages.ts）

将统一的 message 格式转换为各 provider 特定格式：

```typescript
// 统一格式 → Anthropic 格式
function toAnthropic(messages: Message[]): MessageParam[] {
  return messages.map(msg => {
    if (msg.role === "user") {
      return { role: "user", content: convertContent(msg.content) };
    } else if (msg.role === "assistant") {
      return {
        role: "assistant",
        content: msg.content.map(block => {
          if (block.type === "toolCall") {
            return {
              type: "tool_use",
              id: block.id,
              name: block.name,
              input: block.arguments,
            };
          }
          // ... 其他类型
        })
      };
    } else if (msg.role === "toolResult") {
      return {
        type: "tool_result",
        tool_use_id: msg.toolCallId,
        content: convertContent(msg.content),
        is_error: msg.isError,
      };
    }
  });
}
```

## 统一的事件流系统

### 完整事件类型列表

```typescript
export type AssistantMessageEvent =
  // 开始事件
  | { type: "start"; partial: AssistantMessage }

  // 文本内容事件
  | { type: "text_start"; contentIndex: number; partial: AssistantMessage }
  | { type: "text_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
  | { type: "text_end"; contentIndex: number; content: string; partial: AssistantMessage }

  // 思考/推理内容事件
  | { type: "thinking_start"; contentIndex: number; partial: AssistantMessage }
  | { type: "thinking_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
  | { type: "thinking_end"; contentIndex: number; content: string; partial: AssistantMessage }

  // 工具调用事件
  | { type: "toolcall_start"; contentIndex: number; partial: AssistantMessage }
  | { type: "toolcall_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
  | { type: "toolcall_end"; contentIndex: number; toolCall: ToolCall; partial: AssistantMessage }

  // 终止事件
  | { type: "done"; reason: "stop" | "length" | "toolUse"; message: AssistantMessage }
  | { type: "error"; reason: "aborted" | "error"; error: AssistantMessage };
```

### 事件流实现（utils/event-stream.ts）

```typescript
export class AssistantMessageEventStream extends EventStream<AssistantMessageEvent, AssistantMessage> {
  constructor() {
    super(
      (event) => event.type === "done" || event.type === "error",
      (event) => {
        if (event.type === "done") {
          return event.message;
        } else if (event.type === "error") {
          return event.error;
        }
        throw new Error("Unexpected event type for final result");
      },
    );
  }
}
```

## 架构层次图

```
┌─────────────────────────────────────────────┐
│  用户代码（统一接口）                         │
│  stream(model, context, options)            │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  API Registry（注册表）                      │
│  getApiProvider(api) → provider             │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  Provider 实现（适配器模式）                  │
│  - anthropic.ts                             │
│  - openai-completions.ts                    │
│  - google.ts                                │
│  - bedrock.ts                               │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│  Provider SDK（底层 API）                     │
│  - @anthropic-ai/sdk                        │
│  - openai                                   │
│  - @google-cloud/vertex-ai                  │
└─────────────────────────────────────────────┘
```

## 使用示例

### 基本用法

```typescript
import { streamSimple } from "@mariozechner/pi-ai";

const model = {
  id: "claude-3-5-sonnet-20241022",
  name: "Claude 3.5 Sonnet",
  api: "anthropic-messages",
  provider: "anthropic",
  baseUrl: "https://api.anthropic.com",
  // ... 其他配置
};

const context = {
  systemPrompt: "You are a helpful assistant.",
  messages: [
    { role: "user", content: "Hello!", timestamp: Date.now() }
  ],
  tools: [/* ... */]
};

const stream = await streamSimple(model, context);

for await (const event of stream) {
  switch (event.type) {
    case "start":
      console.log("开始接收响应");
      break;
    case "text_delta":
      process.stdout.write(event.delta);  // 实时输出文本
      break;
    case "toolcall_end":
      console.log("需要调用工具:", event.toolCall.name);
      break;
    case "done":
      console.log("完成!", event.message);
      break;
    case "error":
      console.error("错误:", event.error.errorMessage);
      break;
  }
}
```

### 切换 Provider

只需更换 `model` 对象，无需修改业务代码：

```typescript
// 使用 Anthropic
const anthropicModel = { /* ... */ };
const stream1 = await streamSimple(anthropicModel, context);

// 使用 OpenAI
const openaiModel = { /* ... */ };
const stream2 = await streamSimple(openaiModel, context);

// 使用 Google
const googleModel = { /* ... */ };
const stream3 = await streamSimple(googleModel, context);
```

## 设计优势

1. **统一接口**：所有 provider 使用相同的调用方式
2. **可扩展**：新增 provider 只需实现 `StreamFunction` 接口并注册
3. **类型安全**：TypeScript 类型系统确保编译时检查
4. **事件统一**：所有 provider 产生相同的事件流格式
5. **易于切换**：只需更换 `model` 对象，无需修改业务代码
6. **细粒度控制**：详细的事件类型支持精确的流式处理

## 扩展点

### 添加新 Provider

1. 在 `providers/` 目录创建新文件（如 `newprovider.ts`）
2. 实现 `StreamFunction` 接口
3. 在 `register-builtins.ts` 中注册

```typescript
// newprovider.ts
export const streamNewProvider: StreamFunction<"newprovider-api", StreamOptions> = (
  model: Model<"newprovider-api">,
  context: Context,
  options?: StreamOptions,
): AssistantMessageEventStream => {
  // 实现逻辑
};

// register-builtins.ts
registerApiProvider({
  api: "newprovider-api",
  stream: streamNewProvider,
  streamSimple: streamSimpleNewProvider,
});
```

### 自定义事件处理

可以通过监听事件流实现自定义逻辑：

```typescript
for await (const event of stream) {
  if (event.type === "text_delta") {
    // 自定义文本处理
  }
  if (event.type === "toolcall_end") {
    // 自定义工具调用处理
  }
}
```

## 相关文档

- [01-repo-map.md](01-repo-map.md) — 包结构与边界
- [03-agent-loop.md](03-agent-loop.md) — agent loop 的消息/事件流与 LLM 边界
- [06-glossary.md](06-glossary.md) — 术语表

## 源码入口

- Provider 注册表：`packages/ai/src/api-registry.ts`
- 类型定义：`packages/ai/src/types.ts`
- 内置 providers：`packages/ai/src/providers/register-builtins.ts`
- 事件流实现：`packages/ai/src/utils/event-stream.ts`
- 消息转换：`packages/ai/src/providers/transform-messages.ts`
