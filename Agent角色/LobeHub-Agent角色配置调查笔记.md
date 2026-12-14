# LobeHub Agent / 角色配置调查笔记

> 调查对象：`https://github.com/lobehub/lobehub`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`512b68c92ff22836e3006eef583dbaffae6a1a02`（分支：`canary`）
>
> 调查方式：对照角色创建、设置持久化与运行时配置解析；保留其余机制的旧快照源码证据
>
> 调查范围：当前快照覆盖统一创建入口、运行环境及工作区成员覆盖；人格提示、导入和其他字段沿用下文标记的旧快照
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 创建入口、执行环境与成员覆盖

创建弹窗同时提供原生 Agent 表单和第三方运行时选择入口。原生创建以角色身份资料为起点；选第三方运行时时可以沿用表单明确填写的名称和头像，其余默认值交给运行时创建流程。这个入口协调选择与保存，外部进程生命周期由相应宿主管理（`src/features/AgentIdentityModal/CreateContent.tsx:146-208`）。

原生 Agent 的执行环境写在角色的 `agencyConfig`。表单可随角色创建写入环境；若由业务槽为 Agent 配置云主机，则先保存角色，再按返回的设备 ID 绑定。工作区共享 Agent 使用成员自己的本机时，设备选择存入该成员的工作区偏好，其他成员仍可拥有各自的选择。角色身份、可见性与设备绑定因此拥有不同的持久化边界（`src/features/AgentIdentityModal/useCreateAgentIdentityForm.ts:161-299`；`packages/database/src/schemas/agent.ts:72-90`）。

发起运行时，服务端先读取角色，再按调用人加载工作区设备、模型和运行模式偏好，并按共享角色的成员权限与选择策略合并。话题已有运行绑定时，后续路由还会处理话题级选择；角色记录和个人偏好提供运行输入，实际环境由当次计划决定（`apps/server/src/services/aiAgent/pipeline/resolveRunAgentConfig.ts:93-117`、`:173-270`）。云主机供应槽的实际落地与不同成员设备之间的切换未运行验证。

> 证据范围：以上为当前快照的定向复核。下文其余章节基于 `67aaf17da1f43f0b5c851794b796a92d3258b86b`，源码定位以该旧快照为准。

## 1. 结论摘要

LobeHub 的单个 Agent 对象（`LobeAgentConfig`）包含四个主要层：

1. **人格与元数据**：系统提示词、显示名、头像与背景色，另含少样本对话、开场白和独立的角色档案；
2. **模型偏好**：每个 Agent 自选模型与 provider，标准推理参数（temperature、topP、maxTokens 等）统一收在 `params` 里；
3. **对话配置**：由 `chatConfig` 承载，超过 40 个可选字段覆盖推理模式、历史压缩、工具模式、内存、搜索与 Agent 模式；图式编排归入执行配置，见 §5.5；
4. **外部能力**：市场插件、知识库、附件、语音合成与异构 Agent 绑定（`agencyConfig`，含图式编排），设置面板另为此提供连接器、图式运行时与 IM 渠道分区。

与 Cherry Studio 类似，模型参数写在 Agent 内部，不在 Session 级；每个 Agent 还可以独立选择模型和 provider，比 Cherry Studio 更细粒度（支持 `provider` 字段单独覆盖）。

## 2. 配置入口与数据格式

### 2.1 类型包位置

`LobeAgentConfig` 定义在 monorepo 的 `packages/types/src/agent/item.ts`，通过 tsconfig 路径别名 `@/types/agent` 在应用代码中引用。`LobeAgentChatConfig` 在 `packages/types/src/agent/chatConfig.ts`。

### 2.2 Agent 存储

Agent 存在后端数据库，通过 `lambdaClient.agent` trpc 接口读写。前端 `AgentSetting` store（`src/features/AgentSetting/`）管理编辑态；`AgentStoreState` 的 `agentMap` 缓存已加载的 Agent 配置。

## 3. 人格与对话行为

### 3.1 核心身份字段

| 字段 | 类型 | 作用 |
| --- | --- | --- |
| `systemRole` | `string` | 系统提示词，必填，空字符串表示无系统提示 |
| `title` | `string?` | 显示名称 |
| `personalName` | `string?` | 个人名（`packages/types/src/agent/item.ts:21`），标签解析见表格下方说明 |
| `avatar` | `string?` | Emoji 或图片 URL；服务端生成 agent 配置快照时也应用内建头像回退 |
| `backgroundColor` | `string?` | 头像背景色 |
| `virtual` | `boolean?` | 是否为自动生成（如从模板创建）的虚拟 Agent |

`personalName` 的标签解析由 `agentDisplayName(item, fallback)` 完成（`packages/types/src/agent/displayName.ts:35-60`），`agentSecondaryDisplayName` 处理角色与个人名重复；新 Agent 会生成个人名，并支持随机名组合与骰子按钮。

MetaData（`src/features/AgentSetting/store/initialState.ts` 中的 `meta`）包含头像、背景色、描述、标签、标题等展示字段，在 UI 的"元数据"标签页编辑；`loadingState` 为每个 meta 字段单独跟踪保存状态。

schema 把角色档案作为独立 JSONB 列保存：`profile` 的 `AgentProfile` 可记录人格标签、MBTI、星座、展示性别及头像/全身形象的生成方向、风格和参考图；`societyId` 是可检索的普通列，但没有对应 society 表的外键。档案类型的注释把这些内容定位为提示词与形象层的素材，作用范围止于提示与形象生成（`packages/types/src/agent/profile.ts`、`packages/database/src/schemas/agent.ts:61-72`）。本次未沿请求链确认每个档案字段是否都会进入提示词或绘图请求。

### 3.2 少样本与开场

| 字段 | 作用 |
| --- | --- |
| `fewShots` | 少样本示例对话（`FewShots` 类型，来自 `@/types/llm`） |
| `openingMessage` | 用户进入对话时 Agent 显示的开场白文本 |
| `openingQuestions` | 开场推荐问题列表，UI 作为快捷提问显示 |

**少样本字段可存储、导入和复制，普通聊天的注入入口本次未找到。** 对仓库 TypeScript/TSX 中少样本字段及其变体的搜索，命中集中在类型、数据库、会话兼容导入、Agent/群组复制与评估快照；前端源码、Agent Runtime、Mecha 和上下文引擎内未找到对应消费。普通聊天构造上下文时显式交入系统提示、输入模板和历史，少样本字段未进入该参数对象，见[聊天请求构造:225–259](<../../lobehub/src/services/chat/index.ts#L225-L259>)。此结论限定于普通聊天注入面。

| 已确认路径 | 行为与证据 |
| --- | --- |
| 字段持久化与导入 | [Agent schema:86](<../../lobehub/packages/database/src/schemas/agent.ts#L86>)保存 JSONB；[兼容会话写入:260](<../../lobehub/packages/database/src/models/session.ts#L260>)将旧示例字段映射为 `fewShots` |
| Agent 与群组复制 | [Agent 复制:145](<../../lobehub/packages/database/src/models/agent/create.ts#L145>)和[群组复制:145](<../../lobehub/packages/database/src/repositories/agentGroup/copy.ts#L145>)保留原字段 |
| 评估运行快照 | [snapshotAgentConfig:357–378](<../../lobehub/apps/server/src/services/agentEvalRun/createRun.ts#L357-L378>)把字段写进运行快照；该处只保存配置，评估模型请求的具体消费留待评估专题调查 |

因此，角色资产携带少样本内容与普通聊天真正使用示例需要分别记录；当前确认了前者的保存链路。

`openingMessage`/`openingQuestions` 只存于 agents 表（`packages/database/src/schemas/agent.ts:73`），topics/messages 表无开场白列；展示是运行时实时渲染——空话题才显示（`src/features/Conversation/ChatList/index.tsx:199` 附近）——从不写入消息历史，也不存在 AIO Hub 式"开场白固化"状态机。

`AgentOpening` 是开场白与开场推荐问题的编辑入口（#18003）：AgentSetting 的该分区位于 `src/features/AgentSetting/AgentOpening/`，由 OpeningMessage、OpeningQuestions 两个组件承接，含 FollowUpChips 调整。编辑结果写回 Agent 配置，开场白仍未写入消息历史。

### 3.3 输入模板

`chatConfig.inputTemplate` 字段允许设置用户输入的预处理模板，Agent 会在用户消息发送前应用此模板（例如包裹特定前后缀）。

## 4. 模型与输出偏好

### 4.1 基础模型参数

```typescript
interface LobeAgentConfig {
  model: string          // 模型 ID，默认 'gpt-4o-mini'
  provider?: string      // 覆盖全局 provider 选择
  params: LLMParams      // temperature、topP、maxTokens 等标准 LLM 参数（来自 model-bank 包）
}
```

`params` 是 `model-bank` 包定义的标准参数对象，包含常规推理参数。具体字段由 `LLMParams` 类型决定（未在本次调查中展开，以 model-bank 文档为准）。

### 4.2 LobeAgentChatConfig 关键字段

`chatConfig` 字段包含超过40个可选配置项，以下列出主要分组：

**Agent 模式**

| 字段 | 说明 |
| --- | --- |
| `enableAgentMode` | 是否开启 Agent 模式（完整工具集）；`undefined` = 默认 `true` |
| `toolMode` | `'agent'`（默认工具集+插件）/ `'chat'`（仅 runtime 管控工具）/ `'custom'`（精确声明插件集） |
| `skillActivateMode` | `'auto'`：AI 自主激活工具/技能；`'manual'`：用户手动选择 |

**推理与思考**

| 字段 | 说明 |
| --- | --- |
| `enableReasoning` / `enableReasoningEffort` | 开关推理/推理强度 |
| `reasoningEffort` | `'low'` / `'medium'` / `'high'` |
| `thinking` | `'disabled'` / `'auto'` / `'enabled'`（主要用于 Claude） |
| `thinkingBudget` | 思考 token 上限 |
| `enableAdaptiveThinking` | Claude Opus 4.6 自适应思考 |
| `effort` | `'low'` / `'medium'` / `'high'` / `'max'` |
| `preserveThinking` | 保留历史思考内容传给模型（Qwen preserve_thinking） |
| 模型专属推理字段 | 各模型独立的推理强度枚举，字段与模型清单见表格下方 |

模型专属推理字段与模型清单定义于 `chatConfig.ts:30-173`，按字段用途分两组：

| 字段组 | 字段 |
| --- | --- |
| 推理强度字段 | `gpt5ReasoningEffort`、`grok4_3ReasoningEffort`、`deepseekV4ReasoningEffort`、`hy3ReasoningEffort`、`codexMaxReasoningEffort`、`opus47Effort`、`glm5_2ReasoningEffort` 等 |
| 模型专属字段 | `gpt5_1`、`gpt5_2`、`gpt5_2Pro`、`gpt5_6`、`grok4_5`、`grok4_20`、`ring2_6`、`step3_5`、`kimiK3` 等 |

推理强度采用**用户级模型实例默认值、话题固定值与显式子 Agent 覆盖**三层解析，浏览器和服务端共用 Mecha 规则。已迁移的推理强度字段会先从普通 Agent 配置中删除，再合入有效默认值，最后应用子 Agent 的显式字段；普通 Agent 中残留的旧强度配置随之退出这条解析路径。规则范围由[模型推理字段集合:390–428](<../../lobehub/packages/model-bank/src/types/aiModel.ts#L390-L428>)定义，思考预算、历史、缓存等其他配置继续由 Agent 提供，见[resolveEffectiveReasoningChatConfig:47–58](<../../lobehub/packages/model-runtime/src/utils/modelExtendParams.ts#L47-L58>)。

#### 4.2.1 推理配置的入口、持久化与优先级

| 来源或条件 | 生效方式 | 源码依据 |
| --- | --- | --- |
| 未进入具体话题时修改模型强度 | 保存个人模型实例默认值，按用户、渠道、模型定位并跨工作区使用；数据库写入合并已有子字段 | [界面控制:100–121](<../../lobehub/src/features/ChatInput/hooks/useReasoningEffortControl.ts#L100-L121>)；[个人模型配置:225–310](<../../lobehub/packages/database/src/models/aiModel.ts#L225-L310>) |
| 新建支持推理参数的话题 | 等待个人默认值加载，再保存为话题元数据；默认值为空时保存空对象，固定到模型自身默认行为 | [snapshotAgentReasoning:69–93](<../../lobehub/src/store/chat/utils/snapshotAgentModel.ts#L69-L93>) |
| 已有话题修改强度 | 只更新话题固定值，首次更新以个人默认值补齐其他推理字段；同话题写入串行化，保存失败回滚并刷新 | [话题修改:737–748](<../../lobehub/src/store/chat/slices/topic/action.ts#L737-L748>)；[串行写入与失败恢复:801–879](<../../lobehub/src/store/chat/slices/topic/action.ts#L801-L879>) |
| 话题固定值匹配当前渠道与模型 | 整体选用该对象；群组话题还要求回答 Agent 与话题所属 Agent 一致。空对象同样有效，缺字段交由模型默认处理 | [resolveReasoningConfig:105–126](<../../lobehub/packages/mecha/src/modelParams/resolveModelParams.ts#L105-L126>) |
| 话题固定值缺失或模型/所属 Agent 不匹配 | 回退个人模型实例默认值；子 Agent 显式强度随后按字段覆盖所选结果 | [参数合成:251–263](<../../lobehub/packages/mecha/src/modelParams/resolveModelParams.ts#L251-L263>)；[强度合成:47–58](<../../lobehub/packages/model-runtime/src/utils/modelExtendParams.ts#L47-L58>) |

完整消费链为：输入区选择 → 个人模型配置或话题元数据落库 → 宿主提供模型与话题事实 → Mecha 按上述规则解析 → 模型支持的参数映射 → 请求对象。浏览器在发送前确保个人配置已加载，并把解析结果合入请求参数；服务端把同一结果交给运行时的模型参数接口。两侧入口分别见[浏览器请求:198–271](<../../lobehub/src/services/chat/index.ts#L198-L271>)和[ServerContextBuilder:14–37](<../../lobehub/apps/server/src/modules/AgentRuntime/adapters/ServerContextBuilder.ts#L14-L37>)。

参数是否发出还受模型能力约束。模型扩展参数清单为空时，映射器返回空对象；其他情况按清单进入具体字段映射，见[applyModelExtendParams:202–237](<../../lobehub/packages/model-runtime/src/utils/modelExtendParams.ts#L202-L237>)。个人模型默认值只存个人作用域，工作区切换通过宿主读取事实，群组固定值另有所属 Agent 检查，见[服务端事实提供器:44–64](<../../lobehub/apps/server/src/modules/Mecha/ModelParams/providers.ts#L44-L64>)。

服务端一次运行在初始化时冻结模型事实，后续同模型步骤与重试复用已经解析的话题/个人默认值。运行中修改强度作用于后续新运行；压缩等步骤切到其他模型、或旧 operation 缺快照时，重新读取该模型的事实。冻结入口见[模型事实快照:74–104](<../../lobehub/apps/server/src/services/aiAgent/pipeline/toolDiscovery/modelFacts.ts#L74-L104>)，复用条件见[服务端参数交接:102–142](<../../lobehub/apps/server/src/modules/AgentRuntime/adapters/serverCallLlmContextHints.ts#L102-L142>)。此冻结结论限定于服务端路径，浏览器适配器直接读取当次 store 值。

**上下文与历史**

| 字段 | 说明 |
| --- | --- |
| `enableHistoryCount` / `historyCount` | 控制历史消息条数 |
| `enableMaxTokens` | 是否启用 maxTokens 限制 |
| `enableContextCompression` | 超 token 阈值后压缩旧消息为摘要 |
| `compressionModelId` | 指定用于生成压缩摘要的模型 |
| `disableContextCaching` | 关闭上下文缓存（Anthropic cache_control） |

**搜索与知识**

| 字段 | 说明 |
| --- | --- |
| `searchMode` | `'off'` / `'on'` / `'auto'` |
| `useModelBuiltinSearch` | 使用模型内置搜索（如 Gemini grounding） |
| `searchFCModel` | 指定用于搜索功能调用的工作模型（`{ model, provider }`） |
| `urlContext` | 是否传入 URL 上下文 |

**内存系统**

| 字段 | 说明 |
| --- | --- |
| `memory.enabled` | 是否启用长期记忆 |
| `memory.effort` | 记忆处理强度 `'low'` / `'medium'` / `'high'` |
| `memory.toolPermission` | `'read-only'`（仅读记忆）/ `'read-write'`（可写入记忆） |

**自迭代**

| 字段 | 说明 |
| --- | --- |
| `selfIteration.enabled` | 允许 Agent 自我迭代 |

**图像生成**

| 字段 | 说明 |
| --- | --- |
| `imageAspectRatio` | 图像宽高比（如 `"16:9"`） |
| `imageResolution` | `'1K'` / `'2K'` / `'4K'` |

**其他**

| 字段 | 说明 |
| --- | --- |
| `textVerbosity` | `'low'` / `'medium'` / `'high'`，控制输出详略 |
| `toolResultMaxLength` | 工具结果内容最大长度（默认 25000 字符） |
| `topicGroupMode` | 话题列表分组方式（`byTime` / `byProject` / `flat` / `byStatus`） |
| `runtimeEnv.workingDirectory` | 桌面端工作目录（deprecated，推荐用 `agencyConfig.workingDirByDevice`） |

## 5. 外部工具与知识能力

### 5.1 插件（Plugins）

`plugins` 字段是 `AgentPluginEntry[]`，每个条目为三态：

- **bare string**（legacy）：等同 `{ identifier, mode: 'pinned' }`；
- `{ identifier, mode: 'pinned' }`：固定激活，每次请求都注入工具定义；
- `{ identifier, mode: 'auto' }`：自动激活，由 Agent 决定是否使用；
- `{ identifier, mode: 'disabled' }`：在此 Agent 中禁用该插件。

推荐用内置帮助函数操作（如 `getActivePluginIds` 查询激活插件），不要直接读取字段。

### 5.2 知识库

`knowledgeBases?: KnowledgeBaseItem[]` 挂接知识库。每个 Agent 独立的知识库绑定；知识库启用/禁用通过 `agent.toggleKnowledgeBase(agentId, knowledgeBaseId, enabled)` 接口控制。

### 5.3 文件附件

`files?: FileItem[]` 允许将文件绑定到 Agent；文件内容在对话时通过路由后端注入上下文。

### 5.4 TTS

`tts: LobeAgentTTSConfig` 为 Agent 专属 TTS 配置（语音合成服务、voice、speed 等），具体字段在 `packages/types/src/agent/tts.ts` 定义。

### 5.5 异构 Agent 绑定

Agent 配置里的 `agencyConfig` 字段承载异构 Agent 绑定，作用范围有三类：

- 设备级工作目录绑定，由 `workingDirByDevice` 表达；
- 指定异构 Agent Provider，对应 Heterogeneous Agents 功能，详见 `packages/heterogeneous-agents`；
- 图式编排，由 `enableGraphMode` 与 `graph`（`AgentGraph`）一起描述节点、边、路由条件和数据契约。

这三项都归在 `agencyConfig` 内，随 Agent 生效，决定该 Agent 的执行行为（类型即 `LobeAgentAgencyConfig`，定义见 `packages/types/src/agent/agencyConfig.ts:811-838`）。

共享 Agent 的访客运行不会继承创建者配置中的全部外部能力。服务端解析创建者 Agent 后，以 Agent Share 配置剥离文件、知识库、异构 Agent 和设备能力，并按 tool grants 收窄工具；访客 topic 另以 senderId 隔离。角色配置在此只提供被分享的基础 Agent，具体门禁属于外部执行体与 Agent 工具类目。

设置面板在元数据、开场白、插件与知识库等常规页之外，另设三个分区，把 Agent 的配置面从人格、模型与工具扩展到外部连接、图式执行和 IM 渠道绑定：

- 连接器页：承接外部服务接入，位于 `src/features/AgentSetting/AgentConnectors/`；
- 图式运行时页：由 `AgentGraphRuntime` 承担，只在实验开关 `enableAgentGraphConfigLab` 打开时渲染；
- 渠道页：负责 IM 渠道绑定，含飞书 owner 自动查询一类辅助逻辑，代码在 `AgentChannel/` 目录。

`agencyConfig` 相关类型集中在 `packages/types/src/agent/heterogeneousAgent.ts`（225 行）与 `displayName.ts`；复制 Agent 时会保留 `agencyConfig`，数据迁移接受嵌套 `config.meta` 并替换过期 profile。

## 6. 内置 Agent 方向

LobeHub 不在代码中硬编码多个完整的角色预设；角色人格通过以下渠道引入：

1. **Chat Group Wizard 模板**：头脑风暴、分析、写作、规划、产品、游戏六类群组模板由 `src/components/ChatGroupWizard/templates.ts` 提供，每个模板含 2–4 个成员 Agent，成员自带标题、头像、系统提示词与可选插件；它们搭出 Agent 组的起点，单个 Agent 的完整配置仍需另行填写。
2. **Agent 市场**：市场 Agent 由 `lobe-chat-agents` 仓库与远端 API 下发，经 `src/services/agent.ts` 的 `normalizeMarketAgentConfig()` 导入，model 字段写成字符串或对象两种格式都能识别。
3. **Agent Builder**：AI 驱动的建议芯片（`SuggestionChips`）在 `src/features/AgentBuilder/` 中逐步引导用户填写系统提示词和其他字段。
4. **project-coordinator**：按项目生成协调者的内置 Agent，提示词内嵌项目名与 identifier，标题为 `${name} Coordinator`；它同时是 Project 实体的内置执行角色（见独特功能笔记），定义在 `packages/builtin-agents/src/agents/project-coordinator/index.ts`。

`chatConfig.toolMode: 'custom'` 可以创建"精确范围"的子 Agent（如验证器），只拥有声明的插件，不注入任何默认工具。

## 7. 导入与兼容性

- **市场导入**：`importFromMarket()` 把市场 Agent 写入本地数据库，格式差异由 `normalizeMarketAgentConfig()` 抹平；
- **JSON 导出**：`generateFullExport()` 在 `src/features/ShareModal/ShareJSON/` 中生成含完整 Agent 配置的 JSON 文件；
- **SillyTavern 迁移**：没有官方路径；系统提示词对应角色卡的 `system_prompt`，少样本对话对应示例对话，知识库可替代世界书；
- **AIO Hub 预设导入**：类型差异较大，集中在消息树与注入策略，需手工适配。

## 8. 会话绑定、请求时解析与重新生成

- **发送时实时读 Agent 配置**：会话与话题都不保存 Agent 配置副本，各调用点在发送时现取。多数调用点经 `agentSelectors.getAgentConfigById(agentId)` 读内存中的配置，另有调用点走 `agentService.getAgentConfigById(agentId)` 从数据库加载；请求构造阶段再取 `systemRole` 作为系统提示。入口是 `src/store/chat/slices/agentRun/actions/entries/conversationLifecycle.ts`，发送侧在 `src/services/chat/index.ts:314`。
- **消息与话题的模型快照**：messages 与 topics 表各带 model 与 provider 列，assistant 消息创建时写入当时的取值（列定义见 `packages/database/src/schemas/message.ts:116-117` 与 `schemas/topic.ts:73-74`，写入点在 `conversationLifecycle.ts:1382-1383`）；请求参数与上下文配方没有对应快照。
- **regenerate 先删后建**：`delAndRegenerateMessage` 先删除旧消息，再基于用户消息重新生成，注释写明 "Delete first, then regenerate…switches to a new branch"——语义是覆盖，旧回复不再保留，AIO Hub 则保留兄弟分支（`src/features/Conversation/store/slices/generation/action.ts:734`）。
- **开场白不落库**：见 §3.2；修改 Agent 的 `openingMessage` 后，尚无消息的既有 topic 会实时显示新文本，首次发送后话题已有消息，开场白随之不再出现。
- **提示词的组织方式**：`systemRole` 是单个字符串，`fewShots` 是平铺的消息数组（`packages/types/src/agent/item.ts`），两者都没有 groupId 或 enabled 之类的分组与开关字段，也不支持单选多选。三个名字相近的概念同样不涉及提示词块：
  - `ChatGroup`（`packages/types/src/agentGroup/index.ts`）：Agent 级分组，提供组级系统提示词与开场白，以及成员 Agent 的启用开关；
  - `chatConfig.topicGroupMode`：话题列表分组；
  - `sessionGroupId`：会话列表分组。

## 9. 主要源码依据

- `lobehub/packages/types/src/agent/item.ts`：`LobeAgentConfig` 主类型。
- `lobehub/packages/types/src/agent/chatConfig.ts`：`LobeAgentChatConfig`（超过 40 个可选字段）。
- `lobehub/packages/types/src/agent/profile.ts`、`packages/database/src/schemas/agent.ts`：角色档案与持久化列。
- `lobehub/packages/types/src/agent/agencyConfig.ts`：异构 Agent 与 Graph Agent 的执行配置。
- `lobehub/packages/types/src/agent/agentConfig.ts`：`AgentMode`、`RuntimeEnvMode`、`RuntimeEnvConfig`。
- `lobehub/packages/types/src/agent/index.ts`：类型统一导出。
- `lobehub/src/features/AgentSetting/store/initialState.ts`：`State` 中的 `config: LobeAgentConfig` 和 `meta: MetaData`。
- `lobehub/src/features/AgentSetting/store/reducers/config.ts`：Config 更新操作（update/togglePlugin/reset）。
- `lobehub/src/services/agent.ts`：Agent CRUD 和市场导入 API 调用层（使用 `LobeAgentConfig`）。
- `lobehub/src/components/ChatGroupWizard/templates.ts`：群组模板（包含成员 Agent 结构示例）。

## 10. 调查边界

本篇关注"Agent 配置模型"，未详细展开 `humanIntervention` 工具审批策略、`headless` 子 Agent 绑路径、MCP 工具执行位置和 builtin 工具零审批问题；这些在 [LobeHub-Agent工具调查笔记.md](../Agent工具/LobeHub-Agent工具调查笔记.md) 中有详细记录。`params` 字段具体子字段以 `model-bank` 包文档为准。

[LobeHub 已调查能力汇总](../已调查能力汇总/LobeHub-已调查能力汇总.md)
