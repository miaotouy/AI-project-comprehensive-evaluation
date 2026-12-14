# LobeHub 已调查能力汇总

> 汇总对象：`LobeHub`（canary）
>
> 汇总更新日期：2026-12-11
>
> 依据：17 份单项目调查笔记；证据快照与范围见下文
>
> 汇总方法：按能力聚合来源笔记，分开列出当期复核范围与历史证据
>
> 汇总范围：聊天、Agent、执行体协作、创作与仓库组织；覆盖范围以各来源笔记为准
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

LobeHub 是聊天与 Agent 工作台。Web SPA 与 Electron 提供交互界面；服务端管理会话、角色、工具和运行记录；CLI 既可操作产品接口，也可承载第三方运行时。模型请求交给供应商适配层。角色配置和运行身份派生出当前回合的工具集与执行位置，工作区成员可以保有各自的设备选择。

## 证据快照与可查主题

| 代码快照 | 覆盖范围 |
| --- | --- |
| `512b68c92ff22836e3006eef583dbaffae6a1a02` | 仓库分布全篇；下表五个专题的定向复核部分 |
| `67aaf17da1f43f0b5c851794b796a92d3258b86b` | 其余 11 篇专题，以及五篇混合快照笔记中明确标记的章节 |

| 主题 | 当前快照确认的实现 | 来源 |
| --- | --- | --- |
| 会话 | 侧栏来源按 Agent 持久化；预读与挂载共用列表查询；Channel 运行按频道另读。 | [会话与消息管理](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md) |
| 角色与环境 | 创建表单同时提供原生角色与第三方运行时入口；工作区成员的个人设备选择可单独持久化，并在运行配置中合并。 | [Agent 角色](../Agent角色/LobeHub-Agent角色配置调查笔记.md) |
| 工具 | 用户自定义 MCP 的默认发现改为明确开启或当轮激活；异构 MCP 桥可查找与调用 LobeHub 工具，审批范围限于可自动执行的工具。 | [Agent 工具](../Agent工具/LobeHub-Agent工具调查笔记.md) |
| 上下文 | Agent 在上下文编译后检查压缩预算，按缓存状态与摘要模型选择压缩路径；同一占位行承接后续模型步骤。 | [对话请求与上下文](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md) |
| 外部协作 | 托管 Agent 可凭作用域密钥领取收件箱运行并回复；结果回写原 Topic。 | [外部执行体与应用协作](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md) |

仓库统一口径为 **28,541** 个跟踪文件、**25,687** 个源码文件 / **4,101,304** 行、**980** 个文档、**8,387** 个测试文件。TypeScript 占源码行 **98.60%**，最大两处源码区为 server 和 features。来源：[仓库分布调查笔记](../仓库分布/LobeHub-仓库分布调查笔记.md)。上述能力为静态源码复核；真实部署、跨设备切换、流式时序与供应商缓存效果仍待运行观察。

## 完成度速览（旧快照）

功能能力共 55 项（正文 52 项 + 文末边界小节 3 项声明不符/入口级能力），按证据状态统计：

- 主链确认：9 项（约 16%）——已在该证据快照复查完整主链
- 静态源码确认：37 项（约 67%）——入口、状态与执行链源码可循
- 入口确认：3 项——入口与主结构存在，完整往返未逐平台/逐场景走通
- 归并已有类目：5 项——能力已并入其他类目笔记，本文件只记一行指认
- 声明不符：1 项
- 暂缓：0 项

合计 55 项。已贯通确认面（主链确认 + 静态源码确认）46 项，约 84%；其余为入口级或边界/待验证项，集中在文末"已知边界与待验证事项"，不在正文反复出现。Agent Groups / Pages 另带入口确认标记，统计时并入归并已有类目计数，避免重复。

证据口径：本节计数归属旧快照。主链确认与静态源码确认以可追踪的入口、状态、执行和结果处理为依据；运行验证单独记录。

## 功能能力摘要（旧快照）

### 角色与上下文

- **Agent 配置模型（LobeAgentConfig 四层）**：单个 Agent 对象含人格/元数据（另有 profile 角色档案）、模型偏好（model+provider+params）、对话配置（chatConfig 超过 40 个可选字段）、外部能力（plugins/knowledgeBases/files/tts/agencyConfig）四层；模型参数写在 Agent 内部不在 Session 级，并支持 provider 字段单独覆盖。Graph Agent 的开关和行为图归角色的 agencyConfig 管理。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)

- **人格与开场行为**：Agent 保存核心身份、少样本和开场配置；开场白在空话题实时渲染，独立于消息历史。少样本字段可随导入、复制和评估快照保存，普通聊天请求注入入口本次未找到。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记 §3.2](<../Agent角色/LobeHub-Agent角色配置调查笔记.md#32-少样本与开场>)

- **模型与推理偏好**：推理强度优先读取匹配渠道与模型的话题固定值，群组中还须匹配所属 Agent；缺失或不匹配时回退个人模型实例默认值；显式子 Agent 强度按字段覆盖所选结果。普通 Agent 的旧强度字段在合成时剥离，其他思考、历史和缓存配置继续由 Agent 提供；模型能力表决定最终发出的字段。浏览器与服务端共用解析规则，服务端同模型运行冻结事实，设置变更在后续新运行生效。证据状态：静态源码确认（已贯通配置、落库与请求交接）。来源：[Agent 角色配置调查笔记 §4.2.1](<../Agent角色/LobeHub-Agent角色配置调查笔记.md#421-推理配置的入口持久化与优先级>)、[Chat UI 调查笔记](<../Chat UI/LobeHub-ChatUI调查笔记.md>)

- **上下文、历史与压缩配置**：chatConfig 控制历史条数（enableHistoryCount/historyCount）、maxTokens、上下文压缩（enableContextCompression/compressionModelId）、上下文缓存开关（disableContextCaching）、搜索（searchMode/useModelBuiltinSearch/searchFCModel）、记忆（memory.enabled/effort/toolPermission）与 toolResultMaxLength（默认 25,000 字符）。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)

- **外部能力绑定**：插件为三态（bare string/pinned/auto/disabled），知识库、文件附件、Agent 专属 TTS 与异构 Agent 绑定（agencyConfig：设备级工作目录/异构 provider）均挂在 Agent 对象上。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)

- **Personal Memory 的主动维护与工具化检索**：用户事实按身份、偏好、经历、活动、情境五层持久化并建立向量索引；用户主动分析或小时工作流按层提取（另有记忆合并与画像更新两条独立管线），开启记忆的 Agent 才会获得可搜索、分类查询和读写的 Memory 工具。检索结果在工具循环中按需回注，不是发送前固定注入或已确认的多阶段认知编排。证据状态：主链确认（静态）。来源：[检索增强与认知编排调查笔记](../检索增强与认知编排/LobeHub-检索增强与认知编排调查笔记.md)

- **上下文拼装与发送预处理**：发送层从编辑器数据提取 skills/tools/mentions/文件引用并预加载选中工具内容（不伪造工具调用占位消息），operationContext 承载 group/thread/page 文档维度并绑定具体 conversation，user memory 有注入点。证据状态：主链确认（发送链前端侧）。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)

- **共享 Mecha 决策内核**：浏览器与服务端各自采集 store/数据库事实，再共同使用 `packages/mecha` 解析 Agent 配置、上下文快照、工具规则和模型参数；宿主仍分别持有 transport、锁、持久化和 UI 状态。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)、[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **命令总线与上下文压缩**：Command Bus 处理 /compact（转独立 compression operation：服务端建压缩组→LLM 摘要流式回填→收口）、/newTopic（可注入 <refer_topic> 节点）与 /goal 注入；最终 token 截断在 Agent runtime/Gateway 侧，发送前 Token 明细条只是估算。压缩完成后运行时会保留 prompt headroom，并抑制同一上下文的连续重复压缩。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/LobeHub-ChatUI调查笔记.md>)

- **内置 Agent 方向与导入兼容**：不硬编码多套完整角色预设，角色人格经 ChatGroupWizard 六类群组模板、Agent 市场导入、Agent Builder 建议芯片与 project-coordinator 内置 Agent 引入；市场导入与 JSON 导出（generateFullExport）有路径，SillyTavern/AIO Hub 无官方迁移路径。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)

- **会话绑定与请求时解析**：发送时实时读 Agent 配置（会话不保存配置副本），消息与 Topic 保存 model/provider 快照防漂移；regenerate 是删除-重生成（覆盖语义、切新分支，与保留旁支的实现不同）；systemRole 是单字符串，无提示词块分组。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)

### 会话与消息

- **会话定位与分桶（messageMapKey）**：会话由多维坐标 ConversationContext 压平的 messageMapKey 分桶定位（main/thread/group/group_agent/page 等 scope）；本地分桶比服务端缓存 key 更细（多 documentId/subAgentId 维度），query.ts 用 representableBucketKey 防御两者不同构。证据状态：静态源码确认。来源：[会话与消息管理调查笔记](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md)、[Chat 调查笔记](../Chat/LobeHub-Chat调查笔记.md)

- **双层 Zustand store 架构**：全局 ChatStore 独占写入消息转写副本并派生展示列表，经本地副本层持久化；会话级 ConversationStore 订阅并单向镜像同一桶，局部写动作先转发回全局。主聊天 Provider 省略消息数组参数；显式传数组仅用于静态转录，关闭同步。store 实例跨 topic 存活，切换时原地重置 UI-only 状态。证据状态：静态源码确认。来源：[会话与消息管理调查笔记](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md)、[消息渲染调查笔记](../消息渲染器/LobeHub-消息渲染调查笔记.md)

- **消息数据形状与树重建**：消息是带 parentId/threadId/groupId 的扁平数组，渲染前经 conversation-flow.parse 重建树（压缩组 parentId 重定向、孤儿兜底、dual-form 新旧链接形态兼容）；分支激活指针存在父消息 metadata.activeBranchIndex，BranchResolver 解析；工具调用与结果是独立持久化消息行，删除组消息需连带收集工具结果行。证据状态：静态源码确认。来源：[会话与消息管理调查笔记](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md)

- **Topic 生命周期与检索**：Topic 支持创建、切换、删除、收藏、完成、导入和复制，列表分页默认每页 20。全文搜索统一经过 FTS facade：默认 PostgreSQL BM25，可选 Elasticsearch 只召回候选，再由 PostgreSQL 按用户、工作区与可见性水化；树修复保持“诊断只读、修复显式”。消息级检索端点未挂接聊天 UI。证据状态：静态源码确认。来源：[会话与消息管理调查笔记](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md)、[检索增强与认知编排调查笔记](../检索增强与认知编排/LobeHub-检索增强与认知编排调查笔记.md)

- **发送主链与 operation 状态机**：一次生成 = 全局 ChatStore.sendMessage 铸造 topic/message id、构造临时消息与 operation，再按 runtime 三分流（异构 CLI / Gateway / client agent）；operation 是前后端任务交接的载体，按用途分四组常量（AI_RUNTIME/INTERIM_LOADING/INPUT_LOADING/QUEUE_BLOCKING）。证据状态：主链确认（前端侧）。来源：[Chat 调查笔记](../Chat/LobeHub-Chat调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)

- **同会话串行队列与排队反馈**：QUEUE_BLOCKING_OPERATION_TYPES 运行期间新发送会 enqueueMessage 排队（含新建 topic 的 _new 桶与铸造中 topic 桶双重探测），QueueTray 提供"立即发送"取消排队；operations 刻意全局保存以支持多 Agent/Topic 并行生成。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/LobeHub-ChatUI调查笔记.md>)

- **Gateway Mux 与排队让行**：实验开关下，同一 gateway URL 与 owner/分享身份复用一条 WebSocket，并按 operation 订阅；顶层 Gateway run 收到排队标记后会在决策点以软中断交还 turn。事件处理器以顺序队列和缓冲器避免占位拉取、chunk 与终态刷新越序。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)

- **流式事件与完成回写**：runAgent 消费 step_start（服务端 uiMessages 快照整体替换，DB 扇出落后于 WS 推送时以推送为 Source of Truth）、visible_output_end、agent_runtime_end（落库快照）；完成事件并行触发桌面通知与 markTopicUnread；审批需人工时置 waitingForHuman 并触发角标通知。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)、[Chat 调查笔记](../Chat/LobeHub-Chat调查笔记.md)

- **工具审批/干预与任务恢复**：conversationControl.ts 按 #shouldUseGatewayResume 二分，Gateway 分支发起新 op 携带 resumeApproval/resumeToolResult，本地分支用 internal_createAgentState 重建状态，异构 Agent 的 AskUser 中断经 IPC（本地）/tRPC（远程 Redis stream）回送。两条审批路径等价性未运行验证，见末尾小节。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)

- **退出恢复（Gateway 重连）**：topic.metadata.runningOperation 在页面加载时被 useGatewayReconnect 捕获，刷新 JWT、新建 WebSocket 并回放事件，把 UI 重新挂到仍在跑的服务端任务。证据状态：静态源码确认。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)

- **Chat 界面交互工作台**：Topic 侧栏（单击/双击 250ms 定时器区分导航与开 tab、拖拽引用、未读点、运行/失败/等待人工图标、草稿提示）+ Lexical Composer 工作台（草稿按会话恢复、输入历史按 user×agent、IME 组合态、mention/slash/action tag、语音消息，以及功能开关控制的实时听写）+ 发送前配置（Token 明细、推理强度预设、模型切换）+ 生成中保留停止、允许排队且有后续内容时并排发送与停止，以及排队托盘 + 消息操作与分支导航 + 审批卡片全局快捷键（1/2/↑/↓/Enter，radiogroup 语义）+ 桌面通知深链回 Topic。UI 行为与跨 tab 同步等未验证项见末尾小节。证据状态：静态源码确认。来源：[Chat UI 调查笔记](<../Chat UI/LobeHub-ChatUI调查笔记.md>)

- **对话导出与分享**：把站内复制/导入/转发（cloneTopic/importTopic/forwardTopic，数据库内完成、无交付文件）与四格式导出（截图 snapdom / 文本 Markdown / PDF 服务端 pdfkit / JSON simple+full）与链接分享（topic_shares 表 + /share/t/:id 公开页）明确分成两个面；分享页实时读取源 topic 的消息；JSON full 与 importTopic 构成可往返导入链（非无损：不导入文件关联/翻译/TTS/压缩组）。OSS 默认隐藏链接分享入口，见末尾小节。证据状态：静态源码确认。来源：[对话导出与分享调查笔记](../对话导出与分享/LobeHub-对话导出与分享调查笔记.md)

- **消息渲染与输出呈现**：conversation-flow 三阶段 parse 把消息树压成 flatList，virtua 虚拟列表按 role 分派渲染；Markdown 静态/流式两条路径、Lobe 自定义标签（lobeArtifact/lobeThinking 等）、代码块/Mermaid/HTML artifact、工具渲染注册表（Render/Inspector/Streaming/Intervention/Placeholder/Portal）、assistantGroup 把工作过程折叠为分组展示。证据状态：静态源码确认（源码规模约 2.35 万行，覆盖远超 chat bubble）。来源：[消息渲染调查笔记](../消息渲染器/LobeHub-消息渲染调查笔记.md)

### 生成与创作

- **Artifact 协议与 Portal 投影**：私有标记协议驱动消息内卡片和右侧 Portal，可渲染 HTML、React、SVG、Mermaid 与 Markdown，并支持流式更新。普通 Artifact 的事实源仍是消息文本；HTML Artifact 另有共享打包核心与 CLI 发布入口，发布器返回 revision 和公开 URL，实际发布后端由业务槽提供，OSS 默认槽不可用。证据状态：静态源码确认。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/LobeHub-生成式输出与运行时调查笔记.md)、[对话导出与分享调查笔记](../对话导出与分享/LobeHub-对话导出与分享调查笔记.md)

- **Cloud Sandbox 代码执行**：内置 lobe-cloud-sandbox 工具 13 个 API（executeCode/runCommand/文件操作与导出），远端沙箱执行 Python/JS/Shell，文件可导出为持久化文件对象并登记 work 资产；写文件/执行类工具（executeCode/writeFile/editFile/moveFiles/runCommand）标注 humanIntervention: required 逐个审批。沙箱网络隔离未运行验证，见末尾小节。证据状态：静态源码确认。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/LobeHub-生成式输出与运行时调查笔记.md)、[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **文档工作区（G4 可编辑对象）**：Lexical 富文本编辑器 + 服务端 EditorRuntime（pageCollab 会话、带开关的 Yjs 房间协同），documents 表 content+editorData 双格式；历史快照（saveSource 五类：autosave/manual/restore/system/llm_call）+ 历史对比 + 编辑器内 diff 节点接受/拒绝 + Redis 租约式编辑锁；模型经 Page-Agent/lobe-agent-documents 工具结构化修改同一对象（节点 ID 寻址、load rules 上下文回流），构成 G4 级可编辑工作区（能力等级 G3–G4 并存）。证据状态：静态源码确认。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/LobeHub-生成式输出与运行时调查笔记.md)

- **图像/视频创作工作台**：单一工作台按 generationTopics→generationBatches→generations 三层对象持久化每次创作，挂 asyncTasks（任务状态/超时兜底）与 files（S3 资产，globalFiles hash 去重）；lambda（事务建行、fire-and-forget 触发）/async（实际调模型）双路由，视频另有 webhook 与后台轮询双完成路径；客户端 SWR 指数退避轮询（1s 起、每 5 次翻倍、30s 封顶）；服务端在成功收口前以条件更新填补空主题封面，客户端只刷新；视频对话式编辑核验同主题/模型/渠道及交互句柄，结果保存来源生成 id 并展示版本；Agent 经 builtin-tool-image-generation 4 API 发起生成并把结果以 markdown 图片标签回流聊天。实现完整，部分子面（用户侧取消入口、视频 Agent 工具、工作台→聊天回流、OSS 计费）未找到或为 stub，见末尾小节。证据状态：静态源码确认。来源：[媒体创作调查笔记](../媒体创作/LobeHub-媒体创作调查笔记.md)

### Agent 运行时与外部协作

- **工具目录与注册**：packages/builtin-tools 是一个 42 项的静态注册表，manifest 本体来自 39 个 @lobechat/builtin-tool-* 包（每项含 identifier/manifest/隐藏与可发现状态/动态解析入口），manifest 类型 builtin/default/markdown/mcp/standalone 决定 schema 来源；humanIntervention/work 等框架字段在生成模型可见 schema 时被剥离不泄露给 LLM。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **工具发现与注入**：ToolsEngine.generateTools 统一裁剪"模型能看到什么工具"，规则由 enableChecker 执行（显式激活→平台过滤→声明式规则表）；chat/agent/custom 三模式规则与默认工具不同，chat mode 强制关闭显式激活、图像生成必须 pinned 才注入，agent mode 为 bot 会话注入消息工具、为群组注入 supervisor 编排工具。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **工具审批策略**：checkInterventionNeeded 执行固定顺序九阶段判定（安全黑名单 always 优先且不可绕过→动态规则→headless 特殊放行→required→静态 always→自动运行→未知 manifest→白名单→manual）；批准后进入 waiting_for_human 状态机，待审批工具消息持久化在数据库，前端按工具调用 chunk 与审批事件渲染卡片。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **工具执行位置与隔离**：ToolExecutionService.executeTool 分派：builtin 走 BuiltinToolsExecutor；MCP 按 mcpParams.type 分三路（cloud 走 market/discover gateway、stdio 在设备网关配置且在线时转发到用户设备、否则本地进程内）；所有路径执行前查 connector 权限表，disabled 一律硬拒绝；local-system 客户端执行收敛为共享运行时，桌面端另有 Local Sandbox 执行环境；结果默认按 25,000 字符截断（lobe-agent-documents 例外），超长结果另由服务端归档进 topic document 虚拟文件系统并按同一套行号窗口回注。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **内建工具清单与风险面**：30+ 项内建工具逐项核对 humanIntervention 默认值：lobe-browser（点击/填表/导航零审批）、lobe-local-system（runCommand 为 required、文件类走 pathScopeAudit dynamic）、lobe-message（updateBot/uninstallMessenger 零审批）、lobe-creds（发起第三方 OAuth 零审批）等构成风险面；lobe-cloud-sandbox 写入类 required；lobe-goal 仅 /goal 前缀触发且 always 审批；lobe-image-generation 需 pinned。部分条目字段未逐条核实，见末尾小节。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **扩展机制与信任边界**：扩展经 connector 接入；MCP 三种 transport（http/stdio/cloud）与认证（none/bearer/oauth2）；桌面 stdio MCP 无沙箱隔离（等同本机子进程）；凭据 AES-GCM 加密且未发现跨 connector 复用 token 的路径；Market/Discover gateway 是分层防御最后一环；Composio 支持工作区成员代表 owner 账户调用。DiscoverService 内部与 OAuth scope 运行期收窄未验证，见末尾小节。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **子 Agent 与任务委派**：callSubAgent 是异步 deferred 模型（fork 独立 async operation，父操作转入 waiting_for_async_tool，完成回调回填，启动失败则直接返回失败）；嵌套阻断三层防御（manifest 层删工具/执行体自检/runtime 兜底）；isolated thread 隔离、inheritMessages 默认 false；runInClient 显式选择桌面本机/服务端执行；execSubAgents 并发上限 15、群组 broadcast 无并发上限；客户端 AbortController 级联与服务端轮询式取消存在结构性差异。inheritMessages 转发与 callSubAgent 默认超时待验证，见末尾小节。证据状态：静态源码确认。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **外部执行体统一托管（异构 Agent）**：14 种本地执行体（含 Copilot 与 DeepSeek Harness）+ 4 种 runtime 传输（Claude Code SDK、Cursor ACP、Droid ACP、DeepSeek Harness）+ OpenClaw/Hermes 平台任务，adapter、spawn、AskUser 桥、内建 MCP 与 Codex 协议生成物统一收进 `packages/heterogeneous-agents`；ACP 走共享 stdio 客户端并按请求协商权限选项。统一事件模型覆盖文本、推理、工具、todo、subagent、文件变化、额度、干预与终态；浏览器 MCP 工具桥让外部 Agent 操作内置浏览器。证据状态：主链确认（静态）。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)

- **Agent Share 访客运行**：Agent 可通过链接向已登录访客开放独立聊天。访客 topic 与创建者会话隔离，分享配置限制主题数、回合数、工具/API、模型和错误详情可见性；分享面拆成 `shareChat` 路由族与运行期 gate；工具装配与实际执行双重门禁拒绝设备、凭据、子 Agent 及未授权数据访问。证据状态：主链确认（静态）。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)、[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)

- **Connector 与业务应用**：Connector 以个人/Workspace/Agent scope 保存持久连接，支持 OAuth2/bearer/API key/自定义 header，凭据经 KeyVaultsGateKeeper 加密；工具权限为 auto/needs_approval/disabled，客户端只拿 manifest、服务端调用时解密；Composio 预置 24 种业务应用类型。逐应用可用性未验证，见末尾小节。证据状态：静态源码确认。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)

- **Bot 平台 / Messenger / 设备网关**：Slack/Discord/Telegram/WeChat 等平台安装、绑定、webhook/gateway 与 outbound 已存在（微信走二维码登录），BotCallbackService 校验平台 webhook/QStash 回调并投递 execAgent 队列模式，步骤进度与完成结果回投平台；设备网关把服务端任务路由到桌面设备并反向执行 iMessage 等设备侧消息 API。逐平台完整线程往返未走通，见末尾小节。证据状态：入口确认。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)

### 渠道与调度

- **LLM 渠道数据模型**：渠道建模为 PostgreSQL 的 ai_providers 记录、模型为 ai_models 的 providerId+modelId 组合；Provider 与模型始终成对选择，不按裸模型名在请求失败后寻找另一家 Provider；同一内置 Provider 只保存一组 keyVaults；个人/工作区作用域内 ID 唯一。证据状态：静态源码确认。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)

- **渠道配置生命周期与管理入口**：内置 Provider 目录、服务端环境变量与用户数据库配置三层运行时合并，用户值优先；Web 设置页可查看/新增/编辑/启停/删除/模型管理/连接测试，CLI 提供 Provider list/view/create/edit/config/test/toggle/delete，桌面端复用同一 SPA 设置页；内置与自定义渠道编辑入口分流。面向用户的配置文件、复制渠道、Provider 专用导入导出未找到，见末尾小节。证据状态：静态源码确认。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)

- **协议适配与模型目录**：自定义 Provider 通过 sdkType 选择 OpenAI、Anthropic、Google、Bedrock、Azure、Ollama、Router 等协议适配器；内置目录已包含 Meta AI 与 Unsloth。模型来源由 builtin、remote、custom 与环境变量差量合并，Agent、Topic、Message 分别保存 Provider 与模型，新 Topic 会快照 Agent 选择以防漂移。证据状态：静态源码确认。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)

- **多 Key 与重试**：API Key 字符串可用逗号表达多个 Key；服务端多 Key 默认随机、可 API_KEY_SELECT_MODE=turn 改轮询，客户端固定随机；多 Key 设计上不做失败计数、健康状态、熔断或主动换 Key；Agent Runtime 默认对可重试错误重放 5 次（最多 6 次 attempt），指数退避 1s 起、上限 30s，固定同一 Provider 与模型。证据状态：静态源码确认。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)

- **RouterRuntime 与故障转移边界**：通用 RouterRuntime 支持一个逻辑 Provider 内按 option 顺序 fallback、option 可切换底层 apiType；当前开源 lobehub Router 配置的 routers() 返回空数组，普通 Provider 不因此具备跨渠道故障转移；权重、成本、延迟、健康感知只出现在可注入扩展面上。证据状态：静态源码确认。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)

- **凭据、连接测试与可观测性**：Provider 凭据以 AES-GCM 密文存 PostgreSQL，跨实例恢复需保持同一 KEY_VAULTS_SECRET；fetchOnClient 场景会把解密后的运行时配置下发到浏览器内存；连接检测只对指定模型发送一次最小非流式请求、结果仅保留在当前 UI 状态、不写入调度健康表；全量数据导出含 aiProviders/aiModels，但导出的 Provider 凭据仍是数据库密文。证据状态：静态源码确认。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)

### 独特与差异化能力

本小节保留独特功能笔记的能力卡标题与证据状态（沿用独特功能类目指南定义）。

- **能力一：Schedule——任务调度与自动化（主链确认）**：任务、task topic 与 Brief 构成持久化的隔离日程运行；执行端重验状态，未解决 urgent Brief 会阻止下一轮，heartbeat 另以延迟 tick 续接。任务变更另写活动日志，当前状态仍以 tasks 行为权威。归档与回收站过滤阻止隐身任务启动；列表批量动作支持逐项反馈、乐观更新与撤销，任务和关联 topic 可一起恢复，已中断运行不会因状态撤销自动复活。生产 QStash 与运行中中断仍未验证。来源：[主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/LobeHub-主动Agent与后台任务调查笔记.md)、[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)、[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)

- **能力二：Personal Memory——白盒个人记忆（主链确认）**：完整主链：对话 topic→Upstash Workflow（hourly/用户触发）→CEPA+Identity 五层提取→1024 维向量入库（HNSW）→lobe-user-memory 工具 9 API 读写→记忆管理页面逐条编辑；五层（身份/偏好/经历/活动/情境）+ 版本化合并策略 + 来源追踪 + 用户逐条编辑的对象模型在本样本中无对应实现；记忆工具同时是 Agent 可写面（read-only/read-write 权限）。hourly 扫描资源消耗与提取质量未运行验证，见末尾小节。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)

- **能力三：Agent 运营——Brief 汇报与 Work 产物（主链确认：Brief/Work；入口确认：统计）**："reports on your entire AI team"的实现面：任务完成经 onTopicComplete 程序化合成 briefs 行（decision/result/insight/error + urgent/normal/info + artifacts），HomeInbox 分"Needs you/News"两栏；Work 把文档/任务/外部服务产物统一为带版本与来源谱系的对象（works + work_versions + WorkGallery）；统计页（AgentUsage：7d/30d/90d 用量与成本）与权限页为独立入口。统计数据聚合源未深入，见末尾小节。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)

- **能力四：Agent Builder——对话式 Agent 配置（主链确认）**：内置 agent-builder 角色 + lobe-agent-builder 工具（读模型/搜工具/装插件/改配置），同族 Agent/群组管理工具被剥离避免改到 builder 自己；写侧操作（装插件）注释明确"ALWAYS REQUIRES user approval even in auto-run mode"，配置变更经 AgentBuilderProvider 实时作用于目标 Agent；另有群组版本 group-agent-builder。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)、[Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)

- **能力五：Goals——带验收计划与有界自动修复的目标闭环（主链确认）**：/goal 命令→lobe-goal.createGoal（humanIntervention: always，仅 /goal 前缀注入，模型不能自行触发）→创建任务话题并启动 goal 循环→有界自动修复/验证（goalLoop/settle/sweep）→用户验收；目标定义、预算与生命周期保存在独立的 goals 表，task 只是可选执行载体；目标图另保留拆解节点、关系、决策、Work 证据与事件。轮次与花费双上限防失控。真实任务运行表现未验证，见末尾小节。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)

- **异构 Agent 统一托管（主链确认）**：14 种本地执行体与 OpenClaw/Hermes 都成为一等执行对象，经 driver + stream adapter 统一为 operation/message；完整执行链见“Agent 运行时与外部协作”小节。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)、[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)

**归并已有类目项**：

- Agent Groups（群组对象与模板）——已归并到 Agent 角色笔记与群聊会话类目；本次确认群组路由与成员编辑面。状态：入口确认/归并已有类目。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- Pages（文档协作写作）——文档对象链已归并到生成式输出与运行时笔记；本次确认 page/:id 路由与 PageEditor 产品表面。状态：入口确认。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- Agent 市场/Community（hires 面）——市场导入链已归并到 Agent 角色笔记 §7，本次只作运营盘点组成部分。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- 插件、知识库、搜索、设备工具——回链 Agent 工具笔记，不再重复。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- image/video 创作工作台——README 之外独立创作面，独特功能笔记原不展开，已归并到媒体创作类目并完整覆盖。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)、[媒体创作调查笔记](../媒体创作/LobeHub-媒体创作调查笔记.md)

独特功能笔记建议将 Schedule、Personal Memory、Agent 运营（Brief+Work）、Goals 计入特色功能贡献统计（标签：主动 Agent、记忆演化、活对象），详见[特色功能贡献统计](../AI客户端特色功能贡献统计.md)。

## 应用界面基础设施（旧快照）

- **应用界面基础设施**：界面建立在 @lobehub/ui、antd-style 与 antd 之上，技术栈含 next-themes、motion、virtua 和 Lexical。弹窗与提示主通道已迁向 base-ui 命令式接口，ImperativeModal 等局部兼容组件仍有消费，antd 静态方法层（AntdStaticMethods）已从仓库移除，字体回退列表等新增设置分区进入外观配置。主题由明暗模式、用户色彩设置与首屏脚本共同完成；错误处理分布在路由错误屏、安全边界、启动边界与动态分包监听。移动端有独立路由树和构建产物，桌面端同步明暗模式到 nativeTheme。来源：[应用界面基础设施调查笔记](../应用界面基础设施/LobeHub-应用界面基础设施调查笔记.md)

## 已知边界与待验证事项（旧快照）

### 声明不符

- **Project（按项目组织）**：projects 实体（projects/projectAgents/projectChatGroups/projectKnowledgeBases/projectCompletionReviews 五张表 + tRPC CRUD + CLI 命令 + project-coordinator 内置 Agent）已落地，实体侧为主链确认（静态证据）；话题侧"按项目组织"仍以工作目录为键，两套"项目"语义并存，关联链（topic 如何归属 projects 表）未走通。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)

### 入口确认未闭合

- **IM 网关 / Bot 平台**：平台注册、OAuth 安装、webhook、cron 保活确认存在，但"用户在 IM 发消息→绑定 Agent 会话→回复回 IM"的单平台完整往返与 bot 会话持久化语义未逐一走通。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)、[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)
- **Workspace**：workspaces 表 + /:workspaceSlug/* 路由镜像 + 成员/预算/审计/配额设置页 + 共享设备池确认；成员/权限/预算主链（邀请、角色、配额执行点）未逐个验证。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- **Agent 运营的 hires 面与统计页**：Agent 市场/社区"雇用"链路未单独走通，统计页数据聚合（usage 记录写入与汇总）未验证。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- **Agent Groups 群体编排运行链**：群组作为多 Agent 并行协作入口已确认，但群体编排运行链不在本次范围；Pages 的"多 Agent 同页协作"运行链（协作者如何进入同一文档会话）未验证。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)

### 暂缓与外部依赖

- **QStash 生产接线**：任务自动化在生产环境（QStash）的运行表现、/schedule-dispatch 与 Vercel cron 的实际接线未验证（本地代码只见入口与 fan-out 逻辑）；Personal Memory hourly 扫描的资源消耗与提取质量未运行验证。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- **OSS 闭源扩展点**：媒体创作的计费/配额/完成通知为闭源 stub（ENABLE_BUSINESS_FEATURES=false，charge*/notify* 均为 no-op），付费工作区行为只能从调用点与类型推断；聊天头部的链接分享入口（SharePopover）同样受该开关隐藏。来源：[媒体创作调查笔记](../媒体创作/LobeHub-媒体创作调查笔记.md)、[对话导出与分享调查笔记](../对话导出与分享/LobeHub-对话导出与分享调查笔记.md)
- **外部服务/库依赖**：S3/OSS、PostgreSQL/Redis、sharp/ffmpeg-static、Upstash Workflows/QStash、Composio 等为外部依赖；Composio 预置 24 种业务应用未逐应用验证可用性。来源：[媒体创作调查笔记](../媒体创作/LobeHub-媒体创作调查笔记.md)、[外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)

### 未覆盖类目与未找到项

- **媒体创作**：用户侧取消入口、视频 Agent 工具、工作台→聊天回流入口（sendToChat 类）、recreateImage/recreateVideo 的 UI 调用点均未找到；视频编辑已有来源生成关系，通用图像分支编辑未确认；确认无 generation→Work 关联；未找到 (mobile) 侧 image/video 路由。来源：[媒体创作调查笔记](../媒体创作/LobeHub-媒体创作调查笔记.md)
- **LLM 渠道管理**：面向用户的 Provider 配置文件、复制渠道、Provider 专用 Web 导入/导出、CLI 的复制/导入导出/TUI 均未找到（本次未找到，非项目级绝对不存在）；连接检测结果不写入调度健康表。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)
- **会话与消息**：message.searchMessages 端点存在但未找到聊天 UI 调用；doctor/diagnose 补丁的自动应用路径未读（仅 TopicDoctorModal 人工触发）；全局 messagesMap 是否被 operation 状态选择器之外组件直接订阅未完全排查；多端并发写入合并未覆盖。来源：[会话与消息管理调查笔记](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md)
- **Agent 角色**：普通聊天少样本注入入口本次未找到，评估模型请求如何使用该字段尚未调查；标准采样参数子字段、角色档案逐字段进入提示词或绘图请求的链路尚未展开。记忆检索由检索增强类目承接。推理配置的个人默认值、话题固定值与子 Agent 覆盖已在来源 §4.2.1 贯通。来源：[Agent 角色配置调查笔记](<../Agent角色/LobeHub-Agent角色配置调查笔记.md>)、[检索增强与认知编排调查笔记](<../检索增强与认知编排/LobeHub-检索增强与认知编排调查笔记.md>)
- **对话请求与上下文**：ModelRuntime 实现、各 provider adapter 最终 HTTP 字段、Gateway resume 服务端逻辑均未覆盖；流式缓冲/合并/节流完整链路未验证。来源：[对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)
- **生成式输出**：桌面本地文件全链路与设备网关授权细节未覆盖；diff 节点在 @lobehub/editor 内的生成时机未深挖；Notebook 工具已标记 deprecated（不再注入 LLM 工具）。本地 HTML 发布虽有入口，但依赖开源仓库未提供的业务发布槽。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/LobeHub-生成式输出与运行时调查笔记.md)、[对话导出与分享调查笔记](../对话导出与分享/LobeHub-对话导出与分享调查笔记.md)
- **Agent 工具（细节核实缺口）**：多份 manifest 的 humanIntervention 字段未逐条核实（已标注条目）；DiscoverService 内部（速率限制/参数二次校验）未深入；inheritMessages 转发、callSubAgent 默认超时落点待验证；桌面 Local Sandbox 围栏强度（进程/网络隔离、writable roots）未运行验证。来源：[Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)
- **独特功能运行链**：Goal 循环真实运行表现（轮次/预算触达后的 settle 行为、sweep 巡检接线）、两套"项目"语义的关联链、image/video 工作台与 Work 对象衔接（确认无 generation→Work 关联）未验证。来源：[独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)

### 共性未验证（未运行验证清单）

以下均属方法学约束："未运行验证"仅指未进行黑盒运行、UI 或端到端操作，不否定上述静态源码确认的代码完备性。

- 真实模型调用（各 provider 的 chat/createImage/createVideo）、S3 上传下载、PostgreSQL 事务与 webhook 网络往返。
- 十四种本地执行体与 OpenClaw/Hermes 的安装运行、Windows 进程树终止、SDK/ACP/CLI runtime 切换和真实 resume 行为；进程退出后的会话恢复策略与断线语义。
- Messenger 逐平台签名、附件、线程映射、审批与完整回复往返；微信二维码登录、队列回调与逐平台消息格式；浏览器 MCP 真实登录态、页面安全提示与取消。
- 两套审批恢复路径（Gateway vs 本地 client runtime）的行为等价性。
- UI 行为、键盘可用性、动画、移动端适配与性能；跨 tab 草稿/busy 同步语义；桌面 renderer 崩溃后的白屏/重启/恢复行为。
- 依赖库内部行为：base-ui 弹窗焦点陷阱/自动聚焦/焦点归还/Esc 默认、Toast 堆叠/时长/按 id 更新/桌面位置偏移、antd-style 移动端断点像素值、预设色板清单与色阶生成算法、代码高亮与图表主题完整选项、Web/PWA 推送通知。
- 媒体创作 UI 视觉（网格、进度环、播放器）与 sharp/ffmpeg-static 本机转码/截图输出效果；仓库自带单元测试均未运行（调查约束禁止安装依赖）。

## 来源笔记索引

- [Agent 工具调查笔记](../Agent工具/LobeHub-Agent工具调查笔记.md)
- [Agent 角色配置调查笔记](../Agent角色/LobeHub-Agent角色配置调查笔记.md)
- [Chat 调查笔记](../Chat/LobeHub-Chat调查笔记.md)
- [Chat UI 调查笔记](<../Chat UI/LobeHub-ChatUI调查笔记.md>)
- [LLM 渠道管理调查笔记](../LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md)
- [仓库分布调查笔记](../仓库分布/LobeHub-仓库分布调查笔记.md)
- [会话与消息管理调查笔记](../会话与消息管理/LobeHub-会话与消息管理调查笔记.md)
- [主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/LobeHub-主动Agent与后台任务调查笔记.md)
- [外部执行体与应用协作调查笔记](../外部执行体与应用协作/LobeHub-外部执行体与应用协作调查笔记.md)
- [媒体创作调查笔记](../媒体创作/LobeHub-媒体创作调查笔记.md)
- [对话导出与分享调查笔记](../对话导出与分享/LobeHub-对话导出与分享调查笔记.md)
- [对话请求与上下文调查笔记](../对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md)
- [应用界面基础设施调查笔记](../应用界面基础设施/LobeHub-应用界面基础设施调查笔记.md)
- [消息渲染调查笔记](../消息渲染器/LobeHub-消息渲染调查笔记.md)
- [独特功能调查笔记](../独特功能/LobeHub-独特功能调查笔记.md)
- [生成式输出与运行时调查笔记](../生成式输出与运行时/LobeHub-生成式输出与运行时调查笔记.md)
- [检索增强与认知编排调查笔记](../检索增强与认知编排/LobeHub-检索增强与认知编排调查笔记.md)
