# AstrBot 主动Agent与后台任务调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：cron、群聊条件唤醒、后台工具完成重入、运行对象、交付、取消与重启语义；未启动调度器
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 有三类主动来源：群聊事件满足条件时唤醒、持久化日程到期派发、后台工具完成后重新进入会话。时间任务和后台回流都构造普通唤醒事件进入事件队列，内置运行时为它们排队独立回合；权限和结果投递继续使用 Core 主链。入口见 `astrbot/core/agent_wakeup.py:wake_main_agent`。

日程状态和 Agent 终态分层保存：调度器将主动任务标为 dispatched，表示唤醒事件已派发；模型执行和交付由后续流水线负责。定时任务记录与运行时回合各自描述所处阶段。

## 分型、对象与默认状态

| 分型 | 触发与对象 | 状态权威与交付 |
|---|---|---|
| 群聊条件唤醒 | 群消息、概率和唤醒设置 | 平台事件进入当前会话，回复投递群线程 |
| 日程运行 | cron/一次性规则与 CronJob | 数据库保存规则、状态及下次时间，调度器派发到目标 UMO |
| 后台工具回流 | 工具或 handoff 的后台任务完成 | 进程任务注册表、结果和停止信号，完成后唤醒原会话 |
| 程序化后续回合 | 运行句柄 follow-up | 运行时排队独立回合，可观察事件并显式取消 |

群聊路径仍以新平台消息为条件；日程和后台完成具备独立触发源。配置默认值和概率条件见 `astrbot/core/pipeline/waking_check/stage.py`。

## 日程完整主链

```text
Dashboard / 定时工具创建规则
  -> CronJob 入库 -> CronJobManager 注册调度
  -> 到期读取最新任务、校验启用 -> running
  -> basic handler 或主动 Agent 派发
  -> wake_main_agent 构造来源、权限和目标 -> EventBus
  -> 原生会话排队执行 -> 消息发送工具交付到目标
  -> 调度层写 dispatched / failed，更新下次时间
```

调度器从数据库重建任务，设置错过触发的宽限时间。一次性任务按调度分支的结算条件删除；手动运行可忽略启用状态并保留一次性规则。实现见 `astrbot/core/cron/manager.py:sync_from_db、_run_job`。

主动唤醒携带日程 ID、描述与目标来源，角色由任务记录的调用者信息和管理员允许条件解析。模型共享会话有效配置中的工具、压缩和步数预算。cron 与后台唤醒关闭普通最终文本自动交付，提示要求通过发送工具投递必要结果；内部呈现分支见 `astrbot/core/pipeline/process_stage/method/agent_sub_stages/internal.py:process`。

## 后台执行与重入

后台工具或 handoff 使用进程任务执行，注册到来源事件的后台任务集合；普通后台本地工具可使用独立的较长超时。完成后，将结果和来源说明构造成下一次唤醒，传入原运行时会话、调用者角色、来源事件与停止信号。实现见 `astrbot/core/astr_agent_runtime/tool_executor.py:_execute_background、_do_handoff_background`。

目标运行时会话被显式保留时，后续执行继续进入原对话；普通唤醒未指定会话时再解析目标的当前选择。Core 验证目标平台仍可用，停止信号已置位时直接结束派发。见 `astrbot/core/agent_wakeup.py:wake_main_agent`。

## 管理权限、并发与取消

| 操作或场景 | 行为 | 边界 |
|---|---|---|
| 工具编辑日程 | 校验当前来源与调用者；群管理员可管理当前群允许范围内的任务 | 群作用域与任务创建者分别判断 |
| 同会话多个回合 | 运行时执行锁串行化，新唤醒排队 | 队列和活动句柄位于进程内 |
| 删除日程 | 标记删除中，移除规则，取消并等待已注册的调度执行 | 已完成事件派发后的 Agent 由其回合停止链负责 |
| 停用日程 | 后续调度读取最新 enabled 值 | 在途运行需沿活动任务或 Agent 取消路径处理 |
| 停止后台工作 | 注册表取消后台任务，并共享停止信号阻止后续回流 | 操作需覆盖实际工具和目标回合 |

权限检查见 `astrbot/core/astr_agent_runtime/tools/cron_tools.py:FutureTaskTool`；删除及在途调度处理见 `astrbot/core/cron/manager.py:delete_job`。

## 失败、重启与持续性

日程规则和最近调度状态持久化，重启可重新注册规则。后台协程、运行锁和待执行回合属于进程内状态；本次在唤醒和工具执行路径未找到把普通后台任务恢复为可续跑进程的逻辑。子 Agent 记录另有持久化与加载结算，详见[工具笔记](../Agent工具/AstrBot-Agent工具调查笔记.md)。

调度失败写入错误，Agent 执行失败则由运行事件、trace 与目标消息处理。按任务或来源定位交付时，需要同时查看调度层和会话层。

## 设计取舍与未验证事项

复用普通事件主链让后台工作共享平台路由与权限；调度器仅负责派发时，最终交付状态需在会话侧追踪。错过触发、一次性任务删除、重复回流、取消竞态和目标平台离线尚未运行观察。

## 关键源码索引

- `astrbot/core/db/po.py:CronJob`：持久规则与调度状态。
- `astrbot/core/cron/manager.py:CronJobManager`：注册、派发与删除。
- `astrbot/core/platform/agent_wakeup_event.py:AgentWakeupEvent`：来源与目标契约。
- `astrbot/core/utils/active_event_registry.py`：停止、后台任务与生命周期。
