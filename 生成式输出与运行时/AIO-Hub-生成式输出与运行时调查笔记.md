# AIO Hub 生成式输出与运行时调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：追踪桌面源码，并在同版本 Windows Tauri 主窗口用随附 CLI 和窗口截图核对既有回复。作品内交互依据用户实操反馈，显示状态另与用户提供的截图对照。
>
> 调查范围：桌面聊天作品嵌入、视觉预览、画布工作稿与逐步审批、项目检查点、运行错误及模型回流。媒体创作详见相邻笔记。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

聊天可以交付一份随消息保存的作品，也可以把多轮文件改动留在独立的画布项目中等待审查。前者保存预览时的源码，后者保留原件、改动和版本。两条路径均能把预览截图交给视觉模型继续工作。见 `src/backend/chat/preview-artifacts.ts:deliverPreviewArtifacts` 与 `src/backend/canvas/drafts.ts:CanvasDrafts`。

## 系统边界与完整主链

```text
模型通过受权工具创建/选择画布
→ 查询文件与当前版本
→ 在当前分支的工作稿写文件或应用 diff
→ 读取叠加改动后的预览，按需截图续轮 → 回复附审查卡
→ 用户接受整批改动 → 后台检查版本和冲突，发布项目并记录回执
→ 预览 iframe 运行，错误关联项目/预览代次
→ 模型读取运行错误与文件，继续修改
→ 项目检查点/Git/归档保存，重新打开恢复文件与已保存状态
```

这条路径采用默认的整批审查。开启逐步审查时，每次写文件单独产生候选。入口见 `src/backend/canvas/tool.ts:156-175,246-260`。

项目管理和运行诊断分别暴露专用方法，见 `src/backend/canvas/project-tool.ts`、`runtime-tool.ts`。

## 1. 对象、身份与投影表面

| 层次 | 事实源与表面 |
|---|---|
| 聊天消息 | SQLite 会话中的文本/思考内容块；内联富文本、代码和临时 HTML 预览 |
| 聊天作品 | 助手消息保存路径、显示模式、源码及相关资源，按嵌入标记投影 |
| 画布工作稿 | 按项目与分支归属保存多文件改动，消息中的审查卡引用工作稿 ID |
| 画布项目 | 应用目录中的项目文件及项目元数据；编辑工作台和独立预览窗口 |
| 文件候选 | 后台 SQLite 候选记录，保存前后内容、版本、状态及关联任务 |
| 预览运行态 | 项目/预览会话和代次、错误与回执；由后台运行态服务记录 |
| 媒体资产 | 共享资产文件、来源和生成衍生数据；画廊、聊天和后续工具复用 |

依据：`src/shared/chat/types/message.ts`、`src/backend/canvas/files.ts`。

### 从工作区文件到聊天作品

模型调用 `render_preview` 时，后台从当前会话工作区读取文件，解析引用图片并生成预览快照。只有成功预览过的路径才可作为本次执行的作品标识。助手在普通段落独占一行写入 `【embed::workspace:相对路径】` 时，解析器用它查回执，代码示例和 HTML 内的同形文本保留原样。见 `src/backend/file-operator/render-preview.ts:130-230` 和 `src/shared/chat/preview-artifacts.ts:parsePreviewEmbeds`。

流式阶段按文本块偏移识别刚闭合的标记，对账时可重新投影。交付阶段按路径去重，消息模式把相关图片转成资产引用，独立 HTML 和 SVG 使用内联快照。会话保存的是交付时的内容，后来编辑同名文件不会同步改写历史作品。见 `src/backend/chat/preview-artifacts.ts:83-180` 与 `src/backend/chat/single-node-runtime.ts:941-975`。

### Tauri 现场观察 · 岬角松林

2026-12-18 在 Windows 安装版 `0.8.0-alpha.4.build.76334e8a4` 的主窗口查看一条已完成的回复。用户在聊天正文中就能看到海岛、灯塔、松林和绘制统计，下方还有单独的 HTML 源码链接。生成过程用到了会话工作区，阅读作品时仍停留在聊天页。

| 观察位置 | 现场结果 | 能确认的行为 |
|---|---|---|
| 展开工具过程 | 安全写入文件 → 预览聊天作品 → 运行 JS/TS 片段 → 再次预览 | 摘要把两次预览合并计数，展开后可按顺序核对两条回执 |
| 两张预览卡 | 都以交互模式预览 `scene/pines.html`，宽度均为 690，状态均为已完成 | 两次都返回 `【embed::workspace:scene/pines.html】`，并附有 Three.js 旧构建弃用警告 |
| 最终回复 | 主窗口视口为 1250 × 1114，正文中的作品框约为 763 × 624，单位均为 CSS 像素 | 预览回执记录捕获宽度，阅读时作品按消息列重新布局 |

用户实操确认，可以在回复内拖动旋转、滚轮缩放、调整松树数量和切换绘制方式。截图中，169 棵的近景能看清林间空地，1,073 棵的远景能看到整座岛和更密的树林。

| 观察来源 | 绘制方式 | 松树数量 | 松林绘制调用 | 全场调用 / 帧 | 全场三角形 / 帧 |
|---|---|---:|---:|---:|---:|
| 用户截图，近景 | 逐棵绘制 | 169 | 169 | 293 | 21,222 |
| 用户截图，灯塔特写 | 实例化 | 361 | 1 | 125 | 32,742 |
| Tauri 主窗口现场 | 实例化 | 480 | 1 | 125 | 39,882 |
| 用户截图，远景 | 实例化 | 1,073 | 1 | 125 | 75,462 |

三份实例化样本中，松树从 361 棵增加到 1,073 棵，松林仍只占一次绘制调用，三角形数量则随树量增加。四份读数中，全场调用扣除松林后均为 124 次。表中数值取自作品面板，反映该场景的绘制工作量。帧率和 GPU 耗时尚未测量。

同一执行里连续预览同一路径，后台把最近成功的快照写入该路径对应的位置。最终交付按正文引用的路径取快照，所以两次预览可以只交付一份作品。见 `src/backend/visual-previews.ts:113-116` 和 `src/backend/chat/preview-artifacts.ts:142-163`。

现场检查作品 iframe 的内联文档，确认其中引用 `/libs/three.min.js`，且包含 WebGL 渲染器与实例化绘制代码。源码中，开启 CDN 本地化后，查看器会在构造预览文档时替换匹配的脚本地址。仅凭最终地址无法区分作者直接引用与本地化替换。见 `src/tools/rich-text-renderer/utils/cdnLocalizer.ts:60-62,91-135`。

随附 CLI 能定位作品框，限定到该框时枚举到的控件数为零。现场观察从已完成回复开始，生成当时的首帧时机、模型实际收到的截图与中间脚本的影响仍待验证。

## 2. 工作稿、逐步审批与并发版本

默认整批审查以会话及分支确定编辑归属，后续读取优先看到工作稿。首次编辑已有文件要提供读到的版本，继续编辑时校验工作稿可见版本。单文件变换结果上限为 16 MiB。见 `src/backend/visual-previews.ts:canvasBranchOwner` 和 `src/backend/canvas/drafts.ts:133-205`。

正常完成且没有停止原因的助手回复会结算工作稿，在消息中保存画布和工作稿的标识。作品交付异常时保留其余回复。见 `src/backend/chat/single-node-runtime.ts:941-975`。

下一轮可继续编辑。接受或放弃时都检查工作稿 ID 与版本，接受还要求编辑已经结束且原件没有冲突。发布走项目暂存及回执流程，整批决定由用户提交。见 `src/backend/canvas/drafts.ts:250-302` 与 `src/backend/canvas/projects.ts:acceptDraft`。

逐步模式下，画布写入和 diff 先形成候选，后台记录原文件版本及目标内容，展示层将仍适用的候选叠加为预览。批准后复核当前版本，再以原子写入发布；版本变化则进入冲突状态，避免覆盖外部编辑。依据：`src/backend/canvas/files.ts:prepare/state/apply`、`src/backend/canvas/tool.ts:edit`。

后台日志处理“已准备、尝试发布、回执”之间的异常。启动时恢复已准备发布并分类结果，待审批候选可明确标记中断；恢复面板允许用户重新确认保留候选，模型调用恢复入口需遵守用户动作限制。依据：`src/backend/canvas/files.ts:initialize/recoverPrepared`、`src/backend/canvas/tool.ts:restore_candidate`。

逐步模式的 Diff 应用与普通编辑共用文件候选语义，窗口保存携带读取时取得的预期版本。文件并发冲突通过拒绝与保留候选表达，自动合并能力需另查具体 diff 策略。依据：`src/backend/canvas/tool.ts`、`src/tools/web-canvas/utils/diff.ts`。

## 3. 项目、检查点与重新打开

项目管理提供创建、模板、检查、Git 状态、检查点及恢复等方法。目录文件、Git 和后台回执分别保存工作内容、版本与操作结果；回收站和恢复位置用于处理部分失败。依据：`src/backend/canvas/projects.ts`、`checkpoints.ts`。

UI 编辑使用文件草稿状态与后台文件命令，独立预览读取文件和有效候选。外部文件变更、打开/关闭窗口与项目选择需要同步当前状态，入口见 `src/tools/web-canvas/state/fileDraft.ts`、`stores/canvasStore.ts`。

## 4. 运行环境与能力边界

画布代码运行在宿主浏览器 iframe。预览只授予脚本能力，形成 opaque origin；消息处理核对 iframe source 和 null origin，并关联预览会话。专用 CSP 允许声明的本地资源及 HTTP(S)、WebSocket 和外部 frame，网络访问由这份策略决定。依据：`src/tools/web-canvas/components/window/CanvasPreviewPane.vue`、`composables/useCanvasPreview.ts`。

同一个 HTML 查看器按调用来源选择沙箱权限。上述工作区作品的 iframe 只授予脚本权限，普通交互 HTML 预览还可授予同源、表单和弹窗等权限。作品和画布各自构造文档及内容安全策略。见 [消息渲染笔记](../消息渲染器/AIO-Hub-消息渲染器调查笔记.md) 与 `src/tools/rich-text-renderer/components/HtmlInteractiveViewer.vue:136-148`。

文件、Git、进程和工具执行发生在后台或宿主能力端口，须经工具/领域授权；iframe 的渲染桥负责日志及错误等交接。依据：`src/backend/canvas/tool.ts`、`src/backend/tools/process.ts`。

## 5. 错误回流与模型继续维护

预览捕获控制台和运行异常，后台按项目与预览代次登记；模型可查询当前错误并在读取文件后继续编辑。事件身份和代次用于拒绝旧预览迟到报告，界面与模型读取同一运行态服务。依据：`src/backend/canvas/runtime.ts:CanvasRuntime`、`runtime-tool.ts`。

视觉预览还可让模型直接看到画面。画布工具默认截取 1280 × 720 的首屏，截图前后校验预览版本。Electron 和 Windows Tauri 分别提供专用视口。后端按运行任务暂存截图，下一次具备视觉能力的请求从对应历史节点取图，按回执顺序构造用户图片消息。截图本身留在内存中，聊天作品和工作稿各按自己的契约持久化。见 `src/backend/canvas/visual-preview.ts:46-75` 与 `src/backend/chat/execution/single-node-executor.ts:468-498`。

- Electron 视口按所属窗口检查捕获请求，见 `electron/visual-preview.ts:243-275`。
- Tauri 原生捕获按 Windows 条件编译，见 `src-tauri/src/commands/visual_preview.rs:44-56`。

媒体结果通过资产回执进入模型后，可作为下一次生成的参考，或由画廊恢复参数；它们是文件资产，编辑语义由具体工作站提供。详见 [媒体笔记](../媒体创作/AIO-Hub-媒体创作调查笔记.md)。

## 6. 生命周期、取舍与未验证事项

候选持久化和版本检查使审批跨窗口与异常恢复有可寻址对象；文件、候选、Git、运行实例也因此形成多层状态。保存源码可以恢复工作内容，页面执行中的瞬时状态需由应用自身另行持久化。

画布候选审批竞争、跨轮整批发布与中断恢复、Git 检查点、外部文件监听、网络策略的实际效果及多窗口资源占用尚未实测。移动端与 Electron 的表现需在各自宿主验证。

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
