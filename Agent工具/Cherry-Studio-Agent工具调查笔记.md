# Cherry Studio Agent 工具调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：对照旧快照至目标提交的运行时与工具目录，沿当前工具注册、审批、执行及结果投影进行静态复核
>
> 调查范围：Assistant 普通对话、内建 Agent 和本地 Agent 的工具入口、循环所有者、审批与结果边界；外部 harness 内部实现仅以桌面适配层可见部分为准
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

普通 Assistant 由主进程中的 AI SDK 驱动工具循环。Agent 会话的工具循环归各自运行时，桌面端统一管理准入、审批与消息投影。Claude Code、Pi Durable 与本地驱动并列注册，本地程序可通过 ACP 适配。见 `src/main/ai/runtime/registerDrivers.ts:255-258`。

| 表面 | 工具目录 | 循环与执行域 | 工具结果 |
| --- | --- | --- | --- |
| Assistant Topic | AI SDK 注册表按请求选出内建工具，按配置接入 MCP | 主进程 AI SDK 循环；工具执行位置随实现和 MCP transport 变化 | SDK 工具结果进入下一步，工具 part 投影到消息 |
| 内建 Pi Durable | Pi 执行能力、Cherry 内建 MCP 工具及已解析的外部 MCP | Pi Durable harness 持有循环；Cherry 通过驱动接管桌面策略与投影 | 原生线程事件与结果映射到产品消息 |
| 内建 Claude Code | Claude Code 运行时能力与 Cherry 提供的 MCP 工具 | Claude Code SDK 驱动循环；桌面接入授权和状态 | SDK 事件在主进程转换为消息与工具状态 |
| 本地 Agent | 由对应预设与外部程序协商其能力 | 对应的本地程序及协议驱动；统一桌面入口 | 以协议通知能表达的工具、计划和进度为边界 |

## 注册、注入与一条执行主链

Assistant 的注册表保存名称、工具定义和适用条件；模型请求得到的是为本次请求解析出的定义。工具声明使用 schema 表达输入。工具回合由 AI SDK 的停止条件约束；配置组合在加入额外停止原因时保留步数上限，避免覆盖 SDK 默认值后失去边界。`src/main/ai/tools/adapters/aiSdk/registry.ts:19-55`；`src/main/ai/runtime/aiSdk/params/buildAgentParams.ts:1018-1039`。

以 Inline UI 为例，开关开启时 Assistant 请求可选入 `render_ui`。模型提交组件描述，工具先做 schema 校验，再检查结构引用与表单关系；结构有误时给出可供模型重试的提示，成功仅回传简短确认。桌面从工具输入绘制结果，继续对话时保留普通工具调用语义。`src/main/ai/tools/adapters/aiSdk/builtin/GenUiTool.ts:10-30`。

在 Agent 侧，同一描述经 Cherry 内建 MCP 服务暴露；渠道绑定、内建角色能力及全局开关共同决定是否注入。`src/main/ai/agents/builtin/builtinAgentCapabilities.ts:125-150`。

Pi Durable 在建会话工具集时连接已解析的 MCP 服务，分页读取定义，并封装为 Pi 工具；模型调用时按照所属服务调用 MCP，然后返回结果。`render_ui` 留在消息能记录的直接调用路径上，供消息组件绘制。`src/main/ai/runtime/piDurable/durableMcp.ts:27-186`。

跨会话投递另有产品层：Agent 的持久化交接由 `AgentSessionDeliveryService` 负责，交接会排队，并在目标会话调度锁内检查当前状态后启动。该通道与 harness 内部的子任务是两种不同的执行入口。`src/main/ai/agentSession/AgentSessionDeliveryService.ts:241-344`。

## 插件安装与异步工具

安装插件时，主进程根据清单准备 Skill 文件和 MCP 服务配置，把安装记录及相应能力写入各自的存储。安装流程还处理失败回滚和安装后的资源收尾。工具能否进入某次请求，随后由对应运行时按会话配置决定。见 `src/main/features/plugins/PluginManagerService.ts:786-882`。

Pi Durable 连接内建 Cherry 工具服务时会协商 MCP Tasks。支持该扩展时，工具既可以立即返回结果，也可以返回任务交给主进程继续跟踪。普通 MCP 调用仍走直接请求。这个选择发生在协议客户端，见 `src/main/ai/runtime/piDurable/durableMcp.ts:51-61,131-161`。

主进程记录任务身份和状态，短时间等待后可转到后台跟踪。用户请求取消时，主进程还要向对端确认任务状态，查询失败时继续监视。等待输入的任务另有响应入口。任务与 Agent 定时执行记录分别管理。见 `src/main/ai/mcp/tasks/McpTaskService.ts:264-353,378-465`。

## 审批、执行隔离与结果边界

- **审批发生在主进程。** 对接了命令策略的运行时将命令、方言与角色交给共享规则分析；规则可以无条件拒绝，自动权限模式下也可以单次询问。审批卡的命中规则与当前工作目录来自同一检查结果。当前权限上下文写入检查证据，等待中的审批可在权限更新时按适用回调重新评估。`src/main/ai/toolApproval/commandPolicy/checkCommand.ts:21-78`；`src/main/ai/toolApproval/ToolApprovalRegistry.ts:184-220`。
- **执行隔离**。Pi Durable 的命令包装按可用沙箱选择执行路径。Claude Code 把文件和网络规则传给 SDK，沙箱配置也保留经批准后在沙箱外执行的路径。见 `src/main/ai/runtime/piDurable/durableDesktop.ts` 和 `src/main/ai/runtime/claudeCode/sandboxSettings.ts:23-42`。
- **结果预算分即时与持久化两层。** 普通对话持久化前按上下文配置计算阈值；超大可提取文本写入独立存储，消息保留引用与首尾摘录。这个落库预算和模型步骤中的工具消息预算分开。`src/main/ai/streamManager/persistence/trimToolOutputs.ts:53-145`。

## 未验证事项

目标快照以静态复核为准。各 ACP 预设的外部程序安装、身份验证和实际工具集、审批界面反馈、并行与取消时序、沙箱平台效果、各内建工具的逐项输入和结果上限，均待按对应运行环境验证。协议表单与工作区产物的投影见 [生成式输出与运行时](../生成式输出与运行时/Cherry-Studio-生成式输出与运行时调查笔记.md)。

## 关键源码索引

- `src/main/ai/runtime/registerDrivers.ts:255-258`：桌面 Agent 驱动注册。
- `src/main/ai/tools/adapters/aiSdk/builtin/registerBuiltinTools.ts`：Assistant 内建工具入口。
- `src/main/ai/runtime/agentMcpServers.ts`：Agent MCP 服务组装与暴露条件。
- `src/main/ai/agentSession/AgentSessionRuntimeService.ts`：Agent 会话运行和消息投影。
- [已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md)：桌面能力与证据目录。
