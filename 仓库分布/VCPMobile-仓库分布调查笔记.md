# VCPMobile 仓库分布调查笔记

> 调查对象：`https://github.com/MRiecy/VCPMobile`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`5d8f0de7ed1358149c03d3c4efb3113af35a65fa`（分支：`main`）
>
> 调查方式：使用统一 Git 跟踪文件统计口径，并复核 pnpm/Vite、Tauri Cargo workspace 和双平台工程配置
>
> 调查范围：模块、语言、文档、测试和 Android/iOS 平台组织；构建与运行未验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

VCPMobile 把 Vue/TypeScript 前端、Tauri/Rust 核心和 Android/iOS 工程放在同一应用仓库。Rust 层承担数据库、网络、音频处理和命令，前端承接界面与状态投影；双平台原生插件对接系统媒体、文件和分享能力。iOS 归档链使用仓内锁定的 ONNX Runtime 产物，物理代码体积包含随产物跟踪的头文件与桥接代码。

## 仓库形态、模块与语言

| 区域或指标 | 量级 | 主要职责 |
| --- | ---: | --- |
| 全仓 | 1,509 个 Git 跟踪文件 | 939 个可识别源码文件，328,199 物理行 |
| `src-tauri` | 668 文件 / 213,467 源码行 | Rust 核心、SQLite、IPC、平台工程和原生资源 |
| `src` | 457 文件 / 110,399 源码行 | Vue 界面、共享状态、渲染和会话控制 |
| `tests` | 15 文件 / 2,606 源码行 | Android 端到端、性能测量和设备入口 |
| `tools` | 5 文件 / 725 源码行 | 平台工程配套 |

Rust 占 41.0%，TypeScript 占 19.8%，Vue 占 13.4%。其余包括 C/C++ 头文件（24,967 行），C（22,593 行），以及负责系统桥接的 Kotlin 和 Swift。iOS 语音供应文件影响语言占比；二进制语音产物只进入跟踪文件数和仓库体积。统计使用 [`统计仓库.ps1`](统计仓库.ps1) 的源码和物理行口径。

根 `package.json` 管前端构建，`src-tauri/Cargo.toml` 管 Rust workspace，双平台插件和本地 crate 随应用编译。Android 工程承接设备测试和打包；iOS 工程位于 `src-tauri/gen/apple`，包含 Xcode 目标和分享扩展。iOS 归档工作流调用语音运行时脚本，脚本核对仓内静态库、XCFramework 与 Objective-C 文件树，再输出构建所需的报告。参见 `.github/workflows/ios-archive.yml:78-90`、`src-tauri/runtime-assets/voice/build_runtime.py` 中的 `vendored_ios_report`。

## 文档、测试和历史范围

统一口径识别 321 个文档文件、98,490 行，主要分布在 `docs`（107 份）、`plan`（190 份）和原生工程目录。前两类分别记录产品工程用法与专项研究。统一口径识别 189 个测试文件、42,704 源码行，测试文件数相当于源码文件数的 20.1%；其中 131 个位于前端测试树，双平台插件测试区有 32 个，Android E2E 与性能目录另有独立入口。

当前 `main` 为非浅克隆。可见第一父链自 2026-03-03 至 2026-12-01，跨度 274 天，935 次主线提交，折合每 30 天 102.37 次；截至调查时近 90 天有 228 次。各平台的安装、语音运行时加载和实际测试结果尚未验证。

## 关键源码索引

- `package.json`、`vite.config.ts`、`src-tauri/Cargo.toml`：应用构建与工作区。
- `src-tauri/gen/apple/`、`src-tauri/plugins/vcp-mobile/`：平台工程与原生插件。
- `.github/workflows/ios-archive.yml`、`src-tauri/runtime-assets/voice/runtime.lock.json`：iOS 归档与语音运行材料。
- `src/tests/`、`tests/e2e-android/`、`tests/perf/`：测试与设备测量入口。
