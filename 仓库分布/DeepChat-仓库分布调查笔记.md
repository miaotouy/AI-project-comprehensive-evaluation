# DeepChat 仓库分布调查笔记

> 调查对象：`https://github.com/ThinkInAIXYZ/deepchat`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`d19a16a68c795759e8c915503816473b09a76ba4`（分支：`dev`）
>
> 调查方式：Git 跟踪文件机械统计（`git ls-files` + 逐文件行数，`统计仓库.ps1` 生成底稿），并复核 Electron 构建配置、CI workflow、插件运行时、测试树与主要目录
>
> 调查范围：模块、语言、文档、测试、跨平台、工程配套（CI/脚本/国际化/资源/插件）与结构特征；未运行构建与测试；统计底稿以当前 dev HEAD 为准
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

Git 跟踪文件 4,707 个；可识别源码 3,330 文件 / 820,614 行；文档 110 文件 / 17,412 行；测试 1,072 文件 / 261,841 源码行。

## 结论摘要

DeepChat 将 Electron/Vue 桌面应用、Rust Dim 宿主、平台插件和测试树放在同一仓库。主进程仍是体量最大的产品代码区域；Dim 原生宿主已有独立 Cargo 清单，和主进程的适配层、JavaScript 宿主插件共同接入 Agent 运行时。

相比 `3db91f8` 快照，跟踪文件减少 128 个，可识别源码少 268,343 行。其中测试源码少 205,172 行，测试文件仅少 36 个；测试源码占比从 42.9% 降到 31.9%。文档目录收束为需求、决策和规则三类，资源目录中的 Skill 正文成为最大的文本行数来源。

## 统计口径与仓库形态

本笔记采用《仓库分布调查指南》的统一口径，快照为当前 HEAD commit 的 Git 跟踪文件：

- **快照边界**：统计范围限于当前提交跟踪的 4,707 个文件；保留其中随仓发布的资源和构建配置。
- **量级单位**：文件数与物理行数同时记录；行数由逐行读取计数得出，含空行与注释。
- **语言识别**：按源文件扩展名归类。可识别源码涵盖 TypeScript、Vue、JavaScript/MJS、Rust、Python、Shell、HTML 与 CSS 等扩展名，口径与 `统计仓库.ps1` 一致；JSON、YAML、锁文件以及 svg、png 等数据与图片资源不计入编程语言行数。
- **文档识别**：md、mdx、rst、adoc、asciidoc 与 txt 六类后缀。
- **测试识别**：目录名含 test、spec、__tests__、e2e、playwright 或 cypress 关键字，或文件名匹配 `.test.*` 与 `.spec.*` 模式。
- **模块量级**：先按一级目录统计，再结合 `package.json` 的 scripts、electron-vite 与 electron-builder 构建入口以及 `src/renderer` 下的独立入口，解释真实模块边界。
- **跨平台判定**：`package.json` 构建矩阵与 `electron-builder.yml` 为源码依据；未运行构建，结论属静态确认。

仓库形态：一个 Electron 应用包、一个 Rust 宿主 crate 与多个插件合仓。Electron 保持主进程、preload 和渲染端分层；主聊天窗口之外，还有四个独立入口：

| 入口 | 界面 | 页面入口文件 |
| --- | --- | --- |
| `settings/` | 设置界面 | `src/renderer/settings/index.html` |
| `floating/` | 悬浮窗 | `src/renderer/floating/index.html` |
| `browser-overlay/` | 浏览器浮层 | `src/renderer/browser-overlay/index.html` |
| `splash/` | 启动窗口 | `src/renderer/splash/index.html` |

CUA 和飞书插件各自声明 MCP 服务、设置页与 Skill，CUA 另有外置辅助程序。Dim 的宿主与只读存储桥位于 `plugins/dim`。Nowledge Mem 和 Memcode 以轻量清单及 Skill 接入；四个安装型范例另放在 `examples/user-plugins/`。

根应用清单锁定 pnpm 10.34.5，由 electron-vite 编译、electron-builder 打包。应用构建还调用 `scripts/build-cli.mjs` 生成 CLI 客户端。

## 1. 模块分布与量级

| 一级目录 | 跟踪文件 | 源码行数 |
| --- | ---: | ---: |
| `src` | 3,100 | 496,528 |
| `test` | 1,071 | 261,615 |
| `resources` | 244 | 27,651 |
| `scripts` | 68 | 16,172 |
| `native` | 49 | 15,819 |
| `plugins` | 32 | 2,313 |
| `(root)` | 35 | 405 |
| `build` | 11 | 111 |

源码与测试在一级目录集中。下表细分主要区域，把资源混排对文件数的影响保留下来：

| 区域 | 跟踪文件 | 源码文件 | 源码行数 |
| --- | ---: | ---: | ---: |
| `src/main` | 923 | 923 | 302,542 |
| `test/main` | 697 | 697 | 181,502 |
| `src/renderer` | 1,573 | 548 | 147,239 |
| `test/renderer` | 297 | 297 | 66,959 |
| `src/shared` | 232 | 232 | 34,086 |
| `native/dim-host` | 49 | 45 | 15,819 |
| `src/shadcn` | 306 | 306 | 7,327 |
| `src/cli` | 10 | 10 | 3,005 |
| `src/dc-ui` | 45 | 45 | 1,487 |
| `plugins/dim` | 7 | 6 | 866 |
| `plugins/cua` | 14 | 4 | 859 |

主进程集中 Agent 适配、本地数据与桌面能力。`src/renderer` 的 1,573 个跟踪文件中有 548 个可识别源码，其余主要是图标、翻译、图片等资源。业务界面之外，共用的基础组件分布于 `src/shadcn` 和 `src/dc-ui`。CLI 客户端与服务端也分开：`src/cli` 随构建产出客户端，`src/main/cli` 承接本地控制平面。

## 2. 语言分布与运行时分工

| 语言 | 文件数 | 行数 | 占比 |
| --- | ---: | ---: | ---: |
| TypeScript | 2,614 | 651,380 | 79.4% |
| Vue | 526 | 104,704 | 12.8% |
| JavaScript | 79 | 35,012 | 4.3% |
| Rust | 54 | 16,114 | 2.0% |
| Python | 37 | 9,858 | 1.2% |
| HTML | 10 | 1,695 | 0.2% |
| CSS | 6 | 1,547 | 0.2% |
| Shell | 4 | 304 | 0.0% |

TypeScript 覆盖主进程、preload 和渲染端业务，Vue 集中在界面。Rust 的主要来源是 `native/dim-host`；`Cargo.toml` 引用构建阶段准备的上游 Dim 源。旧快照中的 vendored Swift CUA 驱动已退出 Git 跟踪树，CUA 插件清单改为声明外置 helper 及其各平台查找路径（`plugins/cua/plugin.json`）。

## 3. 文档分布与数量

文档共 110 文件 / 17,412 行。旧快照中的架构和功能规格树已由 `docs/requirements`、`docs/decisions`、`docs/rules` 承接，三类目录分别有 10、9、6 份文件，另有一个索引。下表按物理位置计数；Skill 正文与本体需求分开看。

| 位置 | 文件 / 行数 | 用途 |
| --- | ---: | --- |
| `resources` | 39 / 9,839 | 主要是打包 Skill 正文（37 份） |
| `(root)` | 8 / 3,591 | README 与翻译、贡献约定、变更日志等 |
| `docs` | 26 / 729 | 需求、决策、规则及索引 |
| `.agents` | 10 / 872 | 项目工作流与技能说明 |
| `plugins` | 9 / 610 | 平台插件与 Dim 桥说明 |
| `examples` | 7 / 799 | 用户插件示例说明 |

## 4. 测试分布与数量

按目录与文件名模式统计为 1,072 文件，其中 1,067 个可识别为源码，共 261,841 行。横向文件比（测试文件 / 全仓可识别源码文件）为 32.2%；源码行数比为 31.9%。其中 1 个测试模式文件在 `resources/skills`，其余位于 `test/`。

| 分区 | 文件 / 源码行数 |
| --- | ---: |
| `test/main` | 697 / 181,502 |
| `test/renderer` | 297 / 66,959 |
| `test/e2e` | 61 / 10,393 |

主进程、renderer 和 E2E 分别以 Vitest 与 Playwright 组织，fixtures、helpers、mocks 提供共享数据与替身。memory 保留常规、评估、性能、共享等 Vitest 配置。Dim 宿主 Rust 文件中的 `#[cfg(test)]` 单测随文件归入产品源码；文件模式统计无法拆出其中的测试行（如 `native/dim-host/src/inputs.rs`）。

## 5. 跨平台与发布组织

Electron 构建覆盖 Windows、macOS、Linux 三大平台以及 x64/arm64 两种架构；插件 bundle、DuckDB VSS、Cloudflare 隧道运行时与辅助运行时也按平台分别生成，平台矩阵写在 `package.json` 的 `build:win/mac/linux` 与 `installRuntime:*` 脚本中，各平台构建脚本依次打包 cua、feishu、nowledge-mem、memcode 四个插件。`build` 脚本在类型检查与 electron-vite 构建之后追加 `cli:build`（`scripts/build-cli.mjs`），本地控制平面的 CLI 可执行文件因此随主应用一同产出。

Dim 宿主通过 `scripts/build-dim-host.mjs` 按目标构建，运行时产物与插件进入桌面包。Linux 打包包含 deb，打包工作流另设 deb 冒烟步骤（`electron-builder.yml`、`.github/workflows/_package-linux.yml`）。

macOS 签名与公证另有三个独立脚本（见 `scripts/` 与 `.github/workflows/_package-macos.yml`）。

`package.json` 为构建矩阵入口，本次未运行原生插件。运行时版本：Electron 43.8.3、Node 引擎 >=24.22.1 且 <25、应用版本 1.2.0-beta.4。

## 6. 工程配套、资产与已确认边界

- **CI 与构建**：`.github/workflows` 的 10 份配置覆盖构建、平台打包、PR 检查、发布、包校验与回归。`scripts/` 还承接签名、公证、依赖准备、插件打包、CLI 与 Dim 宿主构建。
- **国际化**：`src/renderer/src/i18n` 有 24 个语言目录，包含阿拉伯语 `ar-SA`。`package.json` 声明 `i18n:validate`、`i18n:types` 与两种源语言校验入口。
- **资源**：`resources/` 有 244 个跟踪文件，源码行数主要来自本地 CDN 副本与打包 Skill。模型/ACP 数据、Dim SDK 锁与元数据和平台图标也一同入仓。下载与构建生成的原生运行时文件未进统计，`runtime/` 仅跟踪 `.gitkeep`。
- **插件**：CUA、飞书、Nowledge Mem、Memcode 各有产品插件清单；Dim 的桥接代码与四个用户插件示例另行组织。CUA 体量的变化主要来自原生驱动源码退出跟踪树，发布依赖仍可从 CUA 插件的 helper 路径与 manifest 复查。
- **历史口径**：当前是浅克隆；`dev` 可见的第一父链为 447 个提交，提交者日期从 2026-07-28 到 2026-12-10，跨度 135 天，折合 99.33 次/30 天；工具在 2026-12-11 统计的近 90 天为 262 次。该分布对应本地可见历史。

## 7. 未验证事项

- 依赖安装、构建与测试都没有执行：未运行 `pnpm install`，也未运行 electron-vite build、electron-builder 或 vitest、Playwright，全部结论来自静态统计与配置阅读。
- CI workflow（`build.yml`、`release.yml` 等）只读了配置未执行；平台打包产物、公证与签名链、`plugins/cua` 原生辅助程序的行为都未运行验证。
- FTS5 搜索（`deepchat_search_documents_fts`）、DuckDB VSS、Light OCR 等运行时能力依赖安装后的原生构建，可用性尚未验证。
- 行数按物理行统计（含空行与注释），未折算逻辑行或代码行；`resources` 中的第三方数据已按全仓口径计入，未单独计算剔除后的口径。

## 8. 关键源码索引

- `package.json`：应用清单、构建矩阵（`build:win/mac/linux`、`installRuntime:*`、`cli:build`）、lint/test/i18n scripts
- `electron-builder.yml`：打包配置
- `.github/workflows/`：CI/发布编排
- `scripts/`：打包、签名、公证、数据拉取、i18n 校验、smoke 测试、`build-cli.mjs`
- `src/main/`、`src/preload/`、`src/renderer/`：Electron 应用运行层；共享契约位于 `src/shared/`。
- `plugins/cua`、`plugins/feishu`、`plugins/nowledge-mem`、`plugins/memcode`：平台插件与原生运行时；`examples/user-plugins/` 为安装型示例
- `test/main`、`test/renderer`、`test/e2e`：测试树
- `docs/README.md`：需求、决策与规则索引
- `native/dim-host/Cargo.toml`、`scripts/build-dim-host.mjs`、`plugins/dim/`：原生宿主、构建与桌面桥
- `resources/cdn`、`resources/dim-sdk`、`resources/skills`：打包资源与第三方数据
