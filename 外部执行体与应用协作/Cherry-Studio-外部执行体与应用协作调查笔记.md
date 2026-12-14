# Cherry Studio 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`798ddb1f0fcfb852afacf025b6c4af0adb44e3b3`（分支：`main`）
>
> 调查方式：对照旧快照与目标提交，复查 Agent 驱动、受管 CLI、渠道主链、远程 Relay 及会话控制
>
> 调查范围：独立执行体与桌面交互边界、受管 Code CLI/Web、IM 渠道和远程设备；逐预设能力与外部服务部署待验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Cherry Studio 有三类协作入口。Agent 工作台把本地或内建 harness 接进同一个桌面会话；Code 页面也能独立拉起外部终端和本地 Web 子进程。外部 IM 与远程设备则是已有 Agent Session 的控制表面。与旧快照相比，运行时注册由两种内建执行路径加本地适配器组成，旧内建 Pi 已退场；远程控制新增官方 Relay 准入和从 Relay 升级到点对点传输的路径。

## 独立执行体及宿主边界

**Agent 工作台。** 会话依据 Agent 类型进入内建 Claude Code、Pi Durable 或本地驱动。对于本地 Agent，驱动先从当前会话、Agent 和分支解析启动目标，然后把工作区、指令与配置交给预设适配器；ACP 公共层和不同程序的预设包分开。Cherry 持有产品会话、工作区、投影与交互状态；适配器和外部程序的能力协商决定可用操作。本地 Agent 接入已有一条主链，各 ACP 预设的模型、工具、子代理与登录能力需分别判断。`src/main/ai/runtime/registerDrivers.ts:251-254`；`src/main/ai/runtime/LocalRuntimeDriver.ts:100-184`。

**受管 Code CLI/Web。** Code 页面可以为外部 CLI 准备配置与终端启动，用户仍在外部终端里与 CLI 交互。DeepSeek Harness 另由专门的服务启动本地 Web 子进程，前端拿到 URL 后以应用标签打开。该产品面与本地 Agent 驱动的会话消息投影属于两条入口。`src/main/services/codeCli/CodeCliService.ts`；`src/renderer/pages/code/hooks/useDeepSeekHarnessController.ts:59-96,117-129`。

## 外部控制链

**IM。** 渠道适配器将平台输入交给消息处理器，后者按渠道和对话定位 Agent 会话，再用无渲染器的普通运行准入启动回合。输出由渠道监听器送回原线程。平台消息策略、回合排队、通知与 Agent 工具权限分别处置。`src/main/ai/channels/ChannelMessageHandler.ts:538-594,847-909`。

**设备连接。** 设备可经局域网或 Relay 与桌面建立会话。官方 Relay 由账号状态决定可用性，桌面向云服务申请限时准入；自定义 Relay 有独立地址配置。配对邀请、用户决策和设备能力仍由桌面管理，Relay 准入与对 Agent RPC 的设备授权分属两层。局域网和 Relay 共享后续连接入口。`src/main/services/remoteAccess/OfficialRelayAccessService.ts:29-104`；`src/main/services/remoteAccess/RemoteAccessService.ts:243-360`。

Relay 连接可协商 WebRTC 数据通道，候选接入时核对原连接的设备身份，再由会话管理迁移传输。官方 Relay 账号准入、设备配对和 P2P 协商分别发生在云、桌面授权和传输层。`src/main/services/remoteAccess/RemoteAccessService.ts:489-624`；`src/main/services/remoteAccess/p2pConnection.ts:10-44`。

**远程 Agent 回路。** 通过已授权连接进入 Agent 请求处理器。桌面能投影会话历史与运行增量，日志实例按会话共享；远端可发起新回合，也可订阅正在运行的桌面回合。提交经 `startAgentSessionRun`，接收状态可与预留消息一起持久化；工具审批结果也进入会话日志投影。`src/main/services/remoteAccess/agentJournal.ts:306-415,455-476,1300-1364`。

## 边界与待验证事项

外部终端负责自身交互和运行状态；工作台 Agent 则将运行时事件转换成 Cherry 消息，远端设备操作的也是这个桌面产品会话。官方 Relay 可达性和登录、P2P 协商及回退、重连后的远端日志恢复、各 ACP 预设及 IM 平台的端到端表现均待运行验证。

## 关键源码索引

- `src/main/ai/runtime/LocalRuntimeDriver.ts`：本地预设的连接、检查与账户接入。
- `src/main/services/remoteAccess/RemoteAccessService.ts`：局域网、Relay、配对、加密连接与传输切换。
- `src/main/services/remoteAccess/agentHandlers.ts`：远程 Agent 控制入口。
- [Agent 工具调查笔记](../Agent工具/Cherry-Studio-Agent工具调查笔记.md)：运行循环、工具注入及审批。
- [对话请求与上下文调查笔记](../对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md)：桌面与外部请求的调度交接。
- [已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md)：按能力查找详细笔记。
