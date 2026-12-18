# Cherry Studio 会话与消息管理调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：对照旧至新提交的数据库 schema、会话分组、消息服务和 Agent 原生线程归属，复核主链
>
> 调查范围：Topic 与 Agent Session 的树、活动路径、正文持久化、搜索及自定义分组；跨设备恢复与故障场景待运行验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

普通 Topic 和 Agent Session 分别建树、分别保有活动节点。普通消息的正文 parts 直接存于消息行 JSON；Agent 消息将产品行、可排序的正文 parts 与原生上下文归属分开。Agent 产品会话和运行时线程有独立生命周期。两类会话都能持久化自定义分组。

## 系统边界与主链

| 对象 | 持久化身份与正文 | 路径归属 |
| --- | --- | --- |
| 普通 Topic | Topic 行及 `message` 表，正文 parts 在消息行 JSON | 消息父指针与 Topic 活动节点 |
| Agent Session | 会话行、`agent_session_message` 消息元数据和独立 part 表 | 产品父指针、活动节点与原生上下文绑定 |
| Harness 上下文 | 独立上下文行，记录原生线程及驱动归属 | 分支归属计算连接产品路径和原生状态 |

普通对话创建回合时，主进程先确定父节点及回应模型，再预留消息。多模型回复可以共享一个用户父节点，各自写回占位；切换活动分支后，读取路径沿目标节点逆向查父链，再生成正向历史。流式投影在生成期间给 UI 提供实时内容，终态回写成为之后读取的依据。`src/main/data/services/MessageService.ts:1257-1342,2264`；[对话请求与上下文调查笔记](../对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md)。

Agent 分支切换也先写产品活动路径。编辑与重发会读取编辑点所需的原生上下文快照；原生上下文服务再依据编辑位置和已绑定的消息选择继续使用的线程或交接边界。原生线程标识按会话与驱动/存储归属约束唯一性，活跃行必须有原生身份。助手投影和后台回复恢复沿产品消息与输入、回复之间的绑定更新。`src/main/data/services/AgentSessionMessageService.ts:1641-1752`；`src/main/data/db/schemas/agentSessionContext.ts:43-104`。

## 组织、移动与搜索

Topic 和 Agent Session 的 `groupId` 指向同一分组表的不同实体类型；分组次序在各自类型内维护，助手或 Agent 归属、活动路径和工作区仍使用独立字段。删除分组只清空会话的分组引用。`src/main/data/db/schemas/group.ts:6-21`；`src/main/data/services/GroupService.ts:234-255`。

会话移动由主进程校验分组类型和位置锚点，再在同一次更新写入归属和排序。`src/main/data/services/TopicService.ts:458-521`；`src/main/data/services/AgentSessionService.ts:2464-2528`。

普通 Topic 以 SQLite 触发器维护可索引文本及 FTS5；Agent 消息正文位于独立 part，写入服务在替换正文时维护消息上的可搜索文本。这里的内容索引供持久化搜索；工作台的当前会话内查找属于读侧交互，详见 [Chat UI 调查笔记](<../Chat UI/Cherry-Studio-ChatUI调查笔记.md>)。`src/main/data/db/schemas/message.ts:158-206`；`src/main/data/db/schemas/agentSessionMessage.ts:202-211`。

## 定时任务与对话的关系

同一个对话可以接收多个任务的报告。关联表以任务和会话的组合为主键，部分唯一索引限制每个任务最多有一个绑定对话。删除任务会级联清理关联行，原对话仍有自己的生命周期。每次触发的执行记录另存于 `src/main/data/db/schemas/agentTaskRun.ts`，绑定约束见 `src/main/data/db/schemas/agentTaskConversation.ts:21-39`。

| 场景 | 执行上下文 | 报告去向 |
| --- | --- | --- |
| 从空上下文执行 | 新建独立后台会话 | 有报告时新建共享执行工作区的对话 |
| 沿用绑定对话 | 从最近可用的回复分叉，沿用工作区和环境。缺少分叉点或分叉失败时从空上下文启动，已取消的执行直接结束 | 将报告投递回绑定对话 |

会话创建与投递分别见 `src/main/ai/agents/taskRunSession.ts:36-119` 和 `src/main/ai/agents/runAgentTask.ts:285-364`。投递失败单独记为未送达，执行本身仍可完成。这样，任务历史、生成时的完整过程和用户收到的报告可以分别保留。

执行会话可在交付结束后回收。需保留的执行会话按七天计算到期时间，孤立会话有一小时宽限期，执行记录的清理期限为 180 天。清理任务分批处理，期限是进入清理范围的条件。见 `src/main/data/services/AgentTaskRunService.ts:70-78` 和 `src/main/ai/agents/agentTaskRunRetentionJobHandler.ts:33-108`。

## 事务与恢复边界

会话树、消息正文和原生历史分别有持久化职责：用户浏览与切换依据产品树；Agent 续跑还需要仍可达的原生上下文。Pi Durable 的后续输入有单独暂存、发布和未发送状态处理，回复恢复可用输入绑定寻找尚待结算的回复。`src/main/data/services/AgentSessionMessageService.ts:1020-1068,1387-1456`。重启、切换分支、后台回合与多窗口并行时的具体时序仍待真实环境验证；回收策略和全文索引性能未做扩展实测。

## 关键源码索引

- `src/main/data/db/schemas/topic.ts`、`src/main/data/db/schemas/agentSession.ts`：活动分支和会话分组字段。
- `src/main/data/db/schemas/agentSessionMessage.ts`：Agent 消息元数据、正文和树约束。
- `src/main/ai/agentSession/threadOwnership.ts:251-374`：产品分支与 harness 上下文交接。
- `migrations/sqlite-drizzle/0052_silky_nighthawk.sql`：两类会话的自定义分组迁移。
- [已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md)：按机制查找详细笔记。
