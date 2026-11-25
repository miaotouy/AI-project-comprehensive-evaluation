# Octopus-SI-OS 仓库分布调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-11-23
>
> 代码快照：`e21d88b6ae536da3f701c9debe73f15807b3fdd6`（分支：`main`）
>
> 调查方式：按 Git 跟踪文件统计，静态复核 workspace、客户端构建配置、运行时制品送入链路和发布工作流
>
> 调查范围：模块与语言分工、文档与测试分布、平台构建、从制品送入到账本落盘的一条运行时路径；测试执行和产品体验留待运行调查
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Octopus-SI-OS 是面向长周期 Agent 任务的实验性运行时，提供 macOS 桌面客户端与终端客户端。仓库分为通用 Rust 运行时、注册表和客户端三层。注册表同时保存 JSON 描述符和可编译的能力包；供应商驱动、工具执行环境等实现包与核心 crate 一起参加 Cargo workspace 构建（`Cargo.toml:1-13`）。

桌面客户端以 Home、Projects、Agents 和 Tasks 为主要操作面（`README.md:24-35`）。CLI 文档把终端描述为同一运行时的另一客户端，可使用同一 Home（`docs/cli.md:1-7`）。

## 模块与语言分布

仓库共有 3,163 个跟踪文件，其中 1,932 个可识别源码文件、797,004 物理行。行数含空行和注释；JSON、锁文件及二进制资源等计入跟踪文件数，源码行按统一扩展名规则计算。

| 区域 | 跟踪文件 | 源码物理行 | 职责 |
| --- | ---: | ---: | --- |
| `registry/` | 1,927 | 480,819 | 接口、工具、Worker 执行环境、制品、验证器和目标模板的描述及配套包 |
| `app/` | 988 | 243,150 | React 界面、Electron 宿主、终端客户端、分发清单及构建脚本 |
| `crates/` | 117 | 63,762 | Rust 入口及通用运行时、策略、接口传输、存储与账本 |
| `third_party/` | 28 | 6,332 | Cargo 本地覆盖的 Pagable 依赖副本 |
| `examples/` | 38 | 2,941 | 可独立使用的示例 |
| 其余 | 65 | 0 | 文档、公开 schema、图片、CI 和根配置等 |

`registry/interface/` 有 283,550 行，`registry/worker_environment_kind/` 有 194,898 行；两者合计占全仓可识别源码行约六成。目录树把具体能力放在其声明附近，Cargo 则只纳入这两个区域下符合成员路径的实现包。应用侧最大的源码区域是界面、Electron 宿主和应用脚本，分别为 142,776、52,669、41,957 行。`app/package.json` 将 Electron 入口、Vite 构建和 CLI 构建拆成独立脚本；分发配置放在 `app/distribution/`。

| 语言 | 文件 | 源码物理行 | 占比 | 主要分工 |
| --- | ---: | ---: | ---: | --- |
| Rust | 886 | 459,143 | 57.6% | 通用运行时、接口包和工具执行环境 |
| JavaScript | 375 | 132,678 | 16.6% | Electron 宿主、CLI、构建脚本和部分扩展包 |
| TypeScript | 442 | 118,664 | 14.9% | 以 React 界面及客户端契约为主 |

Swift 有 58 个文件，集中在手势控制接口和桌面会话环境两处原生能力包，另有应用图标生成脚本。统计保留 Pagable 源码和仓内跟踪的生成客户端类型；公开 JSON Schema 本身按格式排除在源码行之外。生成入口可见 `app/package.json` 的 `gen:types`，以及 `crates/octopus-schemas/src/lib.rs` 的 Rust 类型与已提交 Schema 对照测试。运行时打包产物另有声明，见 `app/distribution/generated-outputs.json`。

## 一条运行主链：接口制品送入到账本

Rust 入口通过 `octopus up` 启动运行时。启动代码准备运行记录与目标实例的目录，在账本根打开 movement 日志及制品 blob 存储，并建立接口到达队列交给 daemon。仓库中随版本分发的 registry 与 Home 中正在运行的安装副本分属不同位置；运行时按 Home 的注册表和状态处理请求。见 `crates/octopus-app/src/main.rs:438-549`、`docs/development.md:63-81`。

普通接口送入制品时，daemon 经应用服务器刷新注册表快照并解析输入。服务器将制品固定到 blob 存储，再让运行时按接口与制品类别定位目标 run 的 checkpoint。候选边分别交给运行时做准入，服务器依据结果写入对应的到达、验证或拒绝记录。输入准备与路由分别见 `crates/octopus-app-server/src/artifact_arrival.rs:175-195` 和 `crates/octopus-app-server/src/arrival.rs:1179-1288`。

准入确认后，应用服务器将 movement 交给账本写入器，底层追加到日志文件。准入后的记录组装见 `crates/octopus-app-server/src/arrival.rs:1037-1144`，文件写入见 `crates/octopus-ledger-store/src/durable_ledger.rs:549-615`。

普通接口入口以首条已准入记录的账本序号作为成功回执，失败分支返回拒绝裁决。这个回执对应制品送入环节（`crates/octopus-app/src/daemon.rs:969-1005`）。

这条链路体现了拆分的实际作用：输入形态和能力实现在接口包附近，路由与准入由通用运行时处理，持久化集中在账本层。定位某个能力时，通常需要顺着注册表中的接口名称找到实现包，再回到核心 crate 核对跨边界行为。

## 文档、测试与发布

文档共 76 个文件、11,701 行。`docs/` 有 23 份，其中 12 份在 contracts 子目录，覆盖运行、策略、制品等对象；其余主要是客户端、CLI、安装和开发说明。`registry/` 的 19 份多随接口与能力包组织；`app/` 的 16 份含 12 份许可证文件。文档总量适合看分布，具体主题应按目录用途区分。

统一规则识别到 172 个测试文件、72,984 行测试源码，测试文件数约为源码文件数的 8.9%。其中 148 个位于 registry，包括 118 个接口区文件与 24 个 Worker 环境区文件；核心 crate 区有 18 个。应用侧统一规则只识别 1 个文件，但还跟踪 110 个 `app/scripts/test-*.cjs` 脚本，命名超出该规则。应用包清单与质量工作流可确认其中有聊天契约、文件接口、工作区设置、CLI 与宿主测试入口。Rust 文件内联的单元测试也不会单列为测试文件。见 `app/package.json:15-41`、`.github/workflows/quality.yml:41-52`。

Electron/React 桌面以 macOS 14+ 为目标。打包脚本组装应用包、原生辅助件和运行时；发布工作流构建 macOS 资产。见 `app/scripts/package-macos.cjs` 和 `.github/workflows/release.yml`。

CLI 使用共享客户端模块并单独打包运行时。终端分发支持 macOS 和 Linux 的 x86-64 与 ARM64 目标，Linux 路径面向无界面运行（`docs/cli.md:8-40`）。本次核对的 `app/scripts/cli-target.cjs`、桌面打包脚本和发布工作流中未找到 Windows 分发目标。

## 证据边界

本地为深度 1 的浅克隆，只看到 2026-11-23 的 HEAD 提交；项目起始时间和历史提交节奏均未统计。模块分工、制品准入路径与打包目标来自静态复核。各平台实际构建、桌面交互、模型服务接入、长时运行和测试结果尚未验证。

## 关键源码索引

- `Cargo.toml:1-13`：workspace 及构建排除项。
- `app/package.json:6-45`：客户端入口、应用构建和测试脚本。
- `crates/octopus-app/src/main.rs:480-549`：状态目录、账本与到达队列。
- `crates/octopus-app-server/src/arrival.rs:1179-1288`：制品固定、目标解析及准入分派。
