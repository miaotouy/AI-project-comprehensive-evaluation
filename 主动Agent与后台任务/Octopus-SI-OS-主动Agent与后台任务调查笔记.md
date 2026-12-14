# Octopus-SI-OS 主动 Agent 与后台任务调查笔记

> 调查对象：`miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：对读架构与策略契约，静态追踪安装包、时钟进程、运行时准入和桌面投影
>
> 调查范围：以 Codex Pack 的空闲系统回顾为主链，覆盖触发、等待、结果、停止与重启；文件观察、记忆整理和其他日程类型仅定位入口
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

- **分型：条件唤醒、同一 Task 续作。** 系统回顾在安装配置阶段获得一个专用 Task；时钟根据账本中的活动计算一小时静默期，把到期事件作为输入送进这个既有 Task。后续触发沿相同入口进入同一 run，无需用户再发消息，也无需为每次触发新建 run。
- **触发、授权和执行各有状态。** 时钟保存本轮活动与送达进度，run 文件保存执行归属与有效入口，账本记录准入、转发和回合输出。触发记录里的“已送达”止于制品准入；任务输出与回合结算由 provider 和客户端投影负责。
- **停止当前回合、暂停未来触发、归档 Task 是三个操作。** Stop 走 provider 的回合控制；暂停修改时钟配置；归档清空该 Task 的活动入口。恢复时钟时，空闲规则按账本与消费水位计算是否补发，和当前模型回合能否恢复分属不同层。

## 系统边界与主链

桌面 Tasks 中的条目对应一个有客户端表面的 run；run 是磁盘上的执行记录，保存 worker、所属 EE、checkpoint 和接口私有状态。EE 是可嵌套的目标与策略范围，桌面以 Project 呈现其中的项目范围。系统回顾 Task 的安装路径把 run 放进 Home 根 EE，仍使用自己的任务聊天表面。工具真正运行的位置由 worker environment 的门接口确定，和 EE 的目标、策略职责分开。参见 `docs/architecture.md:169-254`、`app/electron/projection/scheduled.cjs:213-241`。

```text
Codex Pack 安装配置
  → 启用时钟实例并写入回顾 Task 的 run
  → 账本中的最新合格活动 + 1 小时，且绑定方未被时钟判定为忙
  → 时钟持久化待交制品，提交 cron.current_time
  → 运行时定位活动 checkpoint，形成授权并写入准入、转发记录
  → Task 的 provider 读取入参开始回合，结果沿该 Task 的输出路线返回
  → Triggers 显示投递，Tasks 显示回合输出与结算
```

## 触发、调度与等待

**规则由安装配置写入，驱动从账本取活动。** 随包的系统回顾模板默认关闭。Codex Pack 把系统回顾列为推荐组件；新建桌面配置时推荐项初始选中，可由用户取消。应用所选配置时，客户端复制模板为 `world_self_improvement`，启用其一小时静默规则，并为它发布一个接受 `cron.current_time` 的外部输入 checkpoint。该实例关闭启动即触发；已有合格活动仍可按到期规则触发。安装重入会检查实例配置和已有 run 引用。依据：`registry/interface/world_system_review/activation.json`、`app/src/components/onboarding/WorkspaceSetupOverlay.tsx:1388-1398`、`app/electron/projection/scheduled.cjs:89-192,251-274`。

时钟先从 run 的绑定确定活动范围，再读 `movements.jsonl` 中带执行归属和记录时间的制品记录。普通匹配 run 的制品往来可刷新活动；绑定或曾收到此类时钟事件的 run，只由符合用户接口条件的到达刷新。于是，系统回顾产生的工具和模型流量本身不会开启下一轮静默期。驱动取最新候选记录的时间加一小时；没有合格活动便没有截止时间，等待期间出现新活动会重新计算。账本在启动后按完整行增量读取，普通空闲轮询最长约五秒。依据：`registry/interface/world_cron/cron_life.py:1540-1670,1729-1804`。

**时钟忙碌判断与界面回合状态是两套信号。** 准备制品前，驱动扫描所有具有该时钟活动绑定的 run；只要其中一个文件的 `status` 是 `running`，本次准备就延后，约一秒后再看。桌面任务生成器写入的初值为 `idle`；Tasks 的等待、工作和结算另由账本中的输入、派发及 provider 输出推导。因此，这段代码确认了对 run 文件状态的忙碌检查，实际模型工作期间该文件在何时更新、能否挡住重叠触发，仍需同一 Task 上的运行证据。依据：`registry/interface/world_cron/cron_life.py:1184-1208,1729-1780`、`app/electron/projection/operatorChatTurns.cjs:7`；初值见文末运行记录入口。

**checkpoint 表达等待条件。** 系统回顾的外部入口没有必需验证制品，是持续开放的路由；后续每份不同的合格制品可沿同一入口进入。普通 checkpoint 还可以声明必须收到并验证的制品，例如等待另一条 run 的结果；运行时以准入记录和校验结果推进等待。静默期由时钟进程计时，等待输入的 run 则以记录和绑定存在。依据：`crates/octopus-runtime/src/lib.rs:531-587,781-806,2170-2326`。

同一套触发装配可以从安装包或 Setup 声明创建。安装侧解析项目、接口和制品引用，先生成接收触发的任务，再挂接时钟计划；既有绑定可通过回读作为安装证明。带触发绑定而尚无账本活动的任务默认从 Tasks 列表隐藏；当前打开的任务仍可显示。安装流程见 `app/electron/projection/scheduled.cjs:213-274`。列表过滤见 `app/src/components/shell/OperatorShell.tsx:407-415`。

## 执行、结果与可见性

时钟把截止时间、最近活动、账本区间与回顾指令写进制品；指令字段 `task` 由 Codex 系 provider 的通用输入解码转成回合文本。运行时针对该来源和标签找出所有活动目标，并对每条匹配边分别准入和记账；配置另一条匹配的 run 会增加接收方。单个时钟忙碌检查是准备阶段的判断，准入仍以各目标实际绑定和当次授权为准。依据：`registry/interface/world_cron/cron_life.py:1151-1177`、`crates/octopus-app-server/src/arrival.rs:1195-1252`；解码见文末 provider 入口。

**策略在运行时形成。** 安装配置给回顾 Task 选用专门的系统回顾 worker、角色资料及工具房间，并继承配置时 Home 的 provider 与模型选择。初始套件声明的 Home provider 为 Antigravity；实际走哪一个取决于安装选择。准入时运行时组合 worker 的权限上限、EE 链的限制和 run 的绑定，形成当次有效授权；模型投影和工具门使用这一授权。时钟本身按进程声明读取账本和所需记录，声明关闭网络与本地 IPC；其指令只提供工作内容。依据：`app/distribution/local-packages/packs/codex.json:120-129,247-275`、`crates/octopus-app-server/src/spine_root.rs:704-741`、`registry/interface/world_system_review/life.json`。

provider 返回的制品沿 run 的输出 checkpoint 到任务客户端，消息、流式活动与控制结果仍归原 Task。客户端据 provider 完成记录、终止输出或错误记录结算回合；已送达之后发生的模型错误在任务侧呈现。Triggers 则从准入记录与时钟状态文件读出最近投递、对应任务和可用的下次截止时间。两处视图分别回答“时钟送到了哪里”和“任务执行到哪里”。此路径将预算和超时留在执行层：例如 Antigravity 所用桥接进程设请求超时并沿流报告超时错误，时钟的送达状态没有按模型结果回滚的分支。依据：`app/electron/projection/operatorChatTurns.cjs:7`、`app/electron/projection/scheduledInterfaces.cjs:142-203`；输出绑定与桥接超时见文末索引。

## 并发、停止与恢复

| 操作或情形 | 本快照的处理 |
| --- | --- |
| 修改或暂停规则 | Triggers 更新接口的 `activation.json`。宿主按被活动 run 引用的接口协调进程，接口 JSON 内容变化可使进程重新启动；以关闭配置启动的时钟进入禁用轮询。这里控制的是后续触发，已送入 provider 的回合另走 Stop。见 `app/electron/projection/scheduled.cjs:14-47`、`crates/octopus-interface-transport/src/lib.rs:683-732`、`registry/interface/world_cron/cron_life.py:1807-1831`。 |
| 停止当前回合 | 客户端向目标 run 提交回合控制制品，经活动 checkpoint 送给 provider。Codex 系驱动把运行中 Stop 送为带 thread 和 turn ID 的 `TurnInterrupt`，等待外部执行端应答并报告控制结果。如果仍有待收的已发出工具结果，成功回执可以带上仍需结算的证据。控制代码处理的是目标回合；已产生的工具副作用及外部执行端响应要分别看。见 `app/electron/main.cjs:5385-5395`；驱动定位见文末。 |
| 归档与恢复 Task | 归档先检查 provider 交接已结算、投影显示回合闭合，再保存并清空活动 checkpoint。运行时据此移除该 Task 的接收入口；恢复写回保存的入口集合。共享同一时钟的其他 Task 仍可接收。见 `app/electron/projection/taskArchive.cjs:74-117`、`crates/octopus-interface-transport/src/lib.rs:540-572`。 |
| 重启时钟或丢失回执 | 接口私有的 `cron-inactivity-state.json` 记住已消费的活动序号、待交制品和已准入序号。启动时若账本已有同一制品的准入证据，直接补记完成；若仍是待交状态，使用原制品交付。未准备且到期的静默期按账本补发一次；再次触发需要更新的合格活动。见 `registry/interface/world_cron/cron_life.py:1691-1804`。 |
| 驱动失败或运行时重启 | 准入拒绝可令时钟进程退出；宿主对仍有绑定的失败进程做有上限的退避重启。时钟遇到缺失的完成证据、账本截断或无效状态会报错。运行时启动还会根据已落盘的证据补齐已确认 checkpoint 的待转发记录，provider 则有自己的交接恢复路径。上述恢复各自以所处层的持久化证据为准；已被时钟消费的活动不会因任务回合失败而重新触发。见 `crates/octopus-interface-transport/src/lib.rs:892-911`、`crates/octopus-app/src/daemon.rs:364-413`；provider 启动见文末。 |

主要取舍是用持久化路由承载重复启动，用账本证据区分“触发已交付”和“工作已结算”。它提供同一任务内的历史连续性；代价是进程健康、触发状态、回合状态需要分别判读，接口进程重试与回合重试也各有条件。配置的频率、准备阶段的忙碌检查与宿主进程退避都有限定作用；本次未确认跨所有 Tasks 的统一模型并发配额。

除了轮询 HTTP 或文件，`world_watch` 还可配置为 webhook 接收器。接口在 webhook 模式启动监听器，由请求进入同一观察、条件和制品交付链，停用或切换配置会关闭监听器。这里确认的是已声明的推送型传感器入口；公网部署和真实投递尚待运行验证。见 `registry/interface/world_watch/world_watch_life.py:65-130`。

## 相邻类目与未验证事项

- **会话管理、Agent 工具与外部执行体：** 时钟和用户消息有各自的输入入口，可进入同一任务历史；provider 维护回合及控制回执；工具由授权的 room 执行，时钟只提交事件。桌面 Triggers 与 Tasks 的投影是本次确认的可见性范围，跨端显示和通知另行调查。
- **其他触发与记忆：** 同一套件还声明空闲记忆整理 Task。时钟支持间隔、cron 表达式与一次性截止；外部观察另有 `registry/interface/world_watch/` 的文件与 HTTP 入口。本次仅定位这些相邻路线，未逐条核实其投递、去重和重启语义。
- **运行验证：** 本次未启动应用或模型。待观察项包括实际到期延迟、忙碌字段与 provider 执行的同步、禁用或归档与在途交付的竞态、断线重启后外部回合能否续接，以及 Stop 到目标 provider 与工具执行体的实际时序。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 责任 | 源码入口 |
| --- | --- |
| 配置并绑定空闲回顾 Task | `app/electron/projection/scheduled.cjs:213-278` |
| 空闲活动选择、状态与投递 | `registry/interface/world_cron/cron_life.py:1540-1804` |
| 运行记录、持续输入和输出回送 | `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/chat_run_record.rs:288-333,387-420,913-921` |
| 制品匹配、逐边准入与授权 | `crates/octopus-app-server/src/arrival.rs:1195-1252`；`crates/octopus-app-server/src/spine_root.rs:704-741` |
| provider 解码任务输入 | `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/handler/context_assembly.rs:357-393` |
| provider 回合中断与交接恢复 | `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/handler/turn_control.rs:810-848`；`registry/interface/world_provider_codex/packages/octopus-provider-codex/src/life/main_loop.rs:70-86` |
| 请求超时和流式错误 | `registry/interface/world_provider_codex/packages/octopus-provider-codex/opencodex-bridge/src/main.ts:719-729,964-982` |
