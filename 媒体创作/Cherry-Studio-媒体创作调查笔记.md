# Cherry Studio 媒体创作调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`（Electron + React 桌面客户端，v2 架构）
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：静态追踪绘画页、主进程图像任务、文件引用、聊天工具与产物索引，核对内置模板目录
>
> 调查范围：绘画工作台的输入、生成、取消、历史和文件复用，以及普通助手和 Agent 的绘图结果交付；渠道配置与通用审批见相关专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Cherry Studio 的绘画工作台由用户选择模型、设置参数和管理历史。普通助手及 Agent 也可调用同一主进程生成服务。两条入口的区别主要体现在生成结果如何保存和找回。

1. **绘画工作台**。每条历史记录保存渠道、模型、提示词和可用的请求尺寸，另用文件引用区分参考图和输出图。回选历史时可以重建部分输入，完整表单草稿留在渲染进程。
2. **对话工具**。普通助手和 Agent 的绘图工具共用生成服务，返回文件身份。普通话题还会把成功生成的文件登记到 Outputs，Agent 的 MCP 路径可以把图片本身交回调用方。绘画页的历史记录由工作台单独创建。

主进程负责发起图像请求，模型计算由所选服务执行。直接调用和后台任务都返回文件条目，ComfyUI 在适配器内部提交节点图并轮询结果。路由见 `src/main/ai/AiService.ts:1422-1469`。

对话可以通过消息链接或导航工具打开绘画页。检查绘画页的工具栏和消息插入动作时，本次未找到把画板结果直接插回指定话题的操作。见 `Artboard.tsx:624-657`。

## 系统边界与完整主链

### 边界

| 层 | 承担者 | 证据 |
|---|---|---|
| 创作入口 | `/app/paintings/*` splat 路由（非 provider 深链，注释明示，`src/renderer/routes/app/paintings/$.tsx:4-8`）、侧栏绘画标签、聊天内链、Agent 导航工具 | `sidebar.ts:85-87`、`tabIcons.ts:25`、`Link.tsx:57-58` |
| 事实对象 | 内存草稿保存编辑状态，绘画记录和文件引用保存历史 | `src/main/data/db/schemas/painting.ts:6-26`、`fileRelations.ts:96-115` |
| 输入/表单 | 共享 ComposerSurface 管道（聊天同款）、registry 动态参数字段、模型选择器 | `PaintingComposer.tsx:297-421`、`usePaintingModelCatalog.ts` |
| 任务编排 | `usePaintingGenerationSubmit`（validate→materialize→generate）+ `usePaintingGeneration`（create/update 行 + AbortController + 缓存镜像） | `usePaintingGenerationSubmit.ts:77-107`、`usePaintingGeneration.ts:54-151` |
| 执行位置 | 主进程按模型选择直接调用或后台任务 | `src/main/ai/AiService.ts:1422-1469,1663-1725` |
| 持久化 | `PaintingService`（CRUD/list/reorder）+ `FileManager.createInternalEntry` + 清理 pass | `PaintingService.ts:108-329`、`docs/dev/references/file/file-entry-cleanup.md` |
| 历史 UI | `PaintingStrip`（缩略图条，滚动分页）+ `usePaintingHistory`（30/页 keyset） | `PaintingStrip.tsx:87-157`、`usePaintingHistory.ts:8-57` |
| 对话工具 | 普通助手和 Agent 共用图像生成实现，各自处理结果 | `src/main/ai/tools/adapters/aiSdk/builtin/PaintingTool.ts:34-79`、`src/main/ai/mcp/servers/cherryBuiltinTools.ts:125-152` |

### 完整主链（静态走通）

```text
侧栏绘画标签 / 聊天内链 / Agent 导航 -> /app/paintings/*
  -> PaintingPage（PaintingStrip 历史条 + Artboard 画布 + PaintingComposer 输入）
  -> submit（usePaintingGenerationSubmit：守卫 -> validate -> materialize -> generate）
  -> materialize（usePaintingComposerInputFiles：草稿附件 -> file_entry，delete_when_unreferenced）
  -> usePaintingGeneration：新建记录或更新尚无输出的已有记录，保存输入文件关联
  -> paintingGenerate -> canonicalGenerate（registry 参数清洁/输入图 data URL 化）
  -> generatePainting -> IPC ai.image.generate（requestId 绑定 AbortController）
  -> main AiService.generateImage
       ├─ 同步：splitParamValues -> WireProfile -> aiCoreGenerateImage -> base64 -> createInternalEntry
       └─ 异步：generateImageViaJob -> job image-generation.generate（submit/poll/download/persist）
  -> 返回 FileEntry[] -> renderer updatePainting 写 painting_file_ref（output/input）
  -> 画板预览与多图切换，回选历史可复用提示词、模型与参考图
  -> 取消：IPC ai.image.abort -> runImageRequest abort -> SDK signal / job cancel
```

## 1. 创作入口、触发者与事实对象

**入口**：用户主导是唯一完整触发面。侧栏绘画标签（`sidebar.ts:85-87`，routePrefix `/app/paintings`，resolveUrl 拼 `defaultPaintingProvider`）与 splat 路由（捕获该前缀下任意路径，`$.tsx:9-10`，不读通配段，非深链）之外，聊天侧还有三个进入点：

- 消息 markdown 内的链接：命中已知路由就渲染为导航条目，测试用 `/app/paintings?source=assistant` 覆盖这条路径（`Link.tsx:57-58`，测试见 `Link.test.tsx:59`）
- Agent 导航工具的白名单入口（`NavigateTool.tsx:24`）
- home 消息适配器统一的 `navigateToRoute` 跳转（`homeMessageListAdapter.tsx:521-524`）

绘画页由用户提交，聊天侧的绘图工具另有调用入口，见第 6 节。

**事实对象**分两层：

- **活稿对象**：`PaintingData` 只存活在渲染进程内存里，记录本次生成的 id、providerId、mode（generate 或 edit）、prompt、files、params、model、inputFiles 与 generationStatus；提交生成前由 `createPainting` 先把收据行落库（`model/types/paintingData.ts`）。
- **历史记录**。表结构的注释将尺寸列为可变表单状态，实际表中另有可空的 `requestedSize`。它记录提交时的显示尺寸，可用于结果标签。输入输出文件按角色单独关联。见 `src/main/data/db/schemas/painting.ts:6-26`。

## 2. 参数、素材与模型/渲染执行

绘画表单在尺寸参数允许自动选择时优先以 `auto` 初始化，其余情况使用模型声明的默认值。用户仍可从该模型实际支持的选项里改选。见 `src/renderer/pages/paintings/form/imageGenerationToFields.ts:202`。

**模型能力目录**：三层来源合一：

- **provider 列表**：绘画 provider 由模型能力决定，模型带 image-generation capability 或兼容 OpenAI image 端点即可入选；接入 OVMS 本地服务时还要通过 `ovms.is_supported` 与 `ovms.get_status` 两步探测（`paintingModelOptions.ts:25-42`、`usePaintingProviderOptions.ts:30-46`）
- **模型选择器**：统一从 `/models?providerId=X` 取数（`usePaintingModelCatalog.ts:65-79`）
- **registry 支持块**：`imageGenerationSupport` 由 registry 的 image-generation-support 端点按 provider 与 model 返回，声明可用模式、能力标记、prompt 是否必填、最大输入图数量与 vendor transport 类型（读取与端点实现见 `paintingPipeline.ts:64-85`、`models.ts:182`、`ProviderRegistryService.ts:1342`）

Agent 面绘画模型从 `feature.paintings.default_model_id` 偏好解析（`painting.ts:99-110`），与工作台默认草稿同源（`usePaintingDraftDefaults.ts:17-57`），无默认值时回退 `feature.paintings.default_provider`（zhipu）。

**参数清洁**：表单字段由 registry 的 support 块动态生成，提交时按参数 schema 校验并收紧边界：seed 字符串转数字、enum 与 range 取合法值、自定义尺寸合成为「宽x高」、空值丢弃（`PaintingComposer.tsx:150-161`、`canonicalGenerate.ts:106-201`）。main 侧再把参数袋拆成 AI SDK 的 n/size/seed/aspectRatio 与 vendor 专属剩余袋（如 cfg），维持“字节一致 wire”的不变式（`imageOptions.ts:26-40`）。编辑模式必须携带输入图，缺失时报 `EDIT_IMAGE_REQUIRED`；输入图以 data URL 随 IPC 发送，由 main 按 `cleanupPolicy: 'delete_when_unreferenced'` 持久化。

**执行位置**。主进程发出直接请求，必要时下载供应商返回的图片链接。异步路径则由作业处理器负责提交、轮询、下载和保存，见 `src/main/ai/AiService.ts:1540-1585` 和 `imageGenerationJobHandler.ts:81-150`。

## 3. 任务状态、异步回调与取消

- **状态**：`generationStatus` 取 running、canceled、failed 三值，只存在于页面内存中；同一状态另有一份 Memory 缓存镜像，键为 `painting.generation.${id}`，导航离开再回来可据此重新水合 spinner。painting 行本身没有状态列，收据写入后不再变更（`usePaintingGeneration.ts:92-101`、`PaintingPage.tsx:104-109`）。
- **进度**。后台任务在轮询阶段报告进度，结束时报告完成。主进程等待终态，再将文件返回给绘画页。见 `imageGenerationJobHandler.ts:147,205-208` 和 `AiService.ts:1742-1762`。
- **取消**：一次取消会沿全链路向下传导，逐层生效：
  1. 渲染器给本次生成分配请求标识，中止时把这一标识发回主进程。见 `generatePainting.ts:51-54` 和 `src/main/ipc/handlers/ai.ts:249-253`。
  2. 主进程通过请求标识定位控制器，见 `src/main/ai/AiService.ts:1391-1422`。
  3. 直接调用接收中止信号，异步路径把中止转成任务取消。已提交的远程任务还取决于适配器是否提供撤销操作。见 `AiService.ts:1742-1762` 和 `imageGenerationJobHandler.ts:190-208`。

  取消完成后状态折叠为 canceled，界面不弹错误提示（`usePaintingGeneration.ts:135-145`）。
- **失败**：provider 或 SDK 抛出的错误先由 `exposeAiError` 包成带序列化详情的 IpcError，renderer 侧 `runPainting` 从中还原 HTTP 状态与响应体片段等真实原因，最终以 REMOTE_ERROR 模态提示用户（`ai.ts:39-53`、`runPainting.ts:97-114`，模态定义见 `errors/paintingGenerateError.ts`）。
- **重启与重试**。异步作业配置为启动时放弃未结束的执行，调度器只尝试一次。用户重新生成会发起新的请求。见 `imageGenerationJobHandler.ts:53-59`。

## 4. 结果、历史、资产与工程持久化

- **写入时机**。提交前，已有输出或从未保存的草稿会新建记录。已有记录尚无输出时复用原行，先清空上次请求尺寸。成功后再写入输出文件和本次请求尺寸。见 `src/renderer/pages/paintings/hooks/usePaintingGeneration.ts:63-86,109-128`。
- **命名/去重**：文件由 FileManager 生成 v2 FileEntry，主键为 uuid，内容级去重本次未找到；painting 行按 orderKey 排序，分页采用 keyset 并附带总数（`PaintingService.ts:109-152`）。
- **清理**：`painting_file_ref` 为文件提供保护引用；删除 painting 时外键级联清掉对应 ref，之后的清理 pass 按 `delete_when_unreferenced` 与 1 小时 grace 回收孤儿文件（`:114,133`）。草稿附件不落库，materialize 与 painting 行、input ref 落在同一事务窗口内（`:83`），文件的持久化时机与拥有它的对象同步（清理语义见 `docs/dev/references/file/file-entry-cleanup.md`）。
- **来源关联**。绘画页通过回选历史、复制草稿和引用输入文件支持再次创作。普通话题的 Outputs 按话题和文件建立索引，绘画历史按绘画记录组织。

## 5. 预览、编辑、重试、分支与复用

- **预览**：结果展示在 Artboard 画布上，画布负责 contain-fit 测量、顶部 prompt 条与 reveal 动画，生成期间用骨架屏占位；一次生成多张图时出现 prev/next 切换按钮。历史缩略图条由 PaintingStrip 承担，滚动到底部触发加载更多（`Artboard.tsx:537-661`、`PaintingStrip.tsx:100-112`）。
- **编辑**：裁剪与局部重绘这类像素级编辑本次未找到；页面上的"编辑"是换模型、改 prompt 或换参考图后再生成一次。参考图上传复用 composer 的统一附件管道，接受 `image/*` 类型的文件（`PaintingImageGallery.tsx:32-294`、`PaintingComposer.tsx:53-62`）。
- **重试**：界面没有"重试上一次"按钮，重新提交就产生一次新请求；失败面板展示 REMOTE_ERROR 的具体原因，切换模型时参数草稿保留，`usePaintingModelSwitch` 只在图片能力不兼容时清空（`usePaintingModelSwitch.ts:67-69`、`errors/paintingGenerateError.ts`）。
- **分支**：没有显式分支；多条 painting 是彼此平行的收据，`select` 在历史条目间切换，切换前先用 `saveCurrent` 保存当前草稿（`usePaintingList.ts:47-75`）。
- **复用**。回选历史会恢复提示词、模型、文件和请求尺寸，操作模式初始化为生成。画板显示成品时从记录读取尺寸标签，展示草稿时读表单。见 `src/renderer/pages/paintings/model/mappers/recordToPaintingData.ts:70-84` 和 `Artboard.tsx:278-284`。

## 6. Agent 回流、插件与外部依赖

普通助手只有同时启用绘图且已设置绘画模型时，才把 `generate_image` 交给模型。调用成功且请求带有话题标识时，工具登记文件到 Outputs。索引失败会记日志，已生成的文件仍然返回。见 `src/main/ai/tools/adapters/aiSdk/builtin/PaintingTool.ts:34-79`。

Agent 的内建 MCP 服务允许会话期间更换绘画模型。执行时重读配置，成功后逐个读取生成文件，将可读图片编码为图像内容块，与文本说明一起返回。单个文件读取失败时保留其余图片，生成失败则只返回错误说明。见 `src/main/ai/mcp/servers/cherryBuiltinTools.ts:85-103,125-152`。

两条路径都可以用已有文件标识提供编辑参考图。输入约束来自模型支持的操作和参数，只有支持编辑的模型才接收参考图数组。纯编辑模型使用固定配置时要求提供参考图，可切换模型的入口把最终判断留给执行阶段。见 `src/main/ai/tools/generateImageTool.ts:139-170` 和 `src/main/ai/tools/painting.ts:144-197`。

**本地 ComfyUI 供应商**：ComfyUI 作为一等图像供应商接入，是 AI SDK Provider V3 的一种，适配器族标识为 `comfyui`，默认地址 `http://localhost:8188`。它走自己的节点图 HTTP API：提交任务走 `/prompt`，轮询取结果走 `/history`，队列查询与用户工作流读取共用同一套接口。这条路径复用同步生成，由 transport 内部提交任务并轮询历史取结果，不进入异步 job 系统。模型来自用户服务器上的工作流：发现阶段读取工作流列表，提交前把 UI 格式工作流转换成 API prompt。该供应商只服务图像生成，chat 与 embedding 工厂直接抛错，避免把聊天请求打到只返回网页的服务器。

**外部依赖**。除了远端模型接口，绘画页也可连接本机运行的 ComfyUI 和 OVMS。任务完成后，主进程将结果交给应用文件服务，工作台再维护历史与文件引用。

## 7. 权限、资源边界与失败恢复

- **凭据与权限**。主进程按所选模型配置请求，工具入口的可见性和审批分别由所属运行时处理。见 [Agent 工具](../Agent工具/Cherry-Studio-Agent工具调查笔记.md)。
- **限额**：
  - job：超时 30 分钟、并发 2/queue、`maxAttempts: 1`（防重复计费，`imageGenerationJobHandler.ts:53-59`）
- 工具提示词最多 4,000 字符。参考图数量由模型的编辑能力限定，模型省略上限时，工具 schema 只要求传入的数组非空。见 `src/main/ai/tools/generateImageTool.ts:12-23,156-168`。
  - 工作台：输入图上限按模型 support `maxInputImages`（`canonicalGenerate.ts:102-105`）
  - IPC：job 载荷上限为 1MB，输入图改以 FileEntry id 引用，避开把图片本体塞进 payload（`imageGenerationJobHandler.ts:30-31`）
- **清理保护**。工作台文件按引用关系回收。工具生成走手动清理策略，Outputs 中的登记用于查找文件。见 `src/main/ai/tools/painting.ts:182-197` 和 `src/main/data/services/ArtifactService.ts:139-167`。
- **失败恢复**。中止信号可以停止客户端等待。远端能否撤销取决于服务接口。应用重启后可重新读取已保存的记录和文件。

## 8. 当前创作与文档处理补充

截图能力已具备选择框、标注和 OCR 主链：覆盖层采集用户选择，截图结果可作为输入内容继续进入会话。PDF 翻译使用 BabelDOC 保留版式，翻译结果会写入历史和文件管理器，资源下载过程另有进度反馈。两者分别是输入采集与文档生成/管理路径，本次确认的媒体能力即这两条；通用视频、音频或画布编辑器存在与否需另行核查。

本次未运行 OCR 质量、BabelDOC 下载、翻译成功率或跨平台屏幕捕获。依据：`src/main/services/screenshot/ScreenshotOverlayService.ts`、`src/renderer/windows/screenshot/ScreenshotApp.tsx`、`src/main/services/PdfTranslationService.ts`、`src/renderer/pages/translate/pdf/PdfTranslationView.tsx`。

直接生成和异步任务采用不同的重试策略。直接请求优先使用调用方给出的次数，缺省读取图像重试偏好，默认允许重试两次。见 `src/main/ai/AiService.ts:1550` 和 `src/shared/data/preference/preferenceSchemas.ts:1083`。异步任务的调度器默认只尝试一次，轮询已经提交的任务与重新提交分开处理。见 `src/main/ai/provider/custom/tasks/imageGenerationJobHandler.ts:53-61`。

TokenHub 适配器使用 `/v1/wand` 接口。图像编辑请求在交给供应商前通过 Sharp 归一化参考图，处理 HDR 和旋转信息，见 `src/main/ai/utils/normalizeImageEditInputs.ts`。

## 9. 设计取舍、已确认边界与未验证事项

### 设计取舍与已确认边界

- **请求尺寸与草稿**。提交参数中有明确的尺寸描述时才形成历史标签。自动或自定义选项的占位值会被过滤，随机种子等其他表单项仍由草稿管理。见 `canonicalGenerate.ts:37-43,210-222`。
- **历史与复用**。回选历史时可以复用提示词、模型和参考图。聊天侧可从消息和 Outputs 找回文件，工具可以用文件标识继续编辑。
- **恢复范围**。工作台可重读已经保存的结果，崩溃时仍在轮询的作业按启动恢复策略结算。
- **取消范围**。本地请求取消会传给 SDK 或作业系统，远程计算是否停止取决于具体服务对撤销操作的支持。
- **画板操作**。工具栏提供切换、缩放、旋转和复位。历史列表按记录切换，见 `Artboard.tsx:624-657` 和 `usePaintingList.ts:47-75`。
- **OVMS 门控**：本地图像服务（ovms）作为绘画 provider 候选被纳入，其可达性经 IPC 探测（`usePaintingProviderOptions.ts:30-46`），实际执行依赖本机服务。

### 未验证事项

- 真实模型生成与计费（各 provider 与 OVMS）——未验证：需要真实模型与图形环境。
- job 系统在真实轮询/取消/超时下的行为，以及 `recovery: 'abandon'` 的启动取消时序。
- 清理 pass 对 painting 删除后文件的实际回收（1h grace 语义仅静态确认）。
- Artboard/模板 showcase 的视觉效果、缩放拖动、多图 reveal 动画（`Artboard.test.tsx` 组件测试覆盖状态机，UI 视觉未运行）。
- 聊天 markdown 内链 → 绘画页导航的端到端行为、`source`/`prompt` query 的实际消费（`PaintingPage` 未读 URL 参数，仅 `usePaintingInitialDraft` 用偏好；query 消费本次未确认）。
- 不同模型对多张编辑参考图的支持，以及 MCP 图片回传和 Outputs 索引失败时的界面表现。
- Agent `generate_image` 在真实模型下的工具 schema 解析与编辑参考图行为。

相关交付路径见 [生成式输出与运行时](../生成式输出与运行时/Cherry-Studio-生成式输出与运行时调查笔记.md) 和 [对话导出与分享](../对话导出与分享/Cherry-Studio-对话导出与分享调查笔记.md)。
## 关键源码索引

- 工作台入口见 `src/renderer/pages/paintings/PaintingPage.tsx`。
- 表单与输入：`components/PaintingComposer.tsx`、`PaintingImageGallery.tsx`、`hooks/usePaintingComposerInputFiles.ts`（materialize:188-247）、`hooks/usePaintingGenerationSubmit.ts:77-107`
- 生成编排：`hooks/usePaintingGeneration.ts`（generate:58-147）、`model/paintingPipeline.ts`、`model/canonicalGenerate.ts`、`model/generatePainting.ts`（IPC:40-79）、`model/runPainting.ts`
- 历史与复用：`hooks/usePaintingHistory.ts`、`usePaintingList.ts`、`usePaintingResultSync.ts`、`components/PaintingStrip.tsx`、`Artboard.tsx`
- 模型能力目录：`hooks/usePaintingModelCatalog.ts`、`usePaintingProviderOptions.ts`、`model/utils/paintingModelOptions.ts`、`hooks/usePaintingDraftDefaults.ts`、`hooks/usePaintingTemplateCatalog.ts`
- 图像请求、直接生成和异步任务分别从 `src/main/ai/AiService.ts:1391,1422,1663` 进入。
- 异步 job：`src/main/ai/provider/custom/tasks/imageGenerationJobHandler.ts`、`jobTypes.ts`
- 本地 ComfyUI：`src/main/ai/provider/custom/comfyui/{comfyuiProvider,comfyuiTransport,comfyuiWorkflowDiscovery,uiToApiPrompt}.ts`、`packages/provider-registry/src/providers/comfyui.ts`
- 持久化与索引见 `src/main/data/services/PaintingService.ts` 和 `src/main/data/services/ArtifactService.ts`。
- 对话工具共用的绘图实现见 `src/main/ai/tools/painting.ts`，参数定义见 `src/main/ai/tools/generateImageTool.ts`。
- 清理与文档：`docs/dev/references/file/file-entry-cleanup.md`（§1、§5.1）
- 偏好：`src/shared/data/preference/preferenceSchemas.ts:444`（feature.paintings.default_model_id）、`src/renderer/hooks/useModel.ts:34`
