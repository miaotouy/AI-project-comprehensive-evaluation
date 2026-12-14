# Codex 仓库分布调查笔记

> 调查对象：`https://github.com/openai/codex`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`a68d0012f437afaee6e69b76f502a746cb943a36`（分支：`main`）
>
> 调查方式：Git 跟踪文件机械统计（`统计仓库.ps1` 口径），并复核 Cargo workspace、Bazel 构建、pnpm workspace、发布工作流与各运行时入口
>
> 调查范围：模块、语言、文档、测试和跨平台代码组织；未运行构建与测试
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

当前快照跟踪 11,137 个文件，其中可识别源码 7,774 个文件、2,728,580 行；文档 349 个文件、22,393 行；按路径识别的测试 1,770 个文件、695,021 源码行。相较 2026-11-04 快照，源码增加 368,979 行（15.6%）。

## 结论摘要

Codex 的原生 CLI、TUI 和 app-server 共用一个 Rust Cargo workspace，共 175 个成员。Cargo 承担开发构建，Bazel 参与发行和原生依赖编排，pnpm 工作区承载三个发布包。按可识别源码行数，Rust 占 96.2%；最大物理目录由 core 变为 TUI。Python 主要分布在 SDK、运行时打包和仓库脚本；TypeScript 文件大多是协议生成绑定。

## 统计口径与仓库形态

统计只覆盖当前 commit 的 Git 跟踪文件，规则见[调查指南](调查指南.md)，由[统计仓库.ps1](统计仓库.ps1) 生成底稿。顶层目录分工如下：

| 顶层目录 | 文件数 | 角色 |
| --- | ---: | --- |
| `codex-rs` | 10568 | Rust workspace 主体：CLI、TUI、core、app-server、沙箱、协议与各能力 crate |
| `sdk` | 126 | Python SDK、Python 运行时打包、TypeScript SDK |
| `scripts` | 58 | 打包、安装、MCP 一致性、仓库自检等 Python/Shell 脚本 |
| `.github` | 137 | CI、发布、策略与自动化工作流 |
| `third_party` | 94 | v8、voice、wezterm、wine、powershell 的 Bazel 构建胶水 |
| `tools` | 31 | `argument-comment-lint` 等仓库内开发工具 |
| `patches` | 34 | Bazel 规则、rusty_v8 与 Windows 工具链补丁 |
| `bazel` | 28 | Bazel 平台、规则、模块与工具链定义 |
| `codex-cli` | 9 | npm 包 `@openai/codex` 的包装与容器脚本 |
| `docs` | 15 | 面向用户/贡献者的独立文档 |
| `.vscode`、`.cargo` | 4 | 编辑器与 Cargo 本地配置 |
| 根目录文件 | 33 | 构建入口与仓库级配置 |

构建编排分三层，统一任务入口是根目录的 `justfile`：

- Cargo 负责开发态的编译与测试。
- Bazel 负责可复现发行和 v8、voice 等原生依赖，规则分布在 `MODULE.bazel`、`BUILD.bazel`、`defs.bzl` 与 `bazel/` 目录。
- pnpm 工作区只承载三个发布包：`codex-cli`、`sdk/typescript`、`codex-rs/responses-api-proxy/npm`。

## 1. 模块分布与量级

`codex-rs` 集中 2,653,257 行，占可识别源码 97.2%。TUI 较上一快照多 142,257 行，core 多 78,600 行；两者合计 1,211,576 行。主要区域如下：

| 区域 | 文件 / 行数 | 说明 |
| --- | ---: | --- |
| `codex-rs/tui` | 3185 / 628510 | 终端界面；文件数被 1,628 个 `.snap` 快照与动画帧夹具抬高 |
| `codex-rs/core` | 1340 / 583066 | Agent 主循环、模型交互、会话与工具编排核心 |
| `codex-rs/app-server` | 434 / 235906 | 面向 IDE/客户端/SDK 的 JSON-RPC 服务端 |
| `codex-rs/ext` | 410 / 99878 | 17 个 workspace 成员，覆盖 MCP、技能、网页检索、图像、记忆等扩展及共享接口 |
| `codex-rs/exec-server` | 223 / 78788 | 执行服务与协议 |
| `codex-rs/core-plugins` | 121 / 54661 | 核心插件宿主 |
| `codex-rs/app-server-protocol` | 1275 / 51854 | 协议契约区：333 份 JSON schema + 842 份生成 TypeScript 绑定 |
| `codex-rs/rmcp-client` | 133 / 49508 | MCP 客户端 |
| `codex-rs/cli` | 148 / 48134 | `codex` 二进制入口与子命令 |
| `codex-rs/thread-store` | 90 / 44041 | 会话线程持久化 |
| `codex-rs/network-proxy` | 87 / 39894 | 网络代理与出站控制 |
| `codex-rs/windows-sandbox-rs` | 127 / 31454 | Windows 沙箱实现 |
| `sdk/python` | 89 / 30733 | Python SDK（含文档、示例与测试） |

Cargo workspace 的 `members` 收录 175 个 crate，按能力域分层，目录深度普遍为 1 至 2 层，模块边界基本与 crate 边界一致。

| 能力域 | 代表 crate |
| --- | --- |
| 产品面 | `core`、`tui`、`app-server` |
| 平台沙箱 | `linux-sandbox`、`windows-sandbox-rs`、`mxc-sandbox`、`bwrap` |
| 契约层 | `config`、`protocol`、`app-server-protocol` |
| 会话与状态层 | `agent-graph-store`、`agent-identity`、`rollout`、`state` |
| 云端配套层 | `cloud-client`、`cloud-config`（保留云 API 客户端和托管配置层；独立 `cloud-tasks` 已移除） |
| 代码模式 | `code-mode`、`code-mode-host`、`code-mode-runtime` |
| 通用工具 | 大量 `utils/*` 小 crate |

## 2. 语言分布与运行时分工

| 语言 | 文件 | 行数 | 占可识别源码 |
| --- | ---: | ---: | ---: |
| Rust | 6523 | 2625174 | 96.21% |
| Python | 216 | 69537 | 2.55% |
| TypeScript | 869 | 13342 | 0.49% |
| C | 7 | 5977 | 0.22% |
| Shell | 37 | 5526 | 0.20% |
| PowerShell | 10 | 2554 | 0.09% |

Rust 承担产品主体。Python 主要用于 SDK、运行时打包和工程脚本。869 个 TypeScript 源码文件中，有 842 个位于 `app-server-protocol/schema/typescript`，属协议生成绑定；其余文件主要分布在 SDK 和工程配套。在 `codex-rs`、`sdk`、`codex-cli` 的产品入口，本次找到的聊天界面是 Rust TUI。C 主要来自 V8 等原生依赖配套，PowerShell 多用于 Windows 安装与构建。

## 3. 文档分布

按扩展名共识别 349 个文档文件、22,393 行。根 `docs/` 有 15 份，含安装、配置、命令与沙箱等入口，部分仅提供官网跳转。工作区内的解释材料与资源共置：TUI 计入 78 份，技能目录 26 份、core 16 份、memories 8 份。app-server 的 README 作为单份长文档计入 1,418 行，集中说明 RPC 与通知；TUI、Skills 和 Memories 计数混有夹具与能力素材。

## 4. 测试分布

按路径识别 1,770 个测试文件、695,021 源码行。测试文件数 / 源码文件数为 22.8%；测试源码行 / 可识别源码行为 25.5%。测试文件数含夹具，源码文件中的内联 Rust 测试也可能未被路径规则单列。

| 区域 | 测试文件 / 源码行 |
| --- | ---: |
| `codex-rs/core` | 583 / 276794 |
| `codex-rs/app-server` | 226 / 156645 |
| `codex-rs/tui` | 440 / 110269 |
| `codex-rs/exec-server` | 47 / 21574 |
| `codex-rs/ext` | 43 / 19054 |
| `codex-rs/cli` | 56 / 16652 |
| `codex-rs/rmcp-client` | 28 / 13268 |
| `sdk/python` | 22 / 6883 |

Rust 测试的本地入口由 justfile 的 test 目标调用 cargo nextest；SDK 与脚本测试保留各自入口（`justfile:81-98`、`sdk/typescript/package.json:34-43`）。

测试按对象划分：终端渲染使用 insta 快照，app-server 与 exec-server 各自配有协议测试和集成测试，Python 与 TypeScript SDK 则维护独立的测试套件与一致性夹具。

## 5. 跨平台与发布组织

发行矩阵覆盖 macOS、Linux、Windows 的 x86-64 与 ARM64；macOS 和 Linux 矩阵单列 app-server 包。Windows 走独立工作流。

| 平台 | 发行目标 |
| --- | --- |
| macOS | `aarch64-apple-darwin`、`x86_64-apple-darwin` |
| Linux | `x86_64-unknown-linux-musl`、`aarch64-unknown-linux-musl`，发行物刻意采用 MUSL 静态链接 |
| Windows | `x86_64-pc-windows-msvc`、`aarch64-pc-windows-msvc` |

安装渠道有四条：

- `install.sh` 与 `install.ps1`：默认从 `releases.openai.com` 下载，失败时回退 GitHub Releases。
- npm 包 `@openai/codex`。
- Homebrew cask。
- winget 打包脚本。

沙箱能力按操作系统各有一套 crate 实现：

| 平台 | 沙箱 crate | 说明 |
| --- | --- | --- |
| Linux | `linux-sandbox`、`bwrap` | `bwrap` 为 vendored 的 bubblewrap |
| Windows | `windows-sandbox-rs`、`windows-sandbox-service`、`mxc-sandbox` | 受限令牌与 MXC 路径 |
| macOS | `sandboxing` | Seatbelt 平台实现 |

三者由 `sandboxing`、`process-hardening`、`arg0` 统一编排。Bazel 侧为 Windows 工具链、v8 与原生依赖维护了一组补丁，`patches/` 下共 34 个文件。

## 6. 工程配套与结构特征

仓库的工程配套密度显著高于同类客户端项目：`.github/workflows` 有 31 个文件，覆盖 Rust CI（含 nextest 平台矩阵与全量作业）、Bazel、cargo-deny、codespell、blob 体积策略、CLA、issue 自动化、Python SDK 与 python-runtime 的独立构建/发布、r2 发布、rusty-v8 与 v8 canary 等。`justfile` 暴露了格式化、clippy、nextest、Bazel 构建/测试、`build-for-release` 与配置/schema 生成等入口；`tools/argument-comment-lint` 是仓库自有的 lint 工具，`third_party/` 为 v8、voice、wezterm、wine、powershell 提供 Bazel 集成。

协议 crate 输出 JSON schema 与 TypeScript 绑定供客户端共用；TUI 则跟踪大量渲染快照与动画夹具。在这两个区域，文件数会同时反映契约或夹具维护工作，源码行数更适合比较实现体量。扩展 workspace 成员按 MCP、Skills、搜索、图片、记忆等能力组织。

## 7. 设计取舍与已确认边界

Rust workspace 共用协议类型和平台无关的运行时，Cargo/nextest 服务本地开发，Bazel 管理部分发行构建与原生依赖。协议类型与生成绑定需要同步维护。各系统沙箱在共享选择和权限配置下实现，具体限制由平台后端施加。

图形桌面应用、编辑器扩展与云端 Agent 属于本仓之外的发行面（README 指向 IDE 安装页与 Codex App 页面）。README 所述平台支持与工作流中的发行矩阵只反映构建配置存在，各平台的可用功能以对应发行渠道为准。

## 8. 未验证事项

构建、测试、发行和安装均未执行。浅克隆的 first-parent 记录覆盖 2026-09-08 至 2026-12-11：4,636 次主线提交，近 90 日 4,402 次。提交量适用于这段本地可见窗口；长期节奏仍需完整历史。

## 9. 关键源码索引

- `codex-rs/Cargo.toml`：175 个成员的 workspace 清单与共享依赖
- `codex-rs/cli/Cargo.toml`、`codex-rs/cli/src/main.rs`：`codex` 二进制入口
- `codex-rs/core/`：Agent 核心运行时
- `codex-rs/app-server-protocol/schema/`：协议 JSON schema 与生成 TypeScript 绑定
- `codex-rs/tui/`：终端界面
- `sdk/python/`、`sdk/typescript/`：两套 SDK
- `codex-cli/package.json`：npm 包 `@openai/codex`
- `.github/workflows/rust-release.yml`、`rust-release-windows.yml`：发行目标矩阵
- `justfile`：构建、测试与 schema 生成任务入口
