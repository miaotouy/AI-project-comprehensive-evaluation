# Hermes Agent 主动 Agent 与后台任务调查笔记

> 调查对象：`https://github.com/NousResearch/hermes-agent`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`46f3e49067d81a3f868177cdbefe7e92fb6f2574`（分支：`main`）
>
> 调查方式：静态追踪 heartbeat 的到期受理、cron 的调度与运行账本、Gateway 执行与恢复、Inbox 投递和续聊
>
> 调查范围：会话内 heartbeat 与隔离 cron；Kanban、委派、技能与记忆复习属于相邻能力，本次未展开其调度主链
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

| 运行形态 | 触发与状态权威 | 执行与交付 |
| --- | --- | --- |
| 会话内续作：heartbeat | 用户为会话设置间隔和提示；持久状态还原后由 CLI 或 Gateway 观察到期 | 在原会话走普通 Agent 回合，回复回到原来源 |
| 隔离日程：cron | 用户或模型配置 job；每次 fire 有独立执行 ID 和持久账本 | Agent 回合交由 Gateway owner，脚本任务可独立执行；调度侧负责结果文件和投递 |

当前快照的典型交接是 **cron → Inbox → 普通对话**。调度写入的是任务运行会话的标记；用户可打开此运行会话，并从符合条件的界面首次回复，由 Gateway 换用普通聊天策略继续这段记录。

## Heartbeat：会话内续作

`/heartbeat` 配置提示、间隔和状态，持久记录以会话 ID 定位，暂停、恢复或清除由同一入口写回。CLI 观察当前会话的空闲状态；Gateway 启动时按可服务的 Profile 恢复关注对象。到期生成的是普通用户回合的自动化输入，模型、工具和交付继承当前会话，进程停止时由恢复后的轮询器重新接管（`hermes_cli/heartbeat.py:112-162,196-271`；`gateway/run_heartbeat_restore.py:22-65`）。

Gateway 优先让 heartbeat 进入同一个会话 owner 的输入队列。受理前以逻辑会话检查尚未消化的 heartbeat，避免连续到期堆积。对于尚无可借用的已提交用户输入的消息路由，代码保留适配器回退；触发已记账但尚未开始执行的尝试可退回本次计数和时间锚点。CLI 与 Gateway 同属会话内续作，Gateway 才具有这里的持久受理和来源判断（`gateway/run_heartbeat_acceptance.py:42-116`；`hermes_cli/heartbeat.py:230-269`）。

## Cron：一次 fire 从领取到交付

1. **任务与领取**。CLI 或模型的 cron 工具可维护任务，规则、模型与工作目录等设置保存在各 Profile 的 job 文件中。Gateway ticker 默认每 60 秒检查一次；调度加锁扫描到期项，循环任务先推进下一次到期时间。调度过程中还检查 job/store 状态、维护暂停和已领取的运行。预推进后尚未取得 fire claim 的到期项可按待领取槽位恢复；已有认领的运行则按执行账本处理。账本以 fire 为单位区分领取、接管、运行和终态（`cron/scheduler_tick.py:100-227`；`cron/executions.py:255-389`）。
2. **执行域**。Agent 型任务由调度侧用 fire 标识发起 Gateway RPC，规范 owner 建立独立运行会话并执行，调度侧观察该次运行。即使观察方使用独立 worker，模型回合仍在 Gateway。纯脚本型可在外部 worker 内执行；headless tick 只把 Agent 型任务发给已经就绪的 Gateway，否则记为跳过并保留待调度。Agent 的能力取自该次任务和 Profile 的配置，工具授权详见 [Agent 工具](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)（`cron/scheduler.py:2419-2442`；`cron/scheduler_authority.py:9-29,76-177`）。
3. **收尾与投递**。调度侧接收运行结果，按配置保存输出、投递和更新账本。成功、失败和投递失败各自进入记账逻辑；若 Agent 产生过工具调用且所有调用在执行前均被拒绝，结果可被归为任务失败，避免只凭模型回覆宣告完成（`cron/scheduler_bookkeeping.py:33-111`；`cron/scheduler_turn_verdict.py:17-26`）。

### Inbox 的运行记录与续聊

由普通桌面或 Web 会话创建的 Agent 型任务，省略投递目标或选来源时，cron 工具可默认选 Inbox；Bot Chat 与纯脚本走各自的默认目标。投递时按 fire ID 找本次运行，标记写到压缩谱系的当前会话，并将其置为未读。若任务在创建会话前已失败，通知可回到创建任务的聊天。Inbox 从同一份持久会话记录列出条目，读取状态也随会话保存（`tools/cronjob_tools.py:720-748`；`cron/inbox.py:37-74,98-125`）。

支持续聊的客户端首答会先检查运行已结束且仍绑定 cron 策略，再按当前界面与原工作目录装配交互策略，清除旧的系统提示词快照和工具固定项。记录仍沿用该运行的会话谱系；并发首答通过策略提交时的版本检查汇合。之后普通输入受理和回复处理走 [对话请求与上下文](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md) 的链路（`gateway/session_inbox.py:113-190`）。

## 取消、重启与确认边界

- Heartbeat 的暂停和清除控制之后的触发；已经进入普通 Agent 回合的运行走正常中断。Cron 可单独取消正在运行的 fire，取消请求按执行 ID 写入标记，由执行链检查并结算。日程暂停与单次运行取消分别控制领取和执行（`cron/cancellation.py:56-104,202-259`）。
- Cron Agent 的受理和完成可在调度端和执行端分别核对。调度方无法确认 owner 是否已受理时，保留该 fire 的受理日志并可暂停任务；随后按回执对账，确认终态才恢复该次观察引起的暂停。只有由外部 worker 自己执行的纯脚本，且置于独立 scope，才满足代码所判定的 Gateway 重启安全条件（`cron/scheduler_authority.py:13-25,50-74,197-285`）。
- 未实测跨端 Inbox、重启中的 worker 接管、真实外部通知和时区边界；外部服务的送达语义随适配器而异。

## 关键源码索引

- `gateway/run_heartbeat_acceptance.py:63-116`：到期输入的去重与路由。
- `cron/scheduler_tick.py:100-227`、`cron/scheduler_authority.py:76-177`：一次 fire 的调度与 Gateway 交接。
- `cron/occurrences.py:92-125`、`cron/scheduler_gateway_gate.py:66-82`：待领取到期项与 headless 条件。
- `cron/inbox.py:98-125`、`gateway/session_inbox.py:113-190`：Inbox 投递与继续对话。
