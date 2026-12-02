# Agent Harness 架构图对照

**`coding-agent` 路线适合学一轮智能体是怎么跑完的。Durable + p3 路线适合学怎样把这个过程放进长期运行的服务，让任务能等待、恢复，并按会话分配权限。** 两条路线都通过 `pi-ai` 访问模型。p3 的智能体循环由 Durable 执行。[各包职责与依赖](packages.md)

图里的 Harness 可以理解为包在模型外面的运行层。它准备消息和工具、接收模型提出的工具调用、执行或拦截工具、保存结果并继续下一轮。图里的 **规划器** 决定要做哪些步骤，**调度器** 决定已提交的任务什么时候能跑。这两个角色在 Pi 中有各自的源码入口。

## 图里的模块对应到哪里

| 架构图中的概念 | 路线一 `coding-agent` | 路线二 Durable + p3 |
| --- | --- | --- |
| **客户端、接口层**（App / Web / Desktop，FastAPI REST + SSE） | 学终端界面如何通过会话收发消息。也可以用 SDK 嵌入应用，或通过子进程标准输入输出收发 JSON 命令、响应和事件。[SDK](../packages/coding-agent/docs/sdk.md) · [RPC](../packages/coding-agent/docs/rpc.md) | 学浏览器和 `p3-mac` 怎样连接服务。p3 通过 HTTP 提供网页，通过 Chord 的 WebSocket 连接传递状态和调用。[服务端](../apps/p3/src/server.ts) · [浏览器入口](../apps/p3/src/web/page.tsx) |
| **运行时服务、会话上下文**（`AgentRuntimeService`、`ConversationContextManager`） | 学 `createAgentSession()` 怎样选模型、装配工具和扩展，以及 `AgentSession` 怎样准备上下文、接收新消息。[会话组装](../packages/coding-agent/src/core/sdk.ts) · [上下文压缩](../packages/coding-agent/docs/compaction.md) | 学 p3 怎样把输入路由到会话进程，由它打开 `Harness` 并提交给具体对话。上下文、消息和运行状态由 Durable 管理。[会话进程](../apps/p3/plugins/harness/worker.ts) · [Durable 基本概念](../packages/durable/README.md#concepts) |
| **数据仓储**（`AgentRepository`、`SqliteAgentRepository`） | 学 `SessionManager` 如何用 JSONL 记录会话、分支和压缩结果，恢复时如何重建上下文。JSONL 是每行保存一条 JSON 记录的文件格式。[会话存储](../packages/coding-agent/docs/sdk.md#session-storage) · [文件格式](../packages/coding-agent/docs/session-format.md) | 学 Durable 的存储接口如何保存对话、任务和检查点。p3 为会话开 SQLite 数据库，用 Chord 管理数据库，再通过 Durable 的 `StoreStorage` 接入。[工作进程的数据库](../apps/p3/src/worker.ts) · [存储接入](../apps/p3/plugins/harness/worker.ts) · [Durable 存储选项](../packages/durable/README.md#storage) |
| **总控编排、ReAct 工作节点、模型接口**（`OrchestratorHarness`、`ReActHarness`、`ChatModel`） | 学 `agent-core` 的基本循环。模型要求调用 `read`，程序执行后把内容交回模型，模型再决定继续调用工具还是回答。模型请求走 `pi-ai`。[智能体循环](../packages/agent/src/agent-loop.ts) · [统一模型接口](../packages/ai/src/models.ts) | 学 Durable 如何用 `pi.generation` 和 `pi.tool` 实现同样的循环，让生成任务等待工具结果，再进入下一轮。模型请求也走 `pi-ai`。[生成任务](../packages/durable/src/harness/generation.ts) · [工具任务](../packages/durable/src/harness/tool.ts) |
| **规划、分析、验证、工作节点工厂**（`PlannerHarness`、`worker_factory`） | 学角色怎样配置、实例化、串联和并行。子代理扩展示例用 Markdown 定义 `scout`、`planner`、`worker`、`reviewer`，为子代理启动独立的 `pi` 进程。也有单独的只读规划模式示例。[子代理示例](../packages/coding-agent/examples/extensions/subagent/README.md) · [规划模式](../packages/coding-agent/examples/extensions/plan-mode/README.md) | 学 p3 怎样用 Runner 启动会话进程，以及 `subagent` 怎样在该会话中创建自己的子对话，配置模型和工具。Durable 的规划示例把模型提交的计划保存到文档。[会话 Runner](../apps/p3/plugins/runner/worker-process.ts) · [p3 子代理](../apps/p3/plugins/harness/subagents.ts) · [Durable 规划示例](../packages/durable/test/examples/26-plan-mode.ts) |
| **持久化任务控制与任务图调度**（`TaskGraphController`、`TaskGraphScheduler`） | 学一轮多个工具的顺序或并行执行，以及示例扩展里的子代理串联。要学保存任务检查点和重启恢复，接着读 Durable。[一轮工具调用](../packages/agent/src/agent-loop.ts) | 学 `TaskScheduler` 怎样运行、等待、唤醒和恢复任务。`TaskGraphView` 从已提交的状态展示当前任务与等待关系，p3 用它观察会话活动。[调度器](../packages/durable/src/harness/scheduler.ts) · [任务图](../packages/durable/README.md#task-graph) · [p3 会话观察](../apps/p3/plugins/harness/worker.ts) |
| **运行时事件、工具审批**（`save_event`、`on_event`） | 学如何订阅消息和工具进度，以及用 `tool_call` 钩子修改参数或在工具执行前询问确认。[扩展事件](../packages/coding-agent/docs/extensions.md) · [确认示例](../packages/coding-agent/examples/extensions/permission-gate.ts) | 学如何观察已保存的会话和任务状态。p3 管哪些工具会暴露给模型，Durable 的审批示例演示怎样让一次工具调用等待批准信号，再继续执行。[p3 工具授权](../apps/p3/plugins/tools/worker.ts) · [可恢复审批](../packages/durable/test/examples/44-approval-gate.ts) |
| **能力注册表、Skills、参考资料**（`AgentRegistry`、`SkillRegistry`、`ReferenceProvider`） | 学怎样通过扩展注册工具，发现 Skills 和项目说明，通过 `@文件` 或 MCP 资源给模型提供资料。子代理示例另有角色发现逻辑。[资源加载器](../packages/coding-agent/src/core/resource-loader.ts) · [Skills](../packages/coding-agent/docs/skills.md) · [角色发现](../packages/coding-agent/examples/extensions/subagent/agents.ts) | 学 p3 怎样根据会话能访问的资源，给 Durable 装配模型、工具和提示词。比如 `skills_read` 只读取会话获准使用的 Skills。[能力装配](../apps/p3/plugins/harness/agent-parts.ts) · [Skills 插件](../apps/p3/plugins/prompt/worker.ts) |
| **工具提供器、MCP 服务注册和 HTTP 客户端**（`ToolProvider`、`McpServerRegistry`、`McpHttpToolClient`） | 学终端 Pi 如何读取 MCP 配置、查看连接状态、发现工具、调用工具和读取资源。HTTP 传输的实现是 `StreamableHttpTransport`。[终端 Pi 的 MCP](../packages/coding-agent/docs/mcp.md) · [HTTP 传输](../packages/mcp/src/transports/streamable-http.ts) | p3 文档把 MCP 留给后续工作。学 Durable 服务怎样接 MCP，可以看 p2 如何管理服务连接，并把发现的工具挂到会话。[p3 后续工作](../apps/p3/docs/base.md#out-of-the-base-for-later-packages) · [p2 连接管理](../apps/p2/plugins/mcp/instances.ts) · [p2 工具接入](../apps/p2/plugins/mcp/tools.ts) |
| **外部 MCP 数据服务**（图中为 .NET） | 上面的 MCP 客户端可以用来学连接外部服务。图中的 .NET 数据服务是独立实现，需要另外准备。 [MCP 客户端示例](../packages/mcp/README.md) | p2 的实现能用来学服务端工具接入和状态管理。外部服务负责提供真正的数据和工具。 [p2 MCP 工作进程](../apps/p2/plugins/mcp/worker.ts) |

## 两条路线分别怎么读

### 路线一 `coding-agent`

1. 用「读 `README.md` 并总结」跟一遍 `session.prompt()`。从输出事件往回找，确认模型调用、工具执行和工具结果各在哪一层。[最小 SDK 示例](../packages/coding-agent/examples/sdk/01-minimal.ts) · [智能体循环测试](../packages/agent/test/agent-loop.test.ts)
2. 看 `scout → planner` 和 `worker → reviewer → worker` 两组工作流。弄清每个角色用什么工具，前一步结果如何给下一步，以及失败时怎样终止。再看 `tool_call` 确认示例，理解在哪里拦截一次调用。[子代理扩展](../packages/coding-agent/examples/extensions/subagent/README.md) · [确认示例](../packages/coding-agent/examples/extensions/permission-gate.ts)
3. 沿一个 MCP 工具从配置读到实际调用。区分服务是否连上、工具是否被发现、工具是否会出现在下一轮模型请求中。[MCP 文档](../packages/coding-agent/docs/mcp.md) · [MCP 扩展](../packages/coding-agent/src/extensions/mcp/index.ts)

读完应能画出一条路径。用户消息进入会话，模型选择工具，应用执行或拦截，结果返回模型，事件传回客户端。

### 路线二 Durable + p3

1. 用假模型重看同一轮任务。找出工具调用如何变成 `pi.tool`，工具结果如何写入存储，生成任务怎样继续。[编码工具示例](../packages/durable/test/examples/16-coding-tools.ts)
2. 对照规划、子任务和审批三个示例。先看计划如何保存，再看子任务如何等待、何时恢复，以及批准信号怎样唤醒工具调用。[规划示例](../packages/durable/test/examples/26-plan-mode.ts) · [子任务与重启示例](../packages/durable/test/examples/23-child-tasks.ts) · [审批示例](../packages/durable/test/examples/44-approval-gate.ts)
3. 从 p3 的网页入口跟到会话进程和 `target.submit()`。再跟权限测试里的 `bash`、`write`、`edit` 如何被逐项收回，最终只留下 `read`。[p3 端到端测试](../apps/p3/plugins/harness/test/e2e.test.ts) · [工具权限测试](../apps/p3/plugins/tools/test/worker.test.ts)
4. 如果目标应用要在服务端接 MCP，把 p2 的连接管理和工具适配作为补充阅读。[p2 连接管理](../apps/p2/plugins/mcp/instances.ts) · [p2 工具接入](../apps/p2/plugins/mcp/tools.ts)

读完应能解释一件事。如果服务在两个并行任务尚未汇总时重启，哪些状态已经保存，谁负责恢复任务，以及当前会话还能使用哪些工具。

## 复现整张图还要补的部分

- **计划变成可执行依赖图。** 如果模型先给出「分析 A、分析 B、最后验证汇总」，应用还需要定义计划格式、校验步骤间的依赖，并把它转换为 Durable 任务。仓库提供了规划示例、子代理、并行子任务和等待机制，`TaskGraphView` 负责显示当前任务状态。[并行子任务示例](../packages/durable/test/examples/42-parallel-children.ts)
- **独立的资料提供器。** 仓库有 Skills、文件和 MCP 资源入口。若图里的 `ReferenceProvider` 还负责从文档库自动检索、排序和引用资料，需要另外实现这一层。
- **图上选定的协议和框架。** 需要原样复现时，还要补 FastAPI REST + SSE 接口层、LangChain 或 LangGraph 适配，以及图中的 .NET MCP 数据服务。Pi 在当前仓库中提供的是 SDK、进程间 RPC、Chord WebSocket、自己的执行循环和 MCP 客户端。
