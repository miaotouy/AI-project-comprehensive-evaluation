# AstrBot 对话请求与上下文调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：事件准入、运行时会话、请求组装、压缩、流式、steering、停止与最终化；未进行模型请求和并发运行
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Core 负责输入身份、会话配置、插件能力和平台交付，Agent 运行时负责会话执行与历史结算。普通平台输入通过内部 Agent 阶段进入运行时；程序化调用返回运行句柄，同样在执行前接受 Core 准入。关键入口见 `astrbot/core/pipeline/process_stage/method/agent_sub_stages/internal.py:InternalAgentSubStage.process` 与 `astrbot/core/agent_service.py:AgentService.run_turn`。

原生运行在持有会话执行权后读取已提交历史，再构建本回合请求。模型、工具和上下文事件通过可确认消费的事件流交给宿主，持久化写入被纳入执行推进顺序。

## 总体调用链

```text
平台事件 -> 九阶段流水线 -> prepare_agent_input
  -> runtime.open_session -> session.run_turn
  -> 获得执行锁与准入确认 -> 读取当前对话快照
  -> prepare_request -> persona -> workspace -> knowledge base
  -> 插件工具过滤 -> 联网/安全/计算机/定时/子 Agent 能力
  -> 请求钩子 -> 原生 runner -> Provider 与工具循环
  -> 上下文事件持久化 -> 终态 -> 输出呈现与平台发送
```

程序化入口可以显式指定对话 ID，后续追加输入沿用同一运行时会话。新建会话配置与恢复既有会话分开处理，运行时校验 UMO 归属并排除把子 Agent 对话误作普通主对话。见 `astrbot/core/astr_agent_runtime/runtime.py:AstrAgentRuntime.open_session`。

## 输入、权限与任务状态

输入对象同时携带来源事件、解析后的权限、结构化内容、插件工具/Skill 和交付偏好。Core 在排队回合取得执行权后重新执行准入逻辑，以当时配置准备内容与授权。输入准备与内容安全入口见 `astrbot/core/agent_input.py:prepare_agent_input、admit_agent_input`。

运行时会话对外暴露空闲、排队、执行和关闭状态，并持有活动回合与待执行计数。回合拥有独立 ID、结果、事件和取消操作；普通失败、取消和完成均生成终态。实现见 `astrbot/core/agent/runtime.py:AgentSession.run_turn`。

## 上下文来源与构建顺序

| 阶段 | 作用与交接 |
|---|---|
| 当前历史与输入 | 执行锁内读取对话事件投影，处理文字、引用、图片、文件、语音和显式请求 |
| 角色 | 解析有效会话配置，追加人格提示，前置示例对话，按来源选择工具和 Skill |
| 工作区与知识库 | 加入工作区规则；知识库走临时检索内容或查询工具模式 |
| 其他能力 | 过滤插件，装配联网、安全指令、计算机工具、定时任务、群历史和子 Agent |
| 最终请求 | 按剩余图片能力选择模型和 fallback，校验 endpoint，调用请求钩子，再检查新增图片 |

统一构建顺序见 `astrbot/core/astr_agent_runtime/main_agent/builder.py:build_main_agent`。普通会话读取已提交历史时，为中断后遗留的工具调用补充结果不可用说明，避免把缺失结果当作工具未执行。具体逻辑见 `astrbot/core/astr_agent_runtime/main_session.py:MainAgentSession._prepare_turn`。

## 预算、截断与压缩

上下文管理先执行回合数限制，再按 token 预算处理溢出，内置压缩器默认在预算的 82% 触发。配置了压缩模型时由 LLM 生成摘要并保留近期消息；其余路径按回合裁剪。摘要后仍超预算时，继续移除最旧完整回合，并尽量保留系统内容和有效用户起点。实现见 `astrbot/core/agent/context/manager.py:ContextManager.process、_run_compression`。

默认近期保留比例为 0.15，模型窗口未知时使用 128000 token 后备值；轮数默认无限制。配置和实际消费分别见 `astrbot/core/config/agent_runner.py:AGENT_RUNNER_CONFIG_DEFAULTS` 与 `astrbot/core/astr_agent_runtime/execution.py:create_native_runner`。

压缩、截断及插件历史变更通过上下文事件写入；带持久化失败的变更会向执行层传播错误。历史图片老化和滞回限制曾出现在提交历史中，当前上下文配置与管理路径使用上述回合数、摘要和 token 机制。

## 队列、steering 与并发

同一运行时会话通过执行锁串行处理回合，执行中保留稳定对话身份。普通平台新输入可尝试 steering：只有来源、权限、交付策略和插件范围一致，且目标回合仍活动时才接受。回执确认输入已在持久化边界被消费；未消耗输入按来源到达顺序继续正常处理。见 `astrbot/core/agent/runtime.py:AgentTurn.steer` 与 `astrbot/core/pipeline/process_stage/follow_up.py`。

runner 可在允许中断的位置停止当前模型请求并纳入 steering。显式 follow-up 则创建独立回合排队；cron 和后台唤醒也提交独立回合。同一会话串行与跨会话并行分别由会话及运行时执行域约束，原生实现还有来源级执行保护。

## 流式、输出与最终化

runner 的内部事件流容量为一，生产端等待消费确认后继续。宿主先处理上下文写入，再向平台输出文本、思考、工具和统计事件。实现见 `astrbot/core/agent/event_stream.py:AgentEventStream` 与 `astrbot/core/astr_agent_runtime/runner.py:run_agent`。

原生会话在回合结束时执行历史保存钩子、上下文提交和终态结算。Core 将运行事件投影为消息链，并按中间消息缓冲、思考展示、工具结果展示和流式支持策略交付；程序化调用可关闭自动交付，保留准备好的输出供调用者处理。见 `astrbot/core/astr_agent_runtime/session.py:NativeAgentSession` 与 `astrbot/core/agent_output.py:present_turn`。

WebChat 的生产任务由服务持有，SSE 订阅只消费其累计结果。刷新后可订阅活动任务快照，保存记录用于后续历史加载。服务端重连链见 `astrbot/dashboard/services/chat_service.py:build_chat_run_stream、_consume_chat_run`。

## 停止、失败与可观测性

停止注册表把平台停止动作传到活动回合，原生会话进一步请求 runner 收尾或取消任务；后台工作共享停止信号。SDK 等待结果使用 shield，调用方停止等待与显式取消执行分别提供 API。见 `astrbot/core/agent_service.py:AgentRun.result、cancel`。

编辑和重生成先恢复对应历史位置再执行，模型失败重试与 Provider fallback 在执行层处理。实际模型、角色、工具、流式偏好记录在准备事件与 trace 中；用量按请求写入统计并随展示结果提供。中断遗留上下文在下次准备时补齐工具结果说明。

## 未验证事项

未运行真实模型流、长上下文摘要、steering 与停止竞态、服务重启和多订阅者场景；可靠性与延迟结论需另行观察。

## 关键源码索引

- `astrbot/core/agent/runtime.py:AgentInput、AgentTurn、AgentSession`：执行契约。
- `astrbot/core/astr_agent_runtime/main_session.py:MainAgentSession._prepare_turn`：历史绑定。
- `astrbot/core/agent/conversation_events.py:ConversationEventWriter`：上下文确认。
- `astrbot/core/agent/runners/tool_loop_agent_runner.py:ToolLoopAgentRunner`：模型与工具循环。
