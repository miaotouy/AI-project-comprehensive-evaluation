# Chatbox 仓库分布调查笔记

> 调查对象：`https://github.com/chatboxai/chatbox`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`f88d14be8a72c2b93b2dfcf96b281c7e3e691f2a`（分支：`main`）
>
> 调查方式：Git 跟踪文件机械统计，并复核 pnpm、Electron、Web、Capacitor 构建入口与主要目录
>
> 调查范围：模块、语言、文档、测试和跨平台代码组织；未运行构建与测试
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Chatbox 是 pnpm workspace。根应用用 electron-vite 构建 Electron、Web 与 Capacitor 共享的界面，Electron 安装包由 electron-builder 打包，`packages/chatbox-core` 提供宿主无关的会话、上下文、生成、设置及备份导入逻辑，`packages/chatbox-react` 提供 React 查询与状态绑定。渲染层仍是最大的实现区，占全仓源码物理行的 51.2%；core 约占 18.8%。

## 统计与模块分布

以同类工具 `统计仓库.ps1` 扫描该快照的 Git 跟踪文件；源码及测试行数均为含空行与注释的物理行。测试文件按照路径与文件名识别，含少量夹具。源码包含测试、生成代码，语言仅按文件扩展名识别。

| 指标 | 量级 |
| --- | ---: |
| Git 跟踪文件 | 2,710 |
| 源码 | 2,409 文件 / 426,958 行 |
| TypeScript / JavaScript / CSS | 415,850 / 9,252 / 1,547 行（97.40% / 2.17% / 0.36%） |
| 文档 | 72 文件 / 13,551 行，`docs/` 45 份 |
| 测试 | 835 文件 / 166,935 源码行；测试文件数 / 源码文件数 34.66% |

| 区域 | 跟踪文件 | 源码行 | 测试文件 |
| --- | ---: | ---: | ---: |
| `src/renderer` | 1,329 | 218,580 | 402 |
| `packages/chatbox-core` | 449 | 80,149 | 147 |
| `src/shared` | 401 | 63,772 | 146 |
| `src/main` | 194 | 38,039 | 76 |
| `packages/chatbox-react` | 49 | 9,689 | 17 |
| `test/integration` | 34 | 7,468 | 34 |
| `packages/chatbox-i18n` | 24 | 218 | 1 |

## 语言、文档与测试

TypeScript 同时覆盖三个运行层和 workspace 包。React 组件集中在 renderer；主进程处理桌面宿主和 IPC，shared 放置多端复用的类型及模型协议。统计包含生成的模型目录 `src/shared/model-registry/snapshot.generated.ts` 和头像映射 `packages/chatbox-core/src/session/provider-avatars.generated.ts`；翻译 JSON 和二进制资源只影响跟踪文件量。`docs/technical` 有 28 份文档，`docs/product` 有 4 份；测试分布以同目录单测为主，`test/integration` 集中放跨层用例。开发构建与发布配置分布在 `.erb/`、`.github/` 和根包。

## 跨平台组织与边界

Electron 构建覆盖 Windows、macOS、Linux，另有独立 Web 构建和通过 Capacitor 同步的 iOS/Android 构建（`package.json:18-29,60-64`）。多端共享 renderer/shared，桌面专属能力留在 main/preload，移动差异由构建变量和平台适配层处理。本次只静态确认构建入口。

## 关键源码索引

- `package.json`：Electron、Web 和移动构建矩阵
- `pnpm-workspace.yaml:1-3`：workspace 范围
- `packages/chatbox-core/src/`：宿主无关的会话、上下文、生成与设置领域层
- `packages/chatbox-react/src/`：React Query 与 store 绑定
- `src/main/`、`src/preload/`、`src/renderer/`、`src/shared/`：运行层边界
