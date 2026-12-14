# Dify 仓库分布调查笔记

> 调查对象：`https://github.com/langgenius/dify`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`156d880f1406b5d66e5db44e41686bab15a3d9b4`（分支：`main`）
>
> 调查方式：采用统一 Git 跟踪文件统计底稿，静态复核工作区清单、服务与命令行入口、部署和测试配置
>
> 调查范围：模块、语言、文档、测试、部署与跨平台代码组织；未运行构建与测试
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Dify 是以 Python 服务端和 TypeScript Web 前端为主体的应用平台仓库。共享接口契约、UI 组件和组件文档放在 `packages`；独立的 Python Agent 服务、Go 沙箱运行程序和 difyctl 命令行各有自己的入口。当前快照有 19,312 个跟踪文件，源码约 331.5 万物理行，Python 和 TypeScript 合计占 97.1%。相比 2026-11-04 快照，源码增加 669,701 行，其中 API 区域增加 384,162 行，Web 区域增加 190,228 行。

## 统计与模块分布

| 指标 | 当前快照 | 较 2026-11-04 |
| --- | ---: | ---: |
| Git 跟踪文件 | 19,312 | +3,479 |
| 可识别源码 | 15,669 文件 / 3,315,134 行 | +3,014 文件 / +669,701 行 |
| 文档 | 370 文件 / 99,445 行 | +152 文件 / +27,004 行 |
| 测试 | 6,416 文件 / 1,666,121 源码行 | +1,466 文件 / +387,514 行 |

各区域的文件数包括该区域的全部跟踪文件，行数按可识别源码统计。

| 区域 | 文件 / 源码行 | 主职责与入口 |
| --- | ---: | --- |
| `api` | 6,377 / 1,639,180 | HTTP API、应用和工作流调度、持久化、Celery 任务；服务与 worker 在 Compose 中分开 |
| `web` | 9,739 / 1,221,347 | 管理控制台、工作流编辑和公开应用；页面与通用组件主要在 app，垂直功能也集中在 features（1,261 文件 / 267,155 行） |
| `packages` | 1,909 / 320,583 | 共享契约、UI 与工具链；contracts 有 289 文件 / 221,749 行，组件包 dify-ui 有 267 文件 / 42,612 行 |
| `dify-agent` | 284 / 62,000 | Python Agent 服务、运行循环、模型与工具适配；见 `dify-agent/src/dify_agent/server/` |
| `cli` | 237 / 22,041 | difyctl 命令及打包脚本；入口与发布脚本见 `cli/package.json` |
| `dify-agent-runtime` | 98 / 19,322 | Go 运行程序、会话与快照，程序入口见 `dify-agent-runtime/cmd/runner/main.go` |
| `e2e` | 172 / 15,016 | 独立端到端测试工作区 |
| `sdks` | 54 / 6,542 | 外部调用客户端，含 Node.js 与 PHP |

根清单固定 Node `^24.24.0` 与 `pnpm@12.25.1`；工作区模板、依赖目录和共享包成员由 `pnpm-workspace.yaml` 管理。文件规模反映物理分布：契约与测试的源码都计入所在目录，目录的行数同时包含运行代码和配套实现。

## 语言、文档与测试

| 语言 | 源文件 | 源码行 | 占比 |
| --- | ---: | ---: | ---: |
| Python | 6,381 | 1,706,822 | 51.5% |
| TypeScript | 8,903 | 1,513,714 | 45.7% |
| JavaScript | 159 | 62,534 | 1.9% |
| Go | 89 | 19,051 | 0.6% |

Python 主要承载 API 与 Agent 服务；TypeScript 分布于 Web、包和命令行；Go 集中于 Agent 沙箱运行程序。前两种语言的占比按未四舍五入的源码行数相加。

文档按扩展名统计。文件数主要分布于 packages（86，其中 dify-ui-docs 有 74）、openspec（77）、docs（53）和 web（47）。API 只有 28 个文档文件，却占 69,384 文档行，其中 `api/openapi/` 下的 4 个文件合计 65,461 行。文档行数因此受接口材料影响较大，独立主题需按目录用途判断。

测试集中于 Web（2,864 文件 / 580,865 源码行）和 API（2,812 文件 / 971,503 源码行），另有共享包（281 文件）、端到端（172 文件）、CLI（106 文件）和 Agent（104 文件）。API 测试主要放在 `api/tests/`，Web 测试以 app 与 features 邻近的测试为主。按两类文件计数相除，测试文件数约为源码文件数的 40.9%；测试类别包含夹具与测试资源，此比率只用于分布对照。

## 部署与平台证据

`docker/docker-compose.yaml` 定义自托管的 Web、API、WebSocket、worker、sandbox 和 Plugin Daemon 等服务，并拆出 External Agent 与 KnowledgeFS 升级 worker。另有独立 CLI 构建脚本，以及 Go 运行程序的 Linux 专属隔离实现和其他平台分支（`dify-agent-runtime/internal/server/hardening_linux.go`、`dify-agent-runtime/internal/server/hardening_other.go`）。这些文件支撑各执行面的静态分界；各发行包和运行环境的可用性须在对应平台验证。

## 已确认边界与未验证事项

- 统计基于 Git 跟踪文件，保留资源、翻译、接口材料和测试夹具；源码按扩展名统计物理行，包含空行和注释。
- 当前浅克隆可见的 first-parent 主线为 3,573 个提交，跨度 2026-08-15 至 2026-12-11，共 118 天，约 908.39 次/30 天；最近 90 天可见 2,869 个主线提交。频率只描述当前可见历史。
- 未运行 Docker Compose、Web 构建、Python 服务、CLI 或测试。

## 关键源码索引

- `package.json`、`pnpm-workspace.yaml`：Node/pnpm 工具链及工作区。
- `docker/docker-compose.yaml`：服务与外部运行组件的部署拓扑。
- `packages/contracts/`、`packages/dify-ui/`：共享接口契约与 UI 组件。
- [Dify 已调查能力汇总](../已调查能力汇总/Dify-已调查能力汇总.md)：从物理目录回到产品能力及各专题证据。
