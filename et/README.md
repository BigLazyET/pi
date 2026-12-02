# Pi 应用与本地运行

仓库里有两条智能体实现路线。终端里的 `pi` 由 `packages/coding-agent` 和 `packages/agent` 实现。p2 和 p3 用 `packages/durable` 运行智能体。两条路线共用 `packages/ai` 来访问模型服务。

- [各包职责与依赖](packages.md) 解释 `packages/` 下的 12 个包，以及终端 `pi` 和 p3 实际依赖哪些包。
- [两条学习路线](learning-paths.md) 用同一个读文件的例子，分别跟踪终端 `pi` 和 Durable + p3。
- [Agent Harness 架构图对照](harness-map.md) 逐项对应图里的概念、两条路线的学习重点和源码入口。

## `apps/` 里的六个目录

`p2`、`p3`、`p4` 是可单独运行的服务，负责运行会话和保存数据。带 `-mac` 或 `-windows` 的目录是桌面客户端，把服务提供的网页放进系统原生窗口。

| 目录 | 应用形态 | 平台和依赖 |
| --- | --- | --- |
| [`p2`](../apps/p2/README.md) | 较早的自托管原型，提供网页和终端界面。 | 仓库有 macOS、Linux、Android（Termux）的运行或开发记录。服务需要 Node.js 22.19 起，终端界面需要 26.5.1 起。Windows 浏览器也可访问已部署的服务。见 [运行记录](../apps/p2/docs/handoff.md)。 |
| [`p2-mac`](../apps/p2-mac/README.md) | Mac 菜单栏应用。能启动 p2，也能接入已运行的 p2。 | macOS 14 起。开发版可以从已准备好的源码启动 p2。夜间安装包内置 p2 和 Apple Silicon 版 Node.js。 |
| [`p3`](../apps/p3/README.md) | Pi Roam 服务，带 `p3` 管理命令和网页。 | 服务支持 macOS、Linux、Android，要求 Node.js 26.3.1 起。Windows 目前不能原生运行服务。网页入口见 [服务端代码](../apps/p3/src/server.ts)。 |
| [`p3-mac`](../apps/p3-mac/README.md) | Mac 桌面客户端。打开前需要先在同一台 Mac 上启动 p3。 | Apple Silicon，macOS 26 起。 |
| [`p3-windows`](../apps/p3-windows/README.md) | Windows 桌面原型，目前显示随应用附带的演示页。 | Windows 11，x64 或 ARM64。真实 p3 服务尚未接入。 |
| [`p4`](../apps/p4/README.md) | 在 p3 旁边重建的服务，有 `p4` 管理命令和网页。 | 服务支持 macOS、Linux、Android，要求 Node.js 26.3.1 起。Windows 目前不能原生运行服务。仓库列出的网页最低版本是 Chrome 102、Safari 26.2、Firefox 147。 |

## p2 和 p3 的区别

两者都用独立进程运行每个会话。用户最容易感受到的是项目怎么组织，以及谁可以使用某项资源。

| | p2 | p3 |
| --- | --- | --- |
| 内容组织 | 项目把一组会话归在一起，并为新会话指定默认机器和文件夹。 | 工作区能容纳会话、笔记、清单和画布等。一个会话本身也是带智能体的工作区。 |
| 权限与分享 | 项目由所有者管理，访客可通过分享链接进入。 | 可以给个人、群组或会话里的智能体授予某项资源的权限，例如允许它读笔记或编辑画布。 |
| 启动与数据 | 在 `apps/p2` 执行 `npm start`，默认端口 `8788`，默认数据目录为 `~/.pi/p2`。 | 用 `p3` 启动，可用 `p3 status`、`p3 stop` 管理。默认端口 `8789`，默认数据目录为 `~/.pi/p3/default`。两套服务可以并行运行。 |

见 [p2 项目与分享说明](../apps/p2/README.md)、[p3 工作区与权限说明](../apps/p3/docs/base.md)。仓库将后续的插件接口设计放在 p4，p3 的文档记录了这套设计的前一阶段和已实现的功能。见 [p3 文档入口](../apps/p3/docs/README.md)。

## 这台 Mac 的运行准备

本次检查的机器是 Apple Silicon Mac，装有 macOS 和 Safari `26.2`、Node.js `24.14.1`、npm `11.17.0`，也有 Xcode 和 Rust。根目录缺少 `node_modules` 和生成后的模型目录数据。此前执行 `./pi-test.sh --version` 时，启动在加载 `cross-spawn` 的阶段失败。

在仓库根目录准备终端 `pi`：

```bash
npm ci --ignore-scripts
npm run hydrate:model-data
./pi-test.sh --version
./pi-test.sh
```

前两步需要联网。进入终端界面后，可以用 `/login` 连接在线模型服务，或配置对应的 API 密钥。若要从源码运行 p3 或 p4，需要切换到 Node.js 26.3.1 或更新版本。p3 还需在 `apps/p3` 执行 `npm run build:daemon` 来编译终端使用的后台程序。Safari `26.2` 满足仓库列出的 p4 网页要求。见 [根目录开发说明](../README.md#development)、[p3 源码运行说明](../apps/p3/README.md#in-the-repository)。

浏览器自动化测试有自己的准备条件。p2 和 p4 的这类测试需要通过 `CHROMIUM_BIN` 指定 Chromium 可执行文件，p4 还需设置 `P4_BROWSER_TESTS=1`。见 [p2 测试说明](../apps/p2/README.md#tests)、[p4 浏览器测试入口](../apps/p4/src/api/v1/browser.ts)。

这些命令记录的是准备步骤。此次只验证了缺失项，配置完成后的启动仍待验证。
