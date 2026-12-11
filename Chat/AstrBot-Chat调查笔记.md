# AstrBot Chat调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：IM 与 WebChat 的端到端聊天主链、状态权威与专项交接；实际平台投递和界面表现留待运行观察
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 4.30.4 是以平台消息事件为输入的 Python Agent 宿主，同时提供 Vue WebChat 与 Dashboard。平台适配器负责消息接入和投递，九阶段流水线负责准入与结果处理，运行时会话拥有内置 Agent 的执行链；会话上下文以 SQLite 事件日志为事实源。入口分别见 `astrbot/core/event_bus.py:EventBus` 与 `astrbot/core/agent/runtime.py:AgentSession`。

同一平台会话可以选择不同对话。平台来源标识用于配置路由，对话 ID 用于上下文和运行时会话绑定；WebChat 另有可分页的展示消息和进程内生成任务。阅读这些对象时，需要分别追踪执行状态、模型历史与界面投影。

## 产品表面与系统边界

- **IM**：外部客户端承载聊天窗口，仓库提供 bot/app 连接、命令、群聊唤醒、媒体转换、按钮回调和主动投递。
- **WebChat**：仓库自带聊天工作台、项目分组、侧线程、语音输入、工具过程和可恢复流式订阅。
- **Dashboard**：管理配置档案、平台、模型来源、角色、扩展和定时任务；前端通过鉴权 API 操作 Python 服务。
- **程序化调用**：插件可提交结构化输入，取得运行句柄、观察事件、追加输入和取消。该入口复用运行时和 Core 的授权、交付处理，见 `astrbot/core/agent_service.py:AgentService.run_turn`。

## 端到端聊天主链

```text
IM 入站 / WebChat 提交
  -> 平台适配器构造 AstrMessageEvent -> EventBus
  -> 唤醒、白名单、会话启用、限流、安全、预处理
  -> 插件处理或内部 Agent 分支
  -> Core 解析输入、权限与插件能力
  -> runtime.open_session -> session.run_turn
  -> 读取已提交上下文 -> 构建角色、知识库和工具 -> 模型/工具循环
  -> 上下文与回合事件提交 -> 输出事件
  -> 结果装饰、平台发送 / WebChat parts 与 SSE
```

九阶段顺序由 `astrbot/core/pipeline/stage_order.py:STAGES_ORDER` 固定。内部 Agent 交接点在 `astrbot/core/pipeline/process_stage/method/agent_sub_stages/internal.py:InternalAgentSubStage.process`；运行时在执行锁内重新取得历史，排队输入按实际执行时的上下文构建请求。

## 核心对象与状态权威

| 对象 | 权威与用途 |
|---|---|
| UMO 平台来源标识 | 标记平台、消息类型和聊天目标，供配置、权限、工作区和当前对话路由使用 |
| 对话元数据与上下文 | 元数据表加有序事件日志；读取时投影出模型消息 |
| Agent 会话与回合 | 运行时持有会话执行锁、活动回合、队列与取消句柄 |
| WebChat 展示消息 | 平台消息历史保存 parts、附件和过程信息，并关联上下文事件 |
| WebChat 生成任务 | 服务内存保存生产任务、累计结果和订阅者；刷新可重新订阅仍在运行的任务 |

数据实体见 `astrbot/core/db/po.py:ConversationV3、ConversationEvent、PlatformMessageHistory`，WebChat 任务见 `astrbot/dashboard/services/chat_service.py:ChatRunState`。

## 关键能力与设计边界

同一运行时会话内的回合串行执行。普通平台新消息可尝试并入当前回合作为 steering；接受与否通过回执确认，未消耗的输入继续按顺序走正常处理。定时和后台唤醒提交各自回合，并保留目标会话及调用者权限。

WebChat 编辑、重生成和侧线程使用已提交上下文位置回退或派生。展示消息与模型上下文有各自的数据口径；浏览器刷新恢复已保存消息，并可重连服务内仍存活的生成任务。服务重启后的执行恢复需与持久历史恢复分开观察。

## 专项导航

- [会话与消息管理](../会话与消息管理/AstrBot-会话与消息管理调查笔记.md)：事件日志、投影、历史分支和迁移。
- [对话请求与上下文](../对话请求与上下文/AstrBot-对话请求与上下文调查笔记.md)：输入准备、队列、压缩、停止和最终化。
- [Chat UI](<../Chat UI/AstrBot-ChatUI调查笔记.md>)、[消息渲染器](../消息渲染器/AstrBot-消息渲染器调查笔记.md)：工作台操作与消息内容投影。
- [Agent 角色](../Agent角色/AstrBot-Agent角色配置调查笔记.md)、[Agent 工具](../Agent工具/AstrBot-Agent工具调查笔记.md)、[LLM 渠道](../LLM渠道管理/AstrBot-LLM渠道管理调查笔记.md)：能力选择和执行契约。
- [后台任务](../主动Agent与后台任务/AstrBot-主动Agent与后台任务调查笔记.md)、[外部协作](../外部执行体与应用协作/AstrBot-外部执行体与应用协作调查笔记.md)、[生成式输出](../生成式输出与运行时/AstrBot-生成式输出与运行时调查笔记.md)、[导出](../对话导出与分享/AstrBot-对话导出与分享调查笔记.md)：跨回合和独立结果对象。

## 未验证事项

本次完成静态调用链复查。真实 IM 平台连接、浏览器交互、取消时序、并发写入和长会话性能尚未运行观察。

## 关键源码索引

- `astrbot/core/platform/message_session.py:MessageSession`：平台会话身份。
- `astrbot/core/astr_agent_runtime/runtime.py:AstrAgentRuntime.open_session`：内置运行时绑定。
- `astrbot/core/db/conversation.py:ConversationStore`：上下文事实源。
- `astrbot/dashboard/services/chat_service.py:ChatService.build_chat_stream`：WebChat 入口。
