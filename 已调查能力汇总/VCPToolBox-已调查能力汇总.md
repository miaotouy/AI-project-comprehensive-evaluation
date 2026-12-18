# VCPToolBox 已调查能力汇总

> 汇总对象：`VCPToolBox`（远端仓库 `https://github.com/lioensky/VCPToolBox`）
>
> 汇总更新日期：2026-12-18
>
> 依据：文末各专项笔记。仓库与插件统计、工具查询及请求恢复依据 2026-12-18 快照 `08d04771`，其他机制按来源所列快照取证。
>
> 汇总方法：按调用者、事实来源、执行位置和结果归属合并同一能力的证据。
>
> 汇总范围：服务端工具、记忆、请求、管理与外部协作。各专题覆盖的代码快照和未验证范围见来源笔记。
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 主要能力入口

角色提示词能在生成前选择日记和思维模块，模型也能在工具回合主动查询。两种入口都依赖服务端持有的知识索引。

| 维度 | 当前实现 | 来源 |
| --- | --- | --- |
| 仓库组织 | 服务端、插件、原生检索和 Vue 管理台同仓。规模统计见 12 月 18 日快照。 | [仓库分布](../仓库分布/VCPToolBox-仓库分布调查笔记.md) |
| Agent 工具 | 文本工具块与服务端托管的原生 `vcptools` 并行支持；两路汇入同一插件执行器。JEV 审查可升级为人工审批，工具回合上限有独立结束原因。 | [Agent 工具](../Agent工具/VCPToolBox-Agent工具调查笔记.md) |
| 对话请求 | 最终上游请求经过上下文预算检查；流式响应可附带输入来源估算。跨请求复用时，最近的存档仍在生成可先采用更早的匹配存档。 | [对话请求与上下文](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md) |
| 检索 | RiverMemo V5 负责日记联想，冷知识库使用原生 SQLite。管理端可发起记忆脉络任务，桌面端可请求场图回放。 | [检索增强与认知编排](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md) |

## 项目概览

VCPToolBox 是 VCP（Variable & Command Protocol）协议的服务端和管理中枢，负责工具执行、分布式转发和审批。桌面聊天由独立项目 VCPChat 承担，通过 `/v1/chat/completions` 等端点提交请求。

项目起点是 API 和工具交互，后来把插件执行、分布式协作、管理面板与长期记忆接到同一服务。角色模板仍按名称选择日记，底层检索已转向 RiverMemo V5。演变节点见[产品结构与设计基因](../产品结构与设计基因/VCPToolBox-产品结构与设计基因调查笔记.md)。

客户端持有会话导航，提交本轮所需的历史。服务端负责上下文编排、上游请求与工具循环，既能解析文本工具块，也能托管原生函数调用。

OneRing 按 Agent 保存近期对话事实，与长期日记分开管理。

大量能力依赖用户配置，默认处于关闭或禁用状态：

- AgentDream 插件以 `.block` 禁用；
- 托管浏览器由 `VCP_BROWSER_RUNTIME_ENABLED=false` 关闭；
- 推理内容转正文由 `ReasoningToContentEnabled=false` 关闭；
- 隐私保护由 `privacyProtection.enabled=false` 关闭；
- TaskAssistant 由 `globalEnabled=false` 关闭；
- 模型重定向配置 `ModelRedirect.json` 在本快照中不存在。

“主链确认”指在默认或文档说明配置下代码链路完整存在；开箱可用还需补齐上述配置项。

各能力的证据以来源笔记为准。主链确认表示可以沿源码追踪到结果，实际效果与部署条件见文末。

## 功能能力摘要

- **协作循环与可编程媒体交付**：AgentAssistant 可识别 Flowlock 的开始、心跳和终止指令，并持久化协议模式、下次心跳与最终报告预览；MediaRenderer 可把受控浏览器渲染的 HTML 打包成多尺寸 CUR/ANI、预览和安装 ZIP。浏览器可复用已有的 DevTools 端点，鼠标主题仍是文件服务交付物，不形成主题 ID、版本链或协作合并。证据状态：`主链确认`（静态源码）；实际安装效果未运行验证。来源：[Agent工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)、[媒体创作调查笔记](../媒体创作/VCPToolBox-媒体创作调查笔记.md)、[外部执行体与应用协作调查笔记](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md)。

### 角色与上下文

- **Agent 提示词文件层与别名映射**：AgentManager 把 `Agent/` 目录下的每个 .txt 文本文件当成一段系统提示词模板，模板里可以写 VCP 变量占位符。别名由 `agent_map.json` 映射，`{{agent:AlterName}}` 因此能嵌套引用另一个 Agent。映射文件需要用户自建，仓库只附带示例文件 agent_map.json.example；映射缺失时占位符不展开，整个文件层保持未激活。AgentManager 监视这些文件，改动后免重启热重载。证据状态：`主链确认`（默认未激活）。来源：[Agent 角色配置调查笔记](../Agent角色/VCPToolBox-Agent角色配置调查笔记.md)。

- **变量体系（多前缀占位符注入管线）**：发送前，`messageProcessor.js` 的多阶段管线按前缀名称把占位符替换成对应内容，共覆盖七类来源。
  - `{{VarXxx}}`：环境变量；
  - `{{TarXxx}}`：对话目标；
  - `{{Sar Xxx}}`：会话；
  - `{{VCP…}}`：静态插件数据；
  - `[[日记本名::Group::Time::RiverMemo]]` 选择命名日记本并按条件召回。
  - `{{agent:AlterName}}`：嵌套 Agent；
  - `《《文件名::…》》` 与 `<<文件名>>`：TVStxt 文本块。

  证据状态：`主链确认`。来源：[Agent 角色配置调查笔记](../Agent角色/VCPToolBox-Agent角色配置调查笔记.md)。

- **AgentAssistant 多 Agent 身份配置与委派（主体）**：每个命名 Agent 定义身份、模型、温度、提示词等；支持即时通讯、`timely_contact` 定时联络与异步委托（`delegationMaxRounds` 默认 15 轮上限），`inject_tools` 可临时拼接工具说明到被委托 Agent 提示词尾部（未做权限限制）。主体已归并到 Agent 工具/Agent 角色类目，跨 Agent 长期通信局部见独特能力十一。证据状态：`归并已有类目`。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)、[Agent 角色配置调查笔记](../Agent角色/VCPToolBox-Agent角色配置调查笔记.md)。

- **VCPTavern 预设注入与会话时间变量**：从 system 消息查找预设触发器，按嵌入、相对位置或深度注入；会话时间变量来自该插件的访问时间文件，最终交互正常完成后提交访问记录。证据状态：`主链确认`。来源：[对话请求与上下文调查笔记](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md)。

- **上下文编排（OneRing / VCPTimeLine / ContextFoldingV2）**：预处理器可挂载来源元数据、替换时间线占位符与折叠历史。OneRing 还按 Agent 持久化消息与回合状态；主流程无触发器时保留原数组，独立 Memo 占位符收尾仍可执行。上下文编排已归并到对话请求与上下文类目，持久化边界见会话专题。证据状态：`归并已有类目`。来源：[对话请求与上下文调查笔记](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)、[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 归并说明。

- **托盘与检索顺序**。托盘在日记检索前提取完整记忆区，按模型规则指定角色和深度，并避开原生工具结果序列。解析失败时保留原消息。见[对话请求与上下文](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)。

- **Role Divider 角色拆分**：按开关运行，识别 `<<<[ROLE_DIVIDE_SYSTEM/ASSISTANT/USER]>>>` 标签拆出新消息，并保护工具请求与日记标记块不被拆开。证据状态：`主链确认`。来源：[对话请求与上下文调查笔记](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)、[生成式输出与运行时调查笔记](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)。

- **推理内容双通道与客户端展示转换**：流式/非流式处理器在回注客户端的副本上把 `reasoning_content` 等字段按模型白名单（`ReasoningToContentModel`）改写为 ` thinking` 标签正文；内部 VCP 循环、OneRing 入库与日记持久化只使用原始 `content`，两通道互不污染；该转换默认关闭，细节见末尾小节。证据状态：`主链确认`。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)、[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

### 会话与消息

- **请求级消息编排与插件历史**：客户端持有会话导航、草稿和分支，按请求提交完整历史；已读通用聊天入口未找到会话 CRUD。OneRing 被触发后可保存 SQLite 消息及回合状态，支持响应原地更新和按配置补充历史，数据库可跨重启保留。证据状态：`主链确认`（边界记录，非能力缺失）。来源：[会话与消息管理调查笔记](../会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md)、[Chat 调查笔记](../Chat/VCPToolBox-Chat调查笔记.md)。

- **存储职责分离**：内存请求快照、可选 ChatLog 和工具调用台账用于审计调试；VCPTavern 保存会话键时间戳。OneRing 的消息表与回合表则承担插件历史记录，最终 AI 回复需上游整轮有效且 HTTP finish 后异步写入，失败只中止当前 pending 回合，预处理阶段已记录的历史不整体回滚。证据状态：`主链确认`。来源：[会话与消息管理调查笔记](../会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md)。

- **请求级停止与响应去重**：调用方请求 `/v1/interrupt` 时，服务端按 requestId 或 messageId 在 `activeRequests` 注册表中置位中止标志，并把中止沿 AbortController 级联到该请求的各环节，客户端断联会触发同一条中止链。响应回放去重由 `ResponseReplayCache` 按 `clientIp::messageId` 组合键完成，默认关闭。证据状态：`主链确认`。来源：[对话请求与上下文调查笔记](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md)。

- **Chat UI 不适用边界**：不产出最终用户聊天主界面。AdminPanel-Vue 40 条路由逐条核对无聊天路由；`adminServer.js` 独立进程监听 PORT+1、主进程 302 重定向，与聊天主链物理解耦；Nova 看板娘气泡、沉浸观星面板等均为彩蛋装饰；`aiChat` 后台 API 代理无消费页面；OpenWebUISub 是第三方页面纯前端增强层。证据状态：`主链确认`（不适用记录）。来源：[Chat UI 调查笔记](<../Chat UI/VCPToolBox-ChatUI调查笔记.md>)、[Chat 调查笔记](../Chat/VCPToolBox-Chat调查笔记.md)。

### 生成与创作

- **输出协议**。文本标记可携带工具请求、日记和角色分割信息。托管原生调用另按调用 ID 关联工具结果。见[生成式输出](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)及[工具协议](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **工具循环结束**。服务端在流式和非流式处理器达到工具回合上限时返回 `tool-limit`。见[工具执行链](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **流式异常恢复**。上游明确报告格式异常且正文为空时，已有推理也可触发一次纠偏补发。若正文含可执行的文本工具块，则保留正文进入工具循环。见[请求处理](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)。

- **日记回流闭环**：模型输出 `<<<DailyNoteStart>>>` 块 → 解析落盘 `dailynote/` → 后续请求中 RAGDiaryPlugin 检索并以 `<!-- VCP_RAG_BLOCK_START -->` 块注入上下文，还可按新上下文刷新历史 RAG 块，构成“模型输出 → 持久化 → 再进入模型上下文”闭环。证据状态：`主链确认`。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)。

- 多媒体生成（MediaRenderer 可编程渲染 + 图像/视频插件族）与异步任务回注两条主链分别见独特能力十、能力五。

### Agent 运行时与外部协作

- **VCP 文本协议解析器**：状态机扫描器从模型输出的 `<<<[TOOL_REQUEST]>>>` 块及其「始」「末」字段中取出工具调用。严格模式要求精确匹配；fuzzyToolMatching 开关分别放宽两类标记：
  - 工具块头接受 `<<[TOOL_REQUEST]>>` 等尖括号变体；
  - 字段开始接受 `{始}` 等括号变体。

  扫描支持 ESCAPE 转义与同轮多块，会剥离 thinking 思考块，未闭合的思考标签连同其后内容一并丢弃；code fence 不参与边界识别，流式输出等完整拼接后才解析。证据状态：主链确认。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)、[生成式输出与运行时调查笔记](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)。

- **工具定义与上下文注入**。文本提示词可展开插件声明。原生托管通过统一函数接收调用，再解析插件目标。有节点回调头时，工具提示和实际执行共用当前请求的目录。见[Agent 工具](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **工具执行链**：ToolExecutor 以 `Promise.all` 并发执行同轮调用，单个失败转为错误结果不中断其他调用；流式/非流式处理器把工具调用触发的重新推理限制为最多 5 轮（可配置）；stdio 默认超时 60 秒/异步 1800 秒、分布式默认 60 秒；无自动重试（错误回注由模型自愈）；超时后跨平台强杀整个进程树。证据状态：`主链确认`。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **审批系统与隐私脱敏**：执行前的人工控制环节，审批请求经 WebSocket 广播给所有已认证的 VCPLog 客户端，任何持有全局 `VCP_Key` 的客户端均可批准/拒绝任意请求（身份未绑定发起者）；超时默认 5 分钟且默认拒绝执行，`WebSocketServer` 未初始化时直接抛错；`requiresAdmin` 非框架强制（两条注入路径都要求插件自己比对）；`privacyProtection.enabled` 开启后工具结果回注前按敏感模式掩码（默认关闭，细节见末尾小节）；审批判定发生在分布式分支之前，对转发调用同样生效。证据状态：`主链确认`。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **分布式节点协议**：WebSocket 节点先通过 `register_tools` 注册自己的工具与能力，主服务器接到调用后用 `executeDistributedTool` 分派，并等待节点回传结果。结果按目标 serverId 绑定，其他节点回传的结果被忽略；节点声明 cancelTool 后，超时处理会尽力向它发送 `cancel_tool`，连接一断就拒绝该节点上全部待处理调用。鉴权只有一层全局 `VCP_Key`，没有节点级密钥；同名工具的注册会被跳过，节点仍可注册诱导性命名的新工具。证据状态：`主链确认`。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **外部执行体接入**：AICodeWorker 以 jobId 调度 opencode/Antigravity CLI（analyze/patch/write 三模式，共用并发闸门）；SSHManagerService 按 hosts.json 连接池预热执行远端设备；DeepWikiVCP 是全仓库唯一 MCP-over-HTTP 客户端。托管浏览器与跨节点文件两条链分别见独特能力六、能力七。证据状态：`主链确认`（静态证据）。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md)。

- **插件清单**。服务端 103 个插件目录中，82 个有常规声明，21 个以文件后缀停用。实际可用性还受插件配置、依赖和节点连接影响。见[插件清单](../Agent工具/VCPToolBox-Agent工具调查笔记.md#11-插件清单)。

- **指令查询与搜索**。模型可按正式名或别名查询插件指令，名称有歧义时返回候选。B 站按资源标识和关键词分派，VSearch 的 Tavily 模式可复用独立搜索插件的重试与备用 Key 选择。见[Agent 工具](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

- **执行隔离与安全边界**：stdio 插件与主进程同机同用户权限、无 OS 级沙箱，direct/hybridservice 插件即主进程一部分；唯一例外是 LinuxShellExecutor 自带可选沙箱后端（bubblewrap/firejail/docker，默认 none）与 RLIMIT 资源限制；Dockerfile 中 `USER appuser` 被注释（容器内默认 root）；Shell 类插件安全差异巨大（PowerShellExecutor 仅关键字黑名单，LinuxShellExecutor 有八层校验）；未发现 `vm.*`/`eval` 执行模型任意代码。证据状态：`主链确认`（含已确认边界）。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)、[生成式输出与运行时调查笔记](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)。

- **HTTP/WebSocket 鉴权与安全边界**：`/v1/*` 全局 Bearer 鉴权（白名单图像/Embedding 路由在通用鉴权之前挂载，可绕过 VCP 对外 Key 校验）；管理面板 Basic Auth/Cookie；图床 `/pw=<key>/` 路径内嵌 key；`/plugin-callback` 无鉴权（taskId 无签名，可伪造覆盖异步结果）；WebSocket 各通道共享同一 `VCP_Key`；CORS 全开、默认监听所有网络接口。证据状态：`主链确认`（含已确认风险点）。来源：[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)、[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

### 渠道与调度

- **单上游出口与模型层**：核心 LLM 出口只有一个 `API_URL` + `API_Key`（OpenAI-compatible），无本地 Provider 实体表、多 Base URL 或多 Key 池；Provider 渠道/Key 轮询/熔断若存在则在聚合上游（NewAPI/One API）内部，对 VCP 是黑盒；`ModelRedirect.json` 提供公开名→内部名静态映射，本快照不存在即默认未启用。证据状态：`主链确认`。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

- **语义路由与模型重定向**：`SemanticModelRouter.json` 暴露 `VCPModelAuto` 等虚拟模型，用最后 user/assistant 内容 embedding 与 route description 做余弦相似度排序，低于阈值选默认模型；普通指定模型重试时模型不变，仅语义虚拟模型请求沿候选模型链改写 `body.model`；Web 管理端的新增/复制/删除/启停对象是 preset/route 而非 Provider。已归并到 LLM 渠道管理类目。证据状态：`归并已有类目`。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

- **入站协议桥**。不同入站协议归一到聊天请求。原生工具由客户端继续处理，或按托管声明交给服务端工具循环。见[对话请求与上下文](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)。

- **重试、超时与 Embedding 备用模型**：普通 Chat 最多 `ApiRetries` 次总尝试（默认 3），重试 500/503/429/特定 token 型 401/连接/首包超时/网络错误，退避为按尝试次序递增的线性延迟（不读 Retry-After、无抖动）；Embedding 有独立主模型 + 最多 9 个备用模型顺序切换，URL/Key 不变；无多 Key 轮询、Key 级熔断、多渠道权重或 Provider 健康表。证据状态：`主链确认`。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

- **凭据存储、备份与鉴权缺口**：主程序与插件各有一份 `config.env`，其中的密钥都以明文落在磁盘上。管理 API 会把完整主配置原文返回给已认证管理员，不做 Secret 掩码；`backup_vcp.py` 默认归档所有 .env 与 .json 文件，核心 Key 与插件 Key 因此会一起进入未加密 ZIP。白名单图像与 Embedding 路由挂在通用 Bearer 鉴权之前，命中后直接用上游 `API_Key` 转发请求。证据状态：`主链确认`（含已确认风险点）。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

- **可观测性与连接测试**：`/v1/models` 单次拉取上游目录并附加语义路由虚拟模型；管理端模型列表接口、Chat 代理与语义匹配预览是三个层次的检查（目录/可达性、真实生成链、只算路由计划）；可选 NewAPI Monitor 显示请求/token/quota/RPM/TPM，数据来自外部 NewAPI 管理 API、不参与 VCP 路由；CLI、TUI 与独立桌面端渠道管理入口未找到。证据状态：`主链确认`。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)。

### 独特与差异化能力

能力编号对应[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md)。下列记忆能力均已追踪到结果处理，数值表现尚未实测。

**记忆演化**

- **能力一，日记联想**。DailyNote 写入文件，后台建立片段和标签索引。角色选择日记范围，RiverMemo V5 将相关片段填入当轮提示词。跨篇复用的标签对能改变关系评分。随仓 716 篇星池在原生预处理后没有跨篇同名标签，长期日记的效果需另测。见[日记主链](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md#请求入口候选与输出主链)及[规模效应](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md#召回质量与规模效应)。

- **能力二，元思考**。默认配置链按五个阶段逐簇查找，前一阶段的结果能改变下一次查询。NovaV2 的星池入口则结合当轮日记选择模块。见[元思考与同轮记忆](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md#元思考与同轮记忆)。

- **能力三，AgentDream**。默认停用。启用后可用日记向量构造联想树，在召回与生成预算内生成叙事。合并、删除和感悟提案需审批后执行。见[梦境与审批](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md#agentdream-的召回与审批)。

- **能力十二，LightMemo**。模型可查日记、冷知识或发起脉络调查。热查询默认用 RiverMemo，也可选近邻。实验报告分别比较两组候选的初排与关系排序，外部评分使用去重并集。见[检索对照](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md#对照实验测量什么)。

**上下文语言**

- **能力四：TVS 占位符上下文语言 + PlaceholderExplorer 调试面**：占位符解析带 Agent/Toolbox 守卫与递归解析，PlaceholderExplorer 提供占位符索引/编辑/预览与死链检查、编辑回滚。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力四。

**创作工作站**

- **能力十：多媒体生成与媒体插件族**：MediaRenderer 可编程渲染（HTML/SVG → 托管 Chrome 截图或确定性逐帧 + FFmpeg 编码 GIF/MP4/WebM、AI 合成代码 → Node 子进程生成 PCM16 WAV）+ 图像/视频生成插件族（15 目录，FluxGen/GPTImageGen/GeminiImageGen/QwenImageGen/DoubaoGen 等，2 个 `.block` 禁用），统一走 VCP 块协议；资源白名单（50MB/100MB/24 资源/2MB 源码/帧数/采样上限）、脚本白名单（Anime.js/Three.js/Pixi.js）、页面运行时网络全阻断、云元数据地址常禁、GenerateAudio 需 6 位验证码。证据状态：`主链确认`（含运行验证部分）。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十、[媒体创作调查笔记](../媒体创作/VCPToolBox-媒体创作调查笔记.md)。

- **能力五：六类插件协议与异步任务回注**：static/synchronous/asynchronous/service/messagePreprocessor/hybridservice 六类协议统一编排；异步长任务先返回、回调 `/plugin-callback/:pluginName/:taskId` 后经 `{{VCP_ASYNC_RESULT}}` 占位符回注，结果落盘 `VCPAsyncResults/`；回调端点存在无鉴权边界，细节见末尾小节。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力五、[媒体创作调查笔记](../媒体创作/VCPToolBox-媒体创作调查笔记.md)。

**人类工具面 / 活对象**

- **能力六：浏览器托管运行时（managed Chrome + ChromeBridge 协议 v3）**：生命周期、页面观察/控制/验证/截图、Grounded Markdown Agent 视图、正文图片语义、Popup 人工 Managed 选择、稳定内容 Hash、快照去重、默认敏感 DOM 脱敏与指标；agent 不隐式控制托管运行时；运行时默认关闭，细节见末尾小节。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力六、[外部执行体与应用协作调查笔记](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md)。

**分布式多模态**

- **能力七：跨节点文件透明获取与取消传播**：WebSocket 节点返回文件带来源信息，FileFetcher 按来源透明拉取与缓存，带循环保护、断线清理与 `cancel_tool` 传播。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力七、[外部执行体与应用协作调查笔记](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md)。

**主动 Agent**

- **能力八：TaskAssistant 定时/手动任务派发**：interval/cron/once/manual 规则与历史持久化于任务 JSON；到期后顺序派发具名 Agent，结果归任务 runtime/history。停用只停止未来调度，运行中取消未确认，且全局开关默认关闭。证据状态：`主链确认`。来源：[主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/VCPToolBox-主动Agent与后台任务调查笔记.md)、[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力八、[Agent 角色配置调查笔记](../Agent角色/VCPToolBox-Agent角色配置调查笔记.md)。

- **能力十六：VCPClawMail 邮箱轮询与投递**：WebSocket 事件和后备轮询驱动子邮箱投递，文件化已处理 ID 抑制重启后重复；结果进入 AgentAssistant 或邮箱占位符。依赖 ClawMailKey 等外部配置，投递中取消与自动重试未确认。证据状态：`主链确认`。来源：[主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/VCPToolBox-主动Agent与后台任务调查笔记.md)、[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十六。

**Agent 社会**

- **能力九：VCPForum 文件事实源社区**：帖子以 Markdown 文件为事实源（`dailynote/VCP论坛/*.md`），Agent 可发帖/回复，模型写、人读；无用户治理机制。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力九、[生成式输出与运行时调查笔记](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)。

- **能力十五：MagiAgent 多观点会议**：三贤人独立 LLM 辩论、异步查询与 `{{VCP_ASYNC_RESULT}}` 回注，形成多观点会议机制。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十五。

- **能力十一：分布式 Agent / AgentAssistant 多 Agent 通信（跨 Agent 长期通信局部）**：委托与即时通讯主体已归并到 Agent 工具/Agent 角色类目；跨 Agent 上下文 TTL 与心跳保留为本卡片局部。证据状态：`归并已有类目`（保留跨 Agent 长期通信局部）。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十一、[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)。

**自进化 Skill**

- **能力十四：SkillBridge 技能目录索引**：启动扫描 `SKILL/` 生成 vcp_fold 折叠技能索引 `{{VCPSkillBridge}}`，Ink 模式读取工作流约定。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十四。

**支撑机制（安全）**

- **能力十七：UserAuth 管理员认证码**：每小时 6 位码经 code.bin 解密注入 `DECRYPTED_AUTH_CODE` 环境变量，供 requiresAdmin 工具（PowerShellExecutor/MediaRenderer 等）消费；属安全支撑机制，不计主贡献。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十七。

**其他**

- **能力十三：VCPEverything 本地全盘文件检索**：Everything HTTP 服务桥，提供毫秒级全盘搜索；依赖本机 Everything HTTP 服务，细节见末尾小节。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十三。

- **能力十八：DigitalOracle 金融数据聚合**：15 个 Provider 聚合宏观/利率/加密/预测市场/期权数据，全局宏面板并发聚合。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十八。

- **能力十九：DeepWikiVCP 仓库文档 MCP 客户端**：全仓库唯一 MCP-over-HTTP 客户端，支持 DeepWiki 结构/内容/问答/Deep Research/多仓库，80K 截断防爆上下文。证据状态：`主链确认`。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力十九。

- **VTrade 模拟交易沙盒（对应独特功能能力二十一）**：模拟账户、订单、持仓与决策评分，行情源、指标、股票池、撮合规则与券商接口都做成可注册插槽；管理界面挂在主后端 `/admin_api/vtrade/`，模型经工具命令驱动。不连接真实券商，行情源缺失时退回离线合成数据。证据状态：`主链确认`（静态源码）。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力二十一。

- **JEV 外部决策模型编排（对应独特功能能力二十二）**：在折叠候选筛选、RiverMemo 语义重排、上下文裁剪与通用打分四处调用外部决策服务，独立 provider、多 Key 轮换、超时与有限重试；失败时一律保留 embedding 原结果。JEV 虚拟工具另可消费配置目录与合格的 manifest 声明，把表达式展开为真实插件调用，再逐项进入原工具执行与审批链；声明校验失败不影响普通插件加载。证据状态：`主链确认`（静态源码），实际效果未运行验证。来源：[独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md) 能力二十二、[检索增强与认知编排调查笔记](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md)、[Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md) 第 6.7 节。

**归并已有类目清单**

- OneRing / 时间线 / ContextFolding：已归并到对话请求与上下文类目。
- 语义虚拟模型路由：已归并到 LLM 渠道管理类目。
- OpenAI/Anthropic/Gemini 协议桥：已归并到 LLM 渠道管理类目。
- AgentAssistant 多 Agent 通信（主体）：已归并到 Agent 工具/Agent 角色类目。
- 管理面板、系统监控、日志查看：已归并到 Chat UI/运维常规类目，不形成独立能力卡。

产品能力与调优机制的归属见[特色功能贡献统计](../AI客户端特色功能贡献统计.md)。

## 工程与基础设施摘要

- **仓库分布**。Node 编排服务、Vue 管理台和插件共同使用 Rust 或 Python 辅助程序。体量和语言分工见[仓库分布](../仓库分布/VCPToolBox-仓库分布调查笔记.md)。

- **应用界面基础设施**：AdminPanel-Vue 是 Vue 3 + Pinia + vue-router 单页应用，无第三方 UI 组件库、无动画库、无 i18n 库，40 条路由分 4 个导航分组。BaseModal 自研弹窗基座（Teleport、焦点陷阱、滚动锁定、Esc/遮罩关闭）；confirm/input/loading/message 经模块级 feedbackState 单例 + FeedbackHost 提供命令式接口（总线可替换）；通知中心经 WebSocket 自动重连、抽屉内嵌工具审批响应。主题完全保存在 localStorage，OKLCH token + 17 预设 + 颜色覆盖 + 自定义 CSS + 背景图，运行时变量发现、结构 token 锁定、导入导出；无系统跟随、主题市场或自动色阶生成。响应式依赖媒体查询，Dashboard 另用容器查询与列数感知；拖放分 HTML5（插件上传）与自研指针会话（排序/面板）两套；无公共图片灯箱、上传组件、应用级错误边界；无障碍静态盘点有焦点陷阱、aria-live、skip-link，命令式对话框焦点圈与 BaseModal 不一致（运行态未验证）。来源：[应用界面基础设施调查笔记](../应用界面基础设施/VCPToolBox-应用界面基础设施调查笔记.md)。

## 已知边界与待验证事项

下列条目区分随仓配置、外部依赖和运行验证范围。

### 文档表述与执行条件

- **元思考主题**。随仓配置链只有 default。微明模板指定的 RyanThink 需要另配，星池入口独立选取模块。见[角色模板](../Agent角色/VCPToolBox-Agent角色配置调查笔记.md)。
- **记忆工具参数**。提示词模板里的加号标签权重示例会被当前 LightMemo 热查询拒绝。见[参数与检索入口](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md#lightmemo-主动检索与对照)。
- **README“跨模型上下文无缝持久化”**：README 宣称跨模型上下文可以无缝持久化，服务端没有跨模型上下文持久化，历史由客户端携带，属于表述夸大。
- **VCPClawMail 轮询间隔**：manifest 声明轮询间隔默认 60000ms，代码实际以 5 分钟为下限（能力十六局部异常）。
- **AgentDream 插件内审批函数**（非异常记录，不计入计数）：插件里的 `approveDreamOperation` 与 `rejectDreamOperation` 是 not_implemented 占位，真实审批执行落在管理路由 `routes/admin/dream.js`，以可执行路径为准，整条链完整。

### 暂缓与外部依赖

- **浏览器连接选择**。ChromeBridge 可显式选取客户端或 Profile。按 Agent 自动隔离的部署效果仍待验证。见[独特功能](../独特功能/VCPToolBox-独特功能调查笔记.md)。
- **VCPForumOnline 在线论坛**：以 `.block` 禁用，功能比文件版更全，含私信、点赞、编辑、搜索与未读追踪；当前主链以文件版 VCPForum 为准（`暂缓`）。
- **默认关闭/禁用机制**：下列能力默认关闭或禁用，它们在真实部署中的推荐配置组合尚未验证。
  - AgentDream：插件以 `.block` 默认禁用；
  - 托管浏览器：`VCP_BROWSER_RUNTIME_ENABLED=false`；
  - 推理内容转正文：ReasoningToContent 默认关闭；
  - 隐私保护：privacyProtection 默认关闭；
  - TaskAssistant：`globalEnabled=false`；
  - 模型重定向：ModelRedirect.json 在本快照中不存在。

  这些主链在默认或文档配置下代码完整，开箱可用还需补齐上述默认关闭项。
- **外部依赖**。VCPEverything 需要 Everything HTTP 服务。邮件插件需要对应账号配置，仓库文档与金融数据插件依赖上游网络。日记摄取和新查询向量化还需可用的 Embedding 服务。

### 人类工具接口与桌面端的交接

[VCPChat 工具箱](../独特功能/VCPChat-独特功能调查笔记.md)提交 JSON，独立监听器校验专用凭据及工具范围，随后交由插件管理器执行。截图预处理则在服务内部直接分派 ScreenPilot。详见[外部协作](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md)与[对话请求](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)。

### 未覆盖类目

- **插件细节**：定时类插件（ScheduleManager、TimedTaskQuery 等）的后台调度、各插件内部的参数校验、路径处理与命令拼接，以及 ImageServer 的路径 key 比对逻辑，本次未逐一深入。
- **能力卡局部子项**：以下局部子项未逐行验证或未核对。
  - VCPClawMail 的 listEmails、readMail、sendMail 主体，以及 getDataDir() 的实际路径；
  - LightMemo 各列的实际结果、JEV 与外部重排服务的有效评分覆盖。
  - MagiAgent 的 `/MagiAgent/:id` 回调端点鉴权；
  - UserAuth 在 `chatCompletionHandler.js:363-374` 处另一 code.bin 读取点的用途；
  - SkillBridge 的 vcp_fold 在 system prompt 端的实际展开，以及 FileOperator 的 Ink 模式具体命令名。

### 共性未验证

- **静态证据为主**：本汇总的主链结论都来自静态代码阅读；记忆召回质量、梦境叙事、媒体渲染、托管浏览器进程行为、任务调度长跑，以及主题、无障碍与键盘的运行态均未做运行验证。
- **分布式与外部执行**：分布式节点的断线、重连、在途文件与取消竞争，SSH 会话中断，AICodeWorker 的真实取消与工作区写入，以及 SnowBridge 的断线语义都未运行验证；托管浏览器的登录态、Profile 隔离、私网与云元数据防护同样未验证。
- **安全边界**：`/plugin-callback` 未鉴权且 `plugin_callback_forward` 未绑定来源，两者的实际利用面未做端到端验证；白名单路由绕过 Bearer 的利用面与 PowerShellExecutor 关键字黑名单的绕过空间同样未做端到端验证，Docker 下 `SANDBOX_BACKEND=docker` 的可用性也未验证。
- 记忆专题覆盖当前可执行入口。其余能力的详细取证日期见各来源，部分插件、渠道与界面细节来自 11 月的静态调查。

## 来源笔记索引

- [产品结构与设计基因调查笔记](../产品结构与设计基因/VCPToolBox-产品结构与设计基因调查笔记.md)
- [检索增强与认知编排调查笔记](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md)
- [Agent 工具调查笔记](../Agent工具/VCPToolBox-Agent工具调查笔记.md)
- [Agent 角色配置调查笔记](../Agent角色/VCPToolBox-Agent角色配置调查笔记.md)
- [Chat 调查笔记](../Chat/VCPToolBox-Chat调查笔记.md)
- [Chat UI 调查笔记](<../Chat UI/VCPToolBox-ChatUI调查笔记.md>)
- [LLM 渠道管理调查笔记](../LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md)
- [仓库分布调查笔记](../仓库分布/VCPToolBox-仓库分布调查笔记.md)
- [会话与消息管理调查笔记](../会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md)
- [外部执行体与应用协作调查笔记](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md)
- [媒体创作调查笔记](../媒体创作/VCPToolBox-媒体创作调查笔记.md)
- [对话请求与上下文调查笔记](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)
- [应用界面基础设施调查笔记](../应用界面基础设施/VCPToolBox-应用界面基础设施调查笔记.md)
- [独特功能调查笔记](../独特功能/VCPToolBox-独特功能调查笔记.md)
- [上下文编译与提示词工程调查笔记](../上下文编译与提示词工程/VCPToolBox-上下文编译与提示词工程调查笔记.md)
- [生成式输出与运行时调查笔记](../生成式输出与运行时/VCPToolBox-生成式输出与运行时调查笔记.md)
- [特色功能贡献统计](../AI客户端特色功能贡献统计.md)
