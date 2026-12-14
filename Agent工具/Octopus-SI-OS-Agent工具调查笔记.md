# Octopus-SI-OS Agent 工具调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：对照架构与工具契约，静态追踪注册表、Codex 驱动、制品路由与工具房进程。
>
> 调查范围：以系统房的只读文件工具为主线；角色编排以及外部执行环境各自留待专项调查。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Octopus 把工具调用和工具结果表示为两次制品交付。提供方驱动负责模型协议和待回填请求，运行记录中的 checkpoint 决定调用能送往哪个接口，工具房负责校验参数和启动工具进程。运行时统一处理制品准入和账本记录，工具操作的语义留在房间一侧。本文用系统房的 `file.read` 追踪这三层如何衔接。

## 总体调用链

1. **声明与发现。** 文件读取描述符声明房间、进程、参数和权限。应用组装层从本次运行形成的授权投影工具目录；驱动再依据运行路由和可见性配置筛选，向 Codex App Server 注册动态函数。
2. **发出与路由。** 模型发出结构化调用，驱动登记待回填请求，并把调用单独交付为 `tool.call`。提供方的输出 checkpoint 根据工具 ID 选出唯一出口，经绑定送往系统房。
3. **准入与执行。** 房间读取随制品交付的授权，复核工具身份和有效描述符，校验 JSON 参数后形成进程权限。读取进程只从授权根内读取合规的 UTF-8 文件。
4. **回注与续跑。** 房间交付 `tool.result`，驱动按本次运行内的调用标识和工具 ID 配对，用动态工具响应解决原 App Server 请求。同一模型回合随后可以继续生成、再发调用或结束。

下文的 **Codex 驱动**、**运行编排包**、**工具房运行库**和**系统房实现**指文末所列源码目录；其后的文件位置相对于对应目录。

## 工具来源与本次目录

- **随仓库分发的工具。** `registry/tool/<id>/tool.json` 分别声明工具身份、所属接口、参数 schema、进程权限和是否跨 World 边界；房间 kind 的目录提供实际可执行包。`file.read` 归系统房，描述符要求路径字符串，支持可选的 JSON Pointer 数组，并拒绝未声明的参数字段。任务与 Home 的 worker 策略文件均列出该工具和系统房，实际能否调用仍取决于运行形成的授权与路由。见 `registry/tool/file.read/tool.json`、`registry/interface/system_worker_operator_task/policy.json:9,138,168`。
- **MCP 接入。** MCP stdio 房间以注册工具暴露目录查询和调用，分别发送 `tools/list` 与 `tools/call`，属于房间工具之内的第二层协议。普通工具目录的组装入口读取本次授权内的注册描述符；MCP 服务端返回的目录属于上述查询的结果。MCP 协议转发见 `registry/worker_environment_kind/mcp_stdio_session/packages/octopus-mcp-stdio-room/src/lib.rs:1128-1140`。
- **Skill。** Skill 正文通过当前 run 已绑定的上下文集合或可读制品取得。注册表中原 `skill.*` 工具已移除；工具层的持久写入样本是记忆条目。见 `docs/contracts/MEMORY_AND_SKILLS.md`、`registry/tool/` 与系统房分发清单。

目录分为三层，注册表有条目只是第一层：

| 层次 | 形成条件 |
|---|---|
| 运行授权投影 | 应用组装层从已形成的授权提取工具，并按工具所属接口与本次获授权接口投影描述及 schema，随调用信封交给驱动。见 `crates/octopus-app-server/src/spine_root.rs:1092-1111`。 |
| 本次模型可见目录 | 提供方按运行记录中的输出 checkpoint 确认可调用项，再应用驱动的隐藏项。普通动态工具、绑定的接口操作和运行控制可共同呈现。接口操作还有独立的逐项允许列表，工具目录可见后仍按各自路由交付。见 Codex 驱动 `handler/operation_catalog.rs:97-139,237-270`。 |
| 房间接收范围 | 房间按制品信封重新检查工具授权与硬阻止集合，并结合当前有效描述符判断归属和参数。模型目录主要用于发现，房间授权才决定进程能否运行。见工具房运行库 `lib.rs:8294-8326`、`:4193-4211`。 |

Codex 驱动为模型协议转换工具名，允许配置别名并为本地函数加命名空间；两个注册项最终使用同一个模型名时会拒绝形成目录。动态定义携带名称、说明和 schema，线程启动时传入 `dynamic_tools`。这段组装代码按授权、路由和配置筛选；本次未在这些入口找到按 token 裁剪动态函数目录的步骤。见 Codex 驱动 `handler/operation_catalog.rs:273-300,324-344`、`handler/thread_params.rs:3-19,346-387`。

可从既有描述符派生更窄的工具。注册表接受可证明收窄的参数 schema，并核对派生项保留相同执行程序和 handler、进程权限处于原范围内。无法证明收窄的参数变更在注册校验处被拒绝。原型工具和派生工具随后都进入常规授权、路由和房间复核。见 `crates/octopus-tool-registry/src/lib.rs` 的 `ToolDescriptor::never_wider_than`。

## 调用表示、校验与执行

**模型协议。** Codex 驱动接收 App Server 的动态工具请求，把模型名称映射回注册 ID，并以工具 ID、参数对象、关联 ID 生成调用制品。原请求 ID 留在驱动的 pending 状态，用于回复同一个请求；制品中的关联 ID 来自模型侧调用 ID。见 Codex 驱动 `handler/drain_events.rs:705-718,986-1030`、`handler/turn_output.rs:228-242`。

OpenCodex 桥接入口从解析后的请求构建工具映射，再交给适配层处理（同包 `opencodex-bridge/src/main.ts:735-741`）。各提供方上游的线协议转换留待另行核对。

**路由和审批。** 运行编排包先确认工具属于本次 grant，再按工具 ID 与制品标签选择唯一的提供方输出 checkpoint；出口缺失或重复都会报错。工具房读取交付信封，重新检查 grant 和硬阻止集合。文件读取在这条路径上由形成授权、房间归属和具体文件范围决定，未经过逐次人工确认。驱动另有绑定接口操作时按声明请求人工审批的分支；它和普通读取走不同的待处理请求类型。见运行编排包 `config.rs:396-434`、Codex 驱动 `handler/drain_events.rs:961-998`。

**参数分两层校验。** 通用调用解码要求工具 ID、可选关联 ID 格式有效，参数为 JSON 对象；外层可携带来源证据字段。工具房随后以有效描述符编译 JSON Schema，检查必填字段、类型和额外参数。以文件读取为例，缺少路径、路径类型不符或出现未声明参数都会在启动工具前被拒绝。房间能识别调用身份时，拒绝会作为带关联 ID 的失败结果交付；制品本身无法解码时走房间通用失败路径。见 `crates/octopus-tool-handlers/src/lib.rs:10-64`，工具房运行库 `lib.rs:4966-4988,8294-8304,8495-8511,8581-8596`。

**执行域与隔离。** 系统房使用独立的本地进程执行读取，和桌面 renderer 分离。描述符只为路径参数声明特定根槽下的读权限，关闭网络和本地 IPC；运行库按参数形成单次调用的权限，默认使用受限进程模式。读取实现再检查规范化路径是否位于授权根，并限于普通文件。参数权限形成见工具房运行库 `lib.rs:4280-4300`，读取端复核见系统房实现 `file_read.rs:117-175`。

## 结果回注、状态与终止

文件读取上限为 **4 MiB 原始文件字节**，超限或非 UTF-8 文件返回错误。结果含路径、字节数和整文件内容哈希，并按参数返回全文或选中的 JSON 值。JSON 选取能缩小回注内容，事前仍读取并验证整份文件。读取过程中若检测到大小或修改时间变化，会返回可重新读取的错误。房间把成功和失败分别装入结果正文或错误字段，保留关联 ID。见系统房实现 `file_read.rs:78-104,146-208`。

模型回注用 App Server 的动态工具响应，正文以文本内容块承载 JSON，支持的媒体可另作为图像块。驱动在本次运行的 pending 中查找关联 ID，并核对工具 ID，再回复原请求、移除 pending、继续收取模型事件。导出的工具完成活动是另一条投影，带工具名、调用/线程/回合标识和成功或错误；本文只核实生产端契约。见 Codex 驱动 `handler/driver_resume.rs:12-49,150-162,738-763` 与 `handler/turn_output.rs:269-321`。

| 限制层 | 行为 |
|---|---|
| 读取工具 | 4 MiB 文件上限；支持全文或 JSON 字段投影，二进制文件走读取错误。 |
| Codex 本地响应 | 直接回注先尝试完整文本；序列化文本超出 8 MiB 时才按投影预算生成带证据的缩略结果，描述符给出的预算为 10,000 token。图像投影另外限制最多 16 项、解码后总计 64 MiB。见 Codex 驱动 `handler/native_results.rs:246-294`、`result_media.rs:10-15,42-67`。 |
| 内容可见性 | 授权限定从哪些文件读取，字段选择由调用参数指定。文件读取和普通文本回注路径直接携带获准内容；本次未在这两段实现找到按内容识别秘密并自动脱敏的步骤。 |

提供方驱动持有模型回合并消费事件，工具房异步消费制品。本次阅读的回合驱动按终止事件收束，未找到统一的“模型最多调用工具 N 次”限制。Codex 描述符的默认 5 次用于提供方失败重试；系统房入口配置最多 16 个在途作业、空闲 120 秒后休眠，后者是房间生命周期计时。普通文件读取的描述符和处理入口未设置单次读取耗时上限。回合中断后，晚到的结果走中断结算分支，与正常模型续跑分开。回合两种结算路径见 Codex 驱动 `handler/driver_turn.rs:23-152` 与 `handler/driver_resume.rs:52-106`。重试与房间并发各自可在 `life/turn_driver.rs:332-347` 和系统房入口 `src/bin/tool_door_life.rs:1-21` 定位。

房间按账本 movement 保存本地日志，区分已准备、执行中、完成、拒绝和结果未知。重启遇到执行中记录时先查已保留输出或对应的已准入结果；既无可用输出、又无法确认执行结局时，只有描述符明确支持按原制品重调才进入重试，默认结算为结果未知。Codex 一侧另保留待调用连续性；恢复时结合调用身份与原生历史证据，可重用已记录的响应，也可在满足条件时补入 `function_call_output`。见工具房运行库 `lib.rs:7438-7453,8133-8172,3568-3573`，Codex 驱动 `handler/result_arrival.rs:404-489`。

## 设计取舍与调查边界

描述符、调用制品和执行端校验相互独立，静态目录可以走统一发现流程，工具房仍能按实际调用收窄权限。代价是判断一次工具调用是否可达，至少要对照形成授权、提供方路由和房间描述符。排查“模型可见但调用失败”时，房间拒绝、进程错误和结果关联失败处于不同阶段。

接口操作、运行控制 affordance 与普通房间工具可并列展示，但本文仅追踪了普通工具链及它们的目录分流。MCP 仅核实到目录查询和调用的协议转发；子 Agent、代码模式、外部执行、插件与 OpenAPI 的独立装载链及其权限衔接留待专项。此次未启动提供方、房间或桌面应用，未验证真实模型的多调用行为、目标平台的进程隔离、中断与重启恢复效果。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

- 工具声明与房间绑定：`registry/tool/file.read/tool.json`、`registry/interface/system_room/life.json`。
- Codex 驱动：`registry/interface/world_provider_codex/packages/octopus-provider-codex/src/`。`handler/drain_events.rs` 处理调用，`handler/driver_resume.rs` 处理结果续跑。
- 运行编排包：`registry/interface/system_interface_authoring/packages/octopus-run-authoring/src/`。`config.rs` 确认可调用目录与提供方输出路由。
- 工具房运行库：`registry/worker_environment_kind/process_session/packages/octopus-process-session-tool-runtime/src/`。准入与执行见 `lib.rs:8294-8326,8454-8511`。
- 系统房实现：`registry/worker_environment_kind/system_room/packages/octopus-system-room-env/src/`。`file_read.rs` 实现只读文件协议；系统房入口另在同 kind 的 `packages/octopus-system-room-tool-runtime/src/bin/tool_door_life.rs`。
