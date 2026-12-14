# Cherry Studio Agent 工具调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`798ddb1f0fcfb852afacf025b6c4af0adb44e3b3`（分支：`main`）
>
> 调查方式：对照旧快照至目标提交的运行时与工具目录，沿当前工具注册、审批、执行及结果投影进行静态复核
>
> 调查范围：Assistant 普通对话、内建 Agent 和本地 Agent 的工具入口、循环所有者、审批与结果边界；外部 harness 内部实现仅以桌面适配层可见部分为准
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

普通 Assistant 对话以主进程的 AI SDK 工具循环为执行中心；Agent 会话由主进程统一管理会话执行，实际循环归各 harness。内建 Pi 已切换到 Pi Durable；旧 Pi 包和运行时种类从当前工作区移除。本地运行时驱动与内建 Claude Code、Pi Durable 驱动并列注册，外部 ACP 等协议由本地驱动适配。入口见 `src/main/ai/runtime/registerDrivers.ts:251-254`，旧内建 Pi 移除见提交 `18ac869d12`。

| 表面 | 工具目录 | 循环与执行域 | 工具结果 |
| --- | --- | --- | --- |
| Assistant Topic | AI SDK 注册表按请求选出内建工具，按配置接入 MCP | 主进程 AI SDK 循环；工具执行位置随实现和 MCP transport 变化 | SDK 工具结果进入下一步，工具 part 投影到消息 |
| 内建 Pi Durable | Pi 执行能力、Cherry 内建 MCP 工具及已解析的外部 MCP | Pi Durable harness 持有循环；Cherry 通过驱动接管桌面策略与投影 | 原生线程事件与结果映射到产品消息 |
| 内建 Claude Code | Claude Code 运行时能力与 Cherry 提供的 MCP 工具 | Claude Code SDK 驱动循环；桌面接入授权和状态 | SDK 事件在主进程转换为消息与工具状态 |
| 本地 Agent | 由对应预设与外部程序协商其能力 | 对应的本地程序及协议驱动；统一桌面入口 | 以协议通知能表达的工具、计划和进度为边界 |

## 注册、注入与一条执行主链

Assistant 的注册表保存名称、工具定义和适用条件；模型请求得到的是为本次请求解析出的定义。工具声明使用 schema 表达输入。工具回合由 AI SDK 的停止条件约束；配置组合在加入额外停止原因时保留步数上限，避免覆盖 SDK 默认值后失去边界。`src/main/ai/tools/adapters/aiSdk/registry.ts:19-55`；`src/main/ai/runtime/aiSdk/params/buildAgentParams.ts:935-956`。

以 Inline UI 为例，开关开启时 Assistant 请求可选入 `render_ui`。模型提交组件描述，工具先做 schema 校验，再检查结构引用与表单关系；结构有误时给出可供模型重试的提示，成功仅回传简短确认。桌面从工具输入绘制结果，继续对话时保留普通工具调用语义。`src/main/ai/tools/adapters/aiSdk/builtin/GenUiTool.ts:10-30`。

在 Agent 侧，同一描述经 Cherry 内建 MCP 服务暴露；渠道绑定、内建角色能力及全局开关共同决定是否注入。`src/main/ai/agents/builtin/builtinAgentCapabilities.ts:125-150`。

Pi Durable 在建会话工具集时连接已解析的 MCP 服务，分页读取定义，并封装为 Pi 工具；模型调用时按照所属服务调用 MCP，然后返回结果。`render_ui` 留在消息能记录的直接调用路径上，供消息组件绘制。`src/main/ai/runtime/piDurable/durableMcp.ts:16-91`。

跨会话投递另有产品层：Agent 的持久化交接由 `AgentSessionDeliveryService` 负责，交接会排队，并在目标会话调度锁内检查当前状态后启动。该通道与 harness 内部的子任务是两种不同的执行入口。`src/main/ai/agentSession/AgentSessionDeliveryService.ts:223-326`。

## 审批、执行隔离与结果边界

- **审批发生在主进程。** 对接了命令策略的运行时将命令、方言与角色交给共享规则分析；规则可以无条件拒绝，自动权限模式下也可以单次询问。审批卡的命中规则与当前工作目录来自同一检查结果。当前权限上下文写入检查证据，等待中的审批可在权限更新时按适用回调重新评估。`src/main/ai/toolApproval/commandPolicy/checkCommand.ts:21-80`；`src/main/ai/toolApproval/ToolApprovalRegistry.ts:184-220`。
- **策略与执行隔离各有边界。** Pi Durable 的桌面 Bash 包装按可用的沙箱实例选择执行方式；Claude Code 单独构造其 SDK 沙箱设置。不同内建角色、平台和外部程序采用各自的能力条件。`src/main/ai/runtime/piDurable/durableDesktop.ts:120-166`；`src/main/ai/runtime/claudeCode/sandboxSettings.ts`。
- **结果预算分即时与持久化两层。** 普通对话持久化前按上下文配置计算阈值；超大可提取文本写入独立存储，消息保留引用与首尾摘录。这个落库预算和模型步骤中的工具消息预算分开。`src/main/ai/streamManager/persistence/trimToolOutputs.ts:49-138`。

## 未验证事项

目标快照以静态复核为准。各 ACP 预设的外部程序安装、身份验证和实际工具集、审批界面反馈、并行与取消时序、沙箱平台效果、各内建工具的逐项输入和结果上限，均待按对应运行环境验证。协议表单与工作区产物的投影见 [生成式输出与运行时](../生成式输出与运行时/Cherry-Studio-生成式输出与运行时调查笔记.md)。

## 关键源码索引

- `src/main/ai/runtime/registerDrivers.ts:251-254`：桌面 Agent 驱动注册。
- `src/main/ai/tools/adapters/aiSdk/builtin/registerBuiltinTools.ts`：Assistant 内建工具入口。
- `src/main/ai/runtime/agentMcpServers.ts`：Agent MCP 服务组装与暴露条件。
- `src/main/ai/agentSession/AgentSessionRuntimeService.ts`：Agent 会话运行和消息投影。
- [已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md)：桌面能力与证据目录。
