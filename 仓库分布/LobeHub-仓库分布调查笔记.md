# LobeHub 仓库分布调查笔记

> 调查对象：`https://github.com/lobehub/lobehub`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`512b68c92ff22836e3006eef583dbaffae6a1a02`（分支：`canary`）
>
> 调查方式：使用 `统计仓库.ps1` 的同快照底稿，复核 workspace、应用清单、构建脚本与发布工作流
>
> 调查范围：模块、语言、文档、测试和跨平台代码组织；构建、部署与运行留待验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

LobeHub 是以 TypeScript 为主的 pnpm monorepo。根应用负责 Web 壳与 SPA；服务端、Electron、CLI、认证页、分享页和 Workbench 都有自己的应用目录。三大源码区体量相近：共享包 141.6 万行、根应用源码 139.3 万行、独立应用 120.0 万行。单一区域以 server 最大，其次是业务前端 features。相较 2026-11-04 的快照，源码增加 765,291 行，其中约 46% 的净增长来自按路径和命名识别的测试源码。

## 统计与模块分布

统一口径统计 Git 跟踪树，按扩展名识别源码并计物理行（含注释及空行）。目录量级的文件数含该目录内的文档、配置和资源；语言表只计可识别源码。文档和测试按类目指南的扩展名、目录及文件名规则分别识别，两组可以重叠。

| 指标 | 当前快照 | 较 2026-11-04 |
| --- | ---: | ---: |
| Git 跟踪文件 | 28,541 | +5,220 |
| 可识别源码 | 25,687 文件 / 4,101,304 行 | +5,082 文件 / +765,291 行 |
| 文档 | 980 文件 / 187,255 行 | +53 文件 / +8,471 行 |
| 测试 | 8,387 文件 / 1,822,154 源码行 | +2,115 文件 / +355,849 行 |
| 测试文件数 / 源码文件数 | 32.7% | +2.3 个百分点 |
| 测试源码行 / 全仓源码行 | 44.4% | +0.5 个百分点 |

| 一级目录 | 跟踪文件 | 源码行 | 职责 |
| --- | ---: | ---: | --- |
| `packages` | 8,404 | 1,416,107 | 公共数据模型、模型适配、Agent 与上下文引擎、工具包 |
| `src` | 11,492 | 1,393,274 | Next.js 壳、SPA 路由、业务组件、客户端状态与服务 |
| `apps` | 5,757 | 1,199,695 | 服务端、Electron、CLI、认证、分享、Workbench |
| `scripts` | 327 | 39,473 | 开发、构建与发布辅助脚本 |

| 主要区域 | 跟踪文件 | 源码行 |
| --- | ---: | ---: |
| `apps/server` | 4,218 | 939,248 |
| `src/features` | 7,148 | 841,472 |
| `packages/database` | 1,533 | 383,080 |
| `src/store` | 1,585 | 311,831 |
| `packages/model-runtime` | 650 | 162,233 |
| `apps/cli` | 654 | 135,978 |
| `apps/desktop` | 663 | 113,876 |
| `packages/heterogeneous-agents` | 435 | 87,780 |
| `src/routes` | 971 | 74,213 |
| `packages/context-engine` | 260 | 52,320 |
| `packages/agent-runtime` | 140 | 39,841 |

Web 业务 UI 集中在 features，页面路由负责组装；服务端把 Hono 入口、tRPC 接口和业务服务分开。database 持有 schema、模型和迁移；model-runtime 接供应商 API；Agent 循环、上下文编译和异构执行体适配分散在各自包，再由前后端宿主组装。目录量级含编排、生产逻辑和同域测试，适合比较跟踪树分布。

## 语言、文档与测试

| 语言 | 文件 | 源码行 | 占比 |
| --- | ---: | ---: | ---: |
| TypeScript | 25,163 | 4,044,060 | 98.60% |
| JavaScript | 192 | 29,110 | 0.71% |
| SQL | 244 | 9,873 | 0.24% |

前后端与 Electron 的主要实现共用 TypeScript 生态；SQL 主要随数据库迁移维护。全仓口径保留跟踪的 SDK 生成代码与数据库迁移；OpenAPI YAML、锁文件和打包资源进入文件数，按扩展名规则排除在语言行数外。生成代码和第三方资产的独立源码量级未拆算。生成入口可见 `packages/sdk/package.json` 和 `packages/openapi/package.json`。

文档主要位于 `docs`（579 文件 / 67,565 行），包括使用、自托管、开发和 wiki。`changelog` 仅两份文件却有 47,939 行；`.agents` 集中放协作说明、技能与验收材料（288 份文档 / 46,143 行）。文档物理文件数包含语言副本和工程说明，独立主题数量未去重。

按顶层目录，测试主要在 apps（2,477 文件 / 643,499 行）、packages（2,577 / 629,430）和 src（3,057 / 514,360）。按区域，服务端测试 516,604 行，features 248,373 行，database 227,089 行，store 184,828 行。Vitest 文件与业务代码并列，服务端另有集成测试；独立 `e2e` 目录为 94 个文件 / 12,548 源码行，通过 Cucumber 和 Playwright 组织。本次统计按文件规则识别，测试类型与功能覆盖率留待逐域核对。

## 跨平台组织与工程配套

根 `package.json` 通过 Vite 分别构建主 SPA、移动变体、认证、分享和 Workbench，并把产物交给 Next.js；Docker 构建明确调用移动 SPA。独立 Hono 服务另有 `apps/server/package.json` 入口。桌面使用 Electron 专属 main/preload 与共享前端路由，桌面构建同时装配 CLI。Canary 发布工作流包含 macOS、Windows 和 Linux 构建目标；CLI 有独立发布流程。

持续集成、端到端验证、桌面发布、Core OTA 和 Docker 发布分别留在工作流中。仓库也保留包边界、静态检查和开发工具配置。浅克隆主线可见窗口为 2026-02-20 至 2026-12-11，跨度 294 天，共 1,973 个第一父链提交，其中近 90 天 1,871 个。长期提交节奏需用完整历史另算；跨平台能力以构建配置为依据，实际安装、运行和 OTA 回退未验证。

## 关键源码索引

- `pnpm-workspace.yaml`、根 `package.json`：workspace 和多入口构建。
- `apps/desktop/package.json`、`apps/desktop/vite.renderer.config.ts`：Electron 打包与 renderer 共享边界。
- `apps/server/src/router-hono/`、`apps/server/src/routers/`、`apps/server/src/services/`：服务端三层入口。
- `.github/workflows/release-desktop-canary.yml`、`.github/workflows/release-cli.yml`：发行目标与流程。

[LobeHub 已调查能力汇总](../已调查能力汇总/LobeHub-已调查能力汇总.md)
