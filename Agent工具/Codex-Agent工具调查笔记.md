# Codex Agent 工具调查笔记

> 调查对象：`https://github.com/openai/codex`
>
> 调查更新日期：2026-11-10
>
> 代码快照：`021fccb046508938c4754982efccfb51d6e8356e`（分支：`main`）
>
> 调查方式：只读源码静态梳理工具注册、目录构建、暴露过滤、调用解析、调度、审批、执行与结果回注链路；未运行构建、未实际发起模型请求或工具调用
>
> 调查范围：内置工具、MCP 工具、扩展工具、动态客户端工具、托管模型工具、Code Mode 与工具搜索；参数校验、并发模型、审批与沙箱、结果回注与取消；子 Agent 本地控制器的创建、协作、回收与恢复，以及内部 delegate 生命周期；TUI 工具卡呈现、遥测后端与各具体工具完整业务实现留在相邻类目
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Codex 的工具系统是“中央注册表 + 分层暴露策略 + 回合内并行调度”。模型看到的工具目录在每个 step 构建一次，由内置 handler、MCP、扩展、动态工具与托管工具汇合，再按 `ToolExposure` 决定是直接出现在请求里、只能通过工具搜索发现、只对 Code Mode 可见，还是完全隐藏。

关键事实：

- 每个 step 开始时，目录构建入口 `build_tool_router` 按固定顺序合并各路注册来源，构建本 step 的工具目录，见 `codex-rs/core/src/tools/spec_plan.rs:122-218`。
- 一次工具调用先进入执行入口 `ToolRegistry::dispatch_any_with_state`，前置 hook、环境解析、审批与原生复核都在这里汇合，见 `codex-rs/core/src/tools/registry.rs:724-1033`。
- 采样循环每收到一个 `response.output_item.done` 事件就调用 `build_tool_call` 解析，命中工具后落历史并启动一个执行 future，见 `codex-rs/core/src/stream_events_utils.rs:327-381`。
- 并发能力由工具声明决定：声明支持并行的工具拿读锁，其余工具拿写锁，并行批次里因此仍夹着独占段，见 `codex-rs/core/src/tools/parallel.rs:292-304`。
- 审批在工具执行端统一处理：先运行 permission hook，再在人工审批与 Guardian 自动复核之间选择，见 `codex-rs/core/src/tools/approvals.rs:548-703`。
- 工具结果按调用产生的顺序回注历史，完成时间先后不影响写入次序；采样流结束后用 `FuturesOrdered` 统一 drain，见 `codex-rs/core/src/session/turn.rs:2779-2807、3665-3675`。
- 没有固定的工具迭代次数上限；循环由 `needs_follow_up`、待处理输入、token 预算与自动压缩共同控制。

## 总体调用链

```text
step 开始
  → build_tool_router（spec_plan.rs:122-218）
      ├─ add_core_tool_sources：shell / MCP 资源 / 通用 / 协作（spec_plan.rs:1218-1238）
      ├─ append_mcp_tools + apply_mcp_tool_exposure_policy（spec_plan.rs:153-169、200-292）
      ├─ append_extension_tool_executors（spec_plan.rs:170-198）
      ├─ append_dynamic_tool_runtimes（spec_plan.rs:199）
      └─ finalize_tool_router：冲突处理、工具搜索、Code Mode（spec_plan.rs:401-586）
  → model_visible_specs 进入请求（spec_plan.rs:660-684）
  → 模型返回 FunctionCall / CustomToolCall / ToolSearchCall
  → build_tool_call 解析为 ToolCall（router.rs:271-340）
  → handle_output_item_done 落历史并起执行 future（stream_events_utils.rs:335-380）
  → ToolCallRuntime.handle_tool_call：准入、并行锁、dispatch（parallel.rs:108-448）
  → ToolRegistry.dispatch_any_with_state：hook、审批、执行、生命周期（registry.rs:724-1033）
  → AnyToolResult.into_response 生成 FunctionCallOutput 等（registry.rs:294-317）
  → drain_in_flight 按序回注历史（turn.rs:2779-2807）
  → needs_follow_up 决定是否再来一轮（turn.rs:3236、742）
```

## 1. 工具来源与注册

### 1.1 注册表

所有工具都以 `ToolExecutor` 实现加一条注册表条目存在。条目携带运行时、暴露级别和是否原生复核等信息；注册表本身还持有宿主下发的 `ToolPolicy`（`codex-rs/core/src/tools/registry.rs`、`codex-rs/ext/extension-api/src/tool_policy.rs:10-44`）。

`ToolPolicy` 是启动时的上限，不是会话身份：它可以给出工具白名单、要求托管沙箱、要求统一执行器、是否暴露附加权限参数（`tool_policy.rs:10-21`）。白名单按“命名空间 + 名字”匹配，普通名走默认命名空间（`tool_policy.rs:35-43`）。

### 1.2 核心工具分组

`add_core_tool_sources` 只做四件事（`spec_plan.rs:1218-1238`）：

| 分组 | 主要内容 | 入口 |
|---|---|---|
| shell | `exec_command`、`write_stdin`；统一执行器关闭时退化为一次性执行 | `spec_plan.rs:1275-1306` |
| MCP 资源 | `list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource` | `spec_plan.rs:1309-1324` |
| 通用 | 计划、等待环境、用户提问、权限申请、上下文窗口、时间、睡眠、插件安装、补丁、图片、测试同步 | `spec_plan.rs:1327-1485` |
| 协作 | 多 Agent 的 spawn/send/resume/close/wait/list，以及 Code Mode 执行器 | `spec_plan.rs:1488-1631` |

这些工具大多受 feature 或模型能力双重门控。例如 shell 组要求 `ShellTool` feature 且模型没有把 shell 类型设为禁用；统一执行器关闭时只注册一次性执行，不暴露可恢复进程与 `write_stdin`（`spec_plan.rs:1279-1305`）。

宿主还可以限制线程的根能力：`request_user_input` 的异步变体与向用户发消息的工具在 `root_capabilities_restricted` 为真时不注册这些工具（`spec_plan.rs:1357-1394`）。

### 1.3 MCP 工具

MCP 工具由 MCP 绑定统一追加，随后单独做暴露策略（`spec_plan.rs:153-169`）。服务器级配置决定哪些工具能进入注册表：

| 配置 | 作用 |
|---|---|
| `enabled` | 为 false 时跳过整个服务器 |
| `required` | 初始化失败是否让 `codex exec` 直接失败 |
| `startup_timeout_sec` / `tool_timeout_sec` | 启动与单次调用超时 |
| `enabled_tools` / `disabled_tools` | 先白名单后黑名单 |
| `omit_tools_from` | 从 Direct、Deferred 或 Code Mode 表面移除 |
| `default_tools_approval_mode` | 该服务器默认审批模式 |
| `tool_input_schema_max_bytes` | 单个工具输入 schema 的压缩阈值 |
| `environment_id` | 在哪个执行环境启动该服务器 |
| `supports_parallel_tool_calls` | 是否把该服务器工具标记为可并行 |

字段定义见 `codex-rs/config/src/mcp_types.rs:231-314`。单工具级还有 `tools.<name>` 覆盖。

### 1.4 扩展、动态与托管工具

扩展工具来自扩展注册表，动态工具来自线程声明，两者在目录构建的后段加入注册表（`spec_plan.rs:170-199`）。动态工具的延迟加载标记直接决定它是 `Deferred` 还是 `Direct`（`core/src/tools/handlers/dynamic.rs:75-102`）。

托管工具（例如 web 搜索、图像生成）不进入注册表，而是作为 `hosted_specs` 直接拼进模型可见列表，由模型提供方执行（`spec_plan.rs:200-209`、`:373`）。因此它们不受本地审批与沙箱链路约束，属于模型侧旁路。

网页搜索有原生搜索与 MCP 搜索等执行来源，提供方在每个 step 解析。宿主 MCP 搜索的访问模式通常由宿主策略与本地配置取交集；开启 `HostedSearchPolicy` 且本地模式为 Disabled 时，可以采用宿主模式，但仍须通过受管配置约束（[访问策略](<../../codex/codex-rs/core/src/model_search.rs#L250-L299>)、[提供方选择](<../../codex/codex-rs/core/src/model_search.rs#L303-L430>)）。

目录构建按选择结果收窄搜索入口：原生搜索生效或搜索被禁用时，移除 MCP 模型搜索工具；没有原生模式时，移除独立的 `web.run` 工具，并不生成原生托管搜索声明。宿主 MCP 的发现结果与线程所有者状态还决定能否走原生回退（[目录过滤](<../../codex/codex-rs/core/src/tools/spec_plan.rs#L176-L209>)、[发现与回退条件](<../../codex/codex-rs/core/src/model_search.rs#L404-L444>)）。

搜索所有者按**提供方**仲裁：同一线程已有预留时，同提供方的并发调用共享该预留，另一提供方申请才会失败。搜索调用准入会在线程状态中保留所有者；若只是为原生回退临时预留、尚无搜索调用将其固定，最后一个临时持有者随调用或采样请求结束时释放占位（[SearchOwner](<../../codex/codex-rs/core/src/model_search.rs#L78-L145>)）。这项仲裁本身不串行化或去重同提供方的搜索，实际工具并行仍受第 5.2 节的调度规则约束。

MCP 跳过路径只覆盖宿主管理的模型搜索工具：该 step 选择宿主 MCP 搜索、但线程已被原生搜索占用时，调用返回“该线程正在使用原生搜索”，且不会到达 MCP 对端或取得 MCP attribution。原生回退一侧也会检查同一预留，冲突时移除托管搜索声明，独立网页工具则返回可回注错误（[MCP 调用门](<../../codex/codex-rs/core/src/mcp_tool_call.rs#L491-L522>)、[原生回退预留](<../../codex/codex-rs/core/src/model_search.rs#L104-L141>)、[独立网页工具入口](<../../codex/codex-rs/core/src/tools/handlers/extension_tools.rs#L67-L78>)）。

## 2. 工具发现、过滤与暴露

### 2.1 六个暴露级别

`ToolExposure` 决定工具出现在哪一层（`codex-rs/tools/src/tool_executor.rs:49-99`）：

| 级别 | 初始请求可见 | 工具搜索可发现 | Code Mode 可用 |
|---|---|---|---|
| `Direct` | 是 | 否 | 是 |
| `DirectModelOnly` | 是 | 否 | 否 |
| `Deferred` | 否 | 是 | 是 |
| `DeferredModelOnly` | 否 | 是 | 否 |
| `CodeModeOnly` | 否 | 否 | 是 |
| `Hidden` | 否 | 否 | 否 |

“可见”与“可执行”分离：隐藏工具仍留在注册表里可被调度，只是模型看不到。

### 2.2 暴露计算

MCP 与应用工具的暴露由位集合运算得出（`spec_plan.rs:229-321`）。起点是三种表面的全集，先减掉 `omit_tools_from`，再按命名空间与模型能力调整：

- 命名空间一旦列入 `code_mode.direct_only_tool_namespaces`，其下的工具就失去 Deferred 与 Code Mode 两个表面，只剩直接可见。
- 模型支持工具搜索时，暴露计算优先去掉 Direct 表面，让工具转由搜索发现；在只允许 Code Mode 的会话里，这条规则只对同时保留 Code Mode 表面的工具生效，其余工具改为去掉 Deferred（`spec_plan.rs:297-305`）。
- 开启 `code_mode_only_strict_3p_tools` 后，第三方工具强制留在 Deferred，并忽略 MCP 与应用配置的 `omit_tools_from` 冲突（`spec_plan.rs:273-282、634-657`）。

### 2.3 工具搜索的合成

工具搜索不是常驻工具。只有当模型支持搜索、工具策略允许、并且至少有一个 Deferred 工具能提供搜索元数据时，才合成 `tool_search`（`spec_plan.rs:424-449`）。合成时会移除同名冲突工具，以及占用同名命名空间的工具（`spec_plan.rs:450-477`）。

### 2.4 冲突处理

注册表记录命名冲突。若 `tool_registry.error_on_tool_collisions` 开启，构建阶段直接返回工具冲突错误；否则冲突工具被移除并记录（`spec_plan.rs:508-513`）。Code Mode 的执行器与等待工具也走同一套移除与冲突记录（`spec_plan.rs:414-423`）。

## 3. 模型协议与调用表示

模型侧使用原生工具调用，不依赖文本协议。解析入口 `build_tool_call` 处理三类响应项（`router.rs:271-340`）：

| 响应项 | 载荷 | 说明 |
|---|---|---|
| `FunctionCall` | `ToolPayload::Function` | 普通函数工具，参数是 JSON 字符串 |
| `CustomToolCall` | `ToolPayload::Custom` | 自由文本输入的自定义工具 |
| `ToolSearchCall` | `ToolPayload::ToolSearch` | 仅接受 `execution == "client"` |

工具名由可选命名空间与名字组成；缺省命名空间在比较和注册时统一补齐（`router.rs:284-285`）。如果工具被标记为需要原生复核，解析时会保留原始响应项，供复核链路读取（`router.rs:286-302`）。

Provider 差异被收敛在模型信息与请求构造层：工具类型、是否支持搜索、是否使用精简响应格式等由 `ModelInfo` 决定，工具注册表本身不区分 Provider。

## 4. 参数解析、校验与错误处理

注册表层只校验“工具是否存在”和“载荷类型是否匹配”。工具不存在时返回 `RespondToModel` 文本，让模型自己改正；载荷类型不匹配则视为致命错误（`registry.rs:768-818`）。

具体参数 schema 由各 handler 自己解析。以 `exec_command` 为例，JSON 解析失败会转成可回注错误，并把中间截断后的错误文本回给模型（`core/src/tools/handlers/unified_exec/exec_command.rs:271`）。Code Mode 的源码解析失败同样走可回注错误（`core/src/tools/code_mode/execute_handler.rs:48`）。

错误分两类：

- `RespondToModel`：写回一条工具输出，回合继续，模型有机会重试。
- `Fatal`：向上抛 `CodexErr::Fatal`，终止当前请求。

`handle_output_item_done` 对 `RespondToModel` 的处理是先记录原始工具调用项，再追加一条工具输出（`stream_events_utils.rs:426-452`）。

## 5. 编排循环、并发与终止条件

### 5.1 循环驱动

`try_run_sampling_request` 消费模型流。每遇到一个完成的输出项就交给输出项处理器；如果产生工具 future，就压入 `in_flight`，并置需要继续回合的标记（`turn.rs:3222-3236`）。

采样流结束后，运行循环若发现还有未完成的工具调用，就进入 drain 阶段：逐个等待其完成，再按顺序写入历史（`turn.rs:2779-2807、3665-3675`）。

外层回合循环在模型要求继续或仍有待处理输入时再次发起采样（`turn.rs:644、758`）。

### 5.2 并发模型

工具声明是否支持并行，决定调度时给它读锁还是写锁：读锁可以重叠，写锁独占（`parallel.rs:183、292-304`）。命令执行与写入标准输入都声明支持并行，因此多个命令能同时执行（`unified_exec/exec_command.rs:121-123`、`write_stdin.rs:56`）。

MCP 工具的并行判定是“服务器配置声明支持，或工具注解声明只读”（`core/src/tools/handlers/mcp.rs:172-184`）。动态工具默认支持并行（`handlers/dynamic.rs:87-90`）。

### 5.3 取消与终止

`ToolCallRuntime` 为每次调用建独立任务。取消时若工具声明“取消后仍需完成”，或调用已经到达终态，就等待任务收尾；否则 abort 任务并合成一条“aborted by user”的工具输出（`parallel.rs:368-435`）。

循环没有固定的工具轮数上限：本次在 `core/src/session/turn.rs`、`core/src/config/mod.rs` 与 `config_toml.rs` 中未找到 `max_tool_calls` 或等价字段。代码注释直接说明，只要压缩能把上下文降下来，就不担心中间循环过多（`turn.rs:715`）。实际约束来自 token 预算、自动压缩、用户取消和模型不再发起工具调用。

## 6. 审批、授权与执行边界

### 6.1 审批入口

审批统一收口在 `ApprovalStore::request_approval`（`approvals.rs:548-683`）：

1. 先检查当前审批要求，不满足直接拒绝。
2. 运行 permission request hook；hook 的拒绝优先于一切放行。
3. hook 放行但需要人工确认时，仍进入复核。
4. 需要人工审批就走用户审批，否则尝试 Guardian 自动复核；Guardian 不可用再回落到用户（`approvals.rs:685-703`）。

自动复核覆盖的对象不只是命令执行：补丁、通过 `exec_command` 触发的补丁改写与权限申请都走同一条复核链路。MCP 工具调用还会把准备阶段解析好的环境与文件系统沙箱上下文随审批动作交给复核方，使复核看到的权限与工具实际执行环境一致，无需重新解析（`approvals.rs:402-420`、`mcp_tool_call.rs:1707-1717`）。

用户审批入口已拆成可注入提问过程的形式：审批编排接收一个 `user_prompt` future，把“问谁、怎么问”留给调用方。网络访问审批据此按目标端点串行提问，并在发起该访问的调用结束时统一结算（`approvals.rs:548-583`、`network_approval.rs:887-911`）。

审批策略有四种（`codex-rs/protocol/src/protocol.rs:1163-1186`）：

- `UnlessTrusted`：不可信项目下，除显式策略规则外都要审批。
- `OnRequest`：由模型决定何时请求审批。
- `Granular`：按沙箱升级、规则提示、技能脚本、权限申请、MCP elicitation 五类细分。
- `Never`：不向用户提问，失败直接回给模型。

### 6.2 MCP 审批语义

MCP 工具是否要审批，先看服务器或工具的审批模式（`core/src/mcp_tool_call.rs:2692-2704`）：

| 模式 | 行为 |
|---|---|
| `auto` | 按工具注解推断 |
| `prompt` | 一律审批 |
| `writes` | 非只读就审批 |
| `approve` | 一律放行 |

`auto` 的推断规则（`mcp_tool_call.rs:2673-2690`）：

- 明确标记为破坏性：审批。
- 明确标记为只读：放行。
- 其余情况：只要破坏性或开放世界任一提示缺省为真，就审批。

也就是说，没有注解的 MCP 工具默认按“可能有害”处理。

审批模式还会叠加宿主对连接的更严格要求；`auto` 与 `writes` 互不可比时收敛为 `prompt`（`codex-rs/config/src/mcp_types.rs:42-50`）。普通模式下，权限配置允许自动批准、工具模式/注解免审批或命中会话记忆时，可提前进入执行分支；只有确实需要新决定时才进入第 6.1 节的权限 hook 和人工/Guardian 复核。严格自动复核会跳过这些免审与会话记忆捷径，不能把中央审批入口的 hook 顺序泛化成每次 MCP 调用必经流程（[MCP 审批准入](../../codex/codex-rs/core/src/mcp_tool_call.rs#L1634-L1737)）。

由插件选择建立的 MCP 注册关闭持久批准选项，会话记忆仍按工具身份与审批模式计算；普通服务器在满足策略与提问特性时可提供持久批准。记忆键只在 `auto` 模式下建立；应用服务器还要求存在 connector 身份。键包含服务器、插件/连接身份和工具名，不含本次参数；`prompt` 和 `writes` 下的记忆型决定会归一化为单次批准（[记忆条件](../../codex/codex-rs/core/src/mcp_tool_call.rs#L1922-L1950)、[决定归一化](../../codex/codex-rs/core/src/mcp_tool_call.rs#L2438-L2451)）。

持久批准尝试写入用户配置，成功后重载该层并记入会话缓存；写入失败会记录错误并退为会话记忆，仍允许当前已批准调用。拒绝、超时和取消会产生跳过结果，获批或免审才交给准备好的 MCP 调用执行（[决定与执行分派](../../codex/codex-rs/core/src/mcp_tool_call.rs#L280-L413)、[记忆与持久化](../../codex/codex-rs/core/src/mcp_tool_call.rs#L2465-L2529)）。

### 6.3 执行边界

工具执行发生在会话绑定的执行环境里，而不是统一在宿主进程内。每次调用先解析目标环境，再交给 handler（`registry.rs:847-854`）。

sandbox 相关决策集中在 `core/src/tools/sandboxing.rs`：默认审批要求、原生沙箱强制、首次尝试的沙箱覆盖、无沙箱执行许可、Windows 沙箱级别选择都在这里（`sandboxing.rs:200-330`、`:407-470`）。审批与沙箱分管两层判断：审批决定“是否允许这次升级或例外”，沙箱决定“实际以什么权限执行”；前者通过后，实际执行权限仍由后者设定。

### 6.4 原生复核

部分工具被标记为 `NativeReview::Required`，在审批前后还会走一次原生复核（`registry.rs:888-892`）。多 Agent 历史相关工具在特定 feature 下会启用这一标记（`spec_plan.rs:1501-1509`）。

## 7. 结果回注、执行状态与恢复

### 7.1 结果形状

输出项形状由原始载荷决定（`registry.rs:294-317`）：

- 工具搜索：`ToolSearchOutput`。
- 自定义工具：`CustomToolCallOutput`。
- 其他函数工具：`FunctionCallOutput`。

失败路径在 `parallel.rs:460-485` 单独构造，同样带 `success: false`。

模型可见的输出会被截断。`FunctionToolOutput` 依据模型信息里的截断策略处理字节或 token 预算，并预留序列化开销（`core/src/tools/context.rs:177-260`、`:428-537`）。

### 7.2 生命周期状态

每次调用有独立的 `ToolCallState`，记录是否已到达终态、是否已经交付助手消息等（`parallel.rs:119-157`）。注册表在开始与结束时发出通知，但没有执行 handler 就被拒绝的调用会走 `notify_tool_finish_if_unclaimed`，避免状态悬挂（`registry.rs:1036-1043`）。

取消、失败、完成分别映射到 `Aborted`、`Failed`、`Completed` 三种生命周期结果（`registry.rs:982-996`）。

### 7.3 恢复语义

工具调用项在派发前就写入历史，因此即使进程在工具执行中中断，恢复时仍能看到“调用过什么”。如果取消发生在派发前，执行 future 会补一条中断结果，而不是让调用悬空（`stream_events_utils.rs:358-380`）。

## 8. MCP、动态工具、工具搜索与 Code Mode

### 8.1 MCP

MCP 既提供工具，也提供资源工具。工具调用走 `McpHandler`，审批按第 6.2 节规则，超时与并行能力来自服务器配置。资源工具（列举、读取模板）由核心直接注册，不依赖具体服务器是否提供同名工具。

宿主还能在请求发出前改写 MCP 调用元数据：注册了请求元数据钩子时，钩子在元数据定稿后追加字段；线程声明了元数据接收方时，还会注入根回合 id 与访问计划标识（`mcp_tool_call.rs:566-640`）。这使宿主侧的 MCP 服务能识别调用来自哪个根回合，而核心工具系统不感知具体字段含义。

### 8.2 动态工具

动态工具由客户端在启动线程时声明，handler 把调用转回客户端执行（`handlers/dynamic.rs:122-140`）。它的 schema 与描述完全由客户端提供，因此属于“客户端扩展模型能力”的通道，而不是本地内置能力。

### 8.3 工具搜索

`tool_search` 只暴露搜索接口，不直接暴露全部 Deferred 工具。模型先搜索，拿到工具定义后再发起真实调用。搜索实现由 `ToolSearchHandlerCache` 按注册表内容缓存构建（`spec_plan.rs:1667-1682`）。

### 8.4 Code Mode

Code Mode 把一组嵌套工具塞进单个 `exec` 工具，由 JS 运行时回调 `delegate` 执行（`core/src/tools/code_mode/delegate.rs:306`）。可进入 Code Mode 的暴露级别只有三类（`tool_executor.rs:92-98`）：

- `Direct`
- `Deferred`
- `CodeModeOnly`

两个 `*ModelOnly` 与 `Hidden` 不可用。

`direct_only_tool_namespaces`、`code_mode_only_strict_3p_tools` 与 `omit_tools_from` 都会改变 Code Mode 的可用集合，因此“模型能直接调用的工具”和“JS 里能调用的工具”并不总是同一份。

### 8.5 子 Agent：创建、协作与回收 — 主链确认（静态证据）

本节覆盖本地控制器的模型协作工具，以及内部 delegate 的生命周期交接。证据快照为 `021fccb046508938c4754982efccfb51d6e8356e`（main，2026-11-10 核对），与本文其余章节相同；仓库根为 E:/works/GitStudyNotes/codex，核对时工作树干净。入口、派生配置、输入投递、结果归属和资源收口已贯通，真实模型、并发故障与进程重启均未运行验证。

#### 8.5.1 两代工具表面与完整主链

模型协作有两代协议，版本由线程设置、模型元数据和 feature 共同选择。基础多 Agent 特性默认开启，V2 特性默认关闭，默认值见[特性声明](<../../codex/codex-rs/features/src/lib.rs#L1640-L1651>)。模型元数据也参与有效版本选择，因此实际目录以每步构建结果为准。V1 达到派生深度上限后整组协作工具都停止注册；V2 则按原生工具开关、当前身份与模型的 V2 能力过滤，未使用 V1 的深度门控（[版本选择与容量](<../../codex/codex-rs/core/src/config/mod.rs#L1720-L1740>)、[目录门控](<../../codex/codex-rs/core/src/tools/spec_plan.rs#L762-L818>)）。

| 表面 | 创建与身份 | 协作与等待 | 中断与回收 |
|---|---|---|---|
| V1 | `spawn_agent` 返回线程 ID 与昵称；可选全历史分叉 | `send_input` 提交富输入，可先中断；等待指定目标终态 | `close_agent` 显式关闭；`resume_agent` 从历史重新加载 |
| V2 | 同名创建工具要求任务名，返回规范任务路径；默认继承全历史 | `send_message` 投递邮箱；`followup_task` 提交新任务；等待调用者输入活动 | `interrupt_agent` 停当前任务；空闲 runtime 可卸载并按需重载 |

输入校验由各 handler 解析 JSON 完成。V1 要求消息和结构化输入二选一且非空；V2 创建、消息、等待等参数拒绝未知字段，创建还校验任务名与分叉模式，非法参数作为可回给模型的工具错误返回（[共用输入校验](<../../codex/codex-rs/core/src/tools/handlers/multi_agents_common.rs#L167-L197>)、[V2 创建参数](<../../codex/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L201-L239>)）。

V1 在模型支持工具搜索时采用延迟暴露；V2 默认直接暴露，也可配置为只在模型直接调用面出现。V2 的直接消息和等待各有独立开关，创建、消息与中断还能由特性要求原生复核。两代工具均受注册表白名单和前置 hook 约束；handler 自身没有单独请求人工批准创建线程的分支，实际命令、补丁等权限仍由子线程自己的执行工具判定（[工具装配](<../../codex/codex-rs/core/src/tools/spec_plan.rs#L1488-L1629>)、[白名单准入](<../../codex/codex-rs/core/src/tools/registry.rs#L509-L549>)、[派发与原生复核](<../../codex/codex-rs/core/src/tools/registry.rs#L850-L900>)）。

```text
模型调用创建工具
  → 解析参数、生成父子身份和当前 step 配置
  → AgentControl.spawn
  → 检查执行容量，预留驻留资源和任务名
  → 先持久化 Open 父子边，再创建独立线程
  → 提交初始输入，提交注册表预留，发布线程创建通知
  → 子线程运行普通模型/工具循环
  → 邮箱消息或 follow-up 进入线程输入调度
  → 终态结果回到父线程；等待工具结束或下一采样步消费
  → V1 显式 close / V2 空闲卸载 / 整棵树关闭
  → rollout 保留历史；开放父子关系供恢复使用
```

创建工具完成时返回的是身份与启动结果；子任务答案由后续等待结果或父线程消息交付。V1 还发协作工具开始/完成项，V2 发子 Agent 活动项并记录协作遥测，二者均经常规工具输出回注模型（[V1 创建](<../../codex/codex-rs/core/src/tools/handlers/multi_agents/spawn.rs#L53-L210>)、[V2 创建](<../../codex/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L94-L193>)）。

#### 8.5.2 配置与历史继承

派生从调用工具时捕获的有效 step 设置建立配置，采用当前模型、Provider、推理参数和基础指令，再应用模型覆盖与角色投影。角色允许调整指令和模型类参数，功能与技能仅接受指定的禁用项；最终重新覆盖父回合的审批策略、复核者、cwd 和权限快照。执行环境与禁用插件选择也随创建请求传递，子线程因此沿用发起回合的权限上界（[派生配置](<../../codex/codex-rs/core/src/agent/child_config.rs#L52-L202>)、[角色投影](<../../codex/codex-rs/core/src/agent/role.rs#L36-L127>)）。

两代全历史分叉的默认值和角色规则不同：V1 默认新历史，全分叉时禁止另选角色；V2 默认全分叉，可显式选择新历史，传入旧式正整数轮数仍按全历史处理。V2 可在全分叉时应用所选角色。复制前先 materialize 并 flush 父历史，再按历史模式和保留前缀选项过滤或保留模型上下文；子线程仍按自己的配置重建能力与运行资源（[V2 参数语义](<../../codex/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L201-L239>)、[历史准备](<../../codex/codex-rs/core/src/agent/history.rs#L161-L289>)）。

历史继承与授权继承分别处理。V2 为复制的用户/助手上下文标记祖先来源，清理父线程局部审批证据和累计用量；保留缓存前缀时还注入新子身份提示。实际运行中的工具会话和进程句柄留在各自 runtime。新历史子线程只有在 V2 动态工具特性开启时继承父动态工具定义，其他历史模式按所保存的历史恢复目录声明（[历史来源与审批清理](<../../codex/codex-rs/core/src/agent/history.rs#L279-L439>)、[新历史动态工具](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L80-L108>)）。

#### 8.5.3 启动事务、失败与取消窗口

本地创建先预留容量与唯一任务路径，生成子线程 ID，并在产生子历史前等待开放父子边写入。随后创建线程、投递首条输入、取得状态，最后一次性提交身份和驻留预留并发布创建通知。短暂对象由 `PendingSpawn` 持有到后端能返回结果为止；创建中失败或被取消，会停止并移除子线程、丢弃临时持久化，再等待先前的边写入完成并把它关闭（[创建执行段](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L625-L904>)、[取消清理所有者](<../../codex/codex-rs/core/src/agent/control/spawn_guard.rs#L30-L124>)）。

这一所有权边界结束于创建后端成功返回；之后的工具结果发布属于外层工具循环。父回合被中断时清理该回合任务与待处理输入，已提交的协作子线程拥有独立任务生命周期；整树关闭使用专门的共享取消与等待句柄（[回合中断](<../../codex/codex-rs/core/src/tasks/mod.rs#L615-L643>)、[整树关闭入口](<../../codex/codex-rs/core/src/thread_manager/shutdown.rs#L152-L170>)）。

#### 8.5.4 消息、任务唤醒与结果归属

V1 发送把输入交给目标线程的“开始或插入当前轮”入口，可选先中断目标；返回提交编号。V2 把消息编码为带作者和收件路径的 Agent 通信：普通消息只入邮箱，follow-up 带启动回合标志，并拒绝以根 Agent 为 follow-up 目标。工具侧确认投递成功后返回空成功输出，后续业务答案通过消息或终态通知交付（[V1 发送](<../../codex/codex-rs/core/src/tools/handlers/multi_agents/send_input.rs#L47-L136>)、[V2 投递与重载](<../../codex/codex-rs/core/src/agent/control/api.rs#L100-L178>)）。

邮箱接收与启动回合之间有明确调度边界。消息进入输入队列后，带启动标志的消息会尝试开轮；普通消息可供正在运行的回合消费。默认关闭的消息唤醒特性允许未被中断的根线程在适用协作模式下自动开轮，持久睡眠也提供唤醒条件。投递给已卸载的本地 Agent 时，普通消息可保留在运行树的内存邮箱；follow-up 与冷恢复后的消息会先按需加载目标（[接收与唤醒](<../../codex/codex-rs/core/src/session/handlers.rs#L81-L101>)、[空闲开轮判定](<../../codex/codex-rs/core/src/session/turn_input.rs#L741-L814>)、[卸载目标邮箱](<../../codex/codex-rs/core/src/agent/control.rs#L259-L313>)）。

V2 每次子回合完成或终止时捕获终态，再把可报告的完成/错误结果以只入队消息发给直接父线程；发起 follow-up 的线程另可收到完成活动项。该结果投递采取尽力发送，失败记录日志与指标。普通中断映射为 Interrupted，既不属于等待的最终态，也通常不生成父线程结果消息；安全复核连续拒绝造成的停止会另向父线程报告错误（[终态捕获](<../../codex/codex-rs/core/src/session/mod.rs#L2699-L2767>)、[父结果路由](<../../codex/codex-rs/core/src/agent/control/completion.rs#L25-L154>)、[状态判定](<../../codex/codex-rs/core/src/agent/status.rs#L6-L30>)）。

V1 另启状态订阅 watcher，首次观察到最终态后给父线程注入子任务通知；订阅对状态变化合并，绑定当前 runtime，后续重新加载需重建订阅（[完成 watcher](<../../codex/codex-rs/core/src/agent/control.rs#L441-L570>)、[订阅生命周期](<../../codex/codex-rs/core/src/agent/control/watch.rs#L14-L63>)）。

#### 8.5.5 等待契约

| 场景 | 等待对象与返回 | 超时及取消边界 |
|---|---|---|
| V1 指定目标 | 订阅目标状态；有目标已终态则立即返回，否则等首个终态，再合并当下已就绪者；返回状态映射，完成态携带最后答案 | 默认 30 秒，正值被夹到 10 秒至 1 小时；超时返回空映射和超时标记 |
| V2 输入等待 | 监听调用者邮箱或用户插入活动，保留消息供正常输入消费；返回活动说明与超时标记 | 默认 30 秒、最小 10 秒、最大 1 小时，可由有效配置调整；过小夹到最小，超过最大报参数错误 |

等待超时只结束等待调用，子线程继续按其任务状态运行。V2 等待可被用户新输入唤醒；同一工具名在两代里的参数、返回与等待对象均不同（[V1 等待主段](<../../codex/codex-rs/core/src/tools/handlers/multi_agents/wait.rs#L67-L239>)、[V2 等待主段](<../../codex/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs#L52-L171>)、[非消费活动订阅](<../../codex/codex-rs/core/src/thread_input.rs#L32-L63>)）。

#### 8.5.6 中断、关闭与资源回收

| 动作 | 本地行为 | 后续持续性 |
|---|---|---|
| V2 中断 | 要求目标为已知派生身份，拒绝根与自身；发送当前任务中断，已卸载/已停止目标按成功处理，该操作不会触发重载 | 保留身份与历史；返回中断前状态，后续任务仍可再次启动 |
| V1 显式关闭 | 先尝试标记目标父子边 Closed，再停止目标及内存树可达的运行后代；等待终止并释放线程、计数、驻留和邮箱 | rollout 保留；显式恢复可重开目标，开放后代边用于恢复遍历 |
| V2 驻留卸载 | 容量不足时按最近使用顺序尝试卸载空闲子 runtime；通过独占驻留锁排除发送和重复卸载 | 保留身份、环境绑定和未消费邮件，开放父子边继续存在 |
| 整树关闭 | 关闭新启动准入、取消共享运行树令牌、关闭树邮箱；所有共享该 runtime 的会话进入常规关闭路径 | 等待句柄统一结算已准入会话与清理；线程注册移除及存储交接由调用者完成 |

V1 关闭已加载目标时，边状态写入失败会记录警告并继续停止；已知但未加载目标的边写入失败则直接返回错误。级联停止只遍历内存可达后代，显式 Closed 标记施加在调用目标，后代的逐条边状态保持各自记录（[中断条件](<../../codex/codex-rs/core/src/agent/control/interrupt.rs#L14-L50>)、[关闭与释放](<../../codex/codex-rs/core/src/agent/control/legacy.rs#L7-L125>)）。

驻留卸载先 materialize 历史，再停止会话、保留队列邮件和有效配置/执行环境绑定，最后移除 runtime。候选需已空闲、没有活动回合、持久睡眠或待触发任务；容量驱动的扫描额外跳过尚未初始化的子线程。会话关闭会取消任务、终止统一执行进程、关闭代码模式与 MCP，并结算历史写入器（[驻留卸载与选择](<../../codex/codex-rs/core/src/agent/control/residency.rs#L35-L115>)、[空闲条件](<../../codex/codex-rs/core/src/agent/control/residency.rs#L229-L341>)、[会话资源关闭](<../../codex/codex-rs/core/src/session/handlers.rs#L310-L397>)）。

整树关闭等待的是所有已准入操作和会话离开共享生命周期，后台清理持有成员凭证至其结束；清理异常以有界报告记录，最多保留 64 条。等待 future 被丢弃后，已发出的关闭仍会继续（[运行树关闭与报告](<../../codex/codex-rs/core/src/agent/control/runtime.rs#L40-L186>)、[准入围栏与取消](<../../codex/codex-rs/core/src/agent/control/runtime.rs#L285-L313>)、[公开等待契约](<../../codex/codex-rs/core/src/thread_manager/shutdown.rs#L108-L170>)）。

#### 8.5.7 并发、权限与恢复边界

- **容量按代际分管。** V1 默认最多六个已注册子线程，默认派生深度一；完成任务后仍占身份名额，close 才释放。V2 默认总并发配置四个，减去根后为三个子执行名额，并以同一数值限制驻留子 runtime；空闲卸载后身份可继续保留，累计身份数可超过驻留容量。执行计数在回合 guard 释放时回收，容量不足的创建或新回合准入返回限制错误（[默认值](<../../codex/codex-rs/core/src/config/mod.rs#L263-L273>)、[版本容量换算](<../../codex/codex-rs/core/src/config/mod.rs#L1727-L1740>)、[执行名额](<../../codex/codex-rs/core/src/agent/control/execution.rs#L17-L88>)）。
- **控制调用与子任务并行分层。** 创建、消息、等待和中断等原生协作 handler 沿用非并行默认值，同一回合的这些控制调用进入独占段；V2 列表工具明确支持并行。创建成功后的不同线程各自运行模型/工具循环（[默认并行契约](<../../codex/codex-rs/tools/src/tool_executor.rs#L112-L138>)、[V2 列表声明](<../../codex/codex-rs/core/src/tools/handlers/multi_agents_v2/list_agents.rs#L8-L19>)）。
- **身份预留独立结算。** 任务路径由共享注册表预留，未提交预留在失败时释放；V2 驻留扫描允许保留已卸载身份，身份数与执行、驻留容量分别记账（[身份预留](<../../codex/codex-rs/core/src/agent/registry.rs#L99-L139>)、[V2 创建容量分流](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L650-L684>)）。
- **文件权限与协作寻址分开。** 角色及派生配置控制文件、网络与审批权限；V2 消息要求收发身份在同一控制器注册表中可知，支持路径寻址，根 follow-up 与自身中断另有禁止条件。这里的路径是协作身份，父子层级用于结果归属和恢复所有权；本地实现的消息接口也可面向已知同树成员（[目标解析](<../../codex/codex-rs/core/src/agent/control/target.rs#L13-L60>)、[消息身份检查](<../../codex/codex-rs/core/src/agent/control/api.rs#L100-L178>)）。
- **已消费消息与待投递邮件分层保存。** 通信进入模型历史时，保存为 AgentMessage 响应项并附启动标志元数据；此时可随 rollout 恢复。尚未消费的邮件保存在输入队列或运行树内存邮箱，卸载保留仍是同进程语义；进程终止后的待投递邮件重放属于未覆盖部分（[消息落历史](<../../codex/codex-rs/core/src/session/mod.rs#L4485-L4568>)、[内存邮箱](<../../codex/codex-rs/core/src/agent/control/mailbox.rs#L15-L79>)）。
- **开放关系驱动恢复。** 非临时线程在 AgentGraphStore 记录父子边；V1 显式恢复目标后按开放边广度优先恢复后代（[关系持久化](<../../codex/codex-rs/core/src/agent/control.rs#L639-L670>)、[V1 后代恢复](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L932-L1006>)）。
- **V2 身份先于 runtime 恢复。** 根恢复先登记开放后代身份和任务路径，runtime 由后续投递按需加载；列表只输出当前已加载线程，因而列表结果只覆盖驻留表面（[V2 身份恢复](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L110-L194>)、[列表过滤](<../../codex/codex-rs/core/src/agent/control.rs#L368-L438>)）。
- **V2 重新加载重查权限。** 父所有者路径要求父 runtime 存活、共享同一注册表，历史记录的父 ID 必须一致；沿当前父配置重读角色，并恢复保存的模型信息。保留环境权限发生变化时，本地执行器计算当前所有者权限与子权限的交集，远端执行器的变化直接拒绝；发送者驱动的重载另有保留已卸载权限的分支（[身份与配置恢复](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L235-L405>)、[环境权限重校验](<../../codex/codex-rs/core/src/agent/control/spawn.rs#L406-L528>)）。

#### 8.5.8 内部 delegate 与外部宿主边界

内部 delegate 由核心主动建立私有子会话，采用独立的 I/O 转发和取消令牌；入口硬性要求审批策略为 Never，并共享父运行树、执行环境与执行策略，动态工具初始为空，多 Agent 版本固定禁用。当前审查任务调用一次性 delegate 前还关闭网页搜索与两代协作特性（[delegate 启动](<../../codex/codex-rs/core/src/codex_delegate.rs#L48-L202>)、[审查调用方](<../../codex/codex-rs/core/src/tasks/review.rs#L98-L141>)）。

一次性 delegate 首条输入只允许空闲开轮，结束或中止事件经桥接返回调用方后自动发送 Shutdown，并取消子令牌。外部取消或消费通道关闭时，转发器请求 Interrupt 与 Shutdown，再给事件排空 500 毫秒；该时限作用于排空等待。此机制与第 8.4 节代码模式的嵌套工具 delegate 分属不同层（[一次性生命周期](<../../codex/codex-rs/core/src/codex_delegate.rs#L233-L339>)、[取消与排空](<../../codex/codex-rs/core/src/codex_delegate.rs#L342-L427>)）。

宿主可以注入 `AgentControl` 接管子身份、投递和生命周期；本节主链确认范围是本地控制器。宿主预留的子线程仍经过当前调用上下文、控制器身份和继承配置校验，但宿主后端的具体调度、回收与恢复需按实际实现调查。公开的本地空闲卸载接口会拒绝配置了宿主控制器工厂的 manager（[宿主创建边界](<../../codex/codex-rs/core/src/agent/host/spawn.rs#L100-L185>)、[本地卸载限制](<../../codex/codex-rs/core/src/thread_manager/shutdown.rs#L131-L149>)）。

本节未覆盖留言板独立协作协议、宿主自定义控制器实现、审批与多 Agent 并发的故障注入，也未验证真实模型使用两代工具的效果。Agent roles 的完整配置层级仍见[角色配置调查笔记](<../Agent角色/Codex-Agent角色配置调查笔记.md>)；留言板仅保留入口证据。

## 9. 设计取舍与已确认边界

- **注册与暴露分离**。隐藏工具仍可被内部或 Code Mode 调用，减少“为了内部使用而暴露给模型”的需要。
- **目录按 step 构建**。模型、feature、命名空间策略或 MCP 目录变化后，下一 step 的目录可以不同。
- **并行按工具声明**。默认不并行，只有明确声明可并行的工具才拿读锁；这避免把文件写入类工具混进并行批次。
- **顺序回注**。结果按调用顺序写入历史，保证同一轮工具调用的因果顺序稳定，即使实际完成顺序不同。
- **审批与沙箱分离**。审批解决“是否允许例外”，沙箱解决“实际权限”，两者都不因工具声明而自动放宽。
- **无固定迭代上限**。循环终止依赖模型行为、token 预算与压缩，而不是硬编码轮数。

## 未验证事项

- 未构建或运行 Codex，未观察真实模型请求中的工具 schema 大小、工具搜索命中率与并行批次形状。
- 未启动 MCP 服务器，未验证 `auto` 审批在真实注解缺失或矛盾时的实际提示。
- 未验证 Code Mode 在真实 JS 运行时中的嵌套调用、超时与取消传播。
- 未验证 app-server 客户端提供的动态工具在断线、重连与多客户端场景下的行为。
- 未验证各 Provider 对托管工具与 `tool_search` 的实际支持差异。
- 子 Agent 的真实并发、创建返回与工具结果发布之间的取消窗口、树关闭与历史写入故障，以及进程重启后的待投递邮件恢复未运行验证；留言板独立协议与宿主自定义 Agent 控制器尚未贯通。

## 关键源码索引

- `codex-rs/core/src/tools/spec_plan.rs`：目录构建、来源注册、暴露策略、工具搜索与 Code Mode 合成。
- `codex-rs/core/src/tools/registry.rs`：注册表、调度、hook、生命周期。
- `codex-rs/core/src/tools/router.rs`：模型响应项到 `ToolCall` 的解析。
- `codex-rs/core/src/tools/parallel.rs`：并行锁、取消与结果封装。
- `codex-rs/core/src/tools/approvals.rs`：审批路由、hook 与 Guardian。
- `codex-rs/core/src/tools/sandboxing.rs`：沙箱选择与审批要求。
- `codex-rs/core/src/mcp_tool_call.rs:2673-2704`：MCP 审批推断。
- `codex-rs/core/src/model_search.rs`：搜索提供方仲裁与所有者预留。
- `codex-rs/tools/src/tool_executor.rs:49-99`：暴露级别定义。
- `codex-rs/ext/extension-api/src/tool_policy.rs`：宿主工具策略。
- `codex-rs/core/src/stream_events_utils.rs:327-460`：输出项完成处理。
- `codex-rs/core/src/session/turn.rs:2779-2807`、`:2817-3310`、`:3665-3675`：采样循环与结果 drain。
- `codex-rs/config/src/mcp_types.rs:231-314`：MCP 服务器配置字段。
