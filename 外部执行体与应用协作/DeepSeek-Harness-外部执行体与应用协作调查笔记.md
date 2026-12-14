# DeepSeek Harness 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/deepseek-ai/deepseek-harness`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`（分支：`master`）
>
> 调查方式：静态源码阅读；按快照差异复核外部子代理与 ACP 路径，沿连接器、MCP OAuth、IM 和 Liveshare 核对入口与状态；未运行外部 Agent、真实 CLI 或协议往返
>
> 调查范围：外部子代理、ACP、MCP 与账号授权、hooks、外部进程和 SSH、第三方连接器、IM 托管会话与对外协作入口；模型渠道和本地子代理另记
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

DeepSeek Harness 是 DeepSeek AI 官方的 agent harness，一切能力都是 Cordis 插件。本仓库的对外协作以四条互相独立的主链呈现，均达到主链确认（静态证据）：

- **外部执行体委派（宿主 → 外部进程 Agent）**：宿主在 subagent 注册表下挂了四个外部后端，分别对接 ACP Agent、Claude Code、Codex 与另一套 DSH 进程。它们把对方当作一次性执行体：启动、通信、取消，最后回收最终文本。每次委派都立即返回激活句柄与子 Agent id，答案随后以父 Agent 完成通知的形式回传，实现在 `packages/subagent/subagent/src/{index,manager}.ts`。
- **反向控制表面（外部客户端 → 宿主 Agent）**：外部客户端经 JSON-RPC stdio 连上标准 ACP v1 服务器，就能驱动一个持久的宿主会话：创建或恢复会话、选择模型与思考等级、挂载 MCP server、提交与取消回合、接收语义更新，以及单独关闭会话。服务器实现位于 `packages/acp/acp`。
- **外部协议兼容层**：宿主用三层机制兼容外部协议。MCP 客户端桥把外部服务器提供的工具注册进宿主工具表，模型可见名为 `mcp__<serverName>__<rawName>`，断线后按代际重建；hooks 双桥在扩展点上按 Claude Code 与 Codex 的 hooks.json 契约调用外部命令；Claude Code mods 兼容层把 mod 形式的 hooks 模块当作普通 DSH 插件挂载。
- **远端执行世界**：POSIX SSH provider 家族用一条部署自管的 OpenSSH 连接，把文件系统、子进程、沙箱、终端、LSP 与 PTC 映射到同一台远端主机，而 Harness、模型传输与会话存储仍留在本机，实现在 `packages/ssh/*` 与 `docs/subsystems/ssh.md`。E2B 远程沙箱已经从仓库移除。

另有四条**对外协作面**（非 Agent 委派）：forge 读代码托管平台的变更请求、LiveShare 把单个会话共享给外部观看者、webhook 把已认证外部投递变成普通根会话、plugin-market 经市场索引分发插件包。它们都默认不装载，需要显式组合或 profile 选择。

账号型连接器、IM 机器人和外部 Agent 分属三条主链：账号让宿主 Agent 使用第三方服务，机器人把外部消息投递给宿主会话，外部 Agent 自己持有任务的推理与工具循环。

## 接入角色与系统边界

| 接入角色 | 本仓库对象 | 协议方向与执行位置 |
|---|---|---|
| 外部执行体 | 四个进程外 subagent provider 的子进程 | 宿主启动、观察、取消外部 Agent；工具循环在子进程，结果一次性回传 |
| 外部控制表面（反向） | ACP 服务器暴露的宿主 Agent 会话 | 外部客户端经 stdio JSON-RPC 驱动宿主工具循环 |
| 外部工具服务 | MCP server（stdio 或 streamable-http） | 宿主桥接其工具与资源；凭据与状态由 mcp-manager 管理 |
| 外部命令执行体 | Claude Code/Codex hooks.json 中的命令、Claude Code mod 的 hooks 模块 | 宿主在扩展点按协议调度，经 `ctx.shell` 沙箱执行 |
| 外部协作端 | forge 托管平台、LiveShare 观看端、webhook 投递方 | 宿主按 provider 契约读写；不改变 Agent 循环 |

- 进程内 `spawn`/`fork` provider 创建普通宿主 Agent（独立 preset、深度、可续会话全部支持），与外部执行体分属两侧：前者复用宿主 agent-loop 与 durable 会话，后者各自拥有进程与工具循环且**只执行一次**。
- SSH 把宿主工具的文件、进程及沙箱操作映射到远端执行域，Agent 循环仍由宿主持有。
- hooks 命令本身是宿主调度的一次性命令进程，没有自己的 Agent 工具循环，作为"外部工具链协议兼容"样本记录，不单列主链。

## 完整主链

**主链 A：subagent 外部委派**（六个后端共享激活契约，以外部 provider 为代表）：

```text
模型调用 tool-subagent 注册的 subagent 工具
  -> ctx.subagents.startActivation({ provider, request: { parent, prompt, cwd? }, signal, delivery })
  -> 服务按能力旗标校验请求字段（外部 provider 的 agentOptions/continuable 均为 false）
  -> prepareContinuable（本地）或 start（外部）分派到 provider
  -> provider 经 ctx.subprocess 组装 spawn spec：argv/cwd/擦除后的 env，启动子进程
  -> 协议握手：ACP initialize -> session/new（可挂 MCP）-> prompt
  -> 子进程运行自身工具循环，文本块回流累加最终文本
  -> stopReason 映射为 SubagentResult（永不 reject，diagnostic 上限 4KB）
  -> 工具立即返回激活句柄与 subagentId；结算后向父 Agent 投递完成通知
  -> 取消：dispose()/中断 -> 本地先结算（保留部分文本）-> 远端 cancel -> stdin EOF
     -> 树级 SIGTERM -> grace -> SIGKILL，waitForExit 证明整树静止
```

外部 provider 交回的只有最终文本，推理过程、工具事件与文件变化都不回流。本地 spawn/fork 子 Agent 走另一条路：它持有 durable 会话，结算之后仍能继续接收消息。后续追问由 `tool-subagent-control` 包的四个工具承载。`send_message` 续接已结算的会话，`interrupt_agent` 请求中断。`list_agents` 负责枚举子 Agent，`wait_agent` 负责等待结果。

**主链 B：ACP 服务器反向控制**：

```text
外部客户端（编辑器、脚本、或宿主自己的 subagent-acp provider）
  -> JSON-RPC stdio initialize（标准 ACP v1）
  -> session/new 或 session/load（恢复持久会话，可选 MCP server 与模型/思考等级）
  -> session/prompt -> 宿主 agent 进入 agent-loop 与工具循环
  -> 宿主 session/event 投影为语义更新（只发已提交文本与工具状态）
  -> turn/end 结算 stopReason 并返回
  -> session/cancel -> 结算为 cancelled
  -> 连接关闭 -> quiesce：逐会话 cancel -> 排水后代 -> dispose 全部 Agent
```

服务器只暴露标准 ACP v1 面：创建/恢复/列出/关闭会话、模型与思考等级、MCP 挂载、提交与取消。删除、fork、transcript 重放与附加目录不支持；创建会话时使用配置或请求监听器提供的默认模型；挂载文件系统服务时，工作目录先经该服务解析，再写入会话头（`packages/acp/acp/src/session.ts:120-128`）。

**主链 C：MCP 工具桥**：

```text
插件加载（mcp-client 实例，serverName 唯一性校验；状态由 mcp-manager 汇总）
  -> connection.ts：spawn stdio server 或连接 streamable-http，带 deadline 与 probe
  -> 两阶段换代同步：先取完整 tools/list 分页并构建定义（不动注册表）
     -> 再整代注册/注销，冲突回滚（全有或全无），generation 记录当前代
  -> 模型调用 mcp__<serverName>__<rawName>，执行器只把 rawName 发上 wire（tools/call）
  -> isError 结果转 throw -> ToolRuntime 产出 isError 结果
  -> 断线 -> 有界指数退避重连 -> 新代际重新同步；耗尽预算则注销工具并停止
  -> 资源面由 mcp-resources 暴露 list/read/template 三个共享工具
```

**主链 D：hooks 与 mods 兼容层**：

```text
profile 配置 hooks.json 来源（进程级一次性读取，configPath 单一来源）
  -> hook-protocol 解析 matcher 与 stdin/exit-code/stdout 编解码
  -> Claude Code / Codex 桥在宿主扩展点（pre/post tool、user prompt 等）匹配
  -> 经 ctx.shell 以沙箱执行外部命令，标准输入/输出按各自契约编码
  -> hook/invoked 与 hook/result 事件成对落盘，作为审计而非模型历史

Claude Code mod（defineMod({ name, version, root, userConfig, register })）
  -> 作为普通 DSH 插件行挂载，register 的 hooks 模块在注册期求值
  -> 不读 plugin.json/hooks.json；tier 一律按 user 处理，next.to 拒绝
  -> 宿主未触发的 hook 事件在 mod 加载时给出 warning；未实现的 $ 调用直接拒绝
```

## 1. 外部执行体：subagent 服务与后端

**服务契约**：一个委派契约、多种执行位置。`ctx.subagents` 持有子 Agent 树（祖先、运行时归属、通信），每个后端以配置名注册；委派工具每次只选一个 provider。能力旗标决定请求字段是否合法：外部后端的 `agentOptions`、`continuable`、`inheritsParentContext` 均为 false，因此模型选型与后续消息只对本地子 Agent 生效。

**激活语义**：所有后端都走 `startActivation`。本地 provider 只提供创建输入（`prepareContinuable()`），执行归服务；`delivery: 'caller'` 时可等待激活结果而不向父 Agent 注入消息，`delivery: 'parent'` 是模型工具使用的路径。回调收尾用 `dispose()`：启动 signal 在发布后不再拥有取消权，必须保留回执并按收据取消。

**外部 provider 四个加一个实验**：

| Provider | 外部对象 | 握手与结果 | 备注 |
|---|---|---|---|
| `acp` | 任意 ACP Agent | initialize → session/new → prompt；文本块累加 | 与本仓库 ACP 服务器互为镜像 |
| `claude-code` | Claude Code 真实 CLI | CLI 原生流式输出解析 | 需安装 CLI；目录配置经 working-directory 迁移 |
| `codex` | Codex app-server | app-server JSON-RPC | 一次性执行 |
| `dsh-sdk` | 另一个 harness 进程 | DSH 自有 JSON-RPC；要求目标二进制支持 `session/wait` | 可指向远端 harness |
| `oar`（实验） | OAR 运行时 | 由 `@botiverse/oar` 驱动的一次性执行 | `packages/experimental/subagent-oar` |

**进程与取消**：进程机制归 `dsh-subprocess` seam（spawn、环境擦除、受管范围 teardown），provider 只做协议与结果收口；诊断文本截断到 4096 字节。取消是"本地先结算、远端尽力"，随后按树级 SIGTERM → grace → SIGKILL 收尾，`waitForExit` 证明整树静止。

**深度与隔离**：委派深度由 delegation 配置与 `depth.ts` 管控；子 Agent 继承父的 permission roots（或钉死更严格档），启动时注入 delegation-scope 发布。委派策略固定、以 `source: 'delegation'` 写入子会话日志，可重放。

## 2. 反向控制：ACP 服务器

- **协议面**：标准 ACP v1，经 stdio JSON-RPC；stdout 只承载协议流量。实现文件 `packages/acp/acp/src/{codec,content,mcp,model-control,session,updates}.ts`。
- **会话生命周期**：创建、恢复、列出与独立关闭；持久化跨进程重启可用。每会话拥有自己的 Agent 与工具循环，关闭不依赖连接整体退出。
- **能力边界**：不支持删除、fork、transcript 重放与附加目录；不暴露 DSH 专有的呈现卡、plan、标题、todo、终端视图与 elicitation。需要这些内容的客户端应使用 Web/headless 面。
- **取消与静默**：`session/cancel` 结算为 cancelled；连接关闭触发 quiesce——逐会话 cancel、排水 continuable 后代、dispose 全部 Agent。

## 3. MCP：客户端桥、管理器与资源面

- **客户端桥**（`packages/mcp/mcp-client`）：每个插件实例对应一个 MCP 服务器。传输方式可选 stdio 子进程或 streamable-http。具备认证条件后，连接实例负责握手和首次工具同步；配置了 OAuth 但缺少有效授权的 HTTP 服务器可停在等待授权状态。源码按连接、换代、超时、探活、传输、凭据、状态与模板等职责分文件实现，工具同步逻辑集中在 `tools.ts`。
- **命名与冲突**：模型可见名 `mcp__<serverName>__<rawName>`，受长度与字符集约束并追加身份哈希；调用只发服务器原始名。同名工具冲突按整代回滚，不留半套注册。
- **重连**：断线后按有界指数退避重连，每代重新同步；消耗完预算则撤销该服务器全部工具并停止重试。
- **管理器**（`packages/mcp/mcp-manager`）：汇总各服务器状态与配置面，供设置界面与工具使用；凭据经 `credentials.ts` 走凭据 seam，不落明文配置。
- **资源面**（`packages/mcp/mcp-resources`）：向宿主注册三个共享工具，服务器按调用 Agent 的 scope 解析；结果携带文本与元数据，base64 blob 只附长度说明。
  - `list_mcp_resources`：列出服务器资源。
  - `list_mcp_resource_templates`：列出资源模板。
  - `read_mcp_resource`：读取资源内容。

## 4. hooks 双桥与 Claude Code mods 兼容层

- **协议共享**：Claude Code 桥与 Codex 桥共用同一个 `hook-protocol` 包。这一层提供 matcher 匹配引擎、标准输入/退出码/标准输出的编解码、多 hook 合并，以及 `hook/invoked` 与 `hook/result` 两个事件。两个桥在协议层之上各自实现自己的事件名与字段映射。
- **执行方式**：hook 命令经 `ctx.shell` 在沙箱内执行，继承当前会话的目录与策略；`detached.ts` 处理需要脱离主流程的命令。
- **配置来源**：`configPath` 是进程级一次性读取，没有 per-session 项目内 hooks.json 发现；这是已确认的边界。
- **代码位置**：三包位于 `packages/experimental/{hook-protocol,hooks-claude-code,hooks-codex}`，包名仍为 `@deepseek-ai/dsh-hook-protocol`、`dsh-hooks-claude-code`、`dsh-hooks-codex`。
- **mods 兼容层**（`packages/experimental/claude-code-mods`）：把 Claude Code mod 里的 hooks 模块包装成 `defineMod()` 规格，作为普通 DSH 插件行挂载。与 Claude Code 的差异集中在 `docs/subsystems/claude-code-mods.md`，主要几条是：
  - `plugin.json` 与 `hooks.json` 均不读取，插件信息来自 mod 定义本身；
  - tier 一律按 user 处理，`next.to` 请求直接拒绝；
  - 热重载与 `claude plugin` 系列命令没有对应实现；
  - 测试用 `createModTestKit` 搭建。

## 5. 执行边界：subprocess、PTY、沙箱与 PTC

- **subprocess seam**：宿主用同一套接口管理本机与远端主机上的子进程。`subprocess-local` 负责本机进程，`subprocess-ssh` 把同一接口搬到远端主机。Windows 下的进程树控制由 `win32-process` 承担。子进程输出保留一个尾部窗口，完整流另外落到 spill 文件，并给出该文件路径。
- **PTY**：终端能力由 `terminal` seam 与 `terminal-bash` 后端提供。模型可调用的工具放在 `packages/experimental/tool-terminal`。持久 shell 另由 `tool-bash-persistent` 与 `tool-pwsh-persistent` 承担，两者挂在同一个 PTY 之上。终端会话只存在于进程内存，不写入日志。
- **沙箱**：`sandbox` seam 定义策略，`sandbox-local` 按平台选择后端：Linux 的 bwrap 与 Landlock、macOS 的 Seatbelt、Windows 的 ACL 受限令牌。后端选择在运行时完成，选不出可用后端即拒绝执行（fail-closed）；`sandbox-ssh` 把同一套策略应用到远端主机。
- **PTC runtime**：`ptc-runtime` seam 定义运行时接口，Node 侧实现为 `ptc-runtime-node`。Python 实现放在 `packages/experimental/ptc-runtime-python`。工具呈现改造之后，实际执行由独立执行器插件驱动，细节见 Agent 工具笔记。
- **SSH 远端世界**：五个包把文件系统、子进程与沙箱能力桥接到一台远端主机。管理面 RPC 走 helper 的 exec 流，普通数据流走单独认证的转发 Unix socket；路径语义、可执行文件查找与语言服务器 URL 都指向远端主机，`processPathFromHostPath()` 在 SSH 下不可用；连接断开时结果记为未确认，不重连重放。分工如下：
  - `ssh`：自管 OpenSSH 连接，负责 helper 部署；
  - `ssh-helper-runtime`：内嵌 Node 与 PTC worker 的远端 helper；
  - `fs-ssh`、`subprocess-ssh`、`sandbox-ssh`：分别把文件系统、子进程与沙箱映射到远端。

## 6. 对外协作面

- **forge**（`packages/experimental/forge*`）：一组默认禁用的 capability seam，宿主经 `ctx.forge` 读取代码托管平台的变更请求（PR/MR）。这些能力伴随一个 worktree 服务与 `create_worktree` 工具，包家族按职责分工：
  - `forge-github`：GitHub 侧 provider；
  - `forge-session`：把变更请求绑定到会话，经 `ctx.forgeSession` 暴露给工具；
  - `client-ui-forge`：面板界面。
- **Liveshare**：外部查看者使用绑定身份的 Peer 跟随 Host 会话和执行获准操作。同一工作区的多个会话可共用链接；访问档位、工作区授权和插件方法决定读者能做什么。见[对话导出与分享](../对话导出与分享/DeepSeek-Harness-对话导出与分享调查笔记.md#liveshare发布访问与撤销)。
- **webhook**（`packages/experimental/webhook*`）：provider 适配器负责认证与 JSON 入库，程序化规则决定条件与外部调用，`ctx.webhookRuntime` 管回调生命周期与基于工作区的根会话创建；不保存投递或完成状态，delivery id 只记录不幂等去重。
- **plugin-market / plugin-inventory**：市场索引与已装插件清单，配合 `plugin_manager` 做安装与启停。
- **browser-use 与 computer-use**：`packages/browser-use-*`（Playwright/Chrome DevTools MCP/Stagehand native）与 `packages/computer-use-*`（Cua、Cua macOS、Cua driver MCP/native）构成实验性执行面，模型工具在 `packages/experimental/`。

### 账号连接器和管理表面

连接器账号可分 CLI 和 MCP 两种。以飞书为例，连接器注册受管 CLI、账号状态和 skill，CLI 软件到位后才把运行路径交给模型。登录状态和凭据由原 CLI 配置持有，与用户终端共用；插件页触发检查、浏览器连接、注销和取消。见 `packages/connector/feishu/src/index.ts:48-87` 与同包 `account.ts`。

以 Notion 为例，连接器向 MCP Manager 注册 HTTP 服务及 OAuth 凭据键，向插件页注册账号来源。MCP Manager 暴露连接、正在授权、需要重连等状态；回调和授权尝试由 Host 管理，授权结果保存在凭据域。退出登录时清理对应授权，取消以尝试 ID 为边界。连接后，远端方法经 MCP 客户端同步为模型可用的工具，使用该授权所对应的外部账号。见 `packages/connector/notion/src/index.ts:50-65`、`packages/mcp/mcp-manager/src/index.ts:318-374` 与 `packages/mcp/mcp-client/src/oauth.ts`。

连接器管理面由独立组合包提供。除聚合连接器入口，还能管理写在 profile 中的自定义 MCP 服务器。Host 在保存或删除行时协调配置、凭据与授权；连接器注册的专用账号入口仍保留。见 `packages/experimental/client-ui-connectors/src/index.ts:119-225,308-347`。

### IM 机器人和外部消息投递

IM 机器人是独立的平台应用身份，和飞书等用户账号型连接器分别保存凭据。平台 provider 注册后，已启用的机器人根据自身选项启动，变更选项或凭据会重启对应运行。每个来源分别设置聊天、发送者、可写绑定与可选派发会话；飞书和 QQ 有各自的机器人 provider。见 `packages/experimental/im-connector/src/index.ts:85-117,181-226,525-535`。

IM Host 经 Satori 接收消息，先按来源规则接纳，再持久化并分派；未被其他监听器处理且符合来源派发规则的消息进入对应宿主会话。交付意图单独持久化，恢复时以稳定消息 ID 查找是否已到达会话 inbox，再完成记录。发回 IM 的会话内容要求该会话或托管祖先对目标聊天室持有可写绑定；发送器用操作回执管理平台确认和未知结果。本次未联调平台送达、授权、断线恢复与取消。见 `packages/experimental/im/src/index.ts:118-175` 与同目录 `sessions.ts`、`send.ts:562-584`。

## 7. 设计取舍与已确认边界

- **一次性外部执行 vs 可续本地子 Agent**：外部 Agent 只回传最终文本、不接受后续消息，换取对任意 CLI/协议的兼容；需要多轮追问时只能用本地 spawn/fork。
- **激活模型取代前后台二选一**：委派不再区分"前台结果"与"后台 job"，统一返回激活句柄加完成通知，并保留 `delivery: 'caller'` 供程序化调用等待；代价是结果消费方必须处理异步通知。
- **协议兼容层用宿主沙箱执行外部命令**：hooks 与 mods 的命令受会话沙箱与审批约束，不复刻 Claude Code 的 managed settings 层级。
- **SSH 与沙箱分工**：远端文件效应由被选中的远端沙箱 provider 执行；连接丢失时如实报告未确认结果，不重连重放可能已执行的动作。
- **对外协作面默认关闭**：forge、liveshare、webhook、plugin-market 都需要显式组合或 profile 选择，避免默认暴露网络面。
- **委派能力边界**：仓库不含 E2B 远程沙箱包族，也没有独立的 `subagent-in-process-driver` 包。后台委派沿上述 activation 入口启动并通过通知交付结果，下列旧式参数与 jobs 收集做法均无实现：
  - `backgroundMode`
  - `enableRunInBackground`
  - `run_in_background`
  - 用 `job_output` 收集子 Agent 结果

## 8. 未验证事项

- 未运行任何外部 Agent、真实 CLI 或协议往返：ACP 握手、Codex app-server、CLI 流式解析、取消时序均为静态确认。
- MCP 端到端（stdio/streamable-http 连接、重连退避、换代冲突回滚、凭据解析）未实测。
- hooks 的 stdin/stdout 编解码与 detached 行为的实际语义未运行验证；mods 桥的兼容差异只读了文档表。
- SSH 家族的 helper 安装、转发 socket 认证与远端路径语义未运行验证。
- forge/liveshare/webhook 的安全裁决细节只读了子系统页与入口，未逐行核对实现。
- 终端 PTY 在 Windows（ConPTY）与远端 SSH 下的行为属于运行观察项。

## 9. 关键源码索引

- subagent：`packages/subagent/subagent/src/{index,manager,out-of-process,child-agent,descriptor,depth,activation,lifecycle}.ts`、`tool-subagent/src/{index,preset-selection}.ts`、`tool-subagent-control/src/*`
- 外部 provider：`packages/subagent/subagent-{acp,claude-code,codex,dsh-sdk}/src/index.ts`、`packages/experimental/subagent-oar/src/*`
- ACP 服务器：`packages/acp/acp/src/{index,session,updates,mcp,model-control,codec,content}.ts`
- MCP：`packages/mcp/mcp-client/src/{connection,generation,tools,transport,deadline,probe,credentials,status,templates}.ts`、`mcp-manager/src/*`、`mcp-resources/src/*`
- hooks：`packages/experimental/hook-protocol/src/{runner,merge,matcher,codec,events,detached}.ts`、`hooks-claude-code/src/index.ts`、`hooks-codex/src/index.ts`
- mods：`packages/experimental/claude-code-mods/src/{index,define-mod,engine,host-ops,surfaces,matcher,module}.ts`
- 执行边界：`packages/subprocess/subprocess/src/index.ts`、`subprocess-local/src/spawn.ts`、`packages/terminal/terminal/src/index.ts`、`terminal-bash/src/{index,session,sanitize}.ts`、`packages/sandbox/sandbox-local/src/*`
- SSH：`packages/ssh/ssh/src/index.ts`、`ssh-helper-runtime/src/*`、`fs-ssh/src/*`、`subprocess-ssh/src/*`、`sandbox-ssh/src/*`
- PTC：`packages/ptc-runtime/ptc-runtime/src/index.ts`、`ptc-runtime-node/src/index.ts`、`packages/experimental/ptc-runtime-python/src/index.ts`
- 对外协作：`packages/experimental/forge*/src/*`、`liveshare/src/host/fork-enforcement.ts`、`webhook/src/*`、`packages/boot/plugin-market/src/*`
- CLI/入口：`packages/boot/cmdline/src/index.ts`、`apps/cli/src/bin.ts`、`apps/cli/reference/README.md`
- 文档：`docs/subsystems/{subagent,ssh,mcp,approval,claude-code-mods,forge,liveshare,webhook}.md`

返回[已调查能力汇总](../已调查能力汇总/DeepSeek-Harness-已调查能力汇总.md#agent-运行时与外部协作)。
