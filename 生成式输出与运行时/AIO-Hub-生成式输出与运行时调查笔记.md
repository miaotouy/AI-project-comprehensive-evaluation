# AIO Hub 生成式输出与运行时调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-10
>
> 代码快照：`b2b73fc555337cfbc44fc6ff5c165da653f93de1`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：聊天内容块与 HTML 预览、web-canvas 项目文件/候选/检查点/运行错误、媒体资产和模型继续维护；原生进程工具仅记录边界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

输出具有三个主要层次：聊天有序内容块及临时富文本/HTML 投影，web-canvas 的长期文件项目，以及媒体管线生成的共享资产。画布后台保存候选、版本、提交回执和恢复状态，窗口负责编辑与运行预览；模型可以读取文件、应用 diff、查询运行错误并继续修改。依据：`src/shared/chat/content.ts`、`src/backend/canvas/files.ts:CanvasFiles`。

## 系统边界与完整主链

```text
模型通过受权工具创建/选择画布
→ 查询文件与当前版本
→ 写文件或应用 diff，后台生成候选
→ 窗口预览候选并提交审批
→ 后台复核文件版本和路径，正式写入并保存回执
→ 预览 iframe 运行，错误关联项目/预览代次
→ 模型读取运行错误与文件，继续修改
→ 项目检查点/Git/归档保存，重新打开恢复文件与已保存状态
```

文件候选由画布工具交给候选仓储，入口见 `src/backend/canvas/tool.ts`、`files.ts`。

项目管理和运行诊断分别暴露专用方法，见 `src/backend/canvas/project-tool.ts`、`runtime-tool.ts`。

## 1. 对象、身份与投影表面

| 层次 | 事实源与表面 |
|---|---|
| 聊天消息 | SQLite 会话中的文本/思考内容块；内联富文本、代码和临时 HTML 预览 |
| 画布项目 | 应用目录中的项目文件及项目元数据；编辑工作台和独立预览窗口 |
| 文件候选 | 后台 SQLite 候选记录，保存前后内容、版本、状态及关联任务 |
| 预览运行态 | 项目/预览会话和代次、错误与回执；由后台运行态服务记录 |
| 媒体资产 | 共享资产文件、来源和生成衍生数据；画廊、聊天和后续工具复用 |

依据：`src/shared/chat/types/message.ts`、`src/backend/canvas/files.ts`。

聊天 HTML 代码块随显示进入预览，生命周期依附消息组件。画布则具有独立项目和持续文件身份；重新打开以保存文件为源，iframe 内部 JS 堆、媒体播放和页面瞬时状态另有生命周期。

## 2. 候选、diff 与并发版本

画布写入和 diff 先形成候选，后台记录原文件版本及目标内容，展示层将仍适用的候选叠加为预览。批准后复核当前版本，再以原子写入发布；版本变化则进入冲突状态，避免覆盖外部编辑。依据：`src/backend/canvas/files.ts:prepare/state/apply`、`src/backend/canvas/tool.ts:edit`。

后台日志处理“已准备、尝试发布、回执”之间的异常。启动时恢复已准备发布并分类结果，待审批候选可明确标记中断；恢复面板允许用户重新确认保留候选，模型调用恢复入口需遵守用户动作限制。依据：`src/backend/canvas/files.ts:initialize/recoverPrepared`、`src/backend/canvas/tool.ts:restore_candidate`。

Diff 应用与普通编辑共用文件候选语义，窗口保存携带读取时取得的预期版本。文件并发冲突通过拒绝与保留候选表达，自动合并能力需另查具体 diff 策略。依据：`src/backend/canvas/tool.ts`、`src/tools/web-canvas/utils/diff.ts`。

## 3. 项目、检查点与重新打开

项目管理提供创建、模板、检查、Git 状态、检查点及恢复等方法。目录文件、Git 和后台回执分别保存工作内容、版本与操作结果；回收站和恢复位置用于处理部分失败。依据：`src/backend/canvas/projects.ts`、`checkpoints.ts`。

UI 编辑使用文件草稿状态与后台文件命令，独立预览读取文件和有效候选。外部文件变更、打开/关闭窗口与项目选择需要同步当前状态，入口见 `src/tools/web-canvas/state/fileDraft.ts`、`stores/canvasStore.ts`。

## 4. 运行环境与能力边界

画布代码运行在宿主浏览器 iframe。预览只授予脚本能力，形成 opaque origin；消息处理核对 iframe source 和 null origin，并关联预览会话。专用 CSP 允许声明的本地资源及 HTTP(S)、WebSocket 和外部 frame，网络访问由这份策略决定。依据：`src/tools/web-canvas/components/window/CanvasPreviewPane.vue`、`composables/useCanvasPreview.ts`。

聊天 HTML 预览使用另一套 sandbox、CSP 和外部脚本配置，普通 HTML 节点先经过清洗。它与画布预览的权限集合不同，具体承载见 [消息渲染笔记](../消息渲染器/AIO-Hub-消息渲染器调查笔记.md)。

文件、Git、进程和工具执行发生在后台或宿主能力端口，须经工具/领域授权；iframe 的渲染桥负责日志及错误等交接。依据：`src/backend/canvas/tool.ts`、`src/backend/tools/process.ts`。

## 5. 错误回流与模型继续维护

预览捕获控制台和运行异常，后台按项目与预览代次登记；模型可查询当前错误并在读取文件后继续编辑。事件身份和代次用于拒绝旧预览迟到报告，界面与模型读取同一运行态服务。依据：`src/backend/canvas/runtime.ts:CanvasRuntime`、`runtime-tool.ts`。

媒体结果通过资产回执进入模型后，可作为下一次生成的参考，或由画廊恢复参数；它们是文件资产，编辑语义由具体工作站提供。详见 [媒体笔记](../媒体创作/AIO-Hub-媒体创作调查笔记.md)。

## 6. 生命周期、取舍与未验证事项

候选持久化和版本检查使审批跨窗口与异常恢复有可寻址对象；文件、候选、Git、运行实例也因此形成多层状态。保存源码可以恢复工作内容，页面执行中的瞬时状态需由应用自身另行持久化。

未运行候选审批竞争、发布中断恢复、Git 检查点、外部文件监听、真实 CSP、错误回流、多窗口及大项目资源实验。移动端 HTML 分支与跨宿主细节本篇尚未验证。

## 关键源码索引

- `src/backend/canvas/files.ts`：候选、版本与发布恢复。
- `src/backend/canvas/tool.ts`：写入、diff 和审批。
- `src/backend/canvas/projects.ts`、`src/backend/canvas/checkpoints.ts`：项目版本。
- `src/backend/canvas/runtime.ts`、`src/backend/canvas/runtime-tool.ts`：错误回流。
- `src/tools/web-canvas/components/window/CanvasPreviewPane.vue`：iframe 承载。
- `src/backend/canvas/runtime.ts`：对象、身份与投影表面的补充入口。
- `src/background-runtime/media-generation.ts`：对象、身份与投影表面的补充入口。
- `src/backend/canvas/project-tool.ts`：项目、检查点与重新打开的补充入口。
- `src/tools/web-canvas/composables/useCanvasPreview.ts`：项目、检查点与重新打开的补充入口。
- `src/tools/web-canvas/composables/useCanvasPreview.ts`：运行环境与能力边界的补充入口。
