# AstrBot 消息渲染器调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：统一消息链、WebChat parts、流式合并、列表、Markdown、自定义节点、工具和媒体投影；未做视觉或性能测试
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 的后端以消息组件链表达跨平台内容，适配器把统一语义转换成各 IM 平台的文本、媒体与按钮。WebChat 另将运行输出累计成结构化 parts，Vue 渲染器再分派到正文、思考、工具、媒体、引用、错误和插件视图。两条投影共享业务来源，展示能力由目标表面决定。

后端入口见 `astrbot/core/message/message_event_result.py:MessageChain`，前端主列表见 `dashboard/src/components/chat/ChatMessageList.vue`。

## 完整投影主链

```text
运行时文本/工具/输出事件
  -> Core present_turn -> MessageChain
  -> 结果装饰 -> 平台适配器出站
  -> WebChat back queue -> BotMessageAccumulator
  -> SSE 与平台消息历史
  -> useMessages 合并 parts -> ChatMessageList
  -> Markdown / ReasoningTimeline / ToolCallCard / 媒体 / view / 错误卡
```

装饰阶段负责回复前缀、思考展示、文本转图、TTS、分段与转发条件；适配器处理平台长度、附件和流式能力。主入口见 `astrbot/core/pipeline/result_decorate/stage.py` 与 `astrbot/core/agent_output.py:present_turn`。

## 输入模型、流式与终态

WebChat 服务累计文本和 typed parts，工具调用按 ID 更新参数与结果，思考和正文分开保存。生成任务同时维护累计快照和订阅者，前端刷新后先取得快照再继续消费。实现见 `astrbot/dashboard/services/chat_service.py:BotMessageAccumulator、_consume_chat_run`。

前端将快照、增量、工具事件、统计、错误和结束事件合并到当前消息；终态对仍待处理的工具记录补充中断状态。历史规范化兼容既有字符串与结构化 parts。消费入口见 `dashboard/src/composables/useMessages.ts`。

## 列表、消息壳与阅读状态

主列表按消息 ID 逐项渲染，用户与助手使用不同布局；助手过程可折叠，操作栏承接复制、编辑、重生成与线程选区。历史支持分页加载和滚动定位，自动跟随由页面阅读状态控制。

本次在主消息列表模板与 Markdown 接入中确认：消息列表使用普通逐项渲染，Markdown 节点虚拟化显式关闭。流式节点上限用于渲染预算，单凭这一常量仍需运行观察长消息最终显示行为。

## Markdown 与自定义节点

正文使用 markstream-vue 2.0.26，代码节点替换成主题感知代码块；数学、图表和代码能力由当前解析组件及依赖承接。流式时启用平滑流动，关闭逐字与淡入；节点上限 320，结束后上限参数改为 0。配置见 `dashboard/src/components/chat/message_list_comps/MarkdownMessagePart.vue`。

引用、线程和 HTML 预览有自定义组件注册；其中 HTML 预览标签进入独立 iframe，普通正文和可执行预览的承载策略分开。注册点见 `dashboard/src/components/chat/chatMarkdownComponents.ts:registerChatMarkdownComponents`。

## 结构化内容与交互

| 内容 | 显示与动作 | 数据归属 |
|---|---|---|
| 思考与过程 | 可折叠时间线、运行摘要 | 消息 parts 与 agent stats |
| 工具 | 调用卡、参数、结果、执行状态 | 调用 ID 关联 |
| 图片与视频 | 预览、播放与下载 | 附件引用和鉴权资源 |
| 音频 | 播放器与波形相关组件 | 录音/语音附件 |
| 文件 | 类型卡和下载 | 后端附件记录 |
| 引用与侧线程 | 来源面板、节点和选区动作 | 搜索引用及线程记录 |
| 插件视图 | 稳定视图卡与交互动作 | 独立视图存储 |
| 错误 | 分类描述、配置入口与详细信息 | 错误 code 和文本 |

## 内容承载与平台边界

平台适配器通常把消息链转换为平台原生组件；WebChat 普通 Markdown、插件 iframe 和模型 HTML iframe 采用各自承载路径。HTML 预览允许脚本但使用独立来源沙箱，插件视图通过经过校验的消息桥访问宿主能力。详细对象与权限见[生成式输出笔记](../生成式输出与运行时/AstrBot-生成式输出与运行时调查笔记.md)。

平台输入的提及在模型侧按原组件顺序渲染，避免简单字符串替换改变真实提及位置；这属于模型输入投影。实现见 `astrbot/core/message/mention_render.py:render_mention_body`。

## 扩展与设计取舍

新增后端组件需要同时考虑模型输出投影、消息链序列化与平台转换；新增 WebChat part 还需服务累计、前端类型和组件分派。插件消息视图提供已有扩展通道，业务交互可在该契约内创建稳定对象。

平台自治转换便于适配不同限制；同一内容在轻量 IM 和富 WebChat 上有不同保真度。流式预算、分页和视图常驻各控制一层资源，整体吞吐仍需运行测量。

## 未验证事项

未运行真实平台转换、长 Markdown、恶意 HTML/URL、代码和公式保真、工具卡中断、滚动锚定、音频与插件动作。

## 关键源码索引

- `astrbot/core/message/components.py`：组件与按钮契约。
- `astrbot/core/platform/sources/`：入站与出站转换。
- `dashboard/src/components/chat/message_list_comps/`：内容组件。
- `dashboard/src/components/chat/markdownRenderConfig.ts`：样式与流式预算。
