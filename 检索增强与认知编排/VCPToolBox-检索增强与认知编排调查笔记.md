# VCPToolBox 检索增强与认知编排调查笔记

> 调查对象：`https://github.com/lioensky/VCPToolBox`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`9ccb58e2ba4b47498a0a2124751218e0b06fe812`（分支：`main`）
>
> 调查方式：沿服务装配、冷库启动和查询、管理端检索任务复查源码；其余链路保留旧快照证据
>
> 调查范围：当前快照覆盖 Vexus 冷库和管理端记忆脉络；其他检索谱系、Dream 和外部部署观察采用下文标记的旧证据
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 原生冷库与记忆脉络

**冷库保持原有占位符入口，存储实现换成 Vexus 原生 SQLite。** 服务先启动热日记知识管理器，再按冷库开关初始化原生管理器并交给 RAGDiaryPlugin。已有活动代际时直接使用；缺少活动代际且发现旧资产时启动迁移工作进程，迁移发布后接管。原生冷库按知识库各用一个 SQLite 文件，保存可检索片段和向量；运行时监听源文件变动，检索时可按选定库跨文件排序，并按需从源文件展开命中内容。见 `server.js:1339-1358`、`modules/nativeColdKnowledge.js:32-49,173-285`、`modules/coldKnowledgeStore.js:89-97`。

占位符仍分直接召回与门控召回，由预处理器在拼装消息时替换。开关关闭或冷库未就绪时，代码路径另行处理占位符；旧的 TDB 名称仍留在配置和适配层。参见 `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:2372-2415`。旧数据迁移的耗时、代际切换后的召回一致性以及热/冷混合质量尚未测量。

**管理端 API 提供独立的记忆脉络检索任务。** 发起时选择当前索引目录中的范围，提交主查询和可选带权子查询；服务端按管理员身份限定任务读写，并可复用同输入的在途任务或已完成归档。后端复用热记忆索引，先取向量与初始稀疏候选，再由局部门控和 JEV 的纳入、扩展判断决定是否沿候选片段追加检索；搜索范围、候选量和扩展中心都有边界。参见 `server.js:841-863`、`modules/memoryThreadBackend.js:13-56`、`modules/memoryThread.js:71-256`。

任务返回 ID，可查状态、订阅有序进度、请求取消；归档含查询、状态和结果。服务重启时，未结束的归档记录以 `interrupted` 结算。该入口提供可查询的结构化结果，与普通聊天的自动占位符注入分开；运行耗时、结果一致性及管理端界面行为留待验证。见 `routes/memoryThreads.js:70-142,164-207` 与 `modules/memoryThreadArchive.js:45-55`。

LightMemo 的调查命令复用同一检索服务，但结果按工具预算投影后返回模型。它从当前索引目录排除配置禁止的文件夹，在执行前检查请求范围，路径见 `Plugin/LightMemo/LightMemo.js:101-113` 和 `modules/lightMemoInvestigation.js:8-23`。

> **证据范围**：以上源码定位对应 `9ccb58e2ba4b47498a0a2124751218e0b06fe812`。下文记录 `018cd7fae1bbcf6a993bc45dcdd0914f909ca3bf` 的实现；相同主题以各自快照为准。

## 旧快照结论摘要

**源码事实。** VCPToolBox 的长期记忆不是单一向量库。`dailynote/` 中的 Markdown/TXT 日记被切块、嵌入并写入 SQLite 与按日记本划分的 Vexus 索引；文件标签、标签向量、标签顺序和文件-标签关系又构成 TagMemo/RiverMemo 所需的结构事实。RAGDiaryPlugin 只在请求含日记、知识库或元思考占位符时处理消息，把检索结果替换回占位符所在的 system 消息或特定的虚拟 system user 消息。

**源码事实。** 该快照的检索有两条结构路径。TagMemo 是对 KNN 结果的标签增强和 DTSC 测地读出；RiverMemo 是与 TagMemo 互斥的 Topology V3 路径。默认 RiverMemo 主链已把多日记 ANN、历史查询向量、BM25/文件候选、时间候选、权限作用域、候选融合、正文 hydrate、语义去重和拓扑排序收敛到 `NativeKnowledgeRuntime` 的联合查询；JS 负责构造计划与接收结果。原生 ABI 或资产不可用时是否回退由配置与调用点决定，普通占位符路径允许退回旧的 JS 候选组装加原生拓扑，而显式要求完整原生链的路径可拒绝降级。输出仍是可注入 prompt 的日记片段，并携带 artifact、query、Omega 与原生诊断（`KnowledgeBaseManager.js` 的联合查询段、`RiverMemoEngine.js:220-344`、`rust-vexus-lite/src/knowledge_runtime.rs:782-1408`）。

**源码事实。** 元思考不是 LLM 的逐步推理循环：它顺序检索已索引的“思维簇”，用上一阶段命中向量的均值与原查询向量加权融合，驱动下一阶段检索，并把每阶段文本拼成注入块。AgentDream 则从同一日记和向量索引形成跨时间层级的联想树，调用本地 VCP API 生成梦叙事；模型提出的合并、删除、感悟先落为 `pending_review` 日志，再由管理路由审批后写日记或删除源文件。

**源码事实。** 会话内的日记写入入口是启用中的 DailyNote 常驻工具服务：它向模型暴露创建和更新两条日记命令，请求按单进程 FIFO 排队执行，文件提交后工具即返回结果，SQLite 与 Rust 索引的更新由 KnowledgeBaseManager 在后台继续。AgentDream 的插件声明处于 .block 禁用态，缺少自己的 config.env 时还会主动休眠，因此当前默认文件状态下，常规对话记录由 DailyNote 承担。相关声明与入口见 `Plugin/DailyNote/plugin-manifest.json:3-21,61-90；Plugin/DailyNote/dailynote.js:41-49,1573-1684；Plugin/AgentDream/plugin-manifest.json.block:1-48；Plugin/AgentDream/AgentDream.js:119-135`。

**源码事实。** OneRing 补充的是另一类短期事实源，其账本不参与日记向量检索。顶层 system 提示词含 `[[OneRing::Agent::Frontend]]` 时，预处理器按 Agent 分库维护 user/assistant 消息的时间、来源前端与来源对象；OneRingMemo 随后可把这批近期记录压缩为文本，替换顶层 system 中的 `[[OneRingMemo::Agent]]`。当前提交的 manifest 默认 `ONERING_RECORD_ONLY=true`，默认路径是同步同端 post、补来源尾标并异步写入 AI 最终回复，跨端上下文补齐只在显式关闭该配置后进入。相关实现见 `Plugin/OneRing/OneRing.js:937-958,960-1073,3059-3143；Plugin/OneRing/OneRingMemo.js:190-237；Plugin/OneRing/plugin-manifest.json:37-51`。

**匿名化运行观察。** 在一份外部部署中，会话内主动或指导式 DailyNote 写入是日记的主要来源；这与源码中启用的会话工具和异步索引衔接相符。Dream 的写入比例较低，但除合并、删除或压缩已有日记之外，它还会混入梦境专属的叙事和联想内容。该观察的覆盖范围限于这份部署；其他 VCPToolBox 安装的默认比例、调用频率和内容质量需要各自的运行样本才能确认。

**匿名化目录快照。** 一份外部部署的日记目录同时包含日常/知识资产、公共资料、技术归档、思维簇和按 Agent 命名的梦目录。该快照确认部署中确有独立梦目录与思维簇事实源；各目录的内容质量、每篇来源、索引完成状态与写入比例由目录内容承载，路径名、文件数和体积只反映命名与规模。

**静态推断。** 因此它属于“检索驱动认知编排”及具有会话内主动记录和独立梦境维护的谱系，而非只有相似度召回的知识库 RAG。当前仓库的 `.block` 文件说明 Dream 在此代码快照的默认发现状态为禁用，但匿名化运行观察表明某个外部部署已通过本快照以外的启用/配置状态实际使用该链；二者不能互相替代。算法质量、延迟、跨 Agent 隔离效果和后台维护收益同样未作独立运行测量。

## 谱系定位与系统边界

### 事实对象与来源

**源码事实。** 权威持久化层是项目下 `VectorStore/knowledge_base.sqlite` 与配置的日记根目录，后者默认为 dailynote/。SQLite 按四张表保存索引事实：

| 表 | 保存内容 |
| --- | --- |
| files | 相对路径、所属日记本、校验和、修改时间和大小 |
| chunks | 分块正文及向量 BLOB |
| tags | 全局唯一标签与向量 |
| file_tags | 文件标签及其位置 |

模型名与向量维度共同构成模型签名，两者任一处变化都会使相关派生数据无法沿用。建表与迁移已归 Rust schema 模块负责，JS 侧不再持有独立的 schema 管理器，知识库相关代码在 `modules/knowledgeBase/` 下拆成协调、索引仓库、摄取、检索、标签一致性、日记元数据缓存与向量编解码等 11 个模块。数据库初始化段与表结构定义分别见 `KnowledgeBaseManager.js`、`rust-vexus-lite/src/schema.rs`。

**源码事实。** TagMemo 的派生资产以标签共现、标签间相似度、残差等为输入；RiverMemo 另有 `rivermemo_artifacts` 表，保存来源 V9 artifact、模型/配置/数据库/来源代际、压缩 JSON payload、校验和、状态、节点边数和发布时间。当前生产说明明确将完整图、CSR 和 provenance 交给 Rust 的 `VexusIndex.memoRuntime` 持有，而不是由 Node 中的旧 Map 构建。`rust-vexus-lite/src/schema.rs`、`KnowledgeBaseManager.js:336-371`。

**源码事实。** 思维簇是可检索的日记本/索引名，内容取自持久化的日记目录。当前版本的 `meta_thinking_chains.json` 只定义一条 `default` 链，依次为“前思维簇、逻辑推理簇、反思簇、结果辩证簇、陈词总结梳理簇”，K 序列为 2、1、1、1、1。`Plugin/RAGDiaryPlugin/meta_thinking_chains.json:1-16`。

**匿名化运行观察。** 提供的目录快照包含与该 default 链同名的五个目录。这说明在该部署快照时五个阶段都已有可作为日记本索引来源的文件；是否所有文件都已通过 watcher 摄取、每阶段实际命中了哪些条目及其效果，仍需索引状态和运行追踪确认。

**源码事实。** Dream 运行状态由 AgentDream 的 JSON 日志和调度状态文件组成。每个梦日志保存叙事、记忆树和待处理操作；调度状态保存每 Agent 最近成功做梦时间。它们不是 SQLite 事务的一部分。`Plugin/AgentDream/AgentDream.js:319-344, 919-956`。

### 摄取、删除与派生更新

**源码事实。** 启动时文件观察器可全量扫描日记根目录中的 `.md`、`.txt`，跳过配置的文件夹、前后缀及若干系统目录；运行期优先使用 Rust watcher，拿不到则走 chokidar。add/change 进入固定收集窗口，unlink 进入独立删除批次；不稳定文件会延后重试，稳定事件带 generation 时会丢弃同一路径的旧事件。`modules/knowledgeBase/fileWatcher.js`、`modules/knowledgeBase/ingestionPipeline.js`。

**源码事实。** 摄取批次按第一层目录分为日记本，读取时二次 stat 防止把写入中的快照入库；按内容切块、抽取标签，复用可用的旧向量或批量调用外部 Embedding API。随后在 SQLite 事务中更新文件、chunk、tag 和关联，并更新各日记本索引。Embedding 失败位置以空值跳过，因此“文件被监测到”只说明文件已进入索引流程，各分块是否已完成向量化取决于该次 Embedding 调用的结果。`modules/knowledgeBase/ingestionPipeline.js`。

**源码事实。** 全局 Tag 索引可从持久化双槽基线恢复后回放 SQLite 差分；没有兼容基线才从 `tags` 恢复。日记索引按需载入，闲置默认两小时可卸载。RiverMemo 冷启动仅读 SQLite artifact 清单，兼容清单命中时由 Rust 在首个查询懒加载并原子发布；不命中会在 System Ready 后排入原生 bootstrap。`KnowledgeBaseManager.js` 的索引恢复与冷启动段。

**源码事实。** 新标签和热参数变化会影响派生资产。TagMemo 将派生任务串行化，避开 JS 摄取、删除、Rust 写租约和数据库异常状态；重建失败时可保留累计的新标签并在静默窗口后重试。手动“主动全量训练”也只是把全量派生训练排队。`TagMemoEngine.js` 的派生任务串行化与重建重试段。

## 请求入口、候选与输出主链

### DailyNote：会话内的主动记录主链

**源码事实。** 已启用的 DailyNote 是一个 direct 型 `hybridservice`，对外声明创建（create）与更新（update）两条调用命令。插件管理器把声明的工具描述生成为 `{{VCPDailyNote}}`，只有 Agent 的系统提示词实际包含该占位符时，模型才会收到这些调用说明。创建要求作者、日期和完整正文，可显式指定目录和标签；更新用至少 15 字符的旧文本定位替换内容。声明与注册见 `Plugin/DailyNote/plugin-manifest.json:3-21,61-90`、`Plugin.js:1060-1087`。

**源码事实。** 调用经 VCP 工具循环进入 `PluginManager.processToolCall`，随后由 DailyNote 的常驻服务串行处理。服务会对缺失或错误的 command 按参数推断 create/update；每个请求先进入本进程 FIFO，再交给 `KnowledgeBaseManager.runExternalFileMutation`。文件系统提交是工具返回的完成边界，索引更新在知识库管理器的后台队列继续进行，因此“模型已得到创建成功结果”只代表文件已写入，新日记要等后台索引完成才可被向量检索。`modules/vcpLoop/toolExecutor.js:371-374`、`Plugin.js:1131-1159,1197-1346`、`Plugin/DailyNote/dailynote.js:1573-1651`。

**源码事实。** DailyNote 写入目录会清理路径成分；更新目录解析还以作者别名限制非公共目录匹配。创建正文若显式以 `[HH:MM]` 或 `[HH:MM:SS]` 开头，文件名采用该时间前缀，正文不再另插运行时刻；未显式给出时继续使用服务器当前时间。服务关闭时停止接收新请求并等待队列排空。创建/更新后的文件监测、切块、标签提取、Embedding 与索引更新由知识库摄取管线接手；其中单个 chunk 的 Embedding 失败可被跳过（`Plugin/DailyNote/dailynote.js:609-730`、`modules/knowledgeBase/fileWatcher.js:20-257`、`modules/knowledgeBase/ingestionPipeline.js`）。

**未运行验证。** 当前快照能确认 DailyNote 是启用的会话工具和默认可用的记录路径；每个 Agent 是否带有 `{{VCPDailyNote}}` 要看各自的提示词内容，其相对 AgentDream 或人工管理面板的实际写入比例属于运行统计范围。

### OneRing：跨端近期事实与摘要注入

**源码事实。** OneRing 是 message preprocessor，位于 RAGDiaryPlugin、VCPTimeLine 和 OpenHerPersona 之后、ContextFoldingV2 之前。它只从 messages 开头连续的 system 前缀寻找最后一个主触发符；孤立的 `[[OneRing::Only]]` 不会启动主链。触发后主符被替换为启动通知，Agent 名作为 SQLite 隔离键，frontend 名仅记录来源；每个 Agent 对应一个 WAL SQLite 文件。`preprocessor_order.json:1-9`、`Plugin/OneRing/plugin-manifest.json:3-15`、`Plugin/OneRing/OneRing.js:18-30,102-119,960-989`、`Plugin/OneRing/OneRingDB.js:10-60`。

**源码事实。** 预处理先从 user 块剥离前置系统通知，过滤心跳、邀请和系统控制文本；AA 通讯头与群聊发言头只用于确定 sender。它为真实 user/assistant 块附加包含 sender、时间和 frontend 的尾标，并以来源尾标、快照或可信客户端时间绑定维持时间线元数据。当前请求中的同端块与上次快照可靠对齐时，内容编辑按既有 dbId 更新而不改原时间；快照不足才使用归一化 Levenshtein 模糊匹配。`Plugin/OneRing/OneRing.js:121-249,395-440`、`Plugin/OneRing/OneRingSnapshot.js:28-43,159-239,389-487`、`Plugin/OneRing/OneRingFuzzy.js:8-54,81-95`。

**源码事实。** 非 Only 且关闭 record-only 后，插件从同一 Agent 的近期账本取不在当前 post 中的 role+归一化 hash，受总 block 余量限制；只有能由可信时间戳证明位置的记录才会前插或插入两个原块之间，无法定位时不强行重排。相邻同 role 的近重复块会在输出前消重。代码虽定义了“按时间范围排除当前 frontend”的数据库查询，但本次追踪的补齐路径读取的是该 Agent 的通用最近记录，因此不能称其为严格的“仅其他前端”补齐。`Plugin/OneRing/OneRing.js:701-824,910-935,1232-1240,1317-1406`、`Plugin/OneRing/OneRingDB.js:185-213`。

**源码事实。** `::Only` 或独立 Only 标记会只同步同端 post 而不补齐；但 manifest 默认的 record-only 也会走这一分支。显式 Only 且异步开关开启时，先返回处理后的上游消息，再用定时任务完成落库，所以请求发出与账本写完之间存在可观察的时序窗口。流式和非流式响应 handler 会在工具循环完成后聚合可见正文，以 fire-and-forget 方式回调写入一条 assistant 记录；空正文将对应 pending turn 标为 aborted，推理字段不写入账本。`Plugin/OneRing/OneRing.js:1027-1073,2129-2240,3059-3143`、`modules/handlers/streamHandler.js:124-139,724-725`、`modules/handlers/nonStreamHandler.js:250-274,574-575`。

**源码事实。** OneRingMemo 与主触发、Only 和主热开关解耦：每次预处理收尾只替换顶层 system 前缀中的最后一个 Memo 占位符。它读取最近 3 天账本，若记录不足则回退最近 30 条；摘要通过本机 chat completions 接口分段、递归生成，默认关闭自动生成，结果以临时文件加 rename 原子写入每 Agent JSON 文件。重启后可读取已写摘要，但生成锁与进度是内存状态，不恢复运行中的任务。`Plugin/OneRing/OneRingMemo.js:7-17,19-23,105-160,190-237,279-378`。

### 占位符到查询向量

**源码事实。** RAGDiaryPlugin 扫描 system 消息，以及以 `[系统...]` 开头、被认作虚拟 system 的 user 消息，识别日记、知识库、AIMemo 与 `[[VCP元思考...]]` 声明。没有这些声明时直接返回消息，避免普通请求扫描历史或调用 Embedding。命中后从最后一个真实 user 消息和最后一个 assistant 消息生成向量，默认按 0.7/0.3 加权；assistant 文本中的 `[@tag]` 另会转为硬/软 ghost tag。各目标消息并发处理，最后替换其占位符。`Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:1212-1510`。

**源码事实。** 标准日记查询按 `[[...日记本]]` 等声明选择一个或多个日记本。正常路径以当前查询加最多三个历史主题分段并行搜索，历史分段按衰减权重降分；时间修饰符另从日期范围取 chunk，BM25 修饰符从正文或标签路取得稀疏候选。候选池会过滤已在上下文中的日记前缀，并执行 ID、正文及可选语义近重复去重。`Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:2813-2954`。

**源码事实。** 时间检索保留语义路和时间路的配额，默认按最终 K 的 80/20 切分；新对话可额外附加最多三条最近日记，不占最终 K。语义组会先检测用户文本命中的组并将组向量融合到查询向量。可选外部 reranker 在候选形成后运行，且其单批 token 上限默认 30,000、预取倍率默认 2。`Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:2770-2845, 2995-3061`，`plugin-manifest.json:17-42`。

**源码事实。** 最终结果经过可选时间衰减、外部 rerank、联想共现、父文档展开和最终语义去重；按普通、时间或语义组格式写成 HTML 注释包裹的 `VCP_RAG_BLOCK`，其中正文逐项附 `file:///` 来源路径。Observer 广播最多 20 条清洗后的结果，包含查询、日记本、K、模式开关、BM25、标签统计，以及 RiverMemo 诊断。`Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:3063-3233`，`Plugin/RAGDiaryPlugin/RAGResultFormatter.js:20-173`。

### TagMemo：标签增强与 DTSC 读出

**源码事实。** 普通 KNN 由按日记本的 Vexus 索引执行；请求 `::TagMemo` 时，插件先经 `applyTagBoostAsync` 感应查询标签并得到增强向量。请求 `::TagMemo+` 时，检索会以放大的候选 K 执行 TagMemo DTSC 重排，之后仍收敛到调用方所需 K。单日记本和联合日记本均复用同一原生 QueryObservation；联合搜索先并发取各物理索引，再合并后只作一次读出。`modules/knowledgeBase/searchService.js`。

**源码事实。** TagMemo 初始化只建立 EPA 和残差金字塔门面，不在冷启动同步重算大规模派生数据；生产图资产由 Rust memo runtime 所有。当前 Node 代码保留旧 JS 结构和兼容字段，但注释与调用链均表明生产计算不能再将该 Map/CSR 作为输入。`TagMemoEngine.js` 的初始化段。

### RiverMemo：六路候选、拓扑排序与结构证据

**源码事实。** `::RiverMemo` 使同一声明中的 TagMemo/TagMemo+ 失效。默认开启原生联合查询时，RAGDiaryPlugin 把历史主题向量、文件候选、BM25 与限量时间候选编成 hybrid plan，一次交给知识运行时；成功后不再在 JS 重复执行 BM25、时间路合并或第二次 RiverMemo 排序。若原生联合查询不可用，配置允许时才回到旧的候选组装路径；显式禁用 fallback 的调用会抛错，不伪装成普通 KNN 成功（`Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:2968-3224`、`KnowledgeBaseManager.js` 的联合查询段）。

**源码事实。** RiverMemo 的结构候选仍包含原查询、降噪场、局部场、迁移场、BM25 和 Direct Anchor 等来源，但生产主链的候选获取与融合现由原生知识运行时承担。JS 只在兼容回退路径保留旧候选组装；原生结果通过诊断字段报告联合查询、hybrid plan 和各阶段数量，避免跨 N-API 边界搬运整批高维中间对象（`KnowledgeBaseManager.js` 的候选融合段、`RiverMemoEngine.js:220-344,498-518`、`rust-vexus-lite/src/knowledge_runtime.rs:1174-1408`）。

**源码事实。** 插件为 RiverMemo 查询执行 SQL `files.diary_name IN (...)`，把所得 file ID 作为 `allowedFileIds`；上下文标为 `explicit_sql_scope`，公共、本人、其他 Agent 公共及 provenance 不明均设为不允许，只有 authorized 标记为允许。Rust 输入亦含此 ID 集合。这个范围构建失败会中止查询。`Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:3271-3324`，`RiverMemoEngine.js:261-313`。

**源码事实。** `NativeKnowledgeRuntime` 持有按日记注册的原生索引代际、查询观测和 Memo artifact。联合接口在一个 Rust 任务中完成多索引 ANN、hybrid 候选计划、hydrate、语义去重与 Topology V3 排序；旧接口仍可接收 JS 已准备候选执行拓扑排序。返回条目包含原始/基础分、拓扑和 anchor bonus、命中标签、角色、Omega、河网状态与候选来源；仅在请求 trace 时返回更细证据（`RiverMemoEngine.js:220-344,407-518`、`rust-vexus-lite/src/knowledge_runtime.rs:782-1408`）。

**源码事实。** Omega 只读查询侧河网，不读候选或数据库。它由活跃边相对种子数、涌现节点相对种子数、边流熵的几何均值组成；不完整观测再乘 0.5，并划分 collapsed、sparse、dense 三种 regime。`modules/tagmemoV10/riverObservability.js:34-130`。

**源码事实。** RiverMemo 的生产参数已成文收敛到单一契约文件（`modules/knowledgeBase/memoConfig.js`），其中给出标签增强基数、核心标签放大系数等默认值，并在注释里说明退役的实验室开关刻意不保留，避免让人误以为这些开关仍可调节。与此配套，V10 阶段的大批实验分支文件（条件化、候选超集、几何求解、拓扑匹配等 12 个）已迁至 `docs/archive/tagmemoV10/`，`modules/tagmemoV10/` 只留运行期仍在用的不可变序列化与河网观测两个文件，曲线投影器被删除。归档目录中的代码仍可被 require，但不参与生产调用链。

**源码事实。** 检索与上下文环节还接入了外部决策模型 JEV：按 typesafe 或 openrouter 两套默认端点调用 `jev-latest`，支持多 Key 轮换、超时与有限重试。它在本仓承担四类判断——折叠候选的第二阶段筛选、RiverMemo 语义候选的重排、请求上下文的裁剪、以及三处共用的按阶段打分；插件侧另有 21 个 manifest 用 `jev` 段声明自己的用途与命令选择提示，插件管理器只收集这些声明，不改变运行时行为。JEV 凭据与三类功能开关都在 `config.env.example` 的 JEV 段，默认关闭。

## 元思考：阶段反馈与注入

**源码事实。** `[[VCP元思考:<链>::...]]` 可直接选择链，或用 Auto 对非 default 链的主题向量计算余弦相似度，并受白名单、黑名单和阈值约束。主题向量以配置文件哈希作为磁盘缓存身份；当前只有 default，构建主题向量时还会显式跳过 default，因此当前快照的 Auto 没有其他已配置主题可切换。`Plugin/RAGDiaryPlugin/MetaThinkingManager.js:15-103, 108-145`。

**源码事实。** 每阶段在对应簇上检索该阶段 K；命中时取结果自带向量，必要时按文本回查向量，平均后与最初查询向量按 `metaThinkingWeights`（默认 0.8/0.2）融合，作为下一阶段查询。空结果记录 `degraded` 并沿用当前向量；取不到结果向量或阶段异常则中断剩余阶段。它不会追加模型调用，最终把各阶段命中的思维模块格式化为文本并替换占位符。`Plugin/RAGDiaryPlugin/MetaThinkingManager.js:147-332, 359-401`。

**源码事实。** 元思考结果缓存键包含 user/assistant 文本、最终链名、K 序列、是否使用语义组和 Auto 标志；缓存命中仍会重放保存的 VCP Info。未命中时广播 `META_THINKING_CHAIN`，内容包括显示查询、激活语义组、每阶段簇/K/结果数及文本分数。`Plugin/RAGDiaryPlugin/MetaThinkingManager.js:177-201, 303-330`。

**未运行验证。** 思维簇是否已完成摄取、主题向量缓存是否能在实际文件变动后正确更新、注入块是否总位于最终上游请求，以及其对输出的影响，需在真实服务和具体 prompt 下验证。

## AgentDream：独立梦境内容、审批与写回

**源码事实。** AgentDream 的 manifest 当前以 `.block` 形式存在，故插件发现不会把它作为启用插件加载。即使部署者手动启用 manifest，缺少插件级 `config.env` 仍会令模块进入休眠；配置齐备时才按 Agent 模型、时间窗、频率、概率和冷却设置每 15 分钟检查。默认时间窗 01:00-06:00、频率八小时、概率 0.6；成功后的时间戳写入磁盘，重启会读取它避免立即重复触发。`Plugin/AgentDream/plugin-manifest.json.block:1-48`、`Plugin/AgentDream/AgentDream.js:119-187, 749-956`。

**源码事实。** 梦的召回不调用新的 Embedding API：近期、中期、深远三个时间桶从本地日记扫描而来，近期随机取至多三篇种子，中期取至多两篇；每篇依现有首 chunk 向量在所属 Agent 与公共目录的索引中检索。近期多种子重复命中形成 L1 共振桥梁，L1 再下探 L2，所有 L1/L2 向量归一化合成深层查询；最后把各层完整文件正文截到 `DREAM_MAX_RECALL_TOKENS * 1.5` 字符的共享上限。`Plugin/AgentDream/DreamWaveEngine.js:171-323, 390-469, 513-755`。

**源码事实。** DreamWave 的 Agent 边界是目录名和公共日记署名的启发式过滤：专属目录名包含 Agent 就允许，公共目录有不同署名时排除，无署名或读取失败时保留。它调用 KnowledgeBaseManager 搜索时会使用 TagMemo+ 语法并按路径去重。因而这是服务内的筛选约定，不是 RiverMemo 那样的显式 SQL file-ID 授权域。`Plugin/AgentDream/DreamWaveEngine.js:92-165, 400-468`。

**源码事实。** 生成的记忆树与 Agent system prompt 一起提交到本机 `/v1/chat/completions`，请求有 Bearer Key、最大输出 token、temperature 和默认 118 秒通信超时。只取 `message.content`，移除 reasoning 内容和 VCP 元思考标记，再写入梦日志并广播开始、关联、叙事或错误事件。叙事本身不直接改变日记；只有后续 Dream 工具提案获审批才会写入日记。`Plugin/AgentDream/AgentDream.js:198-363, 466-637, 688-738`。

**匿名化运行观察。** 一份启用 Dream 的外部部署中，产物会在日记联想之外混入梦境专属内容，呈现为独立的梦境叙事，而不是对既有日记作机械合并或摘要。这与源码分离“梦树召回 -> 独立 Agent prompt -> dream narrative -> 待审批操作”的步骤相容，但未运行复现，不能将叙事质量、梦境感或内容来源比例量化为通用结论。

**匿名化目录快照。** 快照中存在多个按 Agent 命名的梦目录。它与外部观察到的低比例 Dream 写入并不矛盾：文件数统计的是保留下来的文件集合，日记写入事件的总量与来源占比需按写入记录单独统计。目录命名属于部署约定；Agent 边界过滤是否无歧义，取决于过滤实现里目录名与署名的具体判据。

**源码事实。** AgentDream 工具操作只会把 merge、delete、insight 记录为 `pending_review`。管理端批准 merge 时先经 `DailyNote` 创建合并日记再逐一删除源文件；批准 delete 时删除目标文件；批准 insight 时经 `DailyNote` 创建梦感悟。删除后尝试从向量库移除文档，失败被忽略；操作结果和审批时间写回日志。拒绝只更新日志状态。`Plugin/AgentDream/AgentDream.js:466-637`，`routes/admin/dream.js:34-164`。

**静态推断。** 这提供了“模型建议、人工批准后执行”的写回闭环，但 merge 的新日记创建与后续多个源文件删除并非一个跨文件/SQLite 原子事务。创建成功后部分删除失败会作为逐项结果保留；实际索引删除异常被吞掉。因此故障后可能存在源文件、日志状态和索引暂时不一致的窗口，最终表现需运行验证。

## 作用域、安全、预算、缓存、观测与恢复

### 已确认的治理条件

| 主题 | 当前实现证据与边界 |
| --- | --- |
| 会话写回 | DailyNote 的启用态工具经单 FIFO 落盘，KnowledgeBaseManager 后台索引；路径组件会清理，更新目录匹配另有作者别名约束。它是当前代码快照中默认可用的会话记录路径，但具体 Agent 是否取得工具描述取决于其提示词的 `{{VCPDailyNote}}` 占位符。`Plugin/DailyNote/plugin-manifest.json:3-21,61-90`、`Plugin/DailyNote/dailynote.js:1573-1684`、`Plugin.js:1060-1087`。 |
| RAG 作用域 | 常规 RAG 由占位符解析出的日记本名限定，联合索引只查询指定成员；RiverMemo 再把成员转换为 `allowedFileIds` 传入原生层。普通全局 `search()` 仍存在，会枚举全部 `files.diary_name`，但本次追踪的 RAGDiary placeholder 主链传入了日记本名。`searchService.js:9-83, 359-375`。 |
| 管理鉴权 | `/admin_api` 在路由前经过管理员 Basic/Cookie 鉴权；未配置管理员凭据时返回 503，认证失败返回 401，并有 IP 尝试限制。Dream 审批端点由这一全局中间件保护。`server.js:658-835`。 |
| Dream 启用与路径边界 | 当前仓库快照的 Dream manifest 为 `.block`；匿名化运行观察显示某个外部部署已启用该链，并产出独立梦境叙事。部署者启用并配置后，审批路由才成为可达写回面。**静态推断：** `routes/admin/dream.js` 对日志文件名只检查 `.json` 后缀后 `path.join`，并未在该文件内做根目录规范化/前缀检查；操作中的 file URL 也直接转成本地路径再 `unlink`。即使入口受管理员认证保护，若攻击者能控制日志名或待审批日志内容，路径范围主要依赖调用者和日志可信性，不能从此路由确认有目录沙箱。`Plugin/AgentDream/plugin-manifest.json.block:1-48`、`routes/admin/dream.js:11-25, 49-59, 100-124, 211-218`。 |
| 查询预算 | 动态 K、修饰符倍率、RiverMemo 候选并集上限、时间路配额、外部 rerank token 上限、最终 K/去重均为显式控制点；Dream 有候选数量、深层 top-3、上下文最多六轮及回忆字符上限。具体生效数值取决于未读取的运行时环境与 `rag_params.json`。 |
| OneRing 近期事实 | 热配置默认最多补充 10 个 user/assistant block；每 Agent 默认只保留最新 100 条消息，设为非正数才不裁剪。OneRingMemo 默认覆盖 3 天、记录不足回退 30 条，输入/输出预算分别为 32,000/2,000 token。消息裁剪不同时清理 postTurns；摘要生成状态和锁不跨进程恢复。`Plugin/OneRing/OneRingConfig.json:1-10`、`Plugin/OneRing/OneRingDB.js:63-97`、`Plugin/OneRing/OneRingMemo.js:7-17,219-237`。 |
| 缓存 | 插件有 query 与 embedding LRU/TTL 缓存，键是 JSON 参数 SHA-256；日记标签热更新会清 query cache。元思考主题向量有文件哈希磁盘缓存，元思考和 RAG 结果缓存还保存可重放的观察事件。`Plugin/RAGDiaryPlugin/CacheManager.js:6-153`，`MetaThinkingManager.js:34-103`。 |
| 原生运行时与派生资产 | 日记索引向原生 registry 注册代际，RiverMemo 查询引用同一运行时持有的索引、观测和 artifact。新 artifact 发布后执行生命周期 prune；标签一致性重置会清 TagMemo/RiverMemo artifact 表，防止旧派生资产继续被选中。`KnowledgeBaseManager.js:998-1025,651-678`、`modules/knowledgeBase/tagConsistencyService.js` 的预览/应用流程（startPreviewTask:268、applyPreview:382）。 |
| 可观测性 | RAG 广播检索详情，RiverMemo 元数据带 artifact/query/Omega/regime/候选统计，元思考广播阶段明细，Dream 广播生命周期事件。RiverMemo 仅在 `includeTrace` 才返回详细拓扑证据，而 RAGDiary 调用固定 `includeTrace: false`，所以正常 RAG Observer 不会取得逐候选拓扑轨迹。`RAGDiaryPlugin.js:3144-3225, 3316-3324`。 |
| 取消与超时 | Dream 的 HTTP 请求有超时；本次追踪的 RAG、RiverMemo N-API、TagMemo 派生队列和元思考链未找到请求级取消接口。派生任务有最大尝试次数与递增退避，但不是用户取消。`AgentDream.js:283-289`，`TagMemoEngine.js` 的派生任务队列与重试段（`:328-366`）。 |
| 运行恢复 | 索引、Tag 基线和 RiverMemo artifact 有启动恢复/懒载与兼容性检查；SQLite 健康状态会门控队列和派生任务。Dream 恢复的是调度时间戳和日志，内存中的 dream 对话上下文在 shutdown 时清空。`KnowledgeBaseManager.js` 的索引恢复与冷启动段，`AgentDream.js:106-114, 919-956`。 |
| OneRing 观察与恢复 | 管理 API 可读写热配置、读取/编辑/生成 Memo，并可通过最终上下文快照查看处理后的上游 body。OneRing 数据库启用 WAL；Memo 文件以原子 rename 保存。未见 messages 裁剪时同步清理 postTurns 或快照的路径，Memo 的生成锁、进度和未完成任务重启后不会恢复。`routes/admin/finalContext.js:79-253`、`Plugin/OneRing/OneRingDB.js:13-60,63-97`、`Plugin/OneRing/OneRingMemo.js:19-23,105-160`。 |

**未运行验证。** SQLite 损坏、Rust artifact checksum 不匹配、Embedding 部分失败、管理端中途断线、重启落在梦审批中、模型/维度切换、外部 reranker 故障和 RiverMemo native ABI 缺失时的端到端可见结果，均只看到局部错误处理或重试代码，尚未通过运行确认。

## 与相邻谱系的可比与不可比边界

VCPToolBox 可以与传统长期记忆/RAG 实现比较以下事实：会话内日记工具写入、文件摄取、chunk/标签索引、关键词与向量候选融合、日记本作用域、结果格式、缓存、引用路径、观察事件和失败处理。

OneRing 可与发送前的聊天摘要、跨端历史补齐和近期上下文注入比较：其事实对象是按 Agent 隔离的原始消息及可选摘要，查询不是 Embedding 相似度或知识库工具调用。它也不直接调用 RAGDiaryPlugin、VCPTimeLine 或向量索引；当前可直接确认的是预处理顺序、避免解析 RAG 注入块中的触发符，以及 ContextFoldingV2 在哈希和向量化前剥离 OneRing 尾标。`Plugin/OneRing/OneRing.js:26-72`、`preprocessor_order.json:1-9`、`Plugin/ContextFoldingV2/ContextFoldingV2.js:18,240-242,331-350`。

它不应仅因使用了向量和 rerank 就与知识资产管线按同一成熟度比较。RiverMemo 的产物包含查询场、六路候选覆盖、结构路径与河网可观测性；元思考的中间产物是下一阶段查询方向。DailyNote 则是模型在会话内显式提交的日记变更；匿名化运行观察表明，AgentDream 在启用的外部部署中还产生独立梦境叙事，并在审批后才形成后台维护提案。它们与“当前问题的相关 chunk”是不同的输出契约。

反过来，这不说明其在权限、隔离、评测或生产稳定性上优于资料摄取型知识库。当前源码可确认 RiverMemo 的显式文件 ID 范围与管理 API 的认证入口，但不能确认多租户模型、统一文件沙箱、检索质量评测、A/B 实验或真实规模性能；本次检查范围内也未找到这些机制的可执行评估链。

## RAG 演变与当前版本边界

**历史确认。** Git 记录显示，RAGDiaryPlugin 在 2025-08-24 进入仓库；随后经历多层匹配、数据库重构和结构召回。2025-11-16 首次以“浪潮”命名，之后可见 V3、V6、V7.1、V8、V8.2、V9 及测地线重构节点。2026-07-21 起提交开始以 V10 推进，7 月 23-24 日进入生产管线和 Rust/Vexus 一体化；当前生产文档改用 RiverMemo Topology V3 描述这一后续链。提交标题可确认演进节点，不能单独证明算法质量或完整公式。

**作者自述。** 本次提供的字幕《【浪潮v9】向统一语义场的山顶攀登而去。》把 V1-V8 回顾为逐层叠加标签、上下文、传播和测地线的经验路径，认为 V9 把原先独立计算的部分统一进一个数学场；V9.1 不再把 Tag 传播路线直接当作测地线，改为在多层语义地图上计算候选路径。视频还报告：V9 相对旧 V8 的中央候选约提升 30%，边缘候选提升更明显；将三项工程修复下放给 V8 后，修复版 V8 与 V9 只差约 0.2%。对应视频时间段为 00:01:01-00:14:43。

**交叉确认与边界。** 2026-07-14 的 V9.1 正式发布说明记录了相同消融结果，并将测试口径限定为 1,500 组次；它明确认为 V8.3 的结构传播方向有效，主要折损来自状态一致性、噪声和派生资产管理，而不是把全部收益归给单一新方程。视频末尾仍把“统一坐标与运动”作为 V10 展望；当前 RiverMemo 已把 V9 源场与河网继续映射为双尺度场、候选曲线、相对拓扑、Omega 和 Direct Anchor 排序。这里确认的是历史意图与工程实现的连续；物理类比属于工程建模表述，其语言学或认知科学依据需要独立证明。`docs/TAGMEMO_V9_1正式版更新说明_2026-07-14.md:1-147`、`docs/RIVERMEMO_TOPOLOGY_V3.md:93-202`。

当前行为仍以本笔记前文追踪的源码为准：TagMemo 保留 V9.1 传播与 V9.2 曲线读出；RiverMemo 是与 TagMemo 互斥的 Topology V3 查询路径，并复用 V9 查询观测。本快照把 V10 的实验分支整体归档、把生产参数收敛为单一契约文件，可视为这一演进线从试验期转入固定实现的收口动作。视频中的“V9.2”是该历史阶段的曲线读出/工程化表述，不是当前整个 VCPToolBox 产品版本。更完整的产品演变与设计作用见[产品结构与设计基因调查笔记](../产品结构与设计基因/VCPToolBox-产品结构与设计基因调查笔记.md)。

## 与仓库内部文档的对照

内部文档自身说明，文档索引生成于 2026-02-13，且代码快速迭代时应以源码为准；当前代码快照晚于该索引。此次以当前实现路径作为事实依据，将内部文档分为近期专项文档、通用上手文档和历史知识切片三类，三类的时效性与适用范围分别判断。`docs/DOCUMENTATION_INDEX.md:3-5,196-200`。

| 主题 | 内部文档的当前表述 | 与当前代码快照的对照 |
| --- | --- | --- |
| 热记忆、DailyNote 与占位符 | 2026-07-13 的《VCP记忆管理系统》已将 `DailyNoteWrite`、`DailyNoteEdit` 列为历史名称，说明当前使用 `DailyNote create/update`；同时区分热日记、TDB 冷知识库、主动回忆与四类日记占位符，并提醒文件写入到可检索之间存在异步窗口。 | 与本笔记的会话工具、日记本范围、热/冷分层和后台索引链一致。源码进一步确认：工具完成边界是文件提交，而不是向量索引完成；RAGDiaryPlugin 的实际扫描消息形态、查询向量融合及去重细节应以本笔记的源码链为准。`docs/VCP记忆管理系统.md:95-105,232-324,704-734`。 |
| TagMemo | 2026-07-15 的深度文档将生产传播底座标为 V9.1、曲线读出标为 V9.2，并描述单轨 artifact、请求级 energy field、候选有序 Tag 曲线与三档证据。 | 与当前代码中 V9 观测、派生资产原子发布和 TagMemo/TagMemo+ 两条读出相符。较早的 `MEMORY_SYSTEM.md` 仍写 V3.7，并把部分 V4/V5 内容列为未实现；它不能用于判定当前算法版本或能力。`docs/TagMemo_Wave_Algorithm_Deep_Dive.md:1-40,1258-1304`、`docs/MEMORY_SYSTEM.md:173-176`。 |
| RiverMemo | 2026-08-04 的 Topology V3 文档明确说明 JS 只准备 V9 观测和双场、一次提交 N-API，Rust/Rayon 完成候选超集、路径、相对拓扑、Omega、Direct Anchor 与排序；它也明确 RiverMemo 不会把未完成的 V9 观测伪装成普通 KNN 回退。 | 与本笔记的六路候选、`allowedFileIds` 授权域、单次 N-API/Rayon 和失败即抛错的结论一致。本笔记额外记录了 RAGDiary 调用固定关闭详细 trace，故普通 Observer 得不到逐候选拓扑轨迹这一实际观察面边界。`docs/RIVERMEMO_TOPOLOGY_V3.md:1-12,136-185,990-1044`。 |
| 元思考 | 通用记忆文档把元思考描述为思维簇的分阶段检索，并保留指定主题或 Auto 的占位符语法。较早知识切片还将其表述为“递归思维链”或“每阶段输出成为下一阶段输入”。 | 当前实现确实用前一阶段命中向量的均值与原查询融合，作为下一阶段的检索向量；但不追加模型调用，也不证明模型进行了逐步推理。当前配置只有 default 链，Auto 没有其他可选主题。故“递归”在这里可确认的是查询向量反馈，不是 LLM 推理或自我进化。`docs/VCP记忆管理系统.md:399-413`、`knowledge/VCP知识/03_VCP元思考系统.txt:3-21`。 |
| AgentDream | 当前通用记忆文档正确标为可选启用，要求检查 `.block` manifest 和插件配置；根目录 `AgentDream.md` 则仍引用有效 manifest、`DailyNoteWrite` 与旧命令名，并称梦结束会直接写入完整梦内容。历史知识切片还把它描述为“暂时下线重构”。 | 当前仓库中 manifest 的确为 `.block`，配置缺失时模块休眠。源码确认梦叙事先写日志，merge/delete/insight 仅作为待审批提案；实际审批写回经现行 DailyNote。因而根目录文档与历史切片分别保留了旧流程和旧状态，不能替代当前实现。是否存在部署专门配置的自动梦日志持久化，仍需运行验证。`docs/VCP记忆管理系统.md:845-871`、`AgentDream.md:50-59,141-161`。 |
| `Agent/` 角色提示词 | Nova、微明、爱弥斯与 DreamNova 模板把元思考和按角色/公共日记本的检索占位符直接写入系统提示词；其中 Nova、微明和 MemoMaster 使用 TagMemo/TagMemo+，Nova、微明还组合 AIMemo。MemoMaster 另规定以 DailyNoteManager、LightMemo 和 DailyNote 对日记做整理、关联与受限写回；Metis 模板用于阅读、编辑和归档思维簇。 | 这说明仓库自带角色模板把“自动注入 + 显式维护工具”作为预期使用方式，但其实际采用的是 TagMemo 链，而非 RiverMemo：本次检查的八个 `Agent/*.txt` 未发现 `RiverMemo`。其中 `RyanThink` 等主题名也不在当前 `meta_thinking_chains.json` 的唯一 default 配置内；是否被运行时配置扩展、是否仍被解析，需要在运行时配置中核对。当前仅有 `agent_map.json.example`，没有实际映射文件，故任一模板是否在此部署加载以实际映射为准。`Agent/Nova.txt:2-8`、`Agent/Weiming.txt:1-7`、`Agent/Aemeath.txt:168-217`、`Agent/DreamNova.txt:1-13`、`Agent/MemoMaster.txt:7-29,120-157,223-266`、`Agent/Metis.txt:41-91`、`agent_map.json.example:1-9`。 |

**文档对照结论。** 较新的专项文档可用于解释当前术语和设计意图，尤其是 TagMemo V9 与 RiverMemo Topology V3；涉及实际启用状态、插件名称、默认链配置、写回时机、回退行为、权限作用域和可观测字段时，仓库内文档存在时间差，仍以当前源码快照为准。历史知识切片可说明项目曾使用的概念和名称，但不作为当前功能可达性或效果的证据。

## 未验证事项

- 未启动服务，未确认 RAGDiaryPlugin 在消息处理总链中的实际注册顺序、占位符替换后的最终请求位置及多占位符并发时的显示行为。
- 当前仓库只提供 `agent_map.json.example`，未提供实际 Agent 映射或运行时环境；未确认 `Agent/` 中哪些模板被加载，`RyanThink` 等非 default 元思考主题是否由部署配置补充，以及模板中 TagMemo+/AIMemo 修饰符在真实请求中的解析结果。
- 匿名化外部运行观察显示，会话内主动或指导式写入是日记的主要来源；本次未读取各 Agent 的实际系统提示词或工具调用日志，未独立复核哪些 Agent 带有 `{{VCPDailyNote}}`、具体计数口径，以及文件提交到可检索索引之间的实际时延。
- 匿名化目录快照确认该部署存在思维簇和梦目录，但未包含文件内容、修改时间、索引状态、调用日志或生成来源；本文不从目录统计反推 DailyNote/Dream 的精确比例，也不据其评估梦叙事或元思考质量。
- 未建立真实日记库，未确认文件 watcher、chunk 复用、标签派生、Rust artifact bootstrap 和 SQLite 恢复的实际时延、资源占用与异常日志。
- 未调用 Embedding、外部 reranker 或 Dream 模型，未验证失败重试、超时、部分向量缺失和输出质量。
- 未启动 OneRing，未验证 chokidar 热加载、WAL 并发、异步 Only 落库与响应 hook 的完成顺序、前端时间戳绑定格式，以及最终上下文快照中的尾标/伪 system user 块显示。
- 未审计配置合并对 `ONERING_RECORD_ONLY` manifest 默认值的实际注入，也未验证自动 Memo 生成所需的本机 Key、模型和周期配置；不能由静态默认值推断任一部署必然只记录或必然生成摘要。
- 未验证 Agent 名在上游配置中的约束以及数据库文件名的路径安全；本笔记的确认范围限于 OneRing 使用 Agent 名划分 SQLite 文件，多租户隔离与文件沙箱需另行验证。
- 未进行认证会话或恶意/异常 dream 日志测试；Dream 路由的路径处理结论仅是静态代码推断，不能替代实际部署配置和访问路径验证。
- 未验证各 Agent 的目录和署名约定能否满足实际隔离要求，也未验证公共无署名日记的预期归属。
- 未配置 JEV 凭据，未验证折叠筛选、语义重排、上下文裁剪与打分的实际效果、延迟与失败降级路径；本次只确认调用链与配置项存在。

## 关键源码索引

- `KnowledgeBaseManager.js` 的索引恢复与冷启动段：SQLite、Tag 索引、Memo artifact 启动恢复与派生任务启动。
- `modules/knowledgeBase/ingestionPipeline.js`：文件批量摄取、切块、Embedding、标签和事务写入。
- `Plugin/DailyNote/plugin-manifest.json`、`Plugin/DailyNote/dailynote.js:1573-1691`：会话内 create/update 工具、常驻 FIFO、文件提交和知识库索引协调。
- `Plugin.js:1060-1087,1131-1159,1197-1346`、`modules/vcpLoop/toolExecutor.js:371-374`：工具描述注入、direct 调用和会话工具循环入口。
- `modules/knowledgeBase/searchService.js:9-83, 115-220, 368-471`：按日记本 KNN、TagMemo 增强和联合索引检索。
- `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:1200-1510, 2602-3375`：占位符入口、候选链、RiverMemo 范围和观察输出。
- `Plugin/RAGDiaryPlugin/MetaThinkingManager.js:108-332`：多阶段思维簇检索、向量反馈、缓存与广播。
- `TagMemoEngine.js` 的派生任务串行化与重建重试段：原生派生资产构建、队列、重试与恢复门控。
- `RiverMemoEngine.js:231-464, 467-545` 与 `rust-vexus-lite/src/rivermemo_topology_v3.rs`：N-API 输入、Rust/Rayon 排序和结果契约。
- `Plugin/AgentDream/plugin-manifest.json.block`、`Plugin/AgentDream/DreamWaveEngine.js:513-755`、`Plugin/AgentDream/AgentDream.js:119-363, 466-637`、`routes/admin/dream.js:49-164`：禁用态、启用条件、梦的多层召回、提案日志和审批写回。
- `Plugin/OneRing/OneRing.js:937-1073, 1232-1406, 2992-3143`：主触发、默认 record-only 分支、补齐/时间线边界和异步 AI 回复入库。
- `Plugin/OneRing/OneRingDB.js:13-97, 118-213` 与 `Plugin/OneRing/OneRingSnapshot.js:159-239,389-487`：按 Agent 账本、保留、turn 状态、同端编辑快照和时间线查询。
- `Plugin/OneRing/OneRingMemo.js:190-237,279-468` 与 `routes/admin/finalContext.js:79-253`：摘要占位符、递归生成、持久化、管理接口及最终上下文观察面。
- `modules/jevClient.js:1-120`、`modules/jevFoldFilter.js`、`modules/jevRiverReranker.js`、`modules/jevContextPruner.js`、`modules/jevScorer.js`：外部决策模型的四类接入点与凭据解析。
- `modules/knowledgeBase/memoConfig.js`、`docs/archive/tagmemoV10/`：RiverMemo 生产契约与已退役实验分支的归档位置。
- `rust-vexus-lite/src/schema.rs`、`modules/knowledgeBase/`：知识库建表迁移与 JS 侧模块拆分。
