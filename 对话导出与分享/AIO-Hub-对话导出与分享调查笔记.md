# AIO Hub 对话导出与分享调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面会话/分支导出、内容口径、冻结预览、截图分享稿、文件交付与便携格式；整库恢复由会话类目承接
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

桌面导出分为后台文本/结构化导出和前端图片分享稿。会话与分支导出读取版本化保存数据，先冻结预览字节，再通过文件服务交付；图片分享则复用消息渲染表面生成图像。上下文导出可重新编译请求材料，需与原始消息、显示内容和历史实发快照分别理解。依据：`src/backend/chat/exports.ts:SessionExports`、`branch-exports.ts:BranchExports`。

## 完整主链

```text
会话菜单/分支节点/消息截图入口
→ 选择范围、格式及内容开关
→ 读取目标保存版本或构建显示分享稿
→ 生成并预览冻结内容/图片
→ 选择目标文件或剪贴板
→ 后台保留任务及输入身份，写出同一份内容
→ 释放预览、暂存和相关资源
```

文本入口见 `src/tools/llm-chat/services/sessionExportClient.ts`、`branchExportClient.ts`；文件输出见 `src/backend/chat/output-files.ts`。

## 1. 范围与内容口径

| 入口 | 导出源与结果 |
|---|---|
| 会话导出 | 保存会话及选定活动路径，支持可读与结构化格式 |
| 分支导出 | 指定节点到根的路径，可加入预设、上下文或附件文本 |
| 原始/便携备份 | 规范消息对象及恢复所需信息，保留结构用途 |
| 图片分享 | 选定消息的显示投影，经过布局与内容开关形成图像 |
| 实发快照 | 已发送尝试的有限诊断记录，供追溯实际请求 |

会话导出接受 Markdown、文本、JSON、原始数据及备份格式；分支导出接受前四种。会话引用必须携带预期版本，过期数据由后台拒绝，界面需要重新构建预览。依据：`src/backend/chat/exports.ts:command`、`branch-exports.ts:previewCommand`。

正文与思考按有序内容块读取，可读导出在原位置标示思考，关闭思考时仅投影正文。用户档案、角色、模型、用量、时间等由选项控制；工具与上游过程按具体导出转换器处理。依据：`src/shared/chat/message-parts.ts:getReadableMessageContent` 和 `src/shared/chat/reading-content.ts:39`。

## 2. 冻结预览与一致文件

后台先读取会话保存版本并构造内容，再交给冻结预览存储。保存命令预留相应预览身份，交付预览时已经确定的字节；用户随后编辑原会话不会悄然改变这份交付物。依据：`src/backend/chat/exports.ts:SessionExports`、`branch-exports.ts`。

分支上下文导出可调用与生成一致的后台预览和附件读取接口，重新展开当前规则、角色及知识。它属于当时重建的上下文；若要追溯某次实际发送，则读取对应实发记录。依据：`src/backend/chat/branch-exports.ts:BranchExportPorts`、`src/backend/chat/context-runtime.ts`。

## 3. 分享稿与图像

截图对话框组织选择内容、显示项、主题和布局，然后把消息组件放入截图渲染区域。渲染器形成的图像承担传播用途，原始会话树和模型请求各有独立数据契约。依据：`src/tools/llm-chat/components/screenshot/ShareScreenshotDialog.vue`。

默认选区随阅读模式变化。普通模式取目标消息和前一条，连续模式取目标所在的完整显示组及前一组。目标落在工具过程中央时，初选范围可以延伸到该组末尾。未指定目标时从序列末尾定位，用户仍可逐条调整。见 `src/tools/llm-chat/components/screenshot/screenshotSelection.ts:resolveScreenshotInitialRange`。

图片、代码、公式与图表依赖截图时的 DOM、字体、资源加载和展开状态；生成结果通过保存或剪贴板交付。截图预览的临时配置与会话持久化分开，实际分辨率、分页/长图上限及跨平台剪贴板行为需运行观察。

分享稿支持逐条消息选择、布局覆盖、背景、水印、品牌及元素显隐；设置变化更新预览，用户点击生成后才创建 PNG。多次生成结果在预览组件的内存历史中保留 Canvas 与图像 URL，可切换、删除、复制和保存；设置变化将旧图标为过时。依据：`src/tools/llm-chat/components/screenshot/ScreenshotPreviewPanel.vue:history/activeItem`、`ShareScreenshotDialog.vue`。

消息候选由聊天区域提供：目标已在当前显示序列时沿用活动路径和展示用开场白；目标位于隐藏分支或被摘要遮罩时，沿该节点回溯到根并保留隐藏节点，形成该分支的截图候选。图像通过专用渲染区域逐条捕获后拼接，布局、字体、外部图片及大画布容量影响最终结果。依据：`src/tools/llm-chat/components/ChatArea.vue:handleScreenshot`、`src/shared/chat/export-content.ts:getBranchExportPath`。

## 4. 附件、交付与治理

文本及结构化文件的附件表现取决于格式和选项，可能为内容抽取、资产引用或原始字段；外部 URL 和本地路径的可读性还受接收环境影响。便携会话格式与整库归档分别负责搬迁和系统级恢复。依据：`src/backend/chat/branch-exports.ts`、`src/shared/chat/session-backup.ts`。

角色素材引用按消息作者解析。会话 Markdown 和分支文本导出会把可解析的引用换成携带作者与条目 ID 的 `agent-asset-entry://` 定位符，无法解析时保留原引用。预览再从本机素材库找图，复制导出文本只带走定位符。见 `src/shared/agents/asset-bindings.ts:exportMessageAssets` 和 `src/tools/llm-chat/components/export/ExportPreviewSection.vue:104`。

用户选定目标文件后，后台文件服务核对输入、目标与保存任务。图片等暂存输入按文件身份/大小复查，保存完成后释放暂存；导出工具明确标为用户操作入口。依据：`src/backend/chat/output-files.ts:ChatOutputFiles`、`src/backend/file-operator/selected-output.ts`。

本次检查会话/分支导出、截图对话框及文件输出，未找到由 AIO 自行创建远端公开会话链接、访问令牌或撤销对象的完整路径。本篇的共享交付物为文件、图像和剪贴板内容。

## 设计取舍与未验证事项

冻结预览使审核内容与文件交付保持一致，代价是额外预览身份和资源释放；截图复用渲染器便于保持风格，但受到 DOM 与外部资源时序影响。

未运行文件选择器、版本冲突重试、导出文件往返、PNG/剪贴板、长图、外链资源及真实跨平台权限。导出开关的隐私效果需用具体样本检查最终文件。

## 关键源码索引

- `src/backend/chat/exports.ts`、`src/backend/chat/branch-exports.ts`：取数与格式。
- `src/backend/chat/frozen-exports.ts`：冻结预览。
- `src/backend/chat/output-files.ts`：保存与暂存输入。
- `src/tools/llm-chat/components/screenshot/ShareScreenshotDialog.vue`：图像分享稿。
- `src/backend/chat/transfers.ts`：附件、交付与治理的补充入口。
- `src/backend/chat/exports.ts:tool`：附件、交付与治理的补充入口。
