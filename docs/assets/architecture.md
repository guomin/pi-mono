# Pi-Mono 架构概览

本文档详细梳理了 Pi-Mono 仓库中各核心 package 的主要角色分配、功能定位以及它们之间的调用关系。

## Package 角色分类

整个 Monorepo 根据职能划分，可以清晰地分为**“核心基础库”**与**“独立应用程序”**两大阵营。

### 📦 核心基础库 (Libraries / 供其他包依赖)
这类 package 主要将其核心能力暴露为 API，作为整个生态的基础支撑，自身不作为最终程序独立启动。

*   **`packages/ai`** (`@mariozechner/pi-ai`)
    *   **定位**：底层大模型 (LLM) 桥接适配器。
    *   **职责**：提供统一的多 API 提供商流式响应（支持 OpenAI, Anthropic, Gemini, Bedrock 等），负责模型发现与统一的工具调用（Tool Calling）转换处理。
*   **`packages/agent`** (`@mariozechner/pi-agent-core`)
    *   **定位**：业务核心的思考引擎与管理中枢。
    *   **职责**：基于 `ai` 库，管理具有状态的 Agent 循环 (Agent Loop)、维护从 LLM 消息到各种应用消息类型的映射，并执行工具指令（Tool Execution）。
*   **`packages/tui`**
    *   **定位**：终端用户界面组件库。
    *   **职责**：将纯文本终端包装成具有交互能力的界面，提供了例如快捷键绑定、弹窗、输入框等纯视觉渲染能力。

### 🚀 独立应用与前端 (Executables / Apps)
这类 package 属于直接面向最终用户的产品应用或运维工具。它们在底层通过依赖上述库来组装完整的应用逻辑，通常带有可自行启动运行的入口 (`bin`) 或者独立的展示环境。

*   **`packages/coding-agent`**
    *   **定位**：命令行里的主打交互式 AI 编程助手工具（CLI App）。
    *   **职责**：将 `agent` (提供AI逻辑引擎) 与 `tui` (提供终端交互视图) 结合封装，让用户可以在本地终端与之进行项目编码对话。
*   **`packages/mom`**
    *   **定位**：企业内部聊天机器人（Slack Bot）。
    *   **职责**：作为一个可独立部署的服务程序，监听 Slack 消息并代理给底层的 `agent` 进行回答和处理。
*   **`packages/pods`**
    *   **定位**：云端开发相关的 CLI 管理工具 (`pi-pods` 命令)。
    *   **职责**：为整个工程提供便捷的基础设施管理，主要用于在 GPU 容器（Pods）实例上部署与管理本地大模型 (vLLM)。
*   **`packages/web-ui`**
    *   **定位**：网页端组件与示例应用合体。
    *   **职责**：除了产出适用于浏览器的 Web Components 外，还在工程内配置了一套可独立演示的网页端问答界面（附带浏览器的流式渲染能力），同样关联了 `agent` 逻辑。

---

## 架构关系图

```mermaid
flowchart TD
  classDef app fill:#eef,stroke:#33b,stroke-width:2px,rx:5px,ry:5px
  classDef lib fill:#efe,stroke:#3b3,stroke-width:2px,rx:5px,ry:5px

  subgraph Apps["🚀 独立应用程序 (用户可见)"]
    direction LR
    CA("💻 coding-agent<br/>(终端CLI工具)"):::app
    MOM("🤖 mom<br/>(Slack Bot机器人)"):::app
    WEB("🌐 web-ui<br/>(example)<br/>(网页版工具)"):::app
    PODS("☁️ pods<br/>(GPU与vLLM部署CLI)"):::app
  end

  subgraph Core["⚙️ 核心基础库 (内部调用)"]
    direction LR
    AGENT("🧠 agent<br/>(Agent核心状态与生命周期)"):::lib
    AI("🔌 ai<br/>(大模型API多源适配桥接)"):::lib
    TUI("🖥️ tui<br/>(终端UI视觉层组件)"):::lib
  end

  CA -->|依赖与执行| AGENT
  CA -->|依赖并渲染| TUI
  MOM -->|依赖与执行| AGENT
  WEB -->|依赖与执行| AGENT
  PODS -->|依赖相关的状态与类型| AGENT
  AGENT -->|核心调度与通信| AI
```