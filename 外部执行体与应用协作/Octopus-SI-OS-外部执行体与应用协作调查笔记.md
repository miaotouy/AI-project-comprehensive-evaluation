# Octopus-SI-OS 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：对照架构、策略和客户端文档，静态追踪接口描述、进程启动、原生协议、制品交接和桌面事件绑定
>
> 调查范围：以原生 Codex app-server 为主，补看 Claude Code 桥接入口；Slack 等业务连接器、通用 MCP 与浏览器工具留给各自专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

**原生 Codex：主链确认，属于宿主控制本机外部执行体。** Octopus 启动托管的 Codex app-server，管理本地 run、输入准入、工具转派和审计；Codex 持有原生线程及回合，并推进模型与工具结果之间的循环。停止命令可到达指定的 Codex 回合，后续输入可按连续性记录续接。虽然注册表把它编入 Provider 类别，这条路径满足外部执行体准入的五项：具名程序和接口、进程与会话生命周期、双向控制及事件、run 与原生线程的映射、可定位的权限和审计边界。

**Claude Code：具名子进程适配入口确认。** 它接在 OpenCodex 桥后方，独立持有自己的 CLI 进程入口。已读源码展示请求重建和工具意图回传的适配方式；Claude 原生会话与 Octopus run 的持久映射、真实中断与恢复尚未走通，因此按狭义适配记录。Codex 主链的证据来自原生 app-server 路径。

下文中 `src/` 和 `opencodex-bridge/` 指 `registry/interface/world_provider_codex/packages/octopus-provider-codex/` 内的路径。

## 原生 Codex：从准入到回流

1. **发现并连接。** 原生接口的 life 描述指向 Rust 驱动，并声明可执行的托管 Codex 路径。桌面说明也区分了随应用分发的二进制与用户另外安装的 CLI。驱动读取自己的描述与账本；原生连接默认按需建立，启动本机 app-server 子进程后，使用标准输入输出交换逐行 JSON-RPC，先完成初始化，再以请求 ID 区分响应、服务端请求与通知。连接由 Octopus 驱动持有，驱动关闭时会清理子进程。见 `registry/interface/world_provider_codex/life.json:1-35`、`src/life/main_loop.rs:886-931` 和 `src/spawn.rs:145-246`。
2. **接收任务并绑定回合。** life 消费已送达接口的账本记录，按 run 建立控制代理；若同一 run 仍有未完成的请求，可持久化新输入并延后处理。分发前核验形成后的模型策略和可调用工具目录。驱动复用、恢复或创建原生线程，先把回合分发制品送交本地准入，再发 `turn/start`。只有拿到有效的原生回合 ID 和进行中状态，控制代理才发布活动目标。见 `src/life/main_loop.rs:654-711`、`src/life/dispatch_admission.rs:22-104`、`src/handler/driver_receive.rs:874-936`。
3. **执行并回流。** Codex 返回模型文本、规划、推理和工具相关事件；驱动按线程及回合关联事件，将动态工具请求转成 Octopus 侧的待处理项，由本地授权接口执行并回传结果。匹配的原生完成通知推进收尾：普通成功路径发布最终答复，失败或中断走各自的终态分支。驱动把流进度和终态制品交给宿主分别准入，桌面可从同一 run 看到投影。终态识别和分批交接见 `src/handler/drain_events.rs:519-619`、`src/life/emission_forwarding.rs:129-172`。

## 状态所有权、停止与恢复

| 层 | 持有的状态 |
| --- | --- |
| Octopus | 本地任务与 run、输入排队、活动控制目标、回流及准入记录。进程驱动里的复用键按 run 划分，独立于账户设置里的 ChatGPT workspace。 |
| Codex app-server | 原生 thread、turn 和原生会话历史。原生回合的运行状态由 app-server 通知，宿主再据此结算本地结果。 |
| 两侧映射 | 当前 run 的 provider 连续性制品及会话快照携带原生坐标和上下文代际；恢复时按接口、run、已声明的输出类型及上下文校验，避免把别的会话投进现有线程。 |

驱动先核对当前进程中的线程；冷连接时，有匹配的连续性证据可发 `thread/resume`，在允许新建的分支才发 `thread/start`。因此，重启恢复依赖持久制品与 Codex 原生历史的对应关系。遇到工具结果续接已留下分发记录、却缺少确切后继回合回执的情形，恢复分支拒绝再次启动后继回合，避免重复推进。见 `src/handler/session_continuity.rs:46-127`、`src/handler/driver.rs:178-379`、`src/handler/native_results.rs:647-672`。

桌面的 Stop 按当前接口和 run 提交控制请求，界面区分发送失败与等待确认。驱动的控制代理用原生 thread 和 turn 发 `turn/interrupt`；收到响应才形成已确认的停止结果。若已有工具副作用进入回收路径，确认结果会标记仍待收取确切结果，后续制品继续结算这部分状态。Stop 的作用范围是回合；驱动另有空闲断开和进程关闭路径。连接中途断开可进入错误与恢复分支；已读路径采用本机重建连接和证据校验，未发现附着到用户已有的远程 app-server 的入口。见 `app/src/components/chat/useChatWorkspace.ts:2922-2959`、`src/handler/turn_control.rs:810-863`、`src/handler/driver_turn.rs:118-133` 和 `src/config.rs:767-780`。

已完成的原生回合可从持久化证据恢复答复，即使外部工具结果较晚到达。驱动在重建原生回合时核对 rollout，答复展示校验区分普通消息和穿插的工具项，再由 Octopus 交付最终输出。仓库集成用例覆盖工具结果迟到后重启传输的路径；真实账号与原生进程恢复尚未实测。见 `src/handler/rollout_recovery.rs` 与 `src/answer_display.rs`。

## 回流能力与治理边界

| 场景 | 宿主处理与边界 |
| --- | --- |
| 文本、推理、工具及文件活动 | 适配器投影文本增量、推理摘要或文本、工具活动和文件变化通知。文件变化通知描述原生事件，文件动作本身仍取决于执行路径与授权。子 Agent 活动有协议事件投影；当前原生实例描述关闭 Codex 的多 Agent 开关。 |
| 审批与结构化提问 | 受支持的原生服务端请求可转成操作者审批、补充输入或结构化问答制品，等待对应答复；响应校验绑定请求身份及 checkpoint 证据，再按请求 ID 回写 app-server。未分类的回合中请求走拒绝路径。 |
| 工具和其他有副作用的动作 | 驱动先以形成后的工具目录校验调用，模型发出的请求按工具或接口动作转派；接口动作可以另行要求操作者审批。原生描述关闭 Codex 自带 shell、浏览器等入口，并指定只读沙箱和隔离工作目录。对于已授权的文件、命令或其他动作，治理归执行这些动作的 Octopus 接口。 |

文件和子 Agent 活动的事件投影见 `src/handler/item_outputs.rs:418-430`。工具目录核验和接口动作审批分别在动态调用的入口与转派环节，见 `src/handler/drain_events.rs:682-744` 和 `src/handler/drain_events.rs:963-1021`。

操作者的响应要先附上对应的准入证据，驱动才向 Codex 回写。账本记录宿主侧分发、结果及审批制品；Codex 自身的历史负责原生回合证据。审批证据与回写见 `src/handler/operator_requests.rs:294-374` 和 `src/handler/driver_resume.rs:602-751`。

原生隔离配置见 `registry/interface/world_provider_codex/interface.json:3060-3142`。上述约束落在动作入口；外部文本仍会进入上下文，针对其内容的独立防护效果尚未验证。

原生桌面配置将凭据指向机器上的 Codex 登录存储。受控的子进程 Home 有独立配置，其认证文件链接到声明的存储；登录包处理令牌刷新与写回。桌面指南说明，默认共享机器上的个人 ChatGPT 登录，切换 ChatGPT workspace 会影响共用该存储的 Codex CLI；可以通过独立的 Codex Home 分开。当前源码路径按接口管理运行时凭据，未见每个 run 分发一套独立用户令牌。见 `src/life/auth_and_policy.rs:112-165`、`src/config.rs:1176-1218`、`registry/interface/world_provider_codex/packages/octopus-codex-login/src/auth/manager.rs:710-784` 和 `docs/getting-started.md:275-305`。

桌面的 Account 设置可读账户状态、邮箱和 ChatGPT workspace，聊天有 Stop 和 Resume 控制；子进程工作目录由驱动配置。所查设置与聊天入口未找到每回合展示原生进程位置、实际工作目录或接管现有 Codex CLI 会话的入口。账户连接状态与 app-server 子进程是否正在运行是两个层次。见 `app/src/components/settings/AccountSettingsSection.tsx:14-75` 和 `app/src/components/chat/useChatWorkspace.ts:2922-3008`。

### 远程 Home 的只读观察

Watcher 为远程 Home 提供独立的访问配置。桌面用远程投影查询读取任务和账本，订阅变动事件更新视图，断线后重连。它扩展了观察范围；进程控制仍由前述本机 Provider 路径承担。见 `app/electron/watchProjection.cjs` 的 `createWatchProjectionStore`；服务端路由见 `app/electron/watchStreamer.cjs`。

## Claude Code：桥接入口的证据边界

Claude Code 以独立接口登记，描述指定 OpenCodex 的 CLI 适配器，life 声明可调用本机 `claude`。应用描述指向该机器上已经登录的 Claude Code，登录入口与原生 Codex 的共享 ChatGPT 存储分开。见 `registry/interface/world_provider_claude_cli/application.json:2-11`、`registry/interface/world_provider_claude_cli/interface.json:3067-3079` 和 `registry/interface/world_provider_claude_cli/life.json`。

桥接入口把请求重建为 Claude 对话输入，准备临时提示与可选的受限工具桥，再将 CLI 参数构造、子进程运行和输出采集委托给 OpenCodex 依赖组件。提示将工具桥定位为意图收集端，工具执行交给宿主。这段证据覆盖桥接入口与请求组织，实际 CLI 参数效果和会话接管仍待单独调查。见 `opencodex-bridge/src/claude-cli.ts:17-64`。

## 相邻类目与未验证事项

从 LLM 渠道看，模型选择、账户和配额在 Provider 接口汇合；本专题从接口启动并控制独立 app-server 处开始。从 Agent 工具与角色看，已授权目录和实际副作用归 Octopus 的运行策略，原生线程归 Codex；Octopus 自己创建的子 run 属于宿主编排。桌面与终端的连续性可从同一 run 的制品继续调查，本文只追踪桌面控制到原生回合的路径。Slack 有独立连接器描述，本次未追踪它的安装、身份绑定与消息路由。

本次为静态调查。真实账号刷新、平台进程权限、停止延迟、工具在途时的效果结算，以及重启后不同版本 CLI 的会话兼容，均待目标环境验证。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 入口 | 复查内容 |
| --- | --- |
| `registry/interface/world_provider_codex/interface.json` 的 `residual_ambient` | 托管 app-server、凭据边界、原生特性与目录配置 |
| `src/life/main_loop.rs` 的 `connect_declared_interface_driver` | 接口 life 与原生／桥接运输的选择 |
| `src/handler/driver_receive.rs:874-936` | 分发、原生回合应答、控制目标与事件消费的衔接 |
| `src/handler/turn_control.rs` 的 `apply_control_to_target` | 活动回合的控制命令与原生确认 |
