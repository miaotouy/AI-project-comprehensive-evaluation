# LobeHub 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/lobehub/lobehub`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`512b68c92ff22836e3006eef583dbaffae6a1a02`（分支：`canary`）
>
> 调查方式：对照托管 External Agent 的派送、REST 准入、操作记录与回复回写；保留其余机制的旧快照源码证据
>
> 调查范围：当前快照覆盖托管 Agent 收件箱；设备执行体、第三方消息平台和恢复分支沿用下文标记的旧快照
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 托管 External Agent 的收件箱交付

外部平台自己运行的 Agent 可以用收件箱承接 LobeHub 回合。Agent 的 External Connections 页面列出待处理运行与收件箱密钥；有管理权限的用户可签发或吊销密钥。密钥作用域绑定特定 Agent，由 REST 中间件和收件箱服务共同检查。界面见 `src/features/AgentInbox/index.tsx:215-265`，签发由 `apps/server/src/routers/lambda/apiKey.ts` 处理。REST 入口见 `packages/openapi/src/routes/agent-inbox.route.ts`。

当异构分派选中 Inbox 交付，LobeHub 准备回复占位和流状态，把待处理输入挂到本次操作的 `metadata.externalInbox`。托管 Agent 在外部读取待处理操作，可经 REST 或 CLI 回复、报告正在处理或拒绝。该操作限定在当前 Agent 且仍在运行；回复时服务端用原运行身份追加 assistant 内容并结算操作，既有 Topic 继续接收结果。排队见 `apps/server/src/services/aiAgent/pipeline/heteroDispatch/inbox.ts:19-82`，读取与回复见 `apps/server/src/services/agentInbox/index.ts:180-331`。

设备型异构执行体由宿主接收运行请求；Inbox 交付由外部 Agent 自取，LobeHub 保有会话、操作记录及回复回写。通知槽的具体实现、真实部署下的并发领取和端到端结算留待验证。

> 证据范围：以上为当前快照的定向复核。下文其余章节基于 `67aaf17da1f43f0b5c851794b796a92d3258b86b`，源码定位以该旧快照为准。

## 结论摘要

LobeHub 在外部执行体、外部应用和外部控制/交互表面三种接入角色上都有实现，且三者从本快照起分属清晰的四层描述符目录：

- `主链确认`：宿主对三类外部执行体分别采用不同接入方式：
  - 本地执行体共 **14 种**，以本地 CLI 形式接入：Amp、Claude Code、CodeBuddy、Codex、Copilot、Cursor、Devin、Factory Droid、Grok Build、Kimi Code、OpenCode、Pi、Qoder、TRAE。
  - 另有 **4 种 runtime 传输**与上述 CLI 描述符并列注册，语义不同：claude-code-sdk、cursor-acp、droid-acp、deepseek-harness。
  - OpenClaw 与 Hermes 属远程任务类，经 gateway 接入，与本地 CLI 的 JSONL adapter 分属两条通道。
- `主链确认`：Connector/Composio 账号与动作权限；CLI Agent 驱动内置浏览器；Bot 平台层安装、回调与 CLI 管理。
- `主链确认`：Agent Share 把 Agent 以链接开放给已登录访客聊天。访客会话与创建者会话分离，拥有主题/回合/花费上限、工具授权、模型与错误信息可见性，以及创建者是否能查看访客会话等治理字段；本快照里分享治理从单一 `shareGate` 拆成 `shareChat` 路由族加运行期 gate。
- `入口确认`：Slack、Discord、Telegram、Feishu/Lark、LINE、QQ、iMessage、WeChat 等平台的安装、绑定、webhook/gateway 和 outbound 已存在；Telegram Guest Mode、Feishu 历史读取与 WeChat 语音解码已有专门入口，但逐平台完整往返仍未运行验证。

外部执行体的描述符集中定义在 `packages/types/src/agent/heterogeneousAgent.ts` 一个文件里，三类接入按顺序排成三段：本地 CLI 从 amp 排到 trae，本地 runtime 传输单独一条、只列 DeepSeek Harness，远程任务条目以 OpenClaw 和 Hermes 收尾，整段横跨 `:78-510`。

注册表与 adapter 实现在 `packages/heterogeneous-agents/src/registry.ts`。该包按职责把代码分成五类子目录：adapters 放各 runtime 的适配器，spawn 放进程与协议会话的启动逻辑，askUser 承接结构化提问，builtinMcp 提供宿主内建 MCP，codex 存放由 Codex app-server 协议生成的类型。描述符与 transport 适配层分属两层：本地执行体数量按描述符条目统计，传输名不计入。

## 接入角色与系统边界

| 角色 | 外部对象 | 宿主持有的状态 |
|---|---|---|
| 外部执行体 | 14 种本地执行体、OpenClaw、Hermes | operation、topic、working directory、原生 session id、进程/任务和事件投影 |
| 外部应用 | Connector、Composio 业务账号 | connection、credential、tool catalog、scope、permission |
| 外部控制/交互表面 | Bot 平台、Messenger、设备网关、内置浏览器 | bot binding、webhook secret、步骤/完成回调、installation、binder、线程/用户、device、browser operation |
| 外部控制/交互表面 | Agent Share 访客页 | share、visitor topic、senderId、operation stream、工具授权与配额 |

## 完整主链

```text
Connect Agent / 模型选择
  -> scanHost 扫描命令、版本与登录状态
  -> driver 依描述符组装参数、stdin、图片与工作目录
  -> spawn 本地 CLI，或经 claude-code-sdk / ACP stdio / codex app-server 建会话
  -> JSONL 或协议 stream 进入 AgentStreamPipeline
  -> adapter 归一为 AgentStreamEvent
  -> Chat store 持久化文本、reasoning、tool、todo、subagent、intervention
  -> 保存原生 sessionId 与 cwd，下一轮 resume
  -> UI cancel 终止进程树或平台任务
```

三类传输共用同一条归一管线，收尾语义各不相同。

Claude Code SDK 把子类差异压在构造参数上，运行期结束以传输关闭为准，因为一次 Query 可能报告多个 result；`ClaudeCodeSdkAdapter` 的两个开关是 `runtimeEndStrategy: 'on-transport-close'` 与 `signalBackgroundTaskCompletion: true`，见 `packages/heterogeneous-agents/src/adapters/claudeCodeSdk.ts`。

Copilot、Cursor、Devin、Droid、TRAE 与 DeepSeek Harness 六个 agent 共用一套 ACP 客户端，入口在 `spawn/acpAgentSession.ts` 与 acpStdioClient.ts：客户端声明协议版本为 1，收到 session/request_permission 时按 agent 各自的偏好层级从 options 数组中挑出一项，取消操作留 2000ms 宽限。Codex 另走 app-server 协议，其类型由 codex/protocol/generated.ts 按协议生成。

本地 CLI 的 JSONL adapter 只覆盖本地执行体；OpenClaw 与 Hermes 属于远程任务，由桌面主进程的 GatewayConnectionCtr.runHeteroTask 分发：它按 topic 与 task 启动进程，OpenClaw 经 `lh notify` 回传结果，Hermes 经标准输出与通知接口回流，任务表记录 PID 以支持终止；分发分支从 `apps/desktop/src/main/controllers/GatewayConnectionCtr.ts:518` 开始。Gateway 客户端协议抽在 packages/agent-gateway-client 包，含多路复用客户端、干预消息与终端回显镜像三个模块。

```text
Bot 平台（slack/discord/telegram/feishu/line/qq/imessage/wechat）
  -> lh bot connect 安装/绑定 Agent（微信走二维码登录）
  -> BotCallbackService 校验平台 webhook 或 QStash 队列回调
  -> 关键词触发或命令提交 Agent 运行（execAgent 队列模式）
  -> 步骤进度与完成结果回投平台
```

## 身份、协议与状态映射

本地 CLI 的原生 session id 和工作目录映射到 LobeHub operation/topic；远程任务另映射 task id、topic id、device 与 PID。两类执行体都有独立工具循环，LobeHub 负责适配与观察，原生工具执行仍留在执行体内部。

宿主能注入的能力集中在 `packages/heterogeneous-agents/src/` 下的三个文件：内建 MCP server 在 `builtinMcp/LobeBuiltinMcpServer.ts`，Claude Code `AskUserQuestion` 的本地 HTTP MCP 生产端在 `askUser/AskUserBridge.ts`，随轮附件处理在 `attachedFiles.ts`。

干预链路走 `AgentStreamEvent` 上的一对事件，`agent_intervention_request` 与 `agent_intervention_response`，由桥接层把外部 runtime 的结构化提问送到渲染层。

Connector 以个人、Workspace 或 Agent scope 保存持久连接；Messenger installation 绑定 LobeHub 用户与平台账号/线程；设备网关把服务端任务路由到具体桌面设备，并反向把 iMessage 等设备侧消息 API 在桌面上执行（`apps/desktop/src/main/services/imessageBridgeSrv.ts`、`controllers/ImessageBridgeCtr.ts`）；bot 平台绑定以 `lh bot` 命令族和平台回调管理。

## 执行、回流与控制语义

统一事件模型覆盖文本、推理、工具、待办、子 Agent、文件变化、额度、干预和终态。Claude Code/Qoder 可接收临时 MCP 配置；`browserMcpTools.ts` 把下列浏览器操作投给外部 Agent，使其能操作 LobeHub 内置浏览器（工具名带 `browser_` 前缀，如 `browser_navigate`）：

```text
navigate / snapshot / click / fill / press / scroll / screenshot / readPage
```

非 CLI 传输的权限语义分三类（Codex 的 app-server 属于 Codex 描述符内部的传输选择，在 runtime 适配器注册表中没有独立条目）：

| 传输 | 权限语义 | 超时兜底 |
|---|---|---|
| `claude-code-sdk` | 以 `permissionMode: 'bypassPermissions'` + `allowDangerouslySkipPermissions` 拉 SDK 会话，并用 `CLAUDE_SDK_DISALLOWED_TOOLS` 关掉部分内置工具（`spawn/claudeAgentSdkSession.ts:333-339`） | 空闲超时与任务状态机（`starting`/`running`/`monitoring`/`idle`/`stale`） |
| `codex-app-server` | 携带 `--dangerously-bypass-approvals-and-sandbox` 类标志 | 同上 |
| ACP 一族 | 由 `session/request_permission` 逐请求协商，按 agent 偏好层级自动选 option | 取消宽限 2000ms |

取消由本地进程树终止或 gateway task 终止到达真实执行体。桌面侧每个执行体都有独立 driver（`apps/desktop/src/main/modules/heterogeneousAgent/drivers/` 下 14 个文件），负责参数拼装与本地进程生命周期；另有 `claudeCodeAccounts.ts`、`codexQuota.ts`、`fileStorePort.ts` 处理账号、额度与文件句柄。

Agent Share 的运行由创建者账号承担模型调用；访客身份写入 topic 的 `senderId`，该对话流的所有者是访客。分享链路在本快照拆成路由与执行、运行期门禁、路由辅助三块，配额与工具可见性各自独立成模块。路由与执行集中在下列目录，按职能拆成 8 个子目录：

```text
apps/server/src/routers/lambda/shareChat/
  conversation  exec  gateway  guards  runControl  runScope  upload  procedures
```

运行期门禁在 `apps/server/src/services/agentRuntime/AgentRuntimeService/shareRunGate.ts`，路由辅助在 `routers/lambda/_helpers/shareVisitorTargetGuard.ts` 与 `agentShareFeatureGate.ts`。

访客配额由 `shareVisitorAbuseGuards.ts` 在创建 topic 与写入 turn 两个时机做原子预留：

| 预留时机 | 预留入口 |
|---|---|
| 创建 topic | `reserveShareVisitorTopicOrThrow`（`:83`）、`reserveShareVisitorTopic`（`:142`） |
| 写入 turn | `reserveShareVisitorTurnOrThrow`（`:178`）、`reserveShareVisitorTurn`（`:228`） |

工具可见性由 `shareToolManifest.ts` 与 `grants.ts` 限制，并在 builtin dispatch 再检查一次；访客沙箱不注入创建者 JWT。

分享数据按对象类型分别落到四张表，表定义都在 `packages/database/src/schemas/` 下：

```text
agentShare  fileShare  documentShare  goalShare
```

仓库另有 verify-share 工作流专门校验这条链路，定义在 `.github/workflows/verify-share.yml`。

产品面（桌面设置与对话界面）会显示已连接 Agent、工作目录和任务/操作视图，并提供干预、取消与 bot/Messenger 绑定入口。

CLI 侧 `lh` 命令族在本快照显著扩张。除 `lh bot`、设备与异构 Agent 外，新增子命令覆盖 Agent 与群组管理、产物与画布、知识库、记忆与召回、模型与 provider、消息与会话组织、文档、项目、技能、通知、检索、终端工具与验收流程，共 27 项：

```text
agent  agent-group  artifact  artifactCanvas  channel  doc  eval  kb  man  memory
message  model  notification  plugin  project  provider  read  recall  resourceUrl
search  session-group  skill  thread  topic  workspace  widget  acceptance/*
```

外部 CLI 输出的文本、工具调用和文件变化按事件流进入宿主会话，可触发文件写盘与浏览器操作，属于不可信输入面；其信任边界取决于各 runtime 的权限模型与宿主注入工具的审批，真实提权风险未做运行评估。

## 权限、凭据与治理边界

Connector 支持 OAuth2、bearer、API key 和自定义 header，凭据经 `KeyVaultsGateKeeper` 加密。工具权限为 `auto / needs_approval / disabled`；客户端只拿 manifest，服务端在调用时解密连接凭据。Composio 当前预置业务应用类型清单在 `packages/const/src/composio.ts`，未逐应用运行验证。

外部 CLI 的原生工具权限仍由各 runtime 承担；LobeHub 侧的能力限于观察、审批部分宿主注入工具和展示文件变化，各 CLI 的安全模型保持各自的实现。凭据刷新与失效流转机制本次未单独验证。

## 相邻类目交接

- 工具目录、调用与 Connector 权限细节见[Agent 工具笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)。
- 异构 Agent 产品定位、Messenger 与浏览器桥的边界见[独特功能笔记](../独特功能/LobeHub-独特功能调查笔记.md)。
- 宿主内建 `callSubAgent` 属 Agent 角色/工具，不计入本类目。

## 已确认边界与未验证事项

- 14 种本地执行体、4 种 runtime 传输与 2 种远程任务均为静态主链确认，未逐个安装运行；SDK、ACP 与 app-server 传输的真实兼容性未运行验证。
- Agent Share 的服务端访客隔离、配额预留与工具双门禁已静态确认；公开链接、登录跳转、并发配额、商业花费门与访客停止操作未做端到端验证。
- Messenger 逐平台签名、附件、线程映射、审批与完整回复往返未验证；bot 平台层的微信二维码登录、队列回调与逐平台消息格式未运行验证。
- 外部 CLI 进程退出后的会话恢复策略（重连、重放或接管）与断线语义未验证。
- Connector 目录列出的是可发现条目，各应用与动作的可用性需逐项确认。
- 浏览器 MCP 工具注册与转发已确认，真实登录态、页面安全提示和取消未运行验证。
- ACP 的权限偏好层级与 Claude Code 的 disallowed tools 集合只按源码核对，未在真实 CLI 上复现拒绝/放行行为。

## 关键源码索引

- `packages/types/src/agent/heterogeneousAgent.ts`（本地 CLI/runtime/远程任务三类描述符与目录清单）
- `packages/heterogeneous-agents/src/{registry.ts,config.ts,attachedFiles.ts}`
- `packages/heterogeneous-agents/src/scan/scanHost.ts`、`spawn/{spawnAgent.ts,agentStreamPipeline.ts}`
- `packages/heterogeneous-agents/src/spawn/{claudeAgentSdkSession.ts,acpAgentSession.ts,acpStdioClient.ts}`
- `packages/heterogeneous-agents/src/adapters/`（含 `claudeCodeSdk.ts`、`*Acp.ts`、`codexAppServer.ts`）
- `packages/heterogeneous-agents/src/{askUser/AskUserBridge.ts,builtinMcp/LobeBuiltinMcpServer.ts}`
- `packages/heterogeneous-agents/src/codex/{CodexThreadSession.ts,CodexAppServerClient.ts,protocol/generated.ts}`
- `packages/agent-gateway-client/src/`（gateway 客户端、干预与终端镜像）
- `apps/desktop/src/main/modules/heterogeneousAgent/`（14 个 driver、`browserMcpTools.ts`、账号与额度模块）
- `apps/desktop/src/main/controllers/GatewayConnectionCtr.ts`
- `src/store/chat/slices/agentRun/actions/transports/hetero/heterogeneousAgentExecutor.ts`
- `packages/database/src/schemas/{connector,agentShare,fileShare,documentShare,goalShare}.ts`
- `apps/server/src/routers/lambda/shareChat/`、`apps/server/src/services/agentRuntime/AgentRuntimeService/shareRunGate.ts`
- `apps/server/src/services/aiAgent/`（`shareVisitorAbuseGuards.ts`、`shareToolManifest.ts`、`grants.ts`、`sandbox.ts`、`subAgentDispatch.ts` 等）
- `packages/const/src/composio.ts`
- `apps/server/src/services/bot/{BotCallbackService.ts,execute.ts,inbound.ts,platforms/}`
- `apps/server/src/router-hono/agent/handlers/`（`messengerInstall`、`messengerWebhook`、`messengerOAuthCallback`、`platformWebhook`、`botCallback`、`gatewayStart`、`gatewayCron`、`gatewayCallback`、`execAgent`、`runStep`、`llmRelay`、`subAgentCallback`、`toolResult` 等）
- `apps/cli/src/commands/`（`bot*`、`connect*`、`device`、`hetero`、`agent*`、`artifact*`、`channel`、`kb`、`memory`、`recall`、`skill`、`workspace` 等）
- `apps/desktop/src/main/services/imessageBridgeSrv.ts`、`controllers/ImessageBridgeCtr.ts`

[LobeHub 已调查能力汇总](../已调查能力汇总/LobeHub-已调查能力汇总.md)
