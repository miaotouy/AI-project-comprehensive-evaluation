# OpenCode 仓库分布调查笔记

> 调查对象：`https://github.com/anomalyco/opencode`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`5e182e053d58bbaf020ec73af63bce84acbf90c0`（分支：`dev`）
>
> 调查方式：采用仓库分布统一工具生成的跟踪文件统计，静态复查 workspace、入口、依赖、构建与发布配置
>
> 调查范围：代码、文档、测试与工程资产分布；重点覆盖 Rust 原生客户端、模型库和现有 JavaScript 服务的关系
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

OpenCode 是以 Bun、TypeScript 和 Turborepo 为主的多运行时 monorepo。当前根清单版本为 2.5.1。Web App 仍是最大源码区，新增的 Rust 原生终端客户端所在目录居第二，超过负责会话与执行的 TypeScript Core。Rust 还用于独立的模型协议库与进程守护组件，这三处的职责各自独立。

`opencode-native` 接管的是终端客户端一侧：它连接已有服务，或启动随包附带、经配置指定或位于 PATH 的 TypeScript 服务程序。会话与工具执行仍由所连接的服务处理。Rust AI 库是并行实现，在原生 CLI 的 Cargo 清单和主线运行路径中，本次未找到其作为会话传输层的接线。

## 规模与布局

统计以 Git 跟踪文件为范围。源码按扩展名识别，行数含空行与注释；测试按目录及文件名模式识别，文件数可包含夹具和快照。一级目录中的行数均为源码物理行。

| 指标 | 2026-12-11 | 较 2026-11-04 快照 |
| --- | ---: | ---: |
| Git 跟踪文件 | 16,432 | +7,211 |
| 可识别源码文件 | 9,788 | +3,846 |
| 源码物理行 | 2,183,712 | +1,093,747 |
| 文档文件 / 文档行 | 2,460 / 663,468 | +1,583 / +410,644 |
| 测试文件 / 测试源码行 | 3,099 / 695,910 | +1,134 / +307,610 |

测试文件数与源码文件数之比约为 31.7%，测试源码行占全部源码行约 31.9%；这两项是分布指标。TypeScript 为 1,712,991 行（78.4%），Rust 为 380,914 行（17.4%），CSS 为 83,125 行（3.8%）。同口径旧快照的 Rust 为 13,923 行。

| 物理目录 | 跟踪文件 | 源码行 | 职责 |
| --- | ---: | ---: | --- |
| `packages/` | 12,346 | 2,021,710 | 产品运行时与客户端、工具链和共享包 |
| `services/` | 3,710 | 152,641 | 站点、更新与文件服务等独立部署单元 |
| `script/` | 112 | 6,911 | 构建、生成与维护脚本 |
| `.github/` | 104 | 1,836 | CI、发布与仓库协作配置 |

| 主要区域 | 跟踪文件 | 源码行 | 职责 |
| --- | ---: | ---: | --- |
| `packages/app` | 1,500 | 416,854 | Solid Web App，供 Electron 复用 |
| `packages/cli-rs` | 2,274 | 382,254 | Rust 终端客户端、协议绑定、本地状态、插件宿主及对照工具 |
| `packages/core` | 1,245 | 319,230 | TypeScript 会话、模型解析、工具及权限服务 |
| `packages/gui-plugins` | 1,308 | 158,917 | GUI 插件与相关界面 |
| `services/site` | 3,671 | 150,704 | 站点实现及内容资产 |
| `packages/tui` | 621 | 130,031 | TypeScript/OpenTUI 终端界面 |
| `packages/ai` | 1,004 | 108,719 | TypeScript 模型协议库 |
| `packages/ai-rs` | 89 | 34,696 | Rust 模型协议库及录制回放适配 |

## 终端、服务与 AI 库的运行关系

- **TypeScript 主线**：根脚本 `dev` 启动 `packages/cli/src/index.ts`。CLI、Web、Electron 和 SDK 分别提供操作入口；服务包实现 HTTP 契约，Core 管理 SQLite 会话、生成步骤和工具。Electron 渲染层复用 App，主进程管理服务连接，并给匹配 sidecar 源的请求加上服务凭据（`packages/desktop/src/main/service/sidecar-credentials.ts`）。服务还提供独立的 workerd profile，复用路由并用宿主存储适配（`packages/server/src/workerd.ts`）。
- **Rust 原生客户端**：`opencode-native` 先处理显式服务器地址或独立服务选项；一般启动从注册状态发现服务，必要时启动 TypeScript `opencode serve`。独立服务跟随客户端的标准输入租约。客户端通过 HTTP 与事件流管理会话视图，另用 WebSocket 连接 PTY 等接口；客户端本地偏好和 TUI 存储与 TypeScript 端共享相应路径。服务选择见 `packages/cli-rs/crates/service/src/connect.rs:161-230`，可执行文件选择与启动参数见同目录 `ts_command.rs:16-66`。客户端的本地状态和服务持有的会话历史由此分属两层。
- **Rust AI 库**：`packages/ai-rs` 是独立 Cargo workspace，有模型协议库和录制回放库。它提供 Rust 调用者的 `Provider::model` 和 `Client::stream`，复用 TypeScript 侧的 HTTP 录制夹具作为行为对照。此处的调用者接口，与 Rust CLI 面向 OpenCode 服务的客户端接口，是两层不同的契约（`packages/ai-rs/crates/opencode-ai/src/client.rs:55-117`、`.github/workflows/check-ai-rs.yml`）。

根 workspace 覆盖产品包、嵌套插件、数据包与服务。TypeScript 协议客户端及 Rust 的 API 代码由同一生成命令更新；生成文件计入源码体量。进程守护组件另有自己的 Cargo 与发布配置。这里的 Rust 分布反映客户端、库和系统组件并行存在，不能用 Rust 行数估计服务端迁移进度（`packages/client/package.json:32`、`.github/workflows/release-process-daemon.yml`）。

## 文档、测试与发行

- **文档**：`services/site` 有 1,942 份、610,398 行，约占文档文件数的 79%；站点内容与语言副本按独立文件计数。插件目录另有 88 份文档；原生客户端的 226 份包括架构、插件 ABI、测试和 parity 差异说明。根文档、开发规范与规格分布于根目录、`.opencode` 和 `specs`。
- **测试**：按源码行，Core 为 196,126 行（548 个识别文件），App 为 124,985 行（537 个），原生 CLI 为 81,478 行（218 个），TypeScript AI 为 66,680 行（606 个）。App 有 Playwright 路径，原生客户端有 Cargo 测试和跨实现 parity，AI 两端有录制回放。原生 CLI 的 parity 辅助文件、AI 录制、生成协议绑定和站点资产保留在全仓口径；未另算排除后的体量。
- **发行**：主线发布从 `packages/cli` 构建 TypeScript 发行物；另有独立工作流构建 Rust `opencode-native`，配置 Linux、macOS 和 Windows 目标，将指定版本的 TypeScript 服务一同打包，按 `cli-rs-v…` 发布预览，与主线更新渠道分开。Web 与 Electron 共享渲染实现，Rust 与 TypeScript 终端客户端共享服务协议。发布依据见 `.github/workflows/release.yml:180-245` 和 `.github/workflows/release-cli-rs.yml:1-34,80-168`。

## 证据边界

浅克隆中可见的第一父链从 2026-08-04 到 2026-12-11，共 4,414 次提交，其中近 90 天 4,036 次。长期提交节奏需要完整历史。构建、安装、主线与预览版共存、热切换和跨平台运行均未实测。

## 关键源码索引

- `package.json`、`turbo.json`：Bun workspace 和任务编排。
- `packages/cli-rs/Cargo.toml`、`packages/cli-rs/crates/service/src/connect.rs`：原生终端客户端及服务选择。
- `packages/ai-rs/Cargo.toml`、`packages/ai-rs/crates/opencode-ai/src/client.rs`：独立模型库及调用入口。
- [LLM 渠道管理](../LLM渠道管理/OpenCode-LLM渠道管理调查笔记.md) · [Agent 工具与执行](../Agent工具/OpenCode-Agent工具调查笔记.md) · [已调查能力汇总](../已调查能力汇总/OpenCode-已调查能力汇总.md)
