# 两条学习路线

想学**编码智能体怎么调用模型和工具**，先读 `coding-agent`。想学**智能体怎么作为长期运行的服务，管理会话、恢复工作并限制工具权限**，读 Durable + p3。终端 `pi` 的 SDK 也可以嵌入其他应用，适合直接复用终端 Pi 的交互和编码能力。见 [SDK 文档](../packages/coding-agent/docs/sdk.md)。

两条路线都用同一个问题来跟代码：**「读一下 `README.md`，然后总结。」** 先找用户消息从哪里进入，再找工具列表从哪里来，最后看工具结果怎么回到模型。

如果你手上有一张 Agent Harness 架构图，可以用 [架构图对照表](harness-map.md) 把图里的模块对应到这两条路线，并找到规划、子代理、任务调度、审批和 MCP 的进阶示例。

## 路线一：从 `coding-agent` 学终端 Pi

1. **先看一个完整的调用。** 读 [最小 SDK 示例](../packages/coding-agent/examples/sdk/01-minimal.ts)，找出 `createAgentSession()`、`session.prompt()` 和 `session.subscribe()`。它们分别创建会话、提交消息、订阅输出。该示例使用正常的模型配置，阅读代码时无需运行。
2. **看会话怎样组装。** 在 [SDK 源码](../packages/coding-agent/src/core/sdk.ts) 里搜索 `createAgentSession` 和 `new Agent`。这里选模型、准备工具和设置，然后把 `agent` 包里的 `Agent` 交给 `AgentSession`。再顺着 [会话入口](../packages/coding-agent/src/core/agent-session.ts) 的 `prompt()` 看消息怎么进入智能体。
3. **跟完一次工具调用。** 打开 [`agent-loop.ts`](../packages/agent/src/agent-loop.ts)，找 `streamAssistantResponse` 和 `executeToolCalls`。模型先返回一个 `read` 调用，循环执行它，再把结果加入下一次模型请求。对照 [`read` 的实现](../packages/coding-agent/src/core/tools/read.ts) 和 [智能体循环测试](../packages/agent/test/agent-loop.test.ts)，把「模型说要读」和「程序真的去读」这两步对应起来。
4. **看会话怎样保存和重开。** 读 [SDK 的会话存储说明](../packages/coding-agent/docs/sdk.md#session-storage) 和 [会话格式](../packages/coding-agent/docs/session-format.md)。重点看 `SessionManager` 保存哪些消息、分支和压缩记录，以及重新打开会话时从哪里重建上下文。

读完可以用一句话复述：`coding-agent` 负责组装和保存会话，`agent` 负责跑模型与工具的循环，`ai` 负责对接模型服务。

## 路线二：从 Durable + p3 学服务端

1. **先只看 Durable。** 读 [Durable 的基本概念](../packages/durable/README.md#concepts) 和 [最小 Harness 示例](../packages/durable/test/examples/05-harness.ts)。`Harness` 是打开一份存储后，用来运行对话和任务的入口。示例展示如何创建对话、注册扩展和解析可用工具。
2. **看一轮对话如何保存进度。** 读 [编码工具示例](../packages/durable/test/examples/16-coding-tools.ts)，它用假模型依次触发读文件、编辑和命令调用，再输出回答。顺着 [模型生成任务](../packages/durable/src/harness/generation.ts) 和 [工具执行任务](../packages/durable/src/harness/tool.ts) 看两个任务如何衔接。接着读 [恢复流程](../packages/durable/README.md#persist-and-resume)，对照重新打开存储和调用 `resume()` 时会发生什么。
3. **看 p3 怎样把消息交给 Durable。** 打开 [p3 的会话进程](../apps/p3/plugins/harness/worker.ts)，找 `Harness.open()` 和 `target.submit()`。p3 配好会话的存储、模型和工具，再交给 Durable 执行。可以用 [p3 的端到端测试](../apps/p3/plugins/harness/test/e2e.test.ts) 对照，测试使用假模型走完真实的服务端与会话进程链路。
4. **看 p3 怎样决定给哪些工具。** 先读 [工作区里的智能体权限](../apps/p3/docs/base.md#what-the-agent-gets)，再看 [编码工具插件](../apps/p3/plugins/tools/worker.ts) 和 [权限测试](../apps/p3/plugins/tools/test/worker.test.ts)。测试里逐项收回 `bash`、`write` 和 `edit` 权限，最后工具列表只剩 `read`。这就是应用层的权限如何影响模型下一轮能看到的工具。

读完可以用一句话复述：p3 负责会话进程、工作区和工具授权，Durable 负责执行并保存可恢复的状态，`ai` 负责对接模型服务。
