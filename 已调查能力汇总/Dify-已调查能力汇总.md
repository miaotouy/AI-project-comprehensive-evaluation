# Dify 已调查能力汇总

> 汇总对象：`https://github.com/langgenius/dify`
>
> 汇总更新日期：2026-12-11
>
> 依据：仓库分布、Agent 工具、对话请求与上下文、生成式输出与运行时、外部执行体与应用协作以 `156d880f1406b5d66e5db44e41686bab15a3d9b4` 为主；其他专题及外部协作中的相邻接入形态沿用 `e568478f8f2b95efc189b698c2f4386a7dbe1c3e` 的证据，具体范围见各来源笔记
>
> 汇总方法：按应用发布、运行记录、公开交互、资源解析与外部接入合并来源结论；保留来源中的静态证据状态与未验证边界
>
> 汇总范围：应用发布与部署环境、聊天与 workflow 运行、会话、公开 UI、工具、模型渠道、消息投影、输出对象、RAG/知识库、Prompt IDE、LLMOps、Agent v2、插件安装、DSL 可移植性与外部协作；文件存储、控制台 workflow 编辑器、触发器与 Enterprise 控制面未作全面调查
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

Dify 的产品中心是租户工作区中**可发布的应用定义**。作者在控制台配置应用、模型、工具、知识和 workflow，终端用户或业务系统通过内置 WebChat/Chatbot、部署环境 WebApp、嵌入组件或 service API 触发它。后端再以应用模式为分界，将一次调用导向 chat、Agent Chat、advanced chat、workflow、Agent 或 completion 的专属生成器。其核心是“定义一次，按多个调用面运行”的应用平台，聊天界面只是其中一个调用面。

```text
工作区成员配置应用与资源
  -> 发布为公开 Web/嵌入/API 可调用面
  -> 终端用户或外部系统提交输入
  -> 应用生成服务按 mode 分派
  -> 消息型生成器或 workflow graph runtime 执行
  -> Conversation/Message、workflow run、task/event 成为服务端记录
  -> 公开 UI 或 API 响应消费结果
```

这个结构同时解释三项重要边界：第一，控制台、公开 Web 和 service API 不是同一权限/配置表面；第二，共享生成入口不保证每个 mode 共享会话、上下文或停止语义；第三，浏览器的聊天状态是事件投影，应用配置、模型凭据和持久化记录在 API/运行时侧。产品骨架的依据来自本汇总列出的 Chat、请求、运行时与渠道管理笔记。

## 已调查能力

### 发布应用的聊天与 workflow 调用

公开 WebChat 和嵌入式页面面向已发布应用。用户提交消息、变量、文件与会话信息，浏览器用 SSE 合并回答、工具活动、文件和流程状态。服务端按应用模式运行：传统 Chat 裁剪消息链历史，Chatflow 从已发布图和节点配置取得上下文。人工暂停后可以订阅受授权的运行状态，并从服务端回读持久化回答。详见[对话请求与上下文](../对话请求与上下文/Dify-对话请求与上下文调查笔记.md)与 [Chat](../Chat/Dify-Chat调查笔记.md)。

### 服务端会话、消息与运行记录

Conversation 与 Message 为已发布聊天提供数据库事实源；会话/消息服务按 application 与 user 限定归属，浏览器 React tree 只承担本轮流式投影。会话可能在首次真正发送时由生成器初始化，历史列表与消息读取采用基于最后 ID 的分页。消息还可关联文件、feedback、annotation、Agent thought 和 workflow run，因此可见回答不是单一 role/content 字符串。

重新生成会新建 Message，并将 `parent_message_id` 指向所选回答之前的有效回答；前端只在本地选择可见 sibling，服务端提示词辅助函数按 parent pointer 回溯一条上下文路径。`MessageChain` 仍会随会话删除清理，却不是当前 sibling 的写入权威。删除先软标会话，再异步删除消息、thought、文件、反馈、表单与变量，失败重试并由 sweep 补投。未确认跨标签并发、崩溃恢复、全文搜索、归档/回收站、导入导出。详见[会话与消息管理](../会话与消息管理/Dify-会话与消息管理调查笔记.md)。

### 面向终端用户的聊天工作台与内容投影

历史模式提供新建、切换、置顶、取消置顶、删除与重命名的会话入口；嵌入式模式在切换/新建前会先停止当前本地任务。Composer 由应用输入 schema 驱动，可提交文件和变量，但不是通用富文本编辑器，也不负责 Provider/工具选择。停止、重新生成、suggested questions、候选回答、引用、Agent thought、文件与 workflow 暂停输入均在共享组件树中进入用户视野。

UI 的状态所有权主要是 hook/context 中的 current conversation、responding、task ID、workflow subscription 与临时 tree；服务端 ID 回填和结束后的消息重取使其与持久化数据重新对齐。可确认组件中的 `aria` 属性与事件绑定，未在浏览器运行，因而没有对键盘、移动端、焦点、长会话性能或通知做实际体验结论。分别见[Chat UI](../Chat%20UI/Dify-ChatUI调查笔记.md)和[消息渲染器](../消息渲染器/Dify-消息渲染器调查笔记.md)。

### 租户级模型渠道与运行时选择

Provider、模型配置、Provider 级凭据、模型级凭据和负载均衡配置由服务端 tenant 作用域管理。`ProviderManager` 读取缓存/持久化配置，`ModelManager.get_model_instance` 再按 tenant、Provider、模型类型和模型名解析可调用实例；默认实例路径不长期缓存凭据，显式启用凭据缓存时才可能取得旧配置。公开 WebChat 因此提交的是应用输入和选择引用，不是原始 API Key。

候选凭据经当前 plugin validate 后按 tenant 加密保存，读取时脱敏；模型目录由已安装 Provider plugin 组装，调用时 Dify 把解密凭据与统一请求交给 Plugin Daemon，再把规整结果的 usage、延迟写进消息/工作流，并交由应用追踪服务聚合成 trace 分发给各 sink。已确认同模型多 Key 的 round-robin 与限流/授权/连接异常冷却，但不能把它写成跨 Provider failover。厂商 HTTP、连接测试真实动作、备份/日志脱敏、usage/成本精度和 trace 实际交付未运行。详见[LLM 渠道管理](../LLM渠道管理/Dify-LLM渠道管理调查笔记.md)。

### 工具、MCP、插件与 Workflow Tool

工作区通过统一工具抽象装配内置、API、插件、MCP 和 Workflow Tool；封装的图绑定一个工作流版本。传统 Agent 在 Dify API 串行调用工具再回注结果。Agent v2 在独立 Python 服务循环，核心工具经内部 API 执行，插件交给 daemon。已配置单工具限额的调用先校验，再按 run 预留次数，拒绝与执行结果都可回到模型和工具活动记录。支持的媒体可由模型按需读取。详见[Agent 工具](../Agent工具/Dify-Agent工具调查笔记.md)。

旧快照的角色专题静态确认传统 Agent 可通过 DALL-E、Stable Diffusion 等工具交付媒体文件，模板也可以串接图片生成和 SVG 转换。模板实跑、独立媒体项目和编辑工作区尚未核查，见[Agent 角色配置](../Agent角色/Dify-Agent角色配置调查笔记.md)。

### Workflow 作为可发布、可再复用的运行单元

Workflow 可由 API 或发布入口运行，也可封装为工具。Workflow run 保存状态与公开 outputs，节点执行保存输入、输出和过程；节点大记录可转存对象存储，运行记录可从控制台或归档面继续读取。Agent v2 节点的工具活动可随普通文本流展示，也可从保存后的节点日志回看。

OpenAPI 的 Workflow/Chatflow 可把调用作为后台 job 交付，调用者按 ID 等待结果或停止。job 以 run 与消息为结果来源，留存时间单独管理。交互语义是推进或控制图执行；对已完成输出的编辑、patch 和持续维护暂无相应证据。详见[生成式输出与运行时](../生成式输出与运行时/Dify-生成式输出与运行时调查笔记.md)。

### 人工协同：暂停、表单与 IM 投递

workflow 可以在执行中暂停为待办任务，由外部人员填写表单后恢复。节点把暂停请求交给图引擎，引擎保存运行状态；服务层负责表单结构编译与迁移、投递、提交校验和恢复执行。投递渠道包括 Web 页面以及 Slack、飞书/Lark、钉钉、企业微信和 Microsoft Teams，渠道侧通过 webhook 回流，并配合联系人绑定、入站消息收件箱和幂等记录。

这条链把工作流从“自动跑完”扩展为“可等待外部决策”，与普通 webhook 的单向触发不同。表单有效期、渠道凭据加密、送达重试、身份绑定与越权提交均未运行验证，详见[独特功能](../独特功能/Dify-独特功能调查笔记.md)与[外部执行体与应用协作](../外部执行体与应用协作/Dify-外部执行体与应用协作调查笔记.md)。

### 知识资产与 RAG Pipeline

Dify 将 Dataset、Document、分段、处理规则、索引状态和检索设置作为 tenant 下可长期维护的知识资产。上传文件、Notion 页面或网页来源写入 Document 后，会通过异步任务索引；聊天/completion 应用的 runner 和 workflow 的 Knowledge Retrieval 节点都能消费检索结果，后者将来源列表作为图变量并记录用量元数据。因此知识库既不是用户本轮上传的附件，也不是只存在于某一个 Chatbot 配置中的静态提示词。

数据集还可以进入独立 RAG Pipeline：控制台提供创建、编辑、节点试跑与 Pipeline 路由，后端维护草稿和已发布 workflow、运行及节点执行记录，并支持 DSL 导入导出。当前是静态 `主链确认`，未运行数据源授权、解析器、向量库、reranking 或实际召回；检索质量、吞吐、费用、删除一致性和权限效果属未验证维度。详见[独特功能](../独特功能/Dify-独特功能调查笔记.md)。

KnowledgeFS 是与既有 Dataset 并行的知识面，由独立部署的知识服务承接存储，仓内保留固定接口契约与能力认证。启用始终要求总开关，同时满足云端/企业版或社区开发条件。对应的检索 v2 节点已静态追到配置、文本/图片输入、Workflow 空间绑定、并发召回、候选融合、重排和引用输出；文本重排不可用会使节点失败，纯图片查询使用空间分数。有条件的空检索质量捕获负责观察，尚未形成自动查询改写或知识写回。外部服务的实际召回、存储一致性与配额效果未验证，详见[检索增强与认知编排](../检索增强与认知编排/Dify-检索增强与认知编排调查笔记.md)。

### Prompt IDE 与配置发布

基础 App 的 configuration 页面将 prompt、变量、上下文数据集、外部数据、模型参数和相邻 Debug/发布表面组合为一份可执行应用定义。Debug 可把未发布配置作为覆盖参数送进实际 chat/completion 运行时；多模型模式将同一输入并排发给最多四个不同模型。发布会新建 `AppModelConfig` 并把 App 的 active config 指向它，正式 service API 改由这份 active config 运行。

未找到独立、可恢复的 Prompt 草稿或实验实体：未发布状态仍在前端，模型比较是客户端并排独立调用。调试消息会落库，但生产统计排除 `DEBUGGER` 来源。传统应用的提示词配置与 Agent v2 的版本化 roster 并非统一角色库，详见[独特功能](../独特功能/Dify-独特功能调查笔记.md)和[Agent 角色配置](../Agent角色/Dify-Agent角色配置调查笔记.md)。

### LLMOps：记录、Trace 与人工注解回复

生产 workflow 调用会留下可查询的 `WorkflowAppLog`，但 debug、trigger 和部分 pipeline/validation 调用不写该记录。应用还可配置外部 Trace provider，服务端加密保存配置；运行结束时由应用追踪服务把多次运行聚合成 trace，经企业遥测、Agent 追踪收集器与应用 tracing provider 等独立 sink 分发，provider 发送失败时，用已规范化的 trace 重试。更直接影响运行结果的是注解回复：人工修订的问答异步索引后，Advanced Chat 会在图运行前检索，命中时返回人工答案、记录 hit history 并终止后续 Graph。

本轮未找到从日志自动生成注解，或自动调整 prompt、知识库、模型的执行器；外部 Trace 接收和索引质量均未运行。详见[独特功能](../独特功能/Dify-独特功能调查笔记.md)。

### Agent v2 与受管插件生态

Agent v2 将 roster Agent、工作流内联 Agent、草稿和发布 snapshot 分开建模。配置页先保存草稿再发布，服务端检查发布权限和知识/Home 绑定，再切换生效配置。Marketplace 的安装和升级由 Dify 发起，实际包运行与删除交给 Plugin Daemon。两者的配置与发布机制见旧快照的[独特功能](../独特功能/Dify-独特功能调查笔记.md)。

Chatflow 节点默认可在同一会话延续 Agent 的历史和工作文件，也可改按 workflow run 隔离。执行记录保存当时的策略与绑定，恢复可再用该范围。详见[对话请求与上下文](../对话请求与上下文/Dify-对话请求与上下文调查笔记.md)。

### 部署环境与资源作用域

App Deployment v2 在内置发布之外增加了环境版本、环境 WebApp/service API 访问点和环境级访问控制；MCP 与 trigger 当前明确不在部署环境支持范围。环境文件通过短期、按 app/end-user 与 upload/resolve/produce scope 的 grant 交接，内容下载另用单文件 token。仓内只确认 Dify 侧入口和协议，实际部署控制面属于 Enterprise 外部边界，因此仍是 `入口确认`，详见[独特功能](../独特功能/Dify-独特功能调查笔记.md)和[产品结构与设计基因](../产品结构与设计基因/Dify-产品结构与设计基因调查笔记.md)。

知识库 Service API Key 可绑定指定 Dataset 或 KnowledgeFS 空间，每次请求重读作用域；没有绑定行的既有 Key 保留租户内全库范围。绑定 Key 访问旧 Dataset 接口时必须携带授权的 Dataset ID，仅绑定 KnowledgeFS 的 Key 会被旧接口拒绝。资源访问令牌则使用另一套显式资源关联，允许集合接口列出授权且启用的知识库；撤销入口会删除整个令牌和全部关联。两套凭据的集合访问语义不同，真实越权与撤销竞争尚未运行，详见[检索增强与认知编排](../检索增强与认知编排/Dify-检索增强与认知编排调查笔记.md)。

### DSL 分发与迁移边界

应用 DSL 把导入导出、推荐应用、Marketplace 模板和应用复制归到同一发布链。导入会进行 YAML/版本校验、十分钟的 tenant/account 绑定确认、依赖检查，并为目标 tenant 清理不能迁移的知识库、触发器和订阅引用；Agent package 也会移除凭据和敏感资源引用。默认导出不含 secret，但同工作区 Copy App 为原子复制而使用含已解密 workflow secret 的受权限保护路径，不能把这两种场景混成同一安全结论。

DSL 不是另一个独立产品运行工作流，故不计入特色贡献；URL 拉取、导入确认、依赖安装和导出文件后续保管都没有运行验证。详见[独特功能](../独特功能/Dify-独特功能调查笔记.md)。

### 外部 Agent 与应用协作

工作区可连接拥有独立执行权的 A2A Agent。验证 Agent Card 后保存连接修订并绑定到工作流节点；Dify 持有本地调用记录与图的暂停、恢复，对端持有自己的任务。Dify 可提交任务、按远端 Task ID 查询或请求取消，把结果映射回节点。该链达到静态主链确认，运行受功能开关约束，远端互操作尚未验证。

Service API、OpenAPI job、Webhook 和 IM 表单属于其他方向的契约：业务系统可以触发或查询 Dify 的运行；事件触发或人的表单响应可以推进 Dify 的图。业务账号 installation 和外部客户端接管仍待专项调查。各方向证据见[外部执行体与应用协作](../外部执行体与应用协作/Dify-外部执行体与应用协作调查笔记.md)。

## 已确认的结构取舍

- **应用定义和运行实例分离**：发布配置、公开 UI 与单次 conversation/workflow run 分属不同对象，便于同一应用提供多种调用面；代价是不同 mode 的运行语义不能简单统一。
- **统一分派与独立运行器**：生成服务集中 mode 分派、权限/限流交接与响应协调，真正上下文、记录和执行仍由专属 generator/graph runtime 持有。
- **工作区资源晚绑定**：Provider、模型凭据、工具与外部连接先按 tenant 配置，实际运行再解析需要的引用；这隔离了公开调用者与凭据，但要求按具体应用/节点追踪“本次实际可见什么”。
- **事件型前端投影**：公开 UI 通过 SSE 合并临时状态并以服务端回填/重取收口，支持文本之外的 thought、文件和 workflow 生命周期；断线、乱序、并发与长期性能仍需运行检验。
- **外部能力契约化**：仓内有 Dify 的 Agent 服务与 Go 运行程序，同时通过协议分接知识文件服务、Plugin Daemon 和 A2A 执行体；外部组件的行为需在各自部署中验证。见[仓库分布](../仓库分布/Dify-仓库分布调查笔记.md)。

## 已知边界与未覆盖事项

本汇总只压缩静态调查结论。没有运行 Docker、真实模型、真实 Provider/MCP/插件或浏览器端到端场景，因此不对可靠性、性能、费用、权限效果、外部平台兼容或生产安全作项目级结论。存在测试目录说明仓库带有测试资产；本轮证据来自静态阅读，测试未执行。

RAG、Prompt IDE、注解回复、Agent v2、人工协同与 Dify 侧插件安装已补入主链；App Deployment v2 只确认 Dify 侧入口与文件 grant，Enterprise control plane 未闭环。文件存储和引用访问、控制台 workflow 编辑器、触发器交付、外部 Trace 的实际可见性、Plugin Daemon/Agent Runtime/OpenShell 的物理执行和 SDK 具体协议仍未形成完整专项。KnowledgeFS 与 IM 渠道的服务端实现或送达效果不在本仓库可验证范围。对话导出与分享已补充专项，但当前只确认管理员留存 JSONL.GZ 命令，未确认终端用户分享主链。

## 来源笔记索引

- [仓库分布](../仓库分布/Dify-仓库分布调查笔记.md)
- [Chat](../Chat/Dify-Chat调查笔记.md)
- [会话与消息管理](../会话与消息管理/Dify-会话与消息管理调查笔记.md)
- [对话请求与上下文](../对话请求与上下文/Dify-对话请求与上下文调查笔记.md)
- [Chat UI](../Chat%20UI/Dify-ChatUI调查笔记.md)
- [消息渲染器](../消息渲染器/Dify-消息渲染器调查笔记.md)
- [Agent 工具](../Agent工具/Dify-Agent工具调查笔记.md)
- [LLM 渠道管理](../LLM渠道管理/Dify-LLM渠道管理调查笔记.md)
- [生成式输出与运行时](../生成式输出与运行时/Dify-生成式输出与运行时调查笔记.md)
- [外部执行体与应用协作](../外部执行体与应用协作/Dify-外部执行体与应用协作调查笔记.md)
- [独特功能](../独特功能/Dify-独特功能调查笔记.md)
- [检索增强与认知编排](../检索增强与认知编排/Dify-检索增强与认知编排调查笔记.md)
- [产品结构与设计基因](../产品结构与设计基因/Dify-产品结构与设计基因调查笔记.md)
- [对话导出与分享](../对话导出与分享/Dify-对话导出与分享调查笔记.md)
- [应用界面基础设施](../应用界面基础设施/Dify-应用界面基础设施调查笔记.md)
- [Agent 角色配置](../Agent角色/Dify-Agent角色配置调查笔记.md)
