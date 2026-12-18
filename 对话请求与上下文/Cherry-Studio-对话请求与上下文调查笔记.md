# Cherry Studio 对话请求与上下文调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：沿旧快照至目标提交的调度、上下文提供者、Agent 原生会话与流投影变更复核主链
>
> 调查范围：普通及临时 Topic 和 Agent Session 的请求进入、上下文、模型分派、并发与后续输入、流式投影及终态回写；工具细节和 Provider 协议分别由对应专项记录
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

主进程以 `AiStreamManager` 统一处理流的准入、订阅和结束，但上下文分属两套机制。普通 Topic 从选中分支的产品消息树重建请求；Agent Session 先解析分支所属的 harness 上下文，再由已选运行时决定续接与原生线程历史。当前注册的 Agent 运行时包括 Pi Durable、Claude Code 和本地 Agent。原生消息可直接用快照或增量投影；普通对话仍由 AI SDK 流累积消息。

## 从提交到请求

1. **准入。** 渲染器的流请求进入主进程，`dispatch` 在同一 Topic 的调度锁内等待上一流的终态回写，再委派上下文提供者。备份恢复暂停写入时，新请求在创建待生成消息前被拦下。计划任务、渠道和远程 Agent 提交也使用同一 Topic 锁，通过无渲染器入口进入 Agent 提供者。`src/main/ai/streamManager/AiStreamManager.ts:588-638`；`src/main/ai/streamManager/api/startAgentSessionRun.ts:24-111`。
2. **构造。** 分派层区分持久化 Topic、临时对话与 Agent Session。普通对话根据重试、编辑和提交入口确定锚点及模型；新请求为实际派发的模型准备待生成的回复。Agent 提供者在事务中预留输入和回复，并允许远程或计划任务调用方在同一事务提交其接收状态。`src/main/ai/streamManager/context/dispatch.ts:95-165`；`src/main/ai/streamManager/context/AgentChatContextProvider.ts:515-567`。
3. **执行。** 主进程用已准备的模型、历史和参数启动流，按模型区分并行执行结果。普通 SDK 流累积为消息；Agent 可由运行时直接交付产品化的消息快照，再投影至订阅端。`src/main/ai/streamManager/AiStreamManager.ts:2383-2517`。
4. **完成。** 每个模型执行分别结算，Topic 状态在同一轮的所有执行均结束后汇合。终止通知与持久化在同一生命周期处理；主进程用执行尝试身份过滤迟到的投影更新。`src/main/ai/streamManager/AiStreamManager.ts:1704-1769`；`src/main/ai/streamManager/TopicMessageProjection.ts:60-114`。

## 上下文来源、预算与压缩

普通 Topic 的上下文沿数据库中的树从根读到本次锚点；选择另一回答分支时，请求读取另一条路径。能力与附件相关信息可从原路径提取，模型文本历史则可以折叠：已有摘要充当压缩锚点，超出触发预算时用摘要和近期历史构造缩短视图，树结构保留。缺少上下文窗口数据时跳过持久压缩；空摘要或异常时保留原有可用历史。`src/main/ai/streamManager/context/PersistentChatContextProvider.ts:900-1086`。

Agent Session 的上下文有独立标识与生命周期。产品会话和消息树提供分支选择；分支所有权计算给出应继续使用的 harness 上下文或需要交接的边界。上下文行记录本地线程 ID、Pi Durable 存储或本地 Provider 归属；活跃上下文必须具备原生线程身份。该结构允许产品分支与原生状态各自维护。`src/main/ai/agentSession/threadOwnership.ts:251-374`；`src/main/data/db/schemas/agentSessionContext.ts:43-104`。

### 消息历史与请求中的图片

普通聊天在组装好消息后按上游请求体限制计算媒体预算，先压缩图片，再按字节数和图片数量裁去超限的历史媒体。超过高水位时，算法按步长回落到目标值。裁剪作用于本次发出的消息，重新打开对话仍以保存的消息为准。见 `src/main/ai/AiService.ts:939-966` 和 `src/main/ai/messages/outboundMediaBudget.ts:61-105`。

Agent 工具返回的内联媒体还有落库后的处理。消息后端保存回复后异步提取媒体，存储层用引用替换内联数据。这里控制历史记录的体积，向模型发送时还要考虑该运行时的媒体预算。见 `src/main/ai/agentSession/persistence/AgentSessionMessageBackend.ts:108-120` 和 `src/main/ai/contextBuild/toolMediaStore.ts:288-338`。

### 定时触发与交付

调度器在后台会话启动 Agent 回合。完成后先解析最后一段文本中的结构化结果，区分运行摘要和可投递报告。若解析失败，合并各文本段并去掉首尾空白，非空内容作为报告。投递由接收会话另开一轮转述，渠道收到的是转述结果。见 `src/main/ai/agents/taskRunResult.ts:61-63` 和 `src/main/ai/agents/runAgentTask.ts:235-352`。上下文分叉与记录保留见 [会话与消息管理](../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md)。

## 后续输入、停止和恢复边界

- **普通 Topic 忙时追加。** 输入按 Topic 调度进入追加队列；当前工具循环可以在合适边界让出，结束后由主进程派发下一轮。多模型同轮需要等各执行结算，失败或停止会影响续发。`src/main/ai/streamManager/AiStreamManager.ts:1704-1778,2049-2099`。
- **Agent 忙时追加。** Agent 提供者以运行时忙状态决定新建或入队。忙时先写用户消息，再向运行时提交；Pi Durable 的显式 follow-up 可以先保存为暂存输入，返回时省略其即时消息投影，之后由原生放置结果驱动更新。`src/main/ai/streamManager/context/AgentChatContextProvider.ts:510-557`。
- **流式投影与原生结果分离。** 主进程按运行来源读取 SDK 消息流或 Agent 快照，同一 Topic 的执行身份限制后续更新。运行时的原生回复恢复由 Agent 会话服务处理；UI 订阅缓存与底层恢复对象各有独立寿命。`src/main/ai/streamManager/AiStreamManager.ts:2445-2516`；`src/main/ai/agentSession/AgentSessionRuntimeService.ts:3660-3738`。

## 取舍与待验证事项

统一主进程准入和投影，方便普通聊天、桌面 Agent 和非 UI 调用者共享并发与终态语义；上下文仍分别由消息树和 harness 所有，尤其需要在切分支、编辑已发送输入和恢复线程时维持身份一致。真实 Provider 取消传播、压缩效果、切分支后的原生续接，以及多模型故障和重启交错仍待运行验证。

## 关键源码索引

- `src/main/ai/streamManager/context/dispatch.ts`：按会话表面选择请求提供者。
- `src/main/ai/streamManager/context/TemporaryChatContextProvider.ts`：临时对话上下文。
- `src/main/ai/streamManager/TopicMessageProjection.ts`：合并流式消息和运行状态。
- [Agent 工具调查笔记](../Agent工具/Cherry-Studio-Agent工具调查笔记.md)：各 harness 分工与工具注入。
- [已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md)：按机制查找笔记。
