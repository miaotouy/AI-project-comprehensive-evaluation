# AIO Hub 消息渲染器调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：追踪桌面源码，并在同版本 Windows Tauri 主窗口用随附 CLI 和窗口截图核对既有回复。现场观察限于下文标明的操作与结果。
>
> 调查范围：桌面消息块、有序流投影、列表布局、富文本 AST、工具与 VCP 节点、HTML 承载及内容交互。运行观察限于 Tauri 下的工具分组与交互作品。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

消息事实对象保存有序文本/思考块，窗口把后台流日志投影为内容，再交给富文本渲染器。列表按角色、来源与过程组织行，内容解析采用自定义 Tokenizer/AST 与稳定区补丁；工具、VCP、媒体、代码和 HTML 进入专用组件。依据：`src/shared/chat/content.ts`、`src/tools/llm-chat/components/message/MessageContent.vue`。

## 总体渲染链路

```text
后台有序内容块、事件与快照
→ BackendGenerationObserver 按游标投影
→ 消息树当前路径 → 分组/过程折叠 → MessageList/MessageRow
→ MessageContent 按文本、思考和工具位置分派
→ RichTextRenderer → 流控制器 → 自定义解析/AST Patch
→ 节点组件、媒体查看器或 HTML 预览
```

主入口：`src/tools/llm-chat/services/backendGenerationObserver.ts`、`composables/ui/useMessagePresentation.ts`。

## 1. 输入模型与流式完成

消息 `content` 是带稳定 ID 的内容块数组，类型为文本或思考；工具调用和上游批次通过消息元数据保留其顺序位置、身份与状态。旧字符串导入经规范化转换，统一正文/思考投影供搜索、复制和请求使用。依据：`src/shared/chat/types/message.ts:ChatMessageNode`、`src/shared/chat/message-parts.ts:normalizeMessageParts`。

窗口观察器读取任务快照和增量游标，按版本与流偏移合并内容；传输失败继续保留观察任务。渲染侧的可重放流源负责把当前文本和后续变化送给组件，重挂载可以从已有内容开始。依据：`src/tools/llm-chat/services/backendGenerationObserver.ts:observe`、`composables/chat/useStreamingMessageSources.ts`。

流源同步前检查当前缓冲区是否仍是正文前缀。正常追加时只推送后缀，正文被改写或旧流已结束时则释放旧源，用完整正文创建新源。见 `src/tools/llm-chat/composables/chat/useStreamingMessageSources.ts:85-89,178-181`。

后台持久化、窗口状态更新与 DOM 绘制具有各自节奏。最终化事件把完整内容及终态交给窗口，富文本控制器完成待定区域解析；具体后台写入见 [请求笔记](../对话请求与上下文/AIO-Hub-对话请求与上下文调查笔记.md)。

## 2. 列表、分组与阅读位置

MessageList 遍历展示槽位，按消息分组和过程折叠组织普通行、聚合行及展开过程。角色身份还包含实际模型、来源和任务信息，避免把不同执行者的回复混成一个展示组。依据：`src/tools/llm-chat/utils/messagePresentation.ts:actorKey`、`components/message/MessageList.vue`。

消息行通过尺寸指令和内容可见性控制参与布局，滚动锚点与导航器协调分支切换和跳转。这里确认的是列表组织与尺寸策略；整棵树加载和 DOM 保留数量需分别观察，完整虚拟化与性能需在目标环境中另行观察。依据：`src/tools/llm-chat/components/message/MessageList.vue`、`composables/ui/useMessageScrollAnchor.ts`。

整轮折叠只改变展示槽位，原始节点继续用于统计与操作。内容较充实的中途正文可留在折叠结果之外，工具过程使用可展开摘要。依据：`src/tools/llm-chat/utils/messageProcesses.ts`、`components/message/MessageProcessRows.vue`。

## 3. Markdown、代码与结构化节点

富文本解析器把文本转换为块/行内 AST，流式处理器区分稳定区和待定尾部，闭合代码块、表格和 HTML 等语义边界后生成补丁。Tokenizer 可使用 Worker，节点注册决定 AST 到组件的映射。依据：`src/tools/rich-text-renderer/core/CustomParser.ts`、`StreamProcessorV2.ts`。

代码块使用高亮/编辑组件，数学与 Mermaid 进入专门承载面。工具节点展示调用方法、参数、状态、审批和结果；VCP 角色、日记、来源引用及工具批次有专用解析或投影逻辑。依据：`src/tools/rich-text-renderer/components/nodes/`、`parser/block/parseVcpRole.ts`。

原生工具还在生成参数时，后台按节点和调用序号累积片段。每个调用向界面传递最近 8192 个 UTF-16 码元以内的尾部，切换节点即清空。进度组件可显示参数片段或可解析的字段，正式调用由协议解码器持有完整参数。见 `src/backend/chat/execution/native-tool-preview.ts:NativeToolPreviewBuffer` 和 `src/tools/llm-chat/components/message/NativeToolProgress.vue:previewText`。

同批调用多个同名工具时，界面用原请求 ID 对齐回执。只有结果能按原顺序完整还原为当前显示正文时，才逐行显示。用户编辑过正文或回执缺失时，保留合并正文。见 `src/tools/llm-chat/utils/toolResultContent.ts:nativeResultRows`。

MessageContent 还处理附件、图片、音频、视频与角色私有资产地址，渲染前按显示规则形成投影。模型工具结果中的媒体先进入资产链，再转为可读取资源，来源与生成对象生命周期分别由工具/资产系统负责。依据：`src/tools/llm-chat/components/message/MessageContent.vue`、`src/backend/vcp/tool-media.ts`。

## 4. HTML、资源与外链

普通 HTML 块经 DOMPurify 清洗后进入页面。交互查看器将源码写入 iframe 的 `srcdoc`，根据作品作用域选择沙箱权限。见 `src/tools/rich-text-renderer/components/HtmlInteractiveViewer.vue:136-148,249-250`。

| 入口 | 沙箱授权 | 证据 |
|---|---|---|
| 普通交互 HTML 查看器 | 脚本、同源、表单、弹窗和模态框 | 查看器在作品作用域以外的代码分支 |
| 工作区交互作品 | 仅 `allow-scripts` | Tauri 中对“岬角松林”实际 iframe 的属性匹配，作品组件向下提供作用域 |
| 独立画布预览 | 仅脚本，另有画布自己的文档策略与通信检查 | [生成式输出与运行时](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md) 中的画布源码路径 |

Tauri 主窗口中的“岬角松林”直接挂在作品容器的 HTML 查看器下。外层容器和 iframe 同高，实测均为 624 CSS 像素，iframe 自身关闭滚动条。组件开启自动高度，并把内容尺寸消息交给宿主处理。见 `src/tools/llm-chat/components/message/ChatPreviewArtifact.vue:26,60-73` 和 `src/tools/rich-text-renderer/components/HtmlInteractiveViewer.vue:590-637`。

外链统一交给宿主默认浏览器。事件委托处理 HTTP(S)、mailto 与协议相对链接，下载和本地锚点继续使用自身路径；失败通过用户错误反馈显示。HTML 预览也安装这一交互处理。依据：`src/tools/rich-text-renderer/utils/externalLinks.ts:handleExternalLinkClick/installExternalLinks`。

助手回复中的工作区标记按普通段落识别，只有匹配预览回执才有对应作品。消息模式复用富文本渲染，交互模式进入 HTML 查看器，SVG 作为图像显示。流式回复可先投影已闭合的标记，历史消息随后从保存的作品快照重建。见 `src/tools/llm-chat/components/message/ChatPreviewArtifact.vue:45-78` 与 `src/backend/chat/preview-artifacts.ts:projectStreamingArtifacts`。

消息组件先读取流式作品，再按路径用消息元数据中的已交付版本覆盖。匹配到标记但还没有作品时，生成中显示等待状态，生成结束后显示嵌入失败和路径。该分支由源码确认。见 `src/tools/llm-chat/components/message/MessageContent.vue:426-444,1714-1731`。

独立预览窗口、打开浏览器、复制代码、导出和折叠属于内容交互；可持久化画布项目及其运行错误回流见 [生成式输出笔记](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md)。

## 5. 扩展、性能策略与验证边界

扩展节点需要贯通 Token/AST 类型、解析、节点注册、组件及流式更新语义。共享富文本类型位于 `src/shared/rich-text/`，具体渲染组件仍留在工具 UI。循环导入可能影响组件初始化，依赖方向需要沿实际节点注册复查。

源码包含流边界、Tokenizer、HTML 生命周期、工具节点与列表交互测试；这些入口可定位已覆盖行为，本次未执行。增量 AST、Worker、延迟绘制和折叠提供性能策略，吞吐、内存及长会话表现尚未测量。

## 未验证事项

运行观察覆盖已完成回复的工具折叠、作品框及其画面。流式交错、代码与图表显示、iframe 网络、键盘与读屏、长回合性能和移动端差异仍待实测。

## 关键源码索引

- `src/shared/chat/content.ts`：有序内容与兼容投影。
- `src/tools/llm-chat/components/message/MessageContent.vue`：块分派。
- `src/tools/rich-text-renderer/core/StreamProcessorV2.ts`：增量解析。
- `src/tools/rich-text-renderer/utils/externalLinks.ts`：宿主外链。
- `src/tools/rich-text-renderer/RichTextRenderer.vue`：总体渲染链路的补充入口。
- `src/tools/rich-text-renderer/parser/tokenizerService.ts`：Markdown、代码与结构化节点的补充入口。
- `src/tools/rich-text-renderer/parser/utils/vcp-citation.ts`：Markdown、代码与结构化节点的补充入口。
