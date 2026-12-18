# AIO Hub 媒体创作调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面模型生成、ComfyUI 工作流应用、任务与画廊、参考素材和遮罩编辑、资产回流及 Agent 媒体方法。外部服务追踪到协议交接。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

媒体工作台使用创作会话、媒体任务和中央资产三个层次组织工作。用户可在树形会话或快速模式提交生成，桌面请求交给后台渠道任务与媒体队列，结果由资产管线落盘；Agent 通过按媒体类型命名的后台方法调用已绑定模型。工作台历史仍有独立文件存储和窗口状态。依据：`src/tools/media-generator/composables/useMediaGenerationManager.ts`、`src/background-runtime/channel-tasks.ts`。 另一条创作路径由 ComfyUI 运行节点图，媒体中心保存可重复运行的应用和取回结果所需的回执。

## 完整主链

```text
提示词、模型、参数与参考资产
→ 工作台创建树节点和媒体任务
→ 按模型能力清洗参数、构建多轮上下文
→ useLlmRequest 提交后台渠道任务
→ 媒体并发队列 → Provider 生成/轮询/流式预览
→ 后台下载、解码、写元数据并入资产库
→ 任务返回资产 ID、路径与衍生信息
→ 工作台保存任务/会话，画廊预览、复用参数或继续创作
```

主入口为 `src/tools/media-generator/composables/useMediaGenerationManager.ts:executeGeneration`，后台资产处理见 `src/background-runtime/media-generation.ts`。

## 1. 入口与事实对象

工作台提供创作会话和快速生成，画廊、任务列表与设置共同管理结果。会话模式保留输入、助手结果与分支，快速模式直接创建任务；Agent 则通过后台工具入口发起。依据：`src/tools/media-generator/views/MediaGeneratorView.vue`、`components/MediaWorkbench.vue`。

| 对象 | 身份与保存边界 |
|---|---|
| 创作会话 | 节点树、活动叶、配置及输入草稿；会话索引和单会话 JSON |
| 工作台媒体任务 | 提示词、参数快照、进度、错误和结果资产；任务文件 |
| 后台渠道任务 | 后台执行、媒体排队、结果帧与诊断身份 |
| Agent 工具任务 | 授权调用、审批、领域执行及可查询结果 |
| 资产 | 独立文件、去重身份、来源与衍生元数据，供跨工具复用 |

依据：`src/tools/media-generator/types.ts`、`composables/useMediaStorage.ts`。

## 2. 模型、参数与参考素材

模型能力及媒体参数元数据决定可用控制项。请求前进行支持项过滤、数值钳制、枚举检查和默认值处理；Provider 再把比例、尺寸、时长、音频和参考图转换成线协议。图像、视频、音频等输出共用渠道路由，但各适配器具有自己的异步与媒体契约。依据：`src/tools/media-generator/composables/useMediaGenerationManager.ts`、`src/llm-apis/adapters/`。

参考资产在请求前解析为对应媒体输入；多轮会话按节点参与上下文的标记裁剪。遮罩编辑要求原图引用与遮罩图片，编辑器维护像素与遮罩导出，再交给支持局部编辑的模型。Agent 侧也验证原图/遮罩配对和图片内容。依据：`src/backend/media-generation/tool.ts:prepareReferenceImages/buildMethods`、`src/tools/media-generator/` 的遮罩编辑入口。

图片生成可以按顺序混用角色素材和聊天图片，重复项保留。工作台还支持把一张拼图拆成多份素材，用户选择格子和名称后，可导出到目录或存入公共图库、用户档案、角色分组。见 `src/backend/media-generation/tool.ts:701` 和 `src/tools/media-generator/components/sticker-sheet/StickerSheetDialog.vue:215-249`。

## 3. Agent 目录与回流

Agent 方法按媒体类型组织为图片、视频与音频生成，并提供模型目录查询；工具设置为每类绑定一个或多个允许模型，默认取首个，显式选择必须命中绑定列表。动态 schema 合并可用模型参数，实际执行再次检查能力与绑定。依据：`src/backend/media-generation/tool.ts:createMediaAgentTool/buildMethods`。

工具结果保留资产 ID、文件路径和类型，并可按配置将图片送回 Agent；音频与视频可通过路径形成播放器内容。任务查询按当前会话和角色限制可见范围，返回进度、错误与已保存资产。依据：`src/backend/media-generation/task-status.ts:queryMediaTask`、`src/backend/media-generation/tool.ts`。

## 4. 后台执行、失败与恢复

桌面立即准备并提交后台队列，浏览器降级路径使用本地槽位。上游进度与流式图片预览反馈到任务面板，最终生成和入库分成两个阶段；入库失败保留重试材料，可单独重试资产处理。依据：`src/tools/media-generator/composables/useMediaGenerationManager.ts:executeGeneration`、`src/background-runtime/media-task-queue.ts`。

取消通过 AbortSignal 到渠道和领域执行，任务保存取消或错误状态。工作台恢复旧任务文件时，把遗留排队/处理中任务明确结算为错误；后台渠道记录也会把进程遗留任务标为中断。窗口内的媒体历史与后台任务有各自恢复规则，真实上游任务能否继续取决于对应适配器。依据：`src/tools/media-generator/composables/useMediaTaskManager.ts:init`、`src/background-runtime/channel-task-records.ts`。

创作会话保存使用成功指纹跳过重复内容；索引读取失败会阻止以空列表覆盖，附件引用随会话保留。具体文件组织见 `src/tools/media-generator/composables/useMediaStorage.ts`。

## 5. 资产、画廊与继续创作

中央资产管线导入下载或解码后的媒体，记录来源、参数和衍生信息。衍生生成数据单独保存并关联资产，输出文件元数据避免重复嵌入完整请求与二进制输入。依据：`src/background-runtime/media-generation.ts:generationParameters`、`src/background-runtime/assets/`。

画廊可预览结果、恢复参数、复用参考和继续创作；资产在聊天、角色素材及其他工具间共享。模型返回的 URL、本机文件和资产 ID 分别通过下载/读取/引用入口处理，远端链接的长期可用性由外部服务决定。依据：`src/tools/media-generator/components/MediaGallery.vue`、`AssetGallery.vue`。

## 6. ComfyUI 工作流应用与原连接重取

用户可以从运行历史提取应用，也可以从独立编辑器发布。发布对话框先展示待确认内容，确认时把可编辑画布、执行图和目标地址一起交给后台。应用库保留输入绑定、选定输出和默认连接，已有应用也能关联画布。见 `src/tools/comfyui/ComfyPublishDialog.vue:22-61` 和 `src/backend/comfyui/library.ts:127-192`。

运行时可改选连接。后台在上传图片前核对用户确认的远程地址，随后固定本次连接，绑定输入并预检节点，再向 `/prompt` 提交执行图。收到外部任务 ID 后先保存回执，再等待执行结果。见 `src/backend/comfyui/tool.ts:202-241` 与 `src/backend/comfyui/client.ts:210-240`。

后台按任务 ID 每秒查询历史，从指定输出节点下载图片并存入资产库。重新取回时按原记录的地址查询，查不到任务就提示检查原连接。用户停止等待与外部队列停止执行是两个状态，远端取消效果待实测。见 `src/backend/comfyui/client.ts:272-310` 和 `src/backend/comfyui/tool.ts:154-182`。

媒体中心把工作流运行记录与工具任务合成列表，用户可从任务行停止等待或重取结果。ComfyUI 后台方法标为用户调用，角色通过前述媒体生成方法访问绑定模型。见 `src/tools/media-generator/composables/useComfyTasks.ts:workflowRows` 和 `src/backend/comfyui/tool.ts:96-104`。

画廊选中的单图按应用 ID 和输入位置送入工作流。目标应用已打开时只替换对应图片，切换应用则重新准备参数和运行位置。反向传递先按资产 ID 取回图片，再交给模型生成的参考图入口。见 `src/tools/comfyui/useWorkflowTransfer.ts:25-55`。

## 设计取舍与未验证事项

后台媒体队列集中并发与资产处理，工作台仍保留独立创作树，Agent 工具任务也有自己的身份；分析恢复时需沿各自所有者确认。Provider 轮询、下载、元数据写入和资产入库构成多阶段失败面。

未调用真实图片/视频/音频服务，未验证遮罩效果、流式预览、取消上游任务、元数据互操作、重复资产来源、重启或画廊参数恢复。移动端媒体工作站超出本篇范围。 编辑器发布、远端节点兼容和断线后重取尚未实测。

## 关键源码索引

- `src/tools/media-generator/composables/useMediaGenerationManager.ts`：工作台执行。
- `src/tools/media-generator/composables/useMediaStorage.ts`：创作持久化。
- `src/background-runtime/media-task-queue.ts`、`src/background-runtime/media-generation.ts`：后台队列与入库。
- `src/backend/media-generation/tool.ts`、`src/backend/media-generation/task-status.ts`：Agent 媒体闭环。
- `src/background-runtime/channel-task-protocol.ts`：入口与事实对象的补充入口。
- `src/shared/runtime/media-generation.ts`：入口与事实对象的补充入口。
- `packages/llm-core/src/`：模型、参数与参考素材的补充入口。
