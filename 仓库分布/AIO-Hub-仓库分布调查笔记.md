# AIO Hub 仓库分布调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：Git 跟踪文件机械统计，按扩展名、测试文件名及目录计数；复查 workspace、后台装配与宿主入口；未运行构建
>
> 调查范围：模块、语言、文档、测试、多宿主与移动端代码组织；统计包括跟踪的测试与生成源码
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AIO Hub 由 Vue 桌面前端、共享 Bun 业务后台、Electron/Tauri 宿主和独立移动端组成。桌面业务的执行与持久化集中在共享后台，宿主提供窗口、原生服务和后台进程管理。根工作区有四个共享包，移动端仍是独立入口。依据：`package.json:workspaces`、`src/background-runtime/worker.ts`。

## 统计口径与模块量级

按当前提交的 Git 跟踪文件读取内容，以换行符计数，含空行、注释和测试源码。源码扩展名沿用本类目的既有集合；生成目录也在统计范围内。

| 指标 | 数量 |
|---|---:|
| Git 跟踪文件 | 6065 |
| 可识别源码 | 5173 文件 / 1,302,451 行 |
| 文档 | 551 文件 / 101,921 行 |
| 测试源码 | 1195 文件 / 284,104 行 |
| 测试 / 源码文件比 | 23.1% |

```text
源码：.vue .ts .tsx .rs .js .css .scss .html .kt .kts .cs
文档：.md .mdx .rst .adoc .asciidoc .txt
测试：*.test.*、*.spec.*，或 __tests__/、tests/ 目录内的上述源码
```

| 源码区域 | 文件数 | 行数 | 职责 |
|---|---:|---:|---|
| src/tools | 2127 | 580,782 | 工具界面、编辑状态和仍保留的局部逻辑 |
| src/backend | 479 | 173,653 | 会话、角色、工具、画布等业务执行与仓储 |
| mobile/src | 316 | 75,574 | 移动端业务及 UI |
| src-tauri/src | 133 | 62,617 | Tauri 宿主、原生能力和后台桥 |
| electron | 238 | 54,371 | Electron 宿主、IPC 和原生适配 |
| src/shared | 321 | 42,661 | 跨执行面的类型、纯逻辑和协议 |
| scripts | 175 | 30,982 | 开发、构建、发布与辅助检查 |
| packages | 161 | 25,960 | 四个共享工作区包 |
| src/background-runtime | 108 | 22,399 | Bun 启动、渠道任务、媒体和宿主服务桥 |
| src/platform | 78 | 6146 | 宿主能力发现及前端平台适配 |

TypeScript（含 TSX）共 797,832 行，占 61.3%。Vue 占 31.6%（412,166 行），Rust 占 6.0%（77,738 行）。窗口交互与后台业务都使用 TypeScript，目录分布更能说明两者的分工。

## 工作区与依赖方向

四个包分别承担 LLM 协议核心、角色预设编译、模型元数据物化和工具图标。根 workspace 声明为共享包目录与 mobile；插件有独立的安装、加载与运行生命周期。包名见 `packages/*/package.json`，插件执行见 `src/backend/plugins/runtime.ts`。

桌面主链为：工具 UI → 平台桥 → 共享后台 RPC → 业务服务/仓储 → 宿主原生端口。聊天生成、工具审批和 VCP 连接均有后台所有者；前端通过快照及事件投影状态。入口见 `src/backend/services.ts:BackendServices` 与 `src/background-runtime/dispatch.ts`。

当前工具目录包含 50 份顶层工具定义、50 份展示声明和 49 份架构文档；21 份旧式注册文件仍与定义、展示声明并存。定义数描述模块组织，实际后台可调用目录由业务注册、平台端口和权限共同决定。依据：`src/tools/*/*.definition.ts`、`src/tools/*/*.registry.ts`。

## 文档、测试与发布组织

文档集中在 docs（300 文件）和 src（185 文件）；后者主要为随工具维护的架构和计划。其余文档分散在移动端、脚本、测试、资源与工程根目录。统计包含由手册编译流程维护的材料，不能据数量直接衡量文档覆盖率。

| 测试区域 | 文件数 | 源码行 |
|---|---:|---:|
| src | 803 | 193,528 |
| electron | 117 | 34,980 |
| tests | 116 | 24,534 |
| mobile | 81 | 15,201 |
| packages | 37 | 10,167 |
| scripts | 41 | 5694 |

后台仓储、工具执行与宿主适配各有就近单测；tests 还保留 Tauri E2E、Android、Windows UI Automation 与场景材料。这里按文件位置统计覆盖分布，实际执行结果和行为覆盖需另行测量。入口见 `package.json:scripts`、`src/backend/vitest.config.ts`。

Electron 与 Tauri 复用前端和 Bun 后台，分别实现宿主管理；浏览器有能力探测与部分降级路径；mobile 使用独立前端和 Tauri Android/iOS 工程。完整桌面能力依赖后台及宿主端口，普通浏览器的可用范围取决于对应适配器。依据：`src/platform/core/capabilities.ts`、`src/platform/browser/`。

## 设计取舍与未验证事项

- 业务后台集中拥有仓储和任务，减少窗口数量对执行生命周期的影响；同时增加 RPC、快照重放与宿主端口维护面。
- 原生能力由 Rust、Electron 适配及插件共同承担；跨宿主复用程度需按具体业务链判断。
- 本次未安装依赖、编译或启动各端；平台可用性、构建产物和端到端测试结果尚未验证。

## 关键源码索引

- `package.json`：版本、工作区及脚本。
- `src/backend/services.ts`、`src/background-runtime/worker.ts`：后台装配与运行入口。
- `electron/main.ts`、`src-tauri/src/commands/background_runtime.rs`：宿主入口与后台生命周期。
- `src/platform/core/capabilities.ts`：能力边界。
- `src/backend/tools/registry.ts`：工作区与依赖方向的补充入口。
- `tests/`：文档、测试与发布组织的补充入口。
- `mobile/package.json`：文档、测试与发布组织的补充入口。
