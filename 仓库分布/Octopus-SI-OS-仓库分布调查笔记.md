# Octopus-SI-OS 仓库分布调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：按 Git 跟踪文件统计，静态复核 workspace、客户端构建配置、运行时制品送入链路和发布工作流
>
> 调查范围：模块与语言分工、文档与测试分布、平台构建、从制品送入到账本落盘的一条运行时路径；测试执行和产品体验留待运行调查
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Octopus-SI-OS 是面向长周期 Agent 任务的实验性运行时，提供 macOS 桌面客户端与终端客户端。仓库分为通用 Rust 运行时、注册表和客户端三层。注册表同时保存 JSON 描述符和可编译的能力包；供应商驱动、工具执行环境等实现包与核心 crate 一起参加 Cargo workspace 构建（`Cargo.toml:1-13`）。

桌面客户端以 Home、Projects、Agents 和 Tasks 为主要操作面（`README.md:28-38`）。CLI 文档把终端描述为同一运行时的另一客户端，可使用同一 Home（`docs/cli.md:1-7`）。

## 模块与语言分布

仓库共有 3,275 个跟踪文件，其中 2,011 个可识别源码文件、849,490 物理行。行数含空行和注释；JSON、锁文件及二进制资源等计入跟踪文件数，源码行按统一扩展名规则计算。

| 区域 | 跟踪文件 | 源码物理行 | 职责 |
| --- | ---: | ---: | --- |
| `registry/` | 1,953 | 494,971 | 接口、工具、Worker 执行环境、制品、验证器和目标模板的描述及配套包 |
| `app/` | 1,063 | 273,358 | React 界面、Electron 宿主、终端客户端、分发清单及构建脚本 |
| `crates/` | 124 | 71,888 | Rust 入口及通用运行时、策略、接口传输、存储与账本 |
| `third_party/` | 28 | 6,332 | Cargo 本地覆盖的 Pagable 依赖副本 |
| `examples/` | 38 | 2,941 | 可独立使用的示例 |
| 其余 | 69 | 0 | 文档、公开 schema、图片、CI 和根配置等 |

`registry/interface/` 有 294,080 行，`registry/worker_environment_kind/` 有 195,847 行；两者合计占全仓可识别源码行约六成。目录树把具体能力放在其声明附近，Cargo 则只纳入这两个区域下符合成员路径的实现包。应用侧最大的源码区域是界面、Electron 宿主和应用脚本，分别为 154,348、60,862、49,689 行。`app/package.json` 将 Electron 入口、Vite 构建和 CLI 构建拆成独立脚本；分发配置放在 `app/distribution/`。

| 语言 | 文件 | 源码物理行 | 占比 | 主要分工 |
| --- | ---: | ---: | ---: | --- |
| Rust | 899 | 477,191 | 56.2% | 通用运行时、接口包和工具执行环境 |
| JavaScript | 405 | 149,541 | 17.6% | Electron 宿主、CLI、构建脚本和部分扩展包 |
| TypeScript | 463 | 129,745 | 15.3% | 以 React 界面及客户端契约为主 |

Swift 有 58 个文件，集中在手势控制接口和桌面会话环境两处原生能力包，另有应用图标生成脚本。统计保留 Pagable 源码和仓内跟踪的生成客户端类型；公开 JSON Schema 本身按格式排除在源码行之外。生成入口可见 `app/package.json` 的 `gen:types`，以及 `crates/octopus-schemas/src/lib.rs` 的 Rust 类型与已提交 Schema 对照测试。运行时打包产物另有声明，见 `app/distribution/generated-outputs.json`。

## 一条运行主链：接口制品送入到账本

Rust 入口通过 `octopus up` 启动运行时。启动代码准备运行记录与目标实例的目录，在账本根打开 movement 日志及制品 blob 存储，并建立接口到达队列交给 daemon。仓库中随版本分发的 registry 与 Home 中正在运行的安装副本分属不同位置；运行时按 Home 的注册表和状态处理请求。见 `crates/octopus-app/src/main.rs:427-640`、`docs/development.md:68-86`。

普通接口送入制品时，daemon 经应用服务器刷新注册表快照并解析输入。服务器将制品固定到 blob 存储，再让运行时按接口与制品类别定位目标 run 的 checkpoint。候选边分别交给运行时做准入，服务器依据结果写入对应的到达、验证或拒绝记录。输入准备与路由分别见 `crates/octopus-app-server/src/artifact_arrival.rs:175-196` 和 `crates/octopus-app-server/src/arrival.rs:1195-1347`。

准入确认后，应用服务器将 movement 交给账本写入器，底层追加到日志文件。准入后的记录组装见 `crates/octopus-app-server/src/arrival.rs:1052-1160`，文件写入见 `crates/octopus-ledger-store/src/durable_ledger.rs:554-622`。

普通接口入口以首条已准入记录的账本序号作为成功回执，失败分支返回拒绝裁决。这个回执对应制品送入环节（`crates/octopus-app/src/daemon.rs:1017-1053`）。

这条链路体现了拆分的实际作用：输入形态和能力实现在接口包附近，路由与准入由通用运行时处理，持久化集中在账本层。定位某个能力时，通常需要顺着注册表中的接口名称找到实现包，再回到核心 crate 核对跨边界行为。

## 文档、测试与发布

文档共 91 个文件、13,274 行。`docs/` 有 24 份，其中 12 份是 contracts 子目录的实现契约；该目录也包含账本恢复、客户端和 CLI 指南。`registry/` 有 19 份，多随接口与能力包组织；`app/` 有 28 份，覆盖依赖许可证、客户端表面、安装和 Math Research 工作区模板。根目录提供中、英、日三种 README。

统一规则识别到 183 个测试文件、78,566 行测试源码，测试文件数约为源码文件数的 9.1%。其中 155 个位于 registry（接口区 121 个、Worker 环境区 24 个、验证器区 10 个）；核心 crate 区有 22 个。应用侧统一规则识别 1 个文件，另有 119 个文件名符合 `app/scripts/test-*.cjs`，它们处在规则覆盖范围之外。应用清单和质量工作流包括聊天、客户端投影、安装发布与沙箱等测试入口；内联 Rust 测试亦随源码文件统计。见 `app/package.json` 与 `.github/workflows/quality.yml`。

Electron/React 桌面面向 macOS 14+。当前工程版本为 0.1.1，Rust 工具链要求 1.96，Electron 锁定为 45.5.0。macOS 打包脚本组装应用、原生辅助件和运行时；桌面更新器负责按平台选资产、验证发布校验和并准备应用替换。版本见 `Cargo.toml` 和 `app/package.json`。更新与校验在 `app/electron/clientUpdater.cjs` 的更新控制器中完成。

CLI 使用共享客户端模块，并单独打包运行时。发布工作流分为 macOS 和 Linux headless 构建任务；Linux 发布目标覆盖 x86-64 和 ARM64，终端安装可选 headless pack。所查工作流和 CLI 平台目标表中未找到 Windows 分发项。见 `.github/workflows/release.yml` 和 `app/scripts/cli-target.cjs`。

## 证据边界

本地仍是浅克隆。当前可见主线 156 条提交，提交者日期覆盖 2026-11-23 至 2026-12-10；起始时间和长期提交节奏留待完整历史统计。规模指标来自 `统计仓库.ps1`；模块分工、制品准入和发布目标来自静态复核。各平台实际构建、桌面交互、模型服务接入、长时运行和测试结果尚未验证。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

- `Cargo.toml:1-13`：workspace 及构建排除项。
- `app/package.json:9-51`：客户端入口、应用构建和测试脚本。
- `crates/octopus-app/src/main.rs:477-640`：状态目录、账本与到达队列。
- `crates/octopus-app-server/src/arrival.rs:1195-1347`：制品固定、目标解析及准入分派。
