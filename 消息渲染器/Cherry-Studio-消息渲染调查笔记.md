# Cherry Studio 消息渲染调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：沿 Home 和 Agent 的订阅、历史消息合并、列表、正文及工具组件做静态源码追踪，未运行桌面应用
>
> 调查范围：消息模型、Markdown/富文本、流式更新、列表和扩展渲染机制
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Cherry Studio 把流式消息分成三件事处理。主进程把一次执行的结果投影成消息，渲染器按修订号更新当前会话的内容，正文组件再按播放速度把文本显示出来。于是，模型已经结束、列表已经收到终态、用户读到最后一个字，可能发生在三个时刻。

Home 和 Agent 共用消息列表。两者用不同的适配器提供会话数据和操作，列表先区分消息组和内容块，再把正文送到 Markdown 管线。工具调用、计划、文件和交互表单都有自己的组件。

## 从会话到消息列表

| 入口 | 读到的内容 | 交给列表的内容 |
| --- | --- | --- |
| 普通 Topic | 当前分支的历史页、已预留消息和正在生成的回复 | 展示顺序、兄弟选择、当前回复及可用操作 |
| Agent Session | 产品消息和运行时事件的投影 | 会话目标、局部内容读取器及 Agent 操作 |
| 图片导出 | 重新读取的会话消息及分块 | 只读适配器，输出范围由导出数据源决定 |

普通话题先把分支数据拆成活动路径和显示条目。多模型回复可以同组展示，因此用于定位的显示索引与构造请求的路径索引各自维护。新回复按消息身份合入可见历史，已有占位可被对应回复接替。见 `src/renderer/hooks/useTopicMessages.ts:229-303` 和 `src/renderer/pages/home/useChatRuntimeState.ts:211-241`。

Home 把页面动作交给列表提供器，Agent 页面额外提供绑定会话的内容读取器。共享列表因而可以针对同类消息使用相同的组件，再按当前表面决定是否开放编辑、审批、导出等操作。见 `src/renderer/pages/home/ChatMain.tsx:57-79` 和 `src/renderer/pages/agents/components/AgentSessionMessages.tsx:120,206-259`。

图片交付复用只读列表，正在播放的文字与导出时读到的内容可能处在不同阶段。捕获范围与附件处理见 [对话导出与分享](../对话导出与分享/Cherry-Studio-对话导出与分享调查笔记.md)。

## 流式订阅与最终化

普通聊天中，主进程消费 AI SDK 消息流。Agent 还可直接提交原生消息快照或增量。投影层按执行身份关联消息，主进程负责终态处理和持久化。执行链详见 [对话请求与上下文](../对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md)，投影入口见 `src/main/ai/streamManager/TopicMessageProjection.ts`。

渲染器订阅时先接收通知，再请求首份快照。快照返回前到达的更新暂存在缓冲区。载入后按订阅身份和修订号处理，防止切换会话时旧订阅的返回值覆盖新视图。见 `src/renderer/services/aiTransport/MessageProjectionService.ts:415-461`。

| 收到的通知 | 处理结果 |
| --- | --- |
| 修订号落后或与当前相同 | 保留当前视图 |
| 修订连续，只有工具结果变化且顺序未变 | 推进修订号，使对应工具详情缓存失效 |
| 修订连续，局部正文可以直接应用 | 更新涉及的内容块并通知订阅方 |
| 数据源切换、局部补丁缺少前序版本或完整合并失败 | 重新订阅并获取快照 |

这些分支集中在 `src/renderer/services/aiTransport/MessageProjectionService.ts:372-413`。局部正文写入见同文件第 199 至 221 行。网络分片、投影修订、屏幕绘制和数据库写入各有触发条件。

## 列表、搜索和折叠状态

长会话由 Virtua 按可视区域挂载消息组，列表用估算高度与预加载数量计算额外渲染范围。阅读位置对应列表项，挂载后的具体高度由虚拟列表测量。见 `src/renderer/components/chat/messages/list/MessageVirtualList.tsx:130-165,345-382`。

会话内搜索先匹配已经加载的消息数据。流式阶段沿用上一份稳定的搜索源，结束后再重算。导航时若目标内容尚未挂载，先定位消息，再等目标进入 DOM 执行高亮。因此虚拟窗口之外的已加载消息也有机会命中。见 `src/renderer/components/chat/messages/list/MessageListSearch.tsx:96-130,327-362`。

推理过程和工具组等区域的展开状态可按消息及折叠项身份保留在窗口内缓存中。组件因滚动卸载后，重新挂载可以读取此前状态。缺少消息作用域时则由组件本地维护。见 `src/renderer/components/chat/messages/hooks/useMessageDisclosureState.ts:21-61`。

## 内容块布局与组件分派

消息正文使用有序的 `UIMessage.parts`。布局器先区分执行过程、行内内容和正式回答。生成时按已有次序投影，完成后再根据实质回答及相邻结果确定最终布局。这样可以在回答旁保留与之关联的结果，把过程性记录交给可折叠区域。见 `src/renderer/components/chat/messages/blocks/messagePartLayouts.ts:188-273,346-380`。

| 内容 | 呈现方式 | 交互边界 |
| --- | --- | --- |
| 用户文字与输入标记 | 按偏好显示换行文本或 Markdown，输入标记可还原为只读组件 | 模型提及和引用保留结构化身份 |
| 助手文字 | 平滑播放后交给 Markdown 或代码组件 | 每段文字使用自己的引用信息 |
| 推理和工具过程 | 作为过程段、工具组或时间线条目 | 展开、审批和结果详情取决于调用状态 |
| Agent 计划 | `data-agent-plan` 对应独立计划块 | 接收运行状态，沿当前消息更新 |
| 图片与文件 | 文件块、图片查看器或预览入口 | 文件读取与预览由宿主服务负责 |

分派入口见 `src/renderer/components/chat/messages/blocks/MessagePartsRenderer.tsx:874-1005`。用户正文由 `src/renderer/components/chat/messages/blocks/MainTextBlock.tsx:440-531` 分流。用户消息的 Markdown 偏好默认关闭，已有用户沿用保存值，见 `src/shared/data/preference/preferenceSchemas.ts:899`。

## 正文播放与 Markdown

正文组件同时接收源文本和生成状态。平滑播放会根据配置速度和剩余积压量推进显示内容。源流结束后若屏幕文字仍落后，组件保持忙碌直到追上源文本。已经在上游调速的内容可以直接显示。见 `src/renderer/components/StreamText/StreamText.tsx:24-57,92-115` 和 `src/renderer/hooks/useSmoothStream.ts:43-94`。

Markdown 有两条显示路径。从历史直接打开的完整正文走静态组件。参加过流式展示的正文在结束后保留原组件类型，关闭未完整语法的补全，以减少重建对选择区和局部状态的干扰。超长流式输入还会跳过部分文本转换。见 `src/renderer/components/markdown/AppMarkdown.tsx:85-137`。

聊天层提供引用、链接、图片和代码块等组件映射，并根据所在表面决定路径解析与 HTML 预览能力。共享 UI 包使用 Streamdown，接入代码高亮、数学公式及 HTML 净化处理。净化后继续处理链接、SVG 引用、标题和脚注。见 `src/renderer/components/chat/messages/markdown/ChatMarkdownRuntime.tsx:54-145` 和 `packages/ui/src/components/composites/markdown/internal.tsx:192-222,254-271`。

独立 HTML 文档可以进入专用预览。生成阶段和完成阶段的入口由消息状态控制，预览的脚本执行条件与正文的 HTML 净化分别管理。交互许可、编辑回写和工作区文件见 [生成式输出与运行时](../生成式输出与运行时/Cherry-Studio-生成式输出与运行时调查笔记.md)。

## 工具调用、审批与交互

工具组件先从消息块提取调用身份、类型与状态，缓存转换后的视图。路由器优先匹配专用服务与规范化工具，再决定是否进入通用 MCP 或供应商工具展示。工具卡可以读取详情、提交审批或展示结果，实际执行和授权由主进程及所属运行时决定。见 `src/renderer/components/chat/messages/tools/model/projectToolCall.ts:358-445` 和 `src/renderer/components/chat/messages/tools/registry/resolveToolRoute.ts:235-311`。

例如，Inline UI 根据工具输入绘制图表、图片和表单。可用的表单在会话空闲且工具完成后，把字段值代入消息模板，再发回当前会话。知识检索卡则解析工具输出，将无命中、执行错误和有效来源分开展示。见 `src/renderer/components/chat/messages/tools/genUi/MessageGenUi.tsx:27-82` 和 `src/renderer/components/chat/messages/tools/knowledge/MessageKnowledgeSearch.tsx:126-164`。

## 设计取舍与验证范围

共享列表使两套会话可以复用正文、工具和导航组件。代价是页面必须同时维护消息身份、展示位置、当前订阅和动作可用性。局部更新依赖修订连续，出现缺口时以重新读取快照恢复。平滑播放单独维护显示进度，因此只看界面上的忙碌提示很难判断上游是否仍在生成。

以上为静态实现。虚拟列表跨页跳转、重订阅后的视觉连续性、大段代码高亮性能、辅助技术播报、HTML 预览权限和真实审批回流仍待运行观察。
