# Octopus-SI-OS 对话请求与上下文调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：对照架构说明和接口描述，静态追踪桌面发送、制品准入、历史组装、Provider 请求及终态投影
>
> 调查范围：桌面 live 模式中已配置的 Home 文本回合；以原生 Codex 为完整样本，Antigravity 追至适配器入口；语音、lab 模式和外部进程管理另属相邻专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

- **一次发送有两次结算。** Electron 拿到操作者消息的准入回执后，客户端已能确认输入送达；回复是否完成，则由同一 run 上后续送达的终态制品决定。客户端的等待或读流出错时，可单独显示「结果未确认」。
- **屏幕上的聊天记录与模型历史各有来源。** 客户端从账本投影消息，用终态快照和固定引用为下一次输入维持上下文坐标；原生 Codex 则用自己的线程保留活跃历史，在新建线程或特定恢复分支中使用 Octopus 绑定的上下文。Home 当前状态随本轮输入固化，角色、工具和授权另从此次调用的绑定取得。
- **实时进度与最终答复分别交付。** 驱动把短间隔增量合并后写入回合流；客户端同时消费流与账本。回合完成时，封存流与终态答复有各自的准入步骤，界面按账本中的终态收口，再回读历史和 run 状态。

## 系统边界与主链

```text
Home 发送 → 持久提交意图 → Electron IPC → operator.message 准入
  → run 的输入 checkpoint → 绑定的 Provider 读取已送达 movement
  → Provider 读取上下文、建立模型请求 → 回合进度流 / 终态制品
  → Home 合并实时事件 → 以终态 movement 结算 → 重读聊天投影
```

架构说明将准入、路由与上下文渲染分开：运行时根据 checkpoint 及当次授权接受制品、记录送达，并附上可读上下文；具体 Provider 负责把材料变成模型输入。一个 Home run 可以连续承载多个文本回合；账本 movement 标记一次交付，run 标识整段任务，消息 ID 则用于辨认具体提交。参见 `docs/architecture.md:319-365`。

下文使用三组源码路径简写：

| 简写 | 仓库内目录 |
| --- | --- |
| `chat-client/` | `registry/interface/world_operator_chat/client/` |
| `chat-plan/src/` | `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/` |
| `codex/src/` | `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/` |

## 从 Home 发送到制品准入

Home 使用单独的聊天工作区，并选中设置阶段登记的 Home run。普通发送先检查运行时、存储和队列状态，去掉文本首尾空白；提交前重新读取该 Home run 的 Provider、模型、推理强度和服务层级。客户端以稳定消息 ID 将待提交意图先写入 IndexedDB 队列，再清理草稿并接手发送。执行时建立临时用户消息和工作占位；既有 run 还会复查可写性及当前回合是否开放。见 `app/src/components/chat/useChatWorkspace.ts` 的 `submitDraft` 和发送执行分支。

live 模式通过 `octopus:submit-chat-turn` 进入 Electron 主进程。主进程校验访问与可写存储，消费已暂存的附件，并向 operator chat 客户端提供可信的投影与制品运输接口。后者确认 run 的实际 chat 接口、Worker 和 Provider 绑定，将文本、消息 ID、可选附件及客户端上下文写成消息载荷。Home 状态由主进程侧从任务、触发器和项目范围投影取得，放在其他客户端上下文之前；渲染端传入同名条目会被拒绝。见 `app/electron/main.cjs:5254-5349` 和 `chat-client/operatorMessages.cjs:75-115`。

随后客户端将载荷以 `operator.message` 标签交给该聊天的具名接口。Home 的常驻输入 checkpoint 接收它，并把制品送往绑定的模型接口；Codex life 从该接口的 movement 中读取送达事件。输入路由见 `chat-plan/src/chat_run_record.rs:156-188`。

提交返回 run、消息身份、准入序号和回流读取起点。若前一次已留下同一消息的准入证据，提交入口可以回收原回执；故障归类中的 `not_sent` 与 `unknown` 分别表示确认未送达和交付待核实，后者须先对账。见 `chat-client/operatorTurns.cjs:369-413` 和 `chat-client/messageAdmission.cjs:87-131`。

## 历史、外部材料与 Provider 交接

| 来源 | 选取与交接方式 |
| --- | --- |
| 上一轮与固定上下文 | 客户端从既有 run 的账本游标往后折叠，按当前输入 checkpoint 及其 epoch 匹配输入序号，再取最近的成功或错误终态快照；本轮的固定引用单独保留。组装 run 时，若可从既有 Provider checkpoint 取回动态历史，就优先沿用；新建延续任务则可从显式选择的终态制品起步。见 `chat-client/conversation.cjs:345-398`、`chat-plan/src/chat_run_record.rs:35-85`。 |
| 角色、知识与可用工具 | 拓扑为当前 run 绑定角色和选定的上下文制品，并处理已声明的集合、应用及工具。调用时，Provider 从绑定负载渲染指令，按当次形成的授权生成工具目录；工具结果作为另一次制品交付回到运行中的回合。集合和工具上下文的绑定见 `chat-plan/src/topology_plan.rs:362-397`、同文件 `469-475`。所查入口中，知识与长期材料借由绑定进入，未见 Home 发送函数逐轮自行向量检索。工具闭环另见 [Agent 工具专题](../Agent工具/Octopus-SI-OS-Agent工具调查笔记.md)。 |
| 本轮输入 | 用户文本、Home 快照和附件共用一个消息载荷。Codex 的文本输入构造先加客户端上下文，再加用户正文，最后处理附件；选中文件也可以通过受绑定的文件投影交接。见 `codex/src/handler/context_assembly.rs:425-466`。 |

**原生 Codex 的上下文有两条入口。** 工作角色经渲染后进入线程的 developer instructions；当次调用还可把历史文本、形成后的授权及 checkpoint 绑定信息在回合开始前注入线程。历史块按外部上下文处理，授权和绑定信息以应用上下文注入。组装时从当前会话历史排除正在处理的输入，避免与本轮正文重复；若新建线程，补入组装出的历史块，已获得延续线程时通常沿用原生历史，仅在相应恢复分支补材料。见 `codex/src/handler/context_assembly.rs:3-24` 和 `codex/src/handler/driver_receive.rs:818-871`。

**协议交接点是线程注入与原生回合请求。** 驱动读取绑定描述中的模型，并核对它在本次形成的模型集合内；线程上下文注入经 `thread/inject_items`，随后以 `turn/start` 交接本轮输入、模型、推理参数及服务层级。见 `codex/src/context_refresh.rs:1734-1789` 和 `codex/src/handler/driver_receive.rs:867-898`。原生线程、工具回传和进程管理见 [外部执行体与应用协作专题](../外部执行体与应用协作/Octopus-SI-OS-外部执行体与应用协作调查笔记.md)。

安装指南将 Antigravity 的 Gemini 4 Neon 列为默认 Home 文本配置，发送仍取实际 run 绑定；其描述选用 OpenCodex 桥的 `antigravity-acp` 适配器。本文的线程注入、预算和收尾细节限于原生 Codex 样本。见 `docs/getting-started.md:90-91` 和 `registry/interface/world_provider_antigravity/interface.json:2713-2724`。

**预算分属两层。** 消息载荷最多带 4 个客户端上下文条目，总文本上限 16 KiB，其中 Home 状态上限 12 KiB；客户端与 Codex 驱动均有载荷校验。原生 Codex 描述另配置 400,000 token 的上下文窗口和 350,000 token 的自动压缩阈值，属于交给原生运行时的参数。驱动也实现了手动 `thread/compact/start` 及其完成确认。所查 Home 发送、会话折叠和 Codex 组装入口未见以聊天消息数截取最近 N 条来预先分配模型 token；自动压缩的实际触发、摘要内容与可恢复范围留待运行验证。见 `chat-client/operatorMessages.cjs:87-115`、`registry/interface/world_provider_codex/interface.json:3080-3089`、`codex/src/handler/driver_compaction.rs:28-60`。

**随回合交付的绑定正文有独立更新边界。** Codex 区分内联角色指令和普通文本附件；后者按制品 ID 携带正文。回合启动通过附加上下文带入正文；进行中的回合可在收到新输入或迟到结果时重新检查绑定，并通过线程注入传递改动的正文。注入要求仍有待处理请求且能定位线程；内部按制品 ID 比较本回合已交付版本。启动和继续入口见 `codex/src/handler/driver_receive.rs`，注入条件见同包 `handler/native_context.rs:125-146`。

## 增量、终态与回读

驱动按原生线程转出文本、推理摘要、计划和工具活动。相邻且属于同一事件流的 delta 在驱动层合并，刷新窗口为 150 毫秒；换流、关键事件和回合完成时先处理待发增量，发布时带序号。前端长读同时看未封存的回合流和已准入的账本记录，以游标跟进。若同一批账本已经包含封存流，则改读封存版本，避免重复消费打开的流。可见消息合并发生在渲染端，增量留证及终态准入则在宿主侧完成。见 `codex/src/handler/turn_sink.rs:1042-1118`、`chat-client/chatArtifacts.cjs:137-229`、`app/src/components/chat/chatTurnObservation.ts:23-52`。

Codex 驱动收到对应的 `TurnCompleted` 后，按成功、失败或中断分流。普通成功需要确认最终答复，以及上下文窗口和 Provider token 用量；活动期出现的文本 delta 只供进度展示。有流记录时，输出端先交付封存流，再交付终态制品；遇到准入失败走错误分支。原生收尾与交付见 `codex/src/handler/drain_events.rs:519-642` 和 `codex/src/life/emission_forwarding.rs:133-172`。

观察器只将符合条件的账本 movement 当作回复终态；成功后清掉本地等待状态并刷新 run 与消息，错误则走实收终态的错误处理。见 `app/src/components/chat/chatTurnObservation.ts:91-120`。

长读的 20 秒或 30 秒是单次观察等待，可继续读下一批。遇到观察错误，当前视图可在后续读取恢复；提交链也会先回读持久投影核对有无终态，仍无证据时保留「结果未确认」。原生事件源在完成通知之前断开，则由驱动报协议错误。两类失败的拥有者不同：前者发生在客户端读取，后者发生在执行端。见 `app/src/components/chat/useChatWorkspace.ts:2618-2645`、`codex/src/handler/driver_turn.rs:129-149`。

## 队列、控制与恢复边界

- **同一 run 默认排队。** 回合仍开放时，普通发送进入 follow-up 队列；调度从可写且空闲的 run 取队首，提交前再次看任务状态。不同 run 各有锁和派发候选，可以独立推进。Steer 是单独入口，目标是仍接受引导的当前回合。见 `app/src/components/chat/useChatWorkspace.ts:2737-2752` 和 `app/src/components/chat/clientTurnQueue.ts:83-106`。
- **Stop 走回合控制通道。** 客户端提交的是具体 run 和接口的控制请求，区分未送出、拒绝和等待确认；原生样本的控制可到达 Codex 回合，中断终态随制品回流。Resume 针对有可用恢复证据的回合；队列重试关心同一消息是否送达，另外的消息修订分支按被替换输入定位历史前缀。继续到新任务时则由所选终态提供起点。见 `app/src/components/chat/useChatWorkspace.ts:2922-3008`、`codex/src/handler/message_revision.rs:9-52`。
- **切换观察对象与停止执行分开。** 切换选中的 run 时，旧视图清理观察回调；活动 run 的终态由宿主产生。客户端重开后可以用队列记录与账本历史核对待确认消息，Provider 的原生线程续接依赖对应的持久连续性记录。桌面主动退出另有启动终端清理，非重启分支会尝试向自己启动的运行时发送 Ctrl-C，再观察它是否停止。见 `app/src/components/chat/useChatWorkspace.ts:715-767`、同文件 `1180-1225`，以及 `app/electron/main.cjs:2852-2906`。

这里的取舍是让副作用、上下文与界面共享可追溯的交付坐标，同时允许 Provider 继续使用原生历史：账本能关联输入、增量与终态，原生驱动则需要维持线程和快照的一致性。提交错误日志带 run 和 surface；文本及活动回流可以再用 movement 序号与 Provider 的线程、回合和 item 坐标定位。实际账号的压缩效果、服务端请求重连、任务跨窗口并发、停止时延及非预期重启后的恢复，本次均未运行验证；其他 Provider 的重试、跨渠道故障转移及重新生成入口留待另查。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 入口 | 复查内容 |
| --- | --- |
| `app/src/components/chat/useChatWorkspace.ts` 的 `beginSubmission` | Home 提交意图、Provider 重读与实际发送 |
| `chat-client/operatorTurns.cjs` 的 `submitOperatorTurn` | 消息载荷、run 绑定和准入回执 |
| `chat-client/conversation.cjs` 的 `readConversationState` | 终态快照、输入到达与固定上下文 |
| `codex/src/handler/driver_receive.rs` 的 `TurnStartParams` 构造处 | 模型与上下文交接到原生回合 |
| `chat-client/chatArtifacts.cjs` 的 `readOperatorChatArtifacts` | 回合流、账本游标和终态投影 |
