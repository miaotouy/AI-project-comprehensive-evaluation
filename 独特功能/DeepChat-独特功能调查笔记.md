# DeepChat 独特功能调查笔记

> 调查对象：`https://github.com/ThinkInAIXYZ/deepchat`
>
> 调查更新日期：2026-11-04
>
> 代码快照：`3db91f876ad903b17215da94cd1a4a6398823dad`（分支：`dev`）
>
> 调查方式：只读源码梳理；结合根 README 功能声明、CHANGELOG 近期条目与 `src/main/` 各子系统入口核对；覆盖 Tape 执行日志/契约谱系、设备双向同步、判定模型、DeepSeek 原生搜索接线与 CLI 本地控制平面；未修改 DeepChat 仓库
>
> 调查范围：CLI 本地控制平面、Tape 执行日志与执行契约谱系、设备双向同步（Cloudflare Tunnel）、判定模型（System One）、DeepSeek 原生 web 搜索、IM 远程控制、Ollama 管理、DeepLink、Skill 跨工具迁移，以及 Codex 用户包与 workspace skills；明确排除普通 Chat 底座与已被现有类目完整覆盖的机制
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 原生执行事实与相邻能力

> 证据：2026-12-11 静态复核 `d19a16a68c795759e8c915503816473b09a76ba4`（分支：`dev`）。本节覆盖以下主链与边界。原能力卡覆盖面较广，Tape 检查器、CLI、设备同步、远程控制和判定模型的其余结论保留旧快照。

- **执行事实来源**：旧能力卡中的 Tape 承担执行事实与回放；内置 Agent 现行路径由原生 Timeline 驱动，再投影至桌面消息库。旧历史兼容与新提交链的职责分开，见 [Chat 概览](../Chat/DeepChat-Chat调查笔记.md) 和 `src/main/agent/dim/sessionConnection.ts:244-265`。
- **备份与工具接入**：WebDAV 增加了云备份目的地，设备双向同步仍由独立链路处理。Perplexity 搜索与 Yir 媒体生成可从 MCP 预设接入，其执行依赖外部服务。这些入口分别归会话数据和 Agent 工具范畴（`src/main/sync/cloudStorageService.ts`、`src/main/mcp/settings.ts:421-447`）。
- **终端与后台**：会话侧栏 PTY 面向用户手动操作，与既有 CLI 控制平面职责分开；定时任务可将一次运行交给现有空闲会话。入口见 `src/main/terminal/sessionTerminalService.ts`、`src/main/scheduler/runSessionStarter.ts`。

## 结论摘要

DeepChat 的十一个候选里，九项达到“主链确认”（静态证据），一项归并已有类目，一项为声明不符：

| 候选 | 状态 | 依据 |
|---|---|---|
| IM 远程控制 | 主链确认 | `src/main/remote/` 完整子系统，5 个 IM 渠道 + 会话绑定 + 命令路由 + 投递服务，见能力卡 1 |
| Tape & Trace | 主链确认 | `src/main/tape/` 分层子系统 + TraceDialog/Tape Trace Inspector 界面 + tape 工具，含执行日志（execution journal）与执行/任务契约（execution/task contract）谱系，见能力卡 2 |
| Skill 跨工具迁移 | 主链确认 | `src/main/skill/sync/adapters/` 11+ 工具适配器 + 格式转换器 + 独立扫描 worker，见能力卡 3 |
| 搜索助手（web 搜索） | 主链确认（web 搜索链）/ 声明不符（"自定义搜索助手模型"） | bocha/brave/deepResearch 内存 MCP + YoBrowser 浏览工具 + DeepSeek 原生 web 搜索（`deepseek-v4-flash`，已接线）；README 声称的可配置自定义搜索引擎 UI 本次仍未找到消费方，见能力卡 4 |
| Ollama 管理 | 主链确认 | OllamaManager + 专用设置页（下载/刷新/运行模型），见能力卡 5 |
| DeepLink | 主链确认 | `deepchat://` 协议三命令（start / mcp / provider），见能力卡 6 |
| CLI 本地控制平面 | 主链确认 | `src/main/cli/` 完整子系统：本地 HTTP RPC + token 鉴权 + 命令面（agent runs/MCP/skill/provider/settings/媒体/OCR）+ launcher 安装与审批 + 作为工具的 `deepchat` CLI，见能力卡 7 |
| Codex 用户包与 workspace skills | 主链确认 | `.codex-plugin/plugin.json` 安装/审查/发布链 + 项目五类 skills 目录即时发现，见能力卡 8 |
| 设备双向同步 | 主链确认 | `src/main/sync/{host,peer,replica}` 主机/对端/副本三层 + Cloudflare Tunnel 连接器 + LWW 合并与墓碑，见能力卡 9 |
| 判定模型（System One） | 主链确认 | `src/shared/jevProtocol.ts` 判题协议 + 工具权限复核与工具结果裁剪两条消费链，见能力卡 10 |
| ACP 作为模型 | 归并已有类目 | 已在 Agent 角色笔记 §3 与 LLM 渠道笔记 §2 主链确认，见“已归并”节 |

结论：README 的 "Why Choose DeepChat" 清单与代码基本一致；"Remote-Ready Workflows"、"Tape.systems Philosophy"、"Skills That Travel"、"Integrated Ollama with comprehensive management"、"Rich DeepLink Support" 均有可走通的主链；CLI 本地控制平面为"多表面连续性"标签再添一个终端表面（能力卡 7）。设备同步与判定模型是本次新增的两项独特能力：前者把会话/定义/记忆做成跨设备可合并单元，后者让模型在权限与裁剪两处对“工具该不该放行、结果该不该保留”做二次判断。README 中"配置一个搜索助手模型连接任意搜索源"的表述与当前可执行路径不符（见能力卡 4 边界）。

## 介绍声明与候选盘点

README 主要特色（`README.md:76-84`、`:91-128`）：Local-First Agent、Tape.systems 哲学、Skills That Travel（跨工具迁移）、Native ACP Integration、Strong MCP、Remote-Ready Workflows、统一多模型管理（含 Ollama 管理）、DeepLink、安全与隐私。CHANGELOG 近期条目密集出现 remote control（Telegram/Feishu/Weixin/Discord/QQBot/WeChat iLink）、`/agent` 远程命令、Tape view manifest/replay lineage、session tape memory、Feishu plugin 设置面，与代码目录吻合。

## 已确认的独特能力

### 能力卡 1：IM 远程控制（多表面连续性）

**用户目标**：离开桌面后通过聊天软件继续控制 DeepChat 会话——这是普通 Chat 客户端无法提供的"远程驾驶"面，且与 AstrBot 的"机器人入站"方向相反（DeepChat 是桌面客户端被 IM 遥控）。

**入口与触发者**：设置中的 Remote 页面（`src/renderer/settings/components/RemoteSettings.vue`），五个渠道分 tab：Telegram、Feishu/Lark、QQBot、Discord、WeChat iLink。触发者始终是 IM 平台的外部消息/回调事件。

**事实对象**：远程端点绑定对象以渠道私有聊天或群标识作为 endpoint，绑定到一个 DeepChat session；PairCode 授权有效期为 10 分钟，失败上限为 5（`src/main/remote/types.ts:33-37`）。

**完整主链**（静态走通）：

```text
IM 入站（telegramPoller / discordGatewaySession / feishuClient / qqbotGatewaySession / weixinIlinkClient）
  -> RemoteCommandRouter.handleMessage（conversation/commandRouter.ts:66）
      -> authGuard.ensureAuthorized（pair code / 白名单）
      -> /start /help /pair /new /sessions /use /stop /open /pending /model /status /agent
  -> RemoteConversationRunner（runner.ts:441-799）
      -> ensureBoundSession / sendInput -> 会话执行（复用桌面 session runtime）
      -> stop / open（桌面开窗）/ getPendingInteraction + respondToPendingInteraction（答复 question/权限）
  -> conversation/blockRenderer.ts 把 assistant blocks 渲染为文本（含 trace/draft/final 形态）
  -> RemoteDelivery（delivery/service.ts）按渠道出站（Telegram 轮询发送、Feishu 卡片等）
```

**持续性**：绑定关系持久化在 `remote/binding/store.ts`（settings store）；运行时（poller/gateway 会话）在 `runtime/manager.ts` 管理，启动重建。Feishu 渠道另有 `plugins/feishu/` 插件（隔离设置面、MCP 预设、流式卡片投递，CHANGELOG 与 `plugins/feishu/` 目录一致）。

**主动性**：远程侧可用 `/stop` 中止生成、用 `/pending` 查看并答复挂起交互、用 `/open` 把会话带到桌面。定时任务（CronJobs）支持 remote delivery 目标（`CronJobsSettings.vue` 的 `remoteDelivery` 配置），计划任务结果可投递到已绑定 IM 端点，远端不是只读终端。

**外部依赖与执行域**：所有执行仍在本机 DeepChat 主进程；渠道凭证（bot token / app secret）存于本地 settings；Feishu/Weixin 需要各自的平台应用注册，属于外部服务依赖。

**独特性判断**：与 AstrBot 的“IM 机器人平台”不同，DeepChat 的远程控制是把现有桌面会话（含 pending interaction、权限审批、模型切换）投影到 IM，桌面与远端共享同一会话事实源；与 VCPChat 的 VCPDesktop 推送是“出站投影”，这里默认是“入站控制 + 出站投递”双工。属于“多表面连续性”标签的稀有能力。

**证据强度**：全部静态源码确认；未运行真实 IM 平台回调（未验证事项见文末）。

### 能力卡 2：Tape & Trace（执行轨迹审计与回放）

**用户目标**：长任务可恢复、可审计、可回放的工作历史。README 称之为 Tape.systems 哲学（`README.md:139-141`）。

**事实对象**：Tape 是一个结构化记录系统，核心对象是 Tape entry（用户消息、工具调用、provider attempt 等事实）与 view manifest（一次请求的“视图快照”）。模块采用完整 DDD 分层，领域层、应用层和 SQLite 基础设施层分别位于 `src/main/tape/domain/`、`application/` 和 `infrastructure/sqlite/`，包含记录、事实、回放、视图、召回和生命周期等服务。

**执行日志与契约谱系**（静态确认）：

- **严格执行日志**：一次 run 的边界与工具分派由四类事件记录，事件字面量如下：

  - `execution/run_started`：run 开始
  - `execution/dispatch_committed`：工具分派提交
  - `execution/tool_outcome`：工具结果
  - `execution/run_terminal`：run 终止

  日志事件带 provenance key、canonical JSON 比对和协议版本；服务启动时按日志行分类恢复，crash 场景能识别出没有收口记录的 run。事件定义在 `tape/domain/executionJournal.ts`，日志分类与恢复逻辑在 `application/executionJournalService.ts`。
- **执行契约**：每次请求按工具、工作区和调用深度冻结一组 ceilings，上限为契约 64 KiB、工具 256 个、subagent 深度 1，工具服务在分派前逐项校验。冻结结果以绑定 id 写入 assistant block 的 `executionContractBinding` 字段。写入位置在 `src/main/tool/index.ts:885-1065`，字段定义见 `src/shared/chat.d.ts:191`。工具执行结果与 provider 重放数据（`providerReplayJson`，见能力卡 4）都由这份日志约束。契约定义见 `tape/domain/executionContract.ts`。
- **任务契约与评估**：任务契约与评估服务分处领域层和应用层。delegation 子任务在冻结时继承父契约，冻结动作记为 `contract/task_frozen` 事件；子任务完成后再由 `contract/evaluated` 事件承接评估。补偿或压缩造成的顺序位移同样会写入 order 类型的消息替换事实，相关实现见 `tape/application/transcript.ts`。

**完整主链**（静态走通）：

```text
消息结算（transcript.ts 完成/错误路径，同步写 Tape facts）
  -> TapeFactService.appendToolFact / factPersistence.appendMessageRecordToTape
  -> SessionTape（入口，sessionTape.ts:118）
  -> 视图：view manifest（确定性 hash + lineage，viewReplayService.ts:50 的 provenance key；
     provider 侧视图清单由 application/providerViewManifest.ts 与 ports/capabilities.ts 承载）
  -> 用户入口：消息菜单 -> TraceDialog.vue（request / view / entries / budget 四 tab，
     展示 requestSeq、provider/model、endpoint、headers/body、manifest 完整性、
     包含/排除条目、token 预算）
  -> 模型入口：tape_search / tape_context 工具（agentTapeTools.ts:10 定义 server 名，
     处理器在 :177；支持 linked scopes = 已 finalize 的直接子 Agent tape）
  -> 跨会话召回：tapeSearchProjectionStore（FTS 投影）+ recallService
```

**持续性**：Tape entries 与 view manifests 落 SQLite；重启后可审计回放。subagent 有显式 tape lineage（`lineageService.ts:293` 的 `TapeLineageService`），README 与 CHANGELOG 的 "replay lineage" 描述一致。

**边界**：本次未验证 Tape 与 compaction（压缩后 entry 保留策略）的交互、FTS 投影的更新时序；Tape view 的确定性 hash 具体算法未逐行核对；execution journal 的崩溃恢复分类（`classifyExecutionJournalRows`）有专项测试（`test/main/tape/executionJournalCrash.test.ts`），但未在本机运行。

**独特性判断**：这是把“请求轨迹 + 会话事实 + 审计视图”做成持久化对象的执行观测能力，区别于 Open WebUI 的对话回放和 Hermes Agent 的批量轨迹生成。标签：执行轨迹审计与回放。

### 能力卡 3：Skill 跨工具迁移（自进化 Skill 生态的传输面）

**用户目标**：把 Skill 在 Claude Code / Codex / Cursor / Windsurf / GitHub Copilot / OpenCode / Goose / Kilo Code / Kiro / Antigravity / Agents 等工具之间迁移，复用领域技能。

**完整主链**（静态走通）：

```text
设置入口 Settings -> Skills（README.md:151-155；renderer/settings）
  -> 安装：文件夹 / ZIP / URL / 拖放（SkillService，skill/index.ts）
  -> 导入/导出：sync/formatConverter.ts 做格式归一；adapters/ 下 11+ 个工具适配器
     （claudeCode / codex / cursor / windsurf / copilot / openCode / goose /
      kiloCode / kiro / antigravity / agents）
  -> 外部发现：sync/toolScanner.ts 扫描各工具 Skill 目录，扫描任务跑在独立 worker
     （scanWorker.ts + scanWorkerEntry.ts），结果由 sync/discoveries.ts 与持久化
     ScanCache、已有 Skill 名比对，只产出新增项
  -> 会话级激活：activeSkillNames 进入工具目录（Agent 工具笔记 §1）
  -> 执行：skill_run 工具（Agent 工具笔记 §6）
```

**边界**：适配器的双向性（导入 vs 导出）未逐一核对；格式转换的兼容面（如 Claude Code 的 SKILL.md frontmatter 变体）未运行验证；worker 扫描在超大 Skill 目录下的超时与取消行为未验证。外部发现走独立 worker，先与 ScanCache 比对再产出新增项，`skillExecutionService.ts` 按同一发现结果装配执行入口。

**独特性判断**：跨工具 Skill 格式迁移是独特产品面（"Skills That Travel"），与 Hermes Agent 的"从经验生成 Skill"（自进化）是同一生态的两个方向：前者是迁移，后者是生成。标签：自进化 Skill 的传输子面。

### 能力卡 4：搜索助手（web 搜索链 + 深度研究）

**用户目标**：让模型自主联网搜索，并高亮信息来源。README 声明三块：内置搜索 API（BoSearch/Brave）、模拟浏览器读取搜索引擎，以及“配置搜索助手模型连接任意搜索源”（`README.md:115-118`）。

**完整主链**（静态走通，web 搜索部分）：

```text
内置内存 MCP 服务器（mcp/settings.ts:123-150，DEFAULT_ENABLED 由会话装配）
  -> bochaSearchServer（bocha_web_search）/ braveSearchServer（brave_web_search）
  -> deepResearchServer（start_deep_research -> execute_single_web_search ->
     request_research_data -> submit_reflection_results -> generate_final_answer，
     反思式增量迭代，基于 deep-research-mcp 改 Bocha 与内容提取）
  -> 浏览器面：YoBrowser 工具（tool 目录 server 名 "yobrowser"，
     desktop/browser/YoBrowserPresenter.ts），模拟真人浏览搜索引擎
  -> 结果投影：assistant block type: 'search'（dispatch.ts:794，
     含 engine/provider 归属与 favicon 页面），渲染层按来源高亮
  -> 自有会话搜索（conversationSearchServer，FTS5）：归并已有类目
     （会话与消息管理笔记 §2/§5.3，Chat UI 笔记 §2）
```

**DeepSeek 原生 web 搜索（#2093，已接线）**：

```text
Composer 搜索开关（isSearchAvailable/isSearchEnabled/toggleSearch，
  useComposerSubmit.ts:287-363，依赖 provider capability supportsSearch &&
  searchExecution === 'provider'）
  -> SendMessageInput.search=true（src/shared/types/agent-interface.d.ts:850）进入请求
  -> deepseekResponsesAdapter.ts 判定（仅 deepseek provider + deepseek-v4-flash +
     官方 api.deepseek.com endpoint 才启用）
  -> OpenAI Responses 请求带 deepseek_provider_web_search 工具，
     include.rawChunks 收集 raw/source 流部件
  -> streamAdapter.ts:111-200 投影为 providerSearch/providerUrlSource 事件
     （http/https 白名单、去重、上限 100 来源）
  -> type:'search' block -> MessageBlockSearch.vue 渲染（消息渲染器笔记 §1/§2）
  -> 搜索调用以 provider_replay 信封随消息块持久化
     （clientMessageProjection.ts 向 renderer 剥离该字段，1 MiB 上限），
     下一轮经 mapReplay 重建为模型上下文
```

**声明不符项**：README 中“配置一个搜索助手模型连接各种搜索源（内网、无 API 引擎、垂直搜索引擎）”对应 i18n 键 `searchEngineName/searchEngineUrl`（`src/types/i18n.d.ts:2182-2186`），但 `src/` 内的 .ts/.tsx/.vue 仍无消费方。因此判定为“遗留声明/未接线配置”，当前可执行路径以 Bocha/Brave/DeepResearch、YoBrowser 和 DeepSeek 原生搜索为准。

### 能力卡 5：Ollama 管理

**用户目标**：不离开 DeepChat 完成本地模型下载、部署、运行管理（README：`README.md:105-107`）。

**完整主链**（静态走通）：

```text
OllamaProviderSettingsDetail.vue（apiType==='ollama' 时嵌入 ModelProviderSettings）
  -> ollamaStore（pull / refresh / runningModels 状态）
  -> ProviderService 路由 -> OllamaManager（provider/managers/ollamaManager.ts:12-81）
      -> OllamaProvider（ollama SDK：listModels / listRunningModels / showModelInfo / pullModel）
  -> pull 进度经 providers.ollama.pull.progress 事件回渲染层（:68-79）
```

**边界**：下载进度事件、并发 pull、Ollama 服务未运行时的 UI 行为未运行验证；模型拉取入口返回 boolean，但进度另走事件通道。

### 能力卡 6：DeepLink

**用户目标**：通过 deepchat:// 协议从外部应用发起会话、一键安装 MCP 服务、导入 Provider。

**完整主链**（静态走通）：

```text
app.setAsDefaultProtocolClient('deepchat')（deeplink/index.ts:66-83）
  -> DeeplinkService.handleDeepLink（:108-153）：deepchat://start | mcp/install | provider/install
  -> start：msg（净化）/ model / agent 参数开新会话（:155-211）
  -> mcp/install：JSON 配置解析、env 校验，MCP 未就绪时挂起待启动后处理（:212-357）
  -> provider/install：payload 校验 + 预览 + 写入（:358-510）
  -> 安全：粘贴内容危险模式扫描（script/iframe/javascript:/on*=，:666-693，
     生成式输出笔记 §1 已引用）
```

**边界**：URL 协议注册的平台差异（Windows/macOS/Linux）未运行验证；协议参数经 URL 传递时的凭据暴露面由调用方承担。

### 能力卡 7：CLI 本地控制平面（终端驾驶面）

**用户目标**：在终端里用 deepchat CLI 直接发起 agent run、管理 MCP/Skill/Provider/设置、做 OCR/转写/媒体生成，桌面应用作为后台宿主执行——与 IM 远程控制（能力卡 1）同属“多表面连续性”方向的终端面。

**入口与触发者**：CLI 可执行文件由构建脚本随主应用产出；首次使用经 launcher 安装或授权，设置页提供管理入口（`scripts/build-cli.mjs`、`launcherService.ts`）。触发者是终端用户或脚本。

**事实对象**：CLI 服务在本机起一个 HTTP 控制面，只监听 localhost，调用方须持有带 scope 的 token 才能通过鉴权。RPC 入口有 `/rpc`、`/stream`、`/upload` 三条；控制协议在共享契约中固定了版本、方法表、事件信封、JSON 响应、流记录与上传头等边界，命令再按 12 组路由面装配，覆盖 80 多个 route。服务主体与路由装配见 `cli/server.ts` 和 `src/main/cli/routes.ts`。协议与命令契约在 `src/shared/contracts/localControl.ts` 与同目录的 `cliCommands.ts` 中定义，token 授权由 `agentTokenAuthority.ts` 承担。

**完整主链**（静态走通）：

```text
deepchat <command>（终端）
  -> CliServer（HTTP，token + scope 校验，policy.ts 准入 + mutationGuard 审批）
  -> 路由组：runService（detached agent runs，run 事件经 typedEventHub 流回）、
     mcpAdminRoutes / skillService / providerModelAdminRoutes / settings /
     ocrService / audioTranscriptionService / computeService（媒体生成）/
     artifactRoutes（artifactSpool 交付）
  -> 复用主应用 session runtime / ToolService / ProviderRuntime
  -> 审批：CliApprovalDialog.vue + approvalBroker.ts（与桌面共用审批 broker，
     复用 CLI 专用 approval routes 与 events）
  -> 审计：auditLog.ts 记录命令面调用；run 输出经 run 事件流返回，错误脱敏
  -> 桌面侧：Settings 提供 launcher 管理（CliLauncherSettingsSection.vue，嵌入 CommonSettings），
     会话带 SessionMetadata { source: 'cli_run' } 标记
     （src/shared/types/agent-interface.d.ts:886）
```

**Agent 侧程序化调用（新增面）**：agent 也能把 `deepchat <命令>` 当作普通工具调用，这条路径由程序化工具面承载，能力以 grant 形式绑定，grant 中记录 schema 版本、capability hash 与 `cli-programmatic` 适配模式。每次执行前后都做一次校验，确认工具面视图仍活跃或已提交；输入、输出、批次步数、子调用数和时长都有上限。CLI 目录只在命令命中注册表且拿到对应 capability 时注入 PATH，其余情况退回非特权环境。程序化工具面在 `cli/deepChatToolPort.ts` 与 `agent/deepchat/runtime/programmaticToolSurface.ts`，命令访问控制在 `agentCommandAccess.ts:66-178`。

**持续性**：launcher 安装可逆，卸载或数据重置仍保留入口；detached run 有独立生命周期与终端状态等待（#2136）；descriptor 文件供 CLI 发现宿主布局（`LOCAL_CONTROL_DESCRIPTOR_FILENAME`）。

**主动性与取消**：CLI 可发起 detached runs（后台持续执行）；fix(cli) 系列收紧了终端状态等待、JSON 安全输出与“只返回最终答案”。

**安全与资源边界**：所有命令经 token scope 授权；变更类命令走变更守卫和审批 broker；上传字节数、审批文本过滤、MCP 状态持久化等都有显式上限与失败归一化（fix(cli) 系列提交）；agent 命令访问受 `agentCommandAccess.ts` 约束，如阻止 CLI 提权管理自身。

**外部依赖与执行域**：全部在本机；CLI 只是主应用进程的远程接口，无云端组件。

**独特性判断**：与 IM 远程控制互补：IM 面由外部消息平台驱动，CLI 面由本机终端或脚本驱动，两者共享同一会话事实源与审批 broker。README 未把 CLI 列为旗舰，但代码已形成完整主链，使用与验证指南见 `docs/guides/cli.md`。标签：多表面连续性。

**证据强度**：全部静态源码确认；未运行 CLI 二进制、未验证 launcher 安装与打包产物。

### 能力卡 8：Codex 用户包与 workspace skills（可携带扩展包）

**用户目标**：把一个经过审查的包作为 Skills、MCP 配置与上下文 hook 的组合单元安装，并让项目仓库自带的 Skills 只在该工作区生效。它把跨工具 Skill 迁移从单文件传输扩展到带来源、版本、权限选择和运行时上下文贡献的包生命周期。

**事实对象与入口**：用户插件只认 `.codex-plugin/plugin.json`。来源可以是本地目录、ZIP 或无凭据的公开 HTTPS Git URL；安装前先复制到临时 snapshot，解析 manifest，并让用户分别选择 Skills、hooks 和 MCP。安装、更新、诊断与卸载界面位于 Plugins Hub，契约见 `src/shared/types/userPlugin.ts`、`src/main/plugin/userPluginSource.ts:188-299` 与 `src/renderer/src/pages/plugins/UserPluginInstallDialog.vue`。

**执行与治理**：hook 的输入边界限定在三类事件上，即会话开始、用户提交提示词和 subagent 启动（SessionStart、UserPromptSubmit、SubagentStart），每条命令默认 5 秒超时；stdout 只接受事件名匹配的 `additionalContext` 文本。调用记录写入 Tape 的 `plugin/context-hook`，失败的调用进入诊断；禁用或更新插件会撤销资格并取消在途命令，Direct ACP Agent 不接收这些 hook 上下文。包读取见 `src/main/plugin/userPluginPackage.ts:287`。hook 注册、`accept`、诊断与重试在 `src/main/plugin/userPluginHooks.ts:45-152、:376-410`。

**工作区 Skills**：Skill 服务只在当前项目根的五个约定位置做即时发现：

```text
.agents/skills/
.deepchat/skills/
.claude/skills/
.codex/skills/
.cursor/skills/
```

发现到的条目先校验物理路径确实位于项目内，再作为只读项目资产合并进本轮路由目录，共享 Skill 缓存不受影响。实现见 `src/main/skill/index.ts:1295-1322` 与 `src/main/skill/routingCatalog.ts`。

**独特性判断**：这一能力组合了包来源审查、按能力授权、运行时上下文贡献、MCP/Skill 发布和项目作用域发现，超出普通 Skill 导入或普通 MCP 配置。标签：可携带 Agent 扩展包、上下文 hook、项目级 Skill。

**证据强度**：主链静态确认；未运行 Git/ZIP 安装、hook 命令、更新回滚和同名 workspace Skill 冲突。

### 能力卡 9：设备双向同步（多设备同一份工作历史）

**用户目标**：在几台自己的机器之间自动延续同一份工作历史——在一台机器上聊的会话、装的 Provider/Agent/MCP 定义、调好的便携设置和记忆，换机器后继续用；与手动备份导入是两条路径。

**入口与触发者**：设置 → Data 里的 Device sync，与 R2、S3 兼容存储并列（`src/renderer/settings/components/TunnelSyncSettings.vue`、`stores/tunnelSync.ts`）。连通性由 Cloudflare Tunnel 提供，它不是数据托管方；只有承担 host 角色的一端需要 cloudflared，对端可以离线编辑、等 host 回来后补齐。

**事实对象与合并单元**：合并以“单元”而不是 SQLite 行为粒度，可执行白名单在 `src/main/sync/replica/units.ts:17`：一个 session 包（会话根、元数据、Tape entries、消息及其依赖内容）、单个 Agent/Provider/MCP 定义、单个便携设置键、单个 prompt 列表，以及单条记忆记录加其域墓碑。运行时句柄、挂起执行与审批、调度任务、机器路径、工具链选择、缓存、派生投影和同步凭证都不参与。

**完整主链**（静态走通）：

```text
本地写入（SQLite 触发器记录 canonical 变更，排除跟踪不进入备份）
  -> replica 层维护最新状态变更索引（src/main/sync/replica/store.ts）
  -> 调度：相关写入后静默 15 秒成为候选，两次自动同步间隔 ≥60 秒、最多等 120 秒，
     同一时刻只允许一个周期在飞（automatic.ts 的计时器与去抖）
  -> peer 出站：向 host 拉取/推送不可变批次（目标 8 MiB、上限 32 MiB，
     分片可续传、摘要校验、写授权版本与吊销检查，peer/index.ts、batches.ts）
  -> host 端：按 LWW 比较修改时间（同时刻用设备 ID 定序），校验后原子应用批次，
     尊重记忆域墓碑；host 再把接受的变更转发给其它配对设备（host/index.ts、snapshot.ts）
  -> 提交后刷新受影响的会话视图、Provider/提示词缓存与设置事件
  -> 状态经类型化事件回到设置页（忙碌/离线/错误）
```

**冲突与删除**：同一 `(kind, id)` 取修改时间较新的版本，本地真实编辑用 `max(now, previous+1)` 保证同毫秒不撞；没有字段合并、冲突选择对话框、CRDT 或整库替换。删除保留 ID 与时间戳成为墓碑，较旧的离线副本无法复活已删除单元；墓碑不做按时间回收。

**边界**：设备时钟被假定正确，没有时钟同步服务或时钟偏移导致的暂停策略；附件与外部资源仍按原有备份边界处理，`deepchat_user_message_files.path` 里的绝对路径不会把文件一起带过去；host 只有一个上游，未做 mesh。首次纳入时对既有可移植数据做一次索引，缺少可信时间戳的旧记录使用确定性的零基线加设备 ID 定序。自动同步不调用手动恢复那套关库/重开与挂起全部会话流程。

**独特性判断**：多数桌面客户端的“同步”是整库云备份或账号托管；这里把同步做成有合并单元的复制协议（LWW + 墓碑 + 双向批次），并让 host 同时充当转发节点。标签：多设备连续工作历史、领域单元级同步。

**证据强度**：规格（`docs/features/cloudflare-tunnel-sync/spec.md`）与实现目录一致，plan 里记录了主进程/渲染层回归与本地 SQLite/HTTP/Electron 冒烟验证结果；公网隧道与 Windows/Linux 打包在外网环境下未验证（本次也未运行）。

### 能力卡 10：判定模型（TypeSafe Jev，局部“系统一”判断）

**用户目标**：把两类高频但很碎的判断交给一个专门的小模型，而不是让主模型或规则硬扛——自动批准模式下这条工具调用该不该放行，以及这条已经结束的工具结果这轮还需要不需要。

**事实对象**：一套判题协议（`src/shared/jevProtocol.ts`）：问题分选择、评分、不适用三类，答案带用量与判决结果；模型本身通过 Provider 目录里的 Jev 类型条目访问（`src/main/provider/providers/jevProvider.ts`，默认端点 `https://api.typesafe.ai/v1/systemone`），Agent 配置里的 `judgmentModel`（providerId + modelId）决定是否启用，缺省即整条判断跳过。

**完整主链**（两条消费链，静态走通）：

```text
1) 工具权限复核（仅 auto_approve 模式）
   auto_approve 命中待审阅工具
     -> reviewAutoApproveToolPermission（toolPermissionReviewer.ts:316）
     -> 组装判题状态：最近 8 条消息 + 工具参数，另带注入压力问题
     -> 判定模型回答 -> 放行 / 拒绝 / 需要用户确认
2) 工具结果裁剪（在既有的按大小截断之前）
   关闭的工具结果 -> collectJevPruningCandidates（jevToolResultPruning.ts:208）
     -> 逐条问“这轮是否还需要” -> 不需要则整条替换为短占位说明
     -> 需要的保持原文，随后仍受按大小截断约束（>阈值仍截头尾）
```

判题状态受 token 与路径数上限约束（`jevReviewState.ts:68`、`:129`），超限时按候选裁剪而不是整段丢弃。

**设计取舍（源码自述）**：裁剪这条链刻意不写 Tape——Tape 是追加式执行日志与持久证据，裁剪只是“这轮给模型看什么”的投影，纯函数、返回新数组，占位说明指回 Tape 恢复路径。它还刻意不告诉判定模型结果的大小或年龄，避免把应用自己的预判喂给审阅者（权限复核曾因此出现“预设答案 + 触发注入判定”的 bug）。裁剪会让工具输出内容进入判定模型，这些内容可被读作指令而没有注入判题标准；接受的风险上限是误删一条结果、需要经 Tape 再取一次，所以判题结果只被用于删除还是保留。

**边界**：`keepThreshold` 自述“来自 fast-jev-compaction 插件且未标定”，评分阈值与问题集属临时值；本次未运行判定模型的假阳/假阴评估，也未验证在无网络或 Provider 不可用时的降级路径。

**独特性判断**：这是把模型判断从“主对话里再问一遍”下沉成独立协议与独立 Provider 条目，并在权限与上下文两个位置各接一条具体决策。与 Codex 的审批代理、Cursor 的自动运行策略相比，这里显式区分“该不该放行”和“该不该保留”，且把判定与执行日志隔离。标签：局部模型判断、权限复核、上下文裁剪。

**证据强度**：协议、Provider 条目、两条消费链与限额均为静态源码确认；阈值标定、误判率与降级行为未运行验证。

## 已归并到现有类目的能力

- **ACP 作为模型**：归并已有类目。Agent 角色笔记 §3（`agentManager.ts` 的 kind 分派）、LLM 渠道笔记 §2（`apiType: acp` 与 ACP backend 的边界）均已主链确认：ACP Agent 作为模型选择器一等条目、ACP-backed subagent 空工具目录、ACP workspace UI。本笔记不再重写。
- **会话内/跨会话搜索**（自有数据搜索）：归并会话与消息管理笔记 §5 与 Chat UI 笔记 §2，已确认搜索入口、FTS5 和会话搜索服务。
- **MCP App 沙箱 / 本机 exec / 历史 Artifact 兼容**：归并生成式输出与运行时笔记（G3 由 MCP App 与命令执行承担）。
- **cron 定时任务**：CHANGELOG 提及"定时任务 + 远程 /agent 命令"；cron 本体属 Agent 工具笔记边界，其 remote delivery 已在能力卡 1 记录交点，不重复展开。

## 声明不符、外部依赖与暂缓项

- “配置搜索助手模型连接任意搜索源”：声明不符（见能力卡 4）。
- Feishu 渠道的安装与鉴权依赖飞书开放平台应用；Weixin iLink 依赖企业微信接口；Telegram/QQBot/Discord 依赖各自 bot 平台——均为外部服务依赖，主链执行需真实凭证（暂缓运行验证）。
- 设备同步的 Cloudflare 公网隧道属于外部依赖：本地回环与合成测试可走通，真实公网传输需要可用的 Cloudflare 账号与网络（plan 中同样列为未完成项）。

## 对特色贡献统计的影响

建议进入主贡献（主链确认，静态证据）：IM 远程控制（多表面连续性）、Tape & Trace（执行轨迹审计与回放，含执行日志/契约谱系）、Skills 跨工具迁移（Skill 生态传输）、CLI 本地控制平面（多表面连续性）、Codex 用户包与 workspace skills（可携带扩展包）、设备双向同步（多设备连续工作历史）、判定模型（局部模型判断）。辅助贡献：Ollama 管理、DeepLink、web 搜索/深度研究链（含 DeepSeek 原生搜索）。归并不计数：ACP 作为模型、自有会话搜索、MCP App/exec。

## 未验证事项

- 未运行任何 IM 平台真实回调/凭证；远程控制的端到端时序（流式回复在 IM 上的分段、交互回调 TTL、Feishu 卡片轮询）为静态推断。
- Tape：压缩与 Tape 的交互、FTS 投影时序、manifest hash 算法未逐行核对；execution journal 崩溃恢复分类依赖专项测试，未本机运行。
- Skill 适配器双向导入导出的兼容面未逐一验证；worker 扫描的取消与超时未实测。
- Ollama pull 进度事件与并发下载的运行时行为未实测。
- DeepLink 在三种平台的协议注册与 MCP 未就绪排队恢复未实测。
- CLI：未运行 CLI 二进制、launcher 安装/卸载与 detached run 的终端行为；token scope、审批与程序化工具面授权的端到端流程为静态走通。
- 用户插件：未运行公开 Git/ZIP/目录安装、hook 命令、更新回滚、诊断重试和 workspace Skill 同名覆盖。
- 设备同步：未运行真实 Cloudflare 隧道、双机配对与合并；LWW 在设备时钟错误下的表现、超大 session（>32 MiB 批次上限）的处置、墓碑长期累积的影响均未验证。
- 判定模型：未运行判题请求，未评估假阳/假阴；阈值未标定，Provider 不可用时的降级未验证。
- 未运行构建、测试或应用本体；证据全部来自当前快照静态源码（同步部分另参考仓库内规格与验证记录）。

## 关键源码索引

- 远程控制入口与命令：`src/main/remote/index.ts`、`src/main/remote/conversation/commandRouter.ts`、`src/main/remote/conversation/runner.ts`
- 远程绑定与运行时：`src/main/remote/binding/store.ts`、`src/main/remote/runtime/manager.ts`、`src/main/remote/types.ts`（命令清单）
- 远程文本渲染与投递：`src/main/remote/conversation/blockRenderer.ts`、`src/main/remote/delivery/service.ts`
- 远程设置面：`src/renderer/settings/components/RemoteSettings.vue`、`CronJobsSettings.vue`（remote delivery）
- Feishu 插件：`plugins/feishu/`（plugin.json / skills / mcp / settings）
- Tape：`src/main/tape/application/{sessionTape,factService,recallService,lineageService,viewReplayService,providerViewManifest,reconcilerService,executionJournalService,taskContractService,taskEvaluationService}.ts`、`src/main/tape/domain/{executionJournal,executionContract,taskContract,taskEvaluation}.ts`、`src/main/tape/infrastructure/sqlite/tapeEntryStore.ts`
- Tape UI：`src/renderer/src/components/trace/TraceDialog.vue`
- Tape 工具：`src/main/tool/agentTools/agentTapeTools.ts:10`、`:177`
- Skill 同步：`src/main/skill/sync/formatConverter.ts`、`src/main/skill/sync/adapters/`、`src/main/skill/sync/{scanWorker,scanWorkerEntry,discoveries,toolScanner}.ts`、`src/main/skill/agentSkillImportService.ts`
- 搜索：`src/main/mcp/inMemoryServers/{bochaSearchServer,braveSearchServer,deepResearchServer}.ts`、`src/main/mcp/settings.ts:123-150`、`src/main/desktop/browser/YoBrowserPresenter.ts`、`src/main/agent/deepchat/runtime/dispatch.ts:794`
- DeepSeek 原生搜索：`src/main/provider/deepseekResponsesAdapter.ts`、`src/main/provider/aiSdk/streamAdapter.ts:111-200`、`src/main/provider/aiSdk/runtime.ts:1169-1249`、`src/renderer/src/components/message/MessageBlockSearch.vue`
- CLI 本地控制平面：`src/main/cli/{server,routes,runService,launcherService,agentTokenAuthority,policy,deepChatToolPort}.ts`、`src/main/approval/approvalBroker.ts`、`src/shared/contracts/{localControl,cliCommands}.ts`、`src/renderer/src/components/cli/CliApprovalDialog.vue`、`docs/guides/cli.md`
- 程序化工具面：`src/main/agent/deepchat/runtime/programmaticToolSurface.ts`、`src/main/agent/deepchat/runtime/programmaticExecParent.ts`、`src/main/cli/agentCommandAccess.ts`
- 设备同步：`src/main/sync/{host,peer,replica}/`、`src/main/sync/replica/units.ts:17`、`src/main/sync/replica/automatic.ts`、`src/main/sync/settings.ts`、`src/renderer/settings/components/TunnelSyncSettings.vue`、`docs/features/cloudflare-tunnel-sync/{spec,plan}.md`
- 判定模型：`src/shared/jevProtocol.ts`、`src/main/provider/providers/jevProvider.ts`、`src/main/agent/deepchat/runtime/{toolPermissionReviewer,jevToolResultPruning,jevReviewState,jevPermissionQuestions}.ts`、`src/shared/types/agent-interface.d.ts:665`（`judgmentModel`）
- Codex 用户包与 workspace skills：`src/main/plugin/{userPluginSource,userPluginPackage,userPluginHooks,userPlugins}.ts`、`src/main/agent/deepchat/runtime/pluginContext.ts`、`src/main/skill/index.ts:1295-1322`、`src/main/skill/routingCatalog.ts`、`src/renderer/src/pages/plugins/UserPluginInstallDialog.vue`
- Ollama：`src/main/provider/managers/ollamaManager.ts`、`src/renderer/settings/components/OllamaProviderSettingsDetail.vue`
- DeepLink：`src/main/deeplink/index.ts:56-510`、`:666-700`（净化）
