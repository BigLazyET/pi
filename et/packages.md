# `packages/` 的职责与依赖

终端 `pi` 的入口是 `coding-agent`。在 `package.json` 的 `dependencies` 中列出来的是直接依赖。顺着这些包自己的依赖继续往下找到的是间接依赖。例如，`coding-agent` 直接用 `ai`，`ai` 又用 `telemetry`。

## 终端 `pi` 和 p3 的依赖关系

| 与 `coding-agent` 的关系 | 仓库里的包 |
| --- | --- |
| 直接运行依赖 | `agent`、`ai`、`codemode`、`mcp`、`schema`、`tui` |
| 通过其他包进入运行依赖链 | `telemetry`，路径是 `coding-agent → ai → telemetry` |
| 在运行依赖链之外 | `durable`、`chord`、`env`、`evals`。`evals` 把 `coding-agent` 声明成开发依赖，用它进行行为评测。 |

见 [`coding-agent` 的依赖声明](../packages/coding-agent/package.json)、[`ai` 的依赖声明](../packages/ai/package.json)、[CLI 安装锁文件](../packages/coding-agent/install-lock/package-lock.json)、[`evals` 的依赖声明](../packages/evals/package.json)。根目录的 `npm run build` 会按顺序构建多个工作区包，包含 `chord`、`durable` 和 `env`。单独安装终端 `pi` 时，安装范围由 CLI 自己的依赖链决定。见 [根目录构建脚本](../package.json)。

下面只画执行一轮对话时经过的主要包。箭头表示依赖方向。

```text
终端 pi  → coding-agent → agent（pi-agent-core）→ ai
p2 / p3  → durable → ai
durable  → chord
```

`agent` 和 `durable` 各自实现了请求模型、执行工具、把工具结果交回模型的循环。`ai` 负责和模型服务通信。p3 的运行依赖链里既没有 `coding-agent`，也没有 `agent`。p3 通过 Durable 获得智能体循环和会话恢复，再通过自己的插件和工作区权限决定给每个会话哪些工具。见 [p3 的依赖声明](../apps/p3/package.json)、[Durable 的依赖声明](../packages/durable/package.json)、[p3 的智能体权限](../apps/p3/docs/base.md#what-the-agent-gets)。

p3 有少量代码从 `coding-agent` 复制过来。例如模型目录合并逻辑和 Markdown 文件开头的元数据解析器。两边各有自己的实现，改动终端 `pi` 里的原版时，p3 不会自动同步。见 [模型目录代码](../apps/p3/plugins/providers/catalog.ts)、[Markdown 元数据解析代码](../apps/p3/plugins/prompt/front-matter.ts)。

## 12 个包各自负责什么

npm 包名均省略 `@earendil-works/` 前缀。

| 目录 | npm 包名 | 主要职责 |
| --- | --- | --- |
| [`coding-agent`](../packages/coding-agent/README.md) | `pi-coding-agent` | 终端 `pi` 和它的 SDK（给其他程序调用的接口）。把会话存储、编码工具、设置、扩展和交互模式组装起来。 |
| [`agent`](../packages/agent/README.md) | `pi-agent-core` | 通用智能体循环。请求模型、执行工具、把结果交回模型，同时发出进度事件。 |
| [`ai`](../packages/ai/README.md) | `pi-ai` | 对接不同的模型服务，提供统一的模型目录、认证、流式输出和用量统计。 |
| [`tui`](../packages/tui/README.md) | `pi-tui` | 终端界面库，处理输入组件、滚动和屏幕刷新。 |
| [`codemode`](../packages/codemode/README.md) | `pi-codemode` | 在受限的 JavaScript 环境中运行模型写的脚本，让脚本调用应用交给它的工具。 |
| [`mcp`](../packages/mcp/README.md) | `pi-mcp` | Model Context Protocol 客户端。通过标准输入输出或 HTTP 连接外部 MCP 服务，发现和调用工具。 |
| [`schema`](../packages/schema/README.md) | `pi-schema` | 定义和校验 JSON 数据的结构。例如检查工具参数是否有必填字段，以及字段类型是否正确。 |
| [`telemetry`](../packages/telemetry/README.md) | `pi-telemetry` | 提供运行指标和追踪的公共接口，例如统计调用次数和记录操作时长。 |
| [`durable`](../packages/durable/README.md) | `pi-durable` | 用可持久化任务运行智能体。保存对话、模型调用和工具执行状态，让会话进程重启后可以恢复未完成的工作。 |
| [`chord`](../packages/chord/README.md) | `chord` | 跨进程的应用框架，让服务端、会话进程和浏览器读取状态、调用方法，并支持插件热重载。 |
| [`env`](../packages/env/README.md) | `pi-env` | 为 Durable 提供远程执行环境。用一个 Rust 后台程序在目标机器上执行文件操作和命令，常通过 SSH 连接。 |
| [`evals`](../packages/evals/README.md) | `pi-evals` | 内部行为评测。例如比较提供参考文档前后，终端 `pi` 完成同类任务的表现。 |
