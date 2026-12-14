# Pi 仓库分布调查笔记

> 调查对象：`https://github.com/earendil-works/pi`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`eefae9281172171e45e052d3bfbb0b089c1009bd`（分支：`main`）
>
> 调查方式：采用同快照的统一 Git 跟踪文件统计 `dist-20261211-pi.json`，复核 workspace、进程入口、宿主、构建与测试脚本
>
> 调查范围：模块、语言、文档、测试和平台代码组织；构建产物和运行表现留待验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Pi 延续按能力拆包的 TypeScript monorepo。CLI/TUI 仍由 coding-agent 提供，p2 与 p4 在 `apps/` 并存。p4 的浏览器工作台与服务端组成本快照最大的源码区域，Chord、coding-agent、p2 和 Durable 紧随其后。原生宿主单列：macOS 可承载本机 p4，Windows 目录在本快照实现了 WebView2 窗口和 MSIX 更新流程，窗口使用独立的替身通道。见 `apps/p4-mac/PiKit/Sources/PiKit/PiAppDelegate.swift`、`apps/p4-windows/Pi/StandInChannel.cs`。

## 统计与模块分布

| 指标 | 数量 |
| --- | ---: |
| Git 跟踪文件 | 7,386 |
| 可识别源码 | 6,416 文件 / 1,339,212 行 |
| 文档 | 308 文件 / 121,409 行 |
| 测试（统一识别） | 3,308 文件 / 679,732 源码行 |
| 测试文件数 / 源码文件数 | 51.56% |
| 测试源码行 / 源码行 | 50.76% |

与 `ff33ef42c4bd762cecd6958e3aabbc8e684ceb05` 对照，跟踪文件增加 3,498 个，源码增加 705,123 行。测试按统一工具识别，计入源码总量；文件比与行数比描述的是仓库分布。浅克隆可见第一父链 5,245 个提交，日期为 2026-08-04 至 2026-12-11，其中近 90 天 4,559 个。

| 主要区域 | 跟踪文件 | 源码行 |
| --- | ---: | ---: |
| `apps/p4` | 2,074 | 344,498 |
| `packages/chord` | 1,242 | 263,275 |
| `packages/coding-agent` | 903 | 187,819 |
| `apps/p2` | 1,148 | 186,333 |
| `packages/durable` | 317 | 102,911 |
| `packages/ai` | 512 | 90,130 |
| `packages/tui` | 133 | 45,222 |
| `packages/env` | 84 | 22,508 |
| `apps/p4-mac` | 151 | 21,265 |
| `apps/p4-windows` | 161 | 18,271 |

语言计数中，TypeScript（含 TSX）1,233,192 行，占 92.08%；随后为 Swift（19,946 行，1.49%）、JavaScript（17,899 行，1.34%）、C#（17,375 行，1.30%）和 Rust（14,421 行，1.08%）。一级目录中，`packages/` 为 3,683 个文件、752,805 源码行，`apps/` 为 3,572 个文件、574,308 源码行。所有行数采用物理行口径。

## 文档、测试与配套资产

文档集中于 `packages/`（188 份）与 `apps/`（104 份）。coding-agent 的 docs 面向 CLI 用法、会话文件格式和扩展开发；p4 的 docs 记录会话、插件 API 与宿主协议。源码编辑之外的发布入口也分属各产品：macOS 有 Xcode 工程与 `p4-mac.yml` 构建工作流；Windows 有 WinUI 工程、MSIX 清单，以及单独的 UI 测试工程。

测试源码最多的是 p4（190,048 行）与 Chord（165,143 行），随后为 coding-agent（85,912 行）和 Durable（65,279 行）。p4 的测试入口同时覆盖应用 test 目录和插件各自的 test 目录；根包测试脚本入口与 p4 分开。测试文件数包含同口径识别的夹具和测试资源，行数仅计算其中可识别源码。

Swift 文件分布在 p2-mac 和 p4-mac，C# 文件在 p4-windows，Rust 文件在 env。全仓统计保留跟踪的生成的模型目录索引，例如 AI 包的 `src/models.generated.ts`。p4 终端还随仓跟踪第三方 Ghostty WASM，进入跟踪文件计数，统一工具按扩展名排除其源码行。仓库分布采用同一统计口径，生成与供应资产未另算扣除后的比例。

## 模块依赖与平台边界

coding-agent 使用 ai 的模型适配和 tui 的终端组件。Chord 提供跨进程对象和插件装配，p4 的 server 与每会话 worker 由它连接，worker 使用 Durable 打开会话存储；env 承接执行环境与机器终端，MCP 和 Code Mode 分包提供工具连接与脚本运行。根 `package.json` 的 `build` 按库的依赖顺序编译，p4 另有自己的构建与插件测试入口。

p4 的命令入口目前限定 POSIX；应用数据目录按平台计算。macOS 目录包含 Swift 宿主和本地 p4 启动；Windows 路径包含原生打包与更新器，以替身通道验证嵌入页交互。p2 与 p2-mac 仍保留各自入口。包在各平台的实际安装、签名与运行结果尚未验证。

## 关键源码索引

- `package.json`、`test.sh`、`apps/p4/package.json`：workspace、包构建和测试入口。
- `apps/p4/src/bin.ts`、`apps/p4/src/files.ts`：命令入口与平台数据目录。
- `apps/p4/src/server.ts`、`apps/p4/src/worker.ts`、`apps/p4/plugins/harness/runtime.ts`：服务端、会话 worker 和 Durable 装配。
- `apps/p4-mac/PiKit/Sources/PiKit/PiAppDelegate.swift`、`apps/p4-windows/Pi/Updater.cs`：原生宿主及更新相关入口。
