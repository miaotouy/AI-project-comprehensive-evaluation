# DeepSeek-Harness 仓库分布调查笔记

> 调查对象：`https://github.com/deepseek-ai/deepseek-harness`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`（分支：`master`）
>
> 调查方式：用本类目统一统计脚本统计干净工作树中的 Git 跟踪文件，对照上一调查快照的目录差异、工作区清单、产品入口与发布配置；未运行构建和测试
>
> 调查范围：模块、语言、文档、测试、平台与工程组织；历史指标受浅克隆范围限制
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

DeepSeek-Harness 是以 Cordis 插件装配为主的 TypeScript monorepo。源码量集中在客户端和实验插件；CLI、Web、Electron 桌面、Python 及 TypeScript SDK 均消费同一宿主体系。工作区新增 `vendor/im/*` 成员模式，IM 适配与消息元素层作为一组有独立清单的源码包维护。

| 横向字段 | 当前快照 |
| --- | --- |
| 产品版本 | 0.2.3-alpha.4（根 `package.json`） |
| 仓库形态 | pnpm 11.28.5 workspace；8 条成员路径或匹配模式；`packages/` 下 56 个一级组目录 |
| Git 跟踪文件 | 25,279 |
| 源码文件 / 物理行 | 9,885 / 2,078,694 |
| 主语言 | TypeScript / TSX：1,944,211 行，约 93.5% |
| 文档文件 / 物理行 | 6,168 / 540,577 |
| 测试模式命中文件 / 测试源码行 | 5,593 / 1,169,926 |
| 独立回放语料目录 | `snapshots/`：2,335 个跟踪文件 |
| 平台 | CLI、本地 Host、Web、Electron、TypeScript / Python SDK、ACP |

跟踪文件数由上一快照的 20,531 增至 25,279，增加 4,748（23.1%）。本文源码、文档和测试均使用统一脚本；旧笔记采用 grep 与自定义分类，测试数尤其受夹具与命名模式差异影响，增长对比仅列同口径的跟踪文件总数。当前浅克隆可见 first-parent 提交 2,259 条，脚本报告的可见日期区间为 2026-08-13 至 2026-12-05。

## 统计口径与模块分布

[`统计仓库.ps1`](统计仓库.ps1) 以 `git ls-files` 取样，按扩展名识别源文件和文档，按目录与文件名识别测试。行数包含空行和注释；目录源码行数也包含其中的测试、生成源码和 vendored 源码。快照、夹具和期望输出按各自文件类型分布，只有匹配测试规则的文件进入测试计数。

| 目录 | 跟踪文件 | 源码行 | 职责 |
| --- | ---: | ---: | --- |
| `packages/` | 13,803 | 1,686,079 | 插件与运行时系统主体 |
| `apps/` | 1,844 | 191,495 | CLI、Web、桌面装配与发布工具 |
| `scripts/` | 529 | 106,646 | 构建、发布、文档和仓库维护 |
| `vendor/` | 375 | 53,534 | Cordis 家族与 IM 包 |
| `python/` | 70 | 9,141 | Python SDK、发布及运行时依赖清单 |
| `native/` | 79 | 3,003 | 原生系统组件与平台构建 |
| `snapshots/` | 2,335 | 7,289 | 会话、SDK 和 Web 回放语料 |
| `.agents/` | 4,447 | 1,110 | 技术记录、技能和开发辅助 |
| `docs/` | 1,555 | 0 | 文档正文、升级条目和配套源文件 |

`packages/` 约占全仓 81.1% 的源码行。其中客户端 483,960 行，负责 UI 插件、连接和浏览器服务；实验组 441,724 行，承载可独立组合的产品能力。核心循环和公共接口集中在 Core（58,761 行）；API（74,103 行）暴露 Host 与客户端控制面，会话组（68,514 行）维护持久化与投影，LLM 组（46,732 行）负责路由、适配和流式契约。实现装配关系见 `packages/README.md` 与 `packages/bundle/base/cordis.patch.yml`；目录只是统计单位，各组内有多个独立包。

## 语言、生成与第三方代码

| 语言 | 文件 | 物理行 |
| --- | ---: | ---: |
| TypeScript / TSX | 8,865 | 1,944,211 |
| CSS | 303 | 49,619 |
| JavaScript | 319 | 26,589 |
| Python | 86 | 20,046 |
| Swift | 99 | 15,120 |
| C++ | 30 | 7,893 |
| C# | 48 | 6,286 |

TypeScript 横跨客户端、Host、Agent 和测试工具。Python 主要用于 SDK 及相关验证；Swift、C++、C# 等见系统能力和桌面平台集成。`vendor/` 约占全仓源码行的 2.6%，其中 `vendor/im/` 为 44,339 行。Cordis 家族和 IM 子树各有来源清单；后者也含仓库自行编写的 Telegram 适配包。

依赖 pi-ai 通过 npm 引入，当前锁定 1.8.0 并应用本地 patch（`pnpm-workspace.yaml:patchedDependencies`）。语言汇总包含已跟踪的生成文件，例如 pi-ai 适配包内的模型目录；本次未独立统计生成源码体积。

## 文档与测试分布

文档数量最多的是 `.agents/`（2,976 份），其中 `.agents/notes/` 有 2,932 份；`packages/` 有 1,207 份，主要随包维护；`docs/` 有 985 份，集中在子系统、升级指南与持久化变更说明。顶层 `snapshots/` 还有 465 个识别为文档的文件，部分是回放工作区素材；双语 README 也各算一个文件。因此物理文档总数和独立主题数采用不同口径。

测试文件集中在 `packages/`（3,769 个、938,928 源码行）和 `apps/`（1,375 个、153,925 源码行）。包内以单元和 Host 集成为主，Web 应用另有浏览器端到端与性能套件。顶层 `snapshots/` 按会话、SDK 和 Web 场景组织回放；其 2,335 个跟踪文件单列，和按测试命名识别的 5,593 个文件使用不同口径。测试运行与目录职责见 `docs/testing.md`。

## 跨平台与工程配套

CLI 可执行入口由 `apps/cli/package.json` 登记；Web 与 Electron 使用各自的应用装配，桌面另有 `apps/desktop-host` 与发布工具 `apps/desktop-publisher`。工作区也纳入原生系统组件、文档站、benchmark 与 Python 单可执行文件的依赖根。

`scripts/build.ts` 分 Host / Client 类型检查与产物构建；平台分工见 `.github/workflows/desktop-publish.yml` 及同目录的原生组件和 Python 构建工作流。平台支持仅静态确认；各系统构建、安装和发布未实测。

目录结构的两条维护线分别是可选插件组合和平台产物。客户端与实验组体量相近，但前者主要提供共同界面基础，后者按组合配置选择。供应链上同时保留跟踪源码的 vendor 包和从 npm 引入、由本地 patch 调整的依赖，统计对这些文件使用一致的扩展名口径。

## 关键源码索引

- `pnpm-workspace.yaml:packages`：成员模式与包管理配置。
- `packages/README.md`、`packages/bundle/base/cordis.patch.yml`：包分组与宿主基座装配。
- `scripts/build.ts`、`apps/cli/package.json`：构建入口与 CLI 发布声明。
- `vendor/README.md`、`vendor/im/README.md`：两组 vendor 来源清单。

返回[已调查能力汇总](../已调查能力汇总/DeepSeek-Harness-已调查能力汇总.md#工程与基础设施摘要)。
