# Open WebUI 已调查能力汇总

> 汇总对象：`Open WebUI`（`https://github.com/open-webui/open-webui`）
>
> 汇总更新日期：2026-12-11
>
> 依据：15 份单项目笔记。Chat、Chat UI、会话与消息、请求与上下文、Agent 工具、对话导出与分享及仓库分布采用 `f8e9e6cef585b4bb83029d717ac4bef47ddb2a28`；其余主题采用 `c38885a1a737da4968f157092f304f3b5481d0bf`。
>
> 汇总方法：按用户操作、消息持久化、执行者和交付面聚类；各结论沿用来源笔记的证据边界。
>
> 汇总范围：现有单项目专题；工程配套单列，伴生仓库及运行验证列入范围说明。
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

Open WebUI 是 SvelteKit 前端与 FastAPI 后端合仓的 Web 聊天和协作平台。普通模型由后端接入 Provider 并驱动工具循环，原生 Machine Agent 有独立分流。消息表保存完整分支；工作台依会话恢复标签及布局，活动回复使用独立 run 状态。Channels、Notes、记忆、Calendar、Automations 与 Arena 等相邻功能按文末来源的快照阅读。

## 完成度速览

- 差异化能力来源覆盖 Channels、Notes、记忆、Calendar、Automations、Arena、外部应用、多标签工作台与人工提问。
- 语音/视频通话模式、企业身份、云文件及多节点运行保留入口级证据。
- 当前快照的核心证据集中在消息行存储、run 恢复、工具目录与审批、可恢复工作台及会话交付。

> 主链确认表示来源笔记已核对入口、状态、执行和输出。运行时序、视觉效果及外部依赖仍按各来源的未验证事项阅读。

## 功能能力摘要

- **服务端工具审批与执行域**：Full access、Ask 与 Auto 在调用前决策；Auto 可使用主模型的审批标记或独立 Decisions 判断。持久聊天可保存等待状态并在结算后续跑。工作区 Python 工具可选 Monty；Pyodide 和 Jupyter 属独立的代码解释器入口。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

### 角色与上下文

- **自定义模型（Agent 角色 / Persona）载体**：没有独立 persona 实体，载体是 Workspace Models——一个模型条目 = 上游基础模型 + system prompt + 推理参数 + 知识引用 + 工具/技能/过滤器绑定 + 访问授权；分 Override（覆盖型）与 Preset（预设型）两种形态，id 为用户名的 slug 化（无 `user/modelid` 前缀），参数一律存 DB 由服务端合并应用。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/Open-WebUI-Agent角色配置调查笔记.md)

- **参数双层合并与路由层注入**：请求侧按「全局默认 < 模型 params < 请求 params」三层合并；真正的 persona 注入在路由层——openai/ollama 端点各自按 `model_id` 重新读 DB 后应用参数与 system prompt，参数与提示以数据库记录为准。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/Open-WebUI-Agent角色配置调查笔记.md)

- **System prompt 处理**：`params.system` 支持变量模板（聊天变量、用户变量、元数据变量、旧式 `{{ }}` 四段渲染），出站时前置拼接到已有 system message 之前，实现「模型人设 + 聊天级 system」并存；Ollama 侧 system 落在 options 里时提升为根级字段。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/Open-WebUI-Agent角色配置调查笔记.md)

- **上下文装配**：持久会话从消息行取当前分支，续写再载入已有回答；系统提示、附件、工具及其他能力按条件注入。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **上下文压缩**：按轮次或完整工具批次保留近期上下文。检查点写入消息摘要或工具所在回答的结构化输出；工具批次裁掉本轮问题时会补回。原消息树仍可浏览。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **知识注入双模式**：legacy 模式把模型 `meta.knowledge` 展开成 files 做 RAG；native FC 模式走内置工具 `query_knowledge_files`；`get_attached_knowledge` 汇总模型、聊天、笔记三处知识。证据状态：静态源码确认。来源：[Agent 角色配置调查笔记](../Agent角色/Open-WebUI-Agent角色配置调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)

### 会话与消息

- **消息事实源**：`chat_message` 承担普通聊天的消息持久化；会话行保留配置和当前节点，读取时重建客户端 history，兼容现有分支结构。旧版 JSON 历史由迁移搬入消息表。来源：[会话与消息管理调查笔记](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)。

- **消息树**：消息行使用会话与消息复合键，按父节点关联构建分支；多模型回复保留列序。编辑和删除有单条消息入口，整包合并仍保留缺席的旧记录。来源：[会话与消息管理调查笔记](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)。

- **会话 CRUD 与生命周期**：常规 CRUD、分叉、克隆、归档、压缩、标签、未读与导入导出位于 chats 路由，工具决议另由主入口的消息 resolve 端点处理；内部会话不出现在普通列表。重新生成新增助手兄弟节点，续写复用原节点。证据状态：静态源码确认。来源：[会话与消息管理调查笔记](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)

- **查询与已读**：会话列表和已读操作可只读取轻量数据；搜索同时匹配标题和消息行，支持完整短语优先、全词匹配、归档/标签等条件及 SQL 分页。来源：[会话与消息管理调查笔记](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)。

- **生成入口与执行者**：普通 Provider 支持多模型并排，由后端建立 run；原生 Machine Agent 单目标分流，经机器选择和会话接续后运行。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **流式输出与重连**：Socket.IO 发送结构化输出和增量；run 层暂存快照和有序事件，读取或重连时叠加恢复，结束后以持久消息为准。启用 Redis 时可跨 worker 登记和取消。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **停止、重试与续写**：停止按会话或单 run 授权；重新生成在原问题下增开回答，续写复用已有回答。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **队列**：客户端可请求在生成中入队，后端按 run 状态决定是否保存 pending 消息，并由运行中回合或聊天空闲后的续处理交付。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **辅助生成**：标题、标签等后台工作与回复本身分开调度。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)。

- **工作台恢复**：Overview 导航消息树。浏览器标签页保存草稿，服务端按用户和会话保存可恢复的标签与布局。临时表面按类型排除。来源：[Chat UI 调查笔记](<../Chat UI/Open-WebUI-ChatUI调查笔记.md>)。

- **导出与分享**：TXT 和纯文本 PDF 取活动分支并清理旧 details 包装，样式 PDF 在浏览器逐页渲染。全量下载以 NDJSON 传输、以 JSON 数组交付。站内链接可交付快照；允许回复时，有写权限的登录者进入源会话。来源：[对话导出与分享调查笔记](../对话导出与分享/Open-WebUI-对话导出与分享调查笔记.md)。

### 生成与创作

- **消息渲染管线**：用 marked 生成 token 树，再由 Svelte 渲染，另有可折叠详情、数学、引用、脚注与提及扩展。HTML 和生成图表经各自的清洗路径。证据状态：静态源码确认。来源：[消息渲染器调查笔记](../消息渲染器/Open-WebUI-消息渲染器调查笔记.md)

- **流式渲染优化**：`content` 变化时 rAF 节流合并一次 lexer 解析，`done` 时立即处理并取消残留帧；`{#key id}` + `TextToken` 复用避免整棵树重建；消息列表用浏览器原生 `content-visibility: auto` 做离屏虚拟化（Safari 按 UA 剔除）。证据状态：静态源码确认。来源：[消息渲染器调查笔记](../消息渲染器/Open-WebUI-消息渲染器调查笔记.md)

- **结构化输出**：`message.output` 存在时走 `StructuredOutputRenderer`，把工具调用 / reasoning / code_interpreter 归组为 detail 项与正文混排；渲染入口按 role 与父消息模型数分发到 User/Response/MultiResponse 组件。证据状态：静态源码确认。来源：[消息渲染器调查笔记](../消息渲染器/Open-WebUI-消息渲染器调查笔记.md)

- **代码解释器（G3 主体）**：唯一具备完整「触发→执行→结果→展示→编辑→保存→重新打开→模型回流」生命周期的输出对象，载体是 Responses API 风格 `open_webui:code_interpreter` output item（持久化于 `ChatMessage.output`）；触发走私有 XML 标签协议，五重门控；执行循环最多 5 轮，结果就地写回同一 item 并回流模型续写。能力等级判定 G3 为主、兼具部分 G4（代码块编辑保存）与部分 G5（模型读写 `/mnt/uploads` 并就地更新）。证据状态：静态源码确认。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/Open-WebUI-生成式输出与运行时调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)

- **Artifact（HTML/SVG 预览）**：由消息正文代码块探测派生（`getCodeBlockContents` 分组提取完整 HTML 文档），在聊天侧栏 iframe 预览（CSP 注入 + sandbox）；无独立对象身份、不可编辑、不可回流，关闭面板后内容仍是消息正文的一部分。证据状态：静态源码确认。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/Open-WebUI-生成式输出与运行时调查笔记.md)

- **Pyodide 文件系统与旧终端工作区**（旧快照证据）：Pyodide 提供浏览器内的会话级文件系统，跨会话持久化默认关闭。旧终端工作区的代理与端口预览以该专项所记快照为准；当前 Machine 入口见 Chat UI 和 Agent 工具。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/Open-WebUI-生成式输出与运行时调查笔记.md)。

- **工具结果物化**：工具执行结果经 files / embeds / sources 三通道挂到消息 JSON 列——base64 图片拆成 `input_image` 供 LLM 消费、前端展示剥离并另附 user 消息；HTML 结果经 `tool_result_embeds` 直达前端 iframe 渲染。证据状态：静态源码确认。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/Open-WebUI-生成式输出与运行时调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)

### Agent 运行时与外部协作

- **来源与目录**：内置工具、工作区 Python、MCP/OpenAPI、Machine 以及前端直连统一交由普通聊天中间件登记。显式 tools 可跳过自动发现的自定义工具。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

- **延迟目录**：按单个 schema 筛选，支持 BM25、嵌入、结构化输出与 Decisions 排序；可批量分派，按成员审批、执行和结算。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

- **工具循环**：中间件校验参数、执行工具、处理结果与引用后回注模型。达到迭代限制时可转为只生成最终答复，Provider 错误进入失败路径。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

- **远程工具**：MCP/OpenAPI 在连接授权后加入运行目录；Tether 可纳入在线设备端服务。普通 Machine 工具参与中间件循环，原生 Agent 另走 Machine runner。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

- **Filter / Pipeline**：本地 Filter 与远程 Pipeline 在请求或响应阶段执行；Pipe 还可作为模型来源。工作区工具的 Monty 设置作用于工具执行域。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

- **子代理**：委派工具创建内部聊天并重入完成管线，可前台等待或限流后台执行，结果可返给父聊天。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)。

### 渠道与调度

- **服务端 LLM 渠道配置**：OpenAI/Ollama 连接表示为配置行（URL + 按索引关联的配置对象，OpenAI 另有同索引 API Key），不是独立 Provider 实体；环境变量是启动种子默认值，运行时权威来源是数据库 `config` 表逐 key 存储；`config.json` 仅作旧版本迁移；管理员 Web Connections 支持查看、新增、编辑、启停、删除与连接测试，无复制/单条导入导出。证据状态：静态源码核对。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)

- **用户 Direct Connections**：用户设置中的 OpenAI 兼容连接列表，由浏览器直连上游并直接测试（依赖上游 CORS），不进入服务端 Config 表；`ENABLE_DIRECT_CONNECTIONS` 总开关只决定能力开放，不提供 Ollama、服务端代理、管理员导入导出或跨用户共享。证据状态：静态源码核对。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)

- **协议适配与模型目录**：统一入口按模型元数据选择 OpenAI 兼容 / Ollama / Azure / Anthropic / Responses 路径，Azure 改写部署路径与 API 版本；OpenAI 同名模型合并时固定首个连接的 `urlIdx`（无跨连接 failover），Ollama 同名模型随机选后端（是分摊不是故障转移）；未找到 LLM 调用级重试循环；`prefix_id` 防不同连接模型 ID 冲突。证据状态：静态源码核对。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)

- **平台与入口矩阵**：管理员 Web Connections 与用户 Direct Connections 构成渠道管理的完整 Web 管理面——查看、新增、编辑、启停、删除、连接测试与通用配置 JSON 导入导出齐备；渠道调查在 CLI 中只确认启动和版本入口，管理操作集中在 Web 界面；原生桌面端另有仓库。证据状态：静态源码核对；桌面端未验证，细节见末尾小节。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)

### 独特与差异化能力

本小节保留独特功能笔记的能力卡标题与证据状态（沿用独特功能类目指南定义）。下列九项具备主链证据。入口级证据、文档与实现差异及伴生仓库范围见文末。

- **能力一：Channels（实时协作空间 + 模型参与）— `主链确认`**：群组/DM/公告三类频道 + 线程/反应/置顶/文件/Webhook 入站；模型被 `@` 或回复触发后以完整 `CHAT_COMPLETION_HANDLER` 管线参与回复，模型回复以模型身份落库；频道可进入端到端加密模式，服务端只中继密文包与协商状态。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力二：Notes（独立文档工作区）— `主链确认`**：笔记 ↔ 隐藏聊天双向绑定（`GET /notes/{id}/chat` 建立 internal 隐藏聊天，模型经 view_note/write_note/replace_note_content 工具直接改写）；Yjs 实时协作经 Redis `YdocManager` 同步；模型编辑受工具权限与聊天权限双闸。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力三：Persistent Memory（跨会话记忆）— `主链确认`**：手动、工具、后台复盘三条写入通道 + 每轮请求前向量检索注入（`user-memory-{user.id}` 集合）；后台复盘每 10 轮（默认）用独立 LLM 请求决定 add/replace/move/remove，失败不阻断聊天；记忆是「用户事实 + 路径组织 + 向量检索」的服务端闭环。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力四：Calendar（个人/共享日历 + 模型调度面）— `主链确认`**：按事件开始时间去重，在同事务中保存提醒标记与收件箱通知，提交后再投递事件与 Socket；改期可再次提醒。创建/更新会拒绝短于一天的重复频率；日历 CRUD 和模型工具仍是日程对象能力。来源：[主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/Open-WebUI-主动Agent与后台任务调查笔记.md)、[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力五：Automations（定时 prompt 自动化）— `主链确认`**：到期认领时按 owner 时区推进下次时间，执行时复验账号活跃与权限。持久 chat 等待生成并复验消息 done/error 后写终态；频道目标返回后直接写 success，终态确认边界不同。停用控制未来调度，未找到运行级独立取消 API；PostgreSQL 使用跳锁认领，其它方言并发需验证。来源：[主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/Open-WebUI-主动Agent与后台任务调查笔记.md)、[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力六：模型 Arena / ELO 评估 — `主链确认`**：用户反馈（rating 1/-1 + 兄弟模型 + 标签）落 `feedback` 表，排行榜实时计算 Elo（初始 1000、K=32），带 query 时用 sentence-transformers 对标签做余弦相似度加权；仅 admin 可见，无缓存表。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力七：外部应用平台（Apps）— `主链确认`**：外部服务以 manifest 注册为应用，经签名上下文 token 与 scope 校验回调 `/apps/{id}/interactions`，被邀请进频道后可接收平台消息事件并发布频道回复。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

- **能力八：多标签工作台 — `主链确认`**：当前聊天页把侧聊、文件、终端、浏览器与 Artifact 等放入标签工作台；可恢复标签单独保存。来源：[Chat UI 调查笔记](<../Chat UI/Open-WebUI-ChatUI调查笔记.md>)。

- **能力九：人工提问（ask_user）— `主链确认`**：每次 1–3 题、每题 2–3 个选项，当前调用批次只允许一个独立提问；未设整个生成回合的累计提问次数。持久聊天共用工具审批的暂停/恢复基础设施，答案作为工具结果回填继续生成，临时聊天走在线回调。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)、[Agent工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)

**归并已有类目项**：

- 模型/Agent（workspace models、persona、知识库绑定）——已归并到 Agent 角色笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- 工具/Filter/Pipeline/MCP/子 Agent——已归并到 Agent 工具笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- 代码执行（Pyodide/Jupyter）与 Artifact 沙箱——已归并到生成式输出与运行时笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- RAG/知识库/检索——已归并到现有 RAG 相关笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- 多模型对话、MoA、消息 fan-out——已归并到对话请求与上下文笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- 聊天消息树、消息行读写与恢复见[会话与消息管理调查笔记](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)。
- 富文本渲染、Markdown、Citations——已归并到消息渲染器笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- LLM 渠道与 Provider 适配——已归并到 LLM 渠道管理笔记。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- 技能（`@` 提及注入、创建引导与版本历史）、通知收件箱、资源评论、工作区全局搜索——已归并到 Agent 工具、主动 Agent 与后台任务、会话与消息管理笔记。

独特功能笔记建议将 Channels、Notes、Persistent Memory、Calendar、Automations、模型 Arena/ELO、外部应用平台、多标签工作台、人工提问九项计入特色功能贡献统计（标签：协同工作区、记忆演化、主动 Agent、模型评估产品面），详见[特色功能贡献统计](../AI客户端特色功能贡献统计.md)。

## 工程与基础设施摘要

- **仓库分布**：共 5,512 个跟踪文件，1,466 个源码文件 / 490,978 行；Svelte、Python、JavaScript 分别占 41.1%、31.5%、16.1%。`src/lib` 与 `backend/open_webui` 各约 24 万行；仓内文档 39 份，统一口径命中 2 个测试文件。来源：[仓库分布调查笔记](../仓库分布/Open-WebUI-仓库分布调查笔记.md)。

- **应用界面基础设施**：SvelteKit SPA 与 Tailwind 共用一套公共组件；弹窗负责焦点和滚动锁定，按最后挂载者优先处理交互。主题在设备端保存，聊天背景和字体另有账户设置。快捷键、通知及独立桌面壳接点见专项。来源：[应用界面基础设施调查笔记](../应用界面基础设施/Open-WebUI-应用界面基础设施调查笔记.md)

## 已知边界与待验证事项

### 声明不符

- **Artifact KV（旧快照的`声明不符`）**：`c38885a1a737da4968f157092f304f3b5481d0bf` 的专项在所查路由、模型和工具中未找到 README 宣称的执行入口。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)。

### 暂缓与外部依赖

- **伴生仓库（`暂缓`）**：Open WebUI Computer、Open Terminal、oikb 及原生桌面应用的内部实现另行调查。当前快照只追到聊天选择 Machine、原生 Agent 分流和工具注册。来源：[Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)、[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)。
- **桌面端（`未验证`）**：独立 `open-webui/desktop` 仓库不在调查范围，桌面端连接管理、导入导出与多服务器切换不能从本仓库推断；本仓库 CHANGELOG 仅确认存在可运行本地实例或连接远程实例的原生桌面应用。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)

### 入口确认（主链未闭合）

- **语音/视频通话模式（CallOverlay，`入口确认`）**：输入栏通话浮层实现单用户免提交互，涵盖麦克风转写、回复朗读与摄像头帧附件；浏览器媒体权限和引擎接入未运行验证。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)。
- **企业身份（`入口确认`）**：LDAP 登录链、OAuth 多 provider 管理与会话、SCIM 2.0 端点（文件头自述 experimental、可能不完全合规）均有路由入口；真实目录接入与 SCIM 合规性未验证。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- **云文件集成（`入口确认`）**：Google Drive / OneDrive 前端 picker 弹窗流可把云端文件导入文件库供聊天/RAG 使用；后端无独立云文件代理路由，主链后半段归并现有 files 体系；真实 OAuth 流程与文件回流未验证。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- **多节点运行（`入口确认`，工程机制）**：`WEBSOCKET_MANAGER='redis'` 启用 AsyncRedisManager 跨节点广播与 RedisDict/RedisLock/YdocManager 三类支撑；多节点真实部署未验证，不进特色贡献计数。来源：[独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)

### 未覆盖类目

- 频道消息（channel 体系，与聊天消息物理隔离）、Ydoc 协作、Direct Connection 客户端内部实现已在相关笔记明确排除。
- Chat UI 笔记对频道与 Direct Connection 的界面形态未调查；会话与消息管理笔记对多实例并发一致性、`json_each` 大表搜索性能未验证。

### 共性未验证

- 15 份来源均为静态源码调查。多 worker 的恢复与取消、Monty 实际隔离、Machine Agent 接续、共享链接权限与 PDF 分页均待运行复核。其他专题的运行边界见各来源。
- 消息表迁移、跨实例写入时序、超大消息树、工作台的键盘焦点、滚动恢复与窄屏操作未运行验证。
- 配置导入导出与连接管理结论来自静态请求路径，实际部署中的数据库加密、备份保护与日志凭据排除未验证。
- 长上下文压缩触发阈值下的实际行为、同一会话多标签页并发提交的队列行为未验证。

## 来源笔记索引

- [Agent 工具调查笔记](../Agent工具/Open-WebUI-Agent工具调查笔记.md)
- [Agent 角色配置调查笔记](../Agent角色/Open-WebUI-Agent角色配置调查笔记.md)
- [Chat 调查笔记](../Chat/Open-WebUI-Chat调查笔记.md)
- [Chat UI 调查笔记](<../Chat UI/Open-WebUI-ChatUI调查笔记.md>)
- [LLM 渠道管理调查笔记](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)
- [仓库分布调查笔记](../仓库分布/Open-WebUI-仓库分布调查笔记.md)
- [会话与消息管理调查笔记](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)
- [主动 Agent 与后台任务调查笔记](../主动Agent与后台任务/Open-WebUI-主动Agent与后台任务调查笔记.md)
- [对话导出与分享调查笔记](../对话导出与分享/Open-WebUI-对话导出与分享调查笔记.md)
- [对话请求与上下文调查笔记](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)
- [检索增强与认知编排调查笔记](../检索增强与认知编排/Open-WebUI-检索增强与认知编排调查笔记.md)
- [应用界面基础设施调查笔记](../应用界面基础设施/Open-WebUI-应用界面基础设施调查笔记.md)
- [消息渲染器调查笔记](../消息渲染器/Open-WebUI-消息渲染器调查笔记.md)
- [独特功能调查笔记](../独特功能/Open-WebUI-独特功能调查笔记.md)
- [生成式输出与运行时调查笔记](../生成式输出与运行时/Open-WebUI-生成式输出与运行时调查笔记.md)
