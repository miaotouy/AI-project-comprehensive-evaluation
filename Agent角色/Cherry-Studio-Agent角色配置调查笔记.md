# Cherry Studio Agent / 角色配置调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：只读核对 Assistant 类型定义、数据库 Schema、AssistantSettings、默认预设、系统提示词装配逻辑和 AgentSession 入口；未修改被调查仓库源码
>
> 调查范围：Assistant/角色能配置什么、模型偏好、工具能力边界及内置默认
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 1. 结论摘要

Cherry Studio 的角色系统核心对象是 **`Assistant`**（助手），一个助手对应一套"模型 + 提示词 + 推理参数 + 工具源"的稳定配置。与 Chatbox 不同，模型参数写在助手内部（`settings` 字段），不在会话级别，因此同一个助手在不同对话中使用相同的参数基准。

助手通过四个关联维度决定能力边界：

- `mcpServerIds`、`knowledgeBaseIds`：关联 MCP 工具与知识库
- `modelId`（`"providerId::modelId"` 格式）：绑定默认模型
- `groupId`：加入分组

Agent 工作台另用 Agent 配置和独立的会话消息表。会话可交给 Claude Code、Pi Durable 或本地驱动，驱动负责适配原生会话，主进程保存产品消息和分支。

## 2. 配置入口与数据格式

### 2.1 数据库 Schema

助手配置存储在 SQLite 数据库 `assistant` 表（`src/main/data/db/schemas/assistant.ts`）：

```sql
assistant(
  id          UUID PRIMARY KEY,
  name        TEXT NOT NULL,
  prompt      TEXT NOT NULL DEFAULT '',   -- 系统提示词
  emoji       TEXT NOT NULL,              -- UI 图标（Emoji）
  description TEXT NOT NULL DEFAULT '',
  modelId     TEXT REFERENCES user_model(id) ON DELETE SET NULL,
  groupId     TEXT REFERENCES group(id)   ON DELETE SET NULL,
  settings    TEXT (JSON),                -- AssistantSettings JSON blob
  orderKey    TEXT,                       -- 排序键
  createdAt, updatedAt, deletedAt         -- 软删除
)
```

关联表通过独立中间表维护：
- `assistant_mcp_server`（有序列表）→ MCP 服务器
- `assistant_knowledge_base`（有序列表）→ 知识库

### 2.2 默认助手预设

首次初始化时，主进程确认库中没有活跃助手、话题和消息，再在事务中建立普通助手、空话题及根消息。系统首选语言为中文时助手名为 Cherry 助手，其余为 Cherie。默认提示词为空，模型来自内置预设。见 `src/main/data/db/seeding/seeders/defaultAssistantSeeder.ts:29-54` 和 `src/shared/data/presets/defaultAssistant.ts:5-20`。

### 2.3 资源目录（Catalog）

`useAssistantCatalogPresets` 钩子和 `resourceCatalog/` 相关代码从远端或本地目录加载助手模板，供用户一键导入；这属于市场化模板体系，不是直接打包在源码中的固定预设。

## 3. 人格与对话行为

### 3.1 Assistant 字段

```typescript
interface Assistant {
  id: string                  // UUID v4
  name: string                // 显示名称（min 1 字符）
  prompt: string              // 系统提示词，空值时跳过人格段
  emoji: string               // Emoji 图标
  description: string         // 长描述
  settings: AssistantSettings // 见下节
  modelId: string | null      // "providerId::modelId" 格式；null = 尚未选择
  groupId: string | null      // 分组 ID
  orderKey: string            // 只读排序键，通过 order 接口修改
  mcpServerIds: string[]      // 有序 MCP 服务器 ID 列表
  knowledgeBaseIds: string[]  // 有序知识库 ID 列表
  createdAt: string           // ISO datetime
  updatedAt: string           // ISO datetime
  modelName: string | null    // 运行时只读：从 modelId 解析的显示名称
}
```

### 3.2 系统提示词装配

普通 Assistant 的系统提示按顺序拼接。先展开助手提示词中的变量，再按实际工具集补入延迟工具目录、引用规则、联网图片说明、Inline UI 指引与搜索日期。MCP 提供的指令在这些段落之后。最后附上默认回复语言，语言说明本身要求优先遵从上文指定的语言。详见 `src/main/ai/runtime/aiSdk/params/assembleSystemPrompt.ts:35-82`。

这意味着空提示词只会使人格段留空。工具、MCP 或语言偏好仍可生成系统消息，所有段落都为空时才省略整个系统提示。

### 3.3 会话绑定与历史快照语义

会话（topic）只保存 `assistantId` 引用（`src/main/data/db/schemas/topic.ts:22`，另有 `activeNodeId`），不保存助手配置副本；每次发送请求都按 id 重读当前助手，因此修改助手后，既有会话的下一次请求立即使用新配置，属于"运行时引用"语义。

重读发生在请求构造阶段：先解析模型，再按 id 读取助手，最后用当前 prompt/settings/tools 构建请求参数（链路见本节末尾源码定位）。

例外是自动命名：`TopicNamingService.generateSummaryTitle` 生成标题的请求刻意**不携带 `assistantId`**，避免把助手的工具配置（MCP/联网/知识库）挂到标题生成请求上。

消息侧只有部分快照：每条 assistant 消息保存 `modelId` 与 `messageSnapshot`（作者 id/name/emoji 加内嵌模型快照），由 `buildAssistantMessageSnapshot` 在占位消息创建时写入；快照不含 temperature 等采样参数，未找到完整助手配置的 revision 快照。

本节源码定位：

| 链路环节 | 源码定位 | 说明 |
| --- | --- | --- |
| 模型解析与助手读取 | `modelResolution.ts:36-49` | `resolveAssistantModelId` 解析助手模型后，助手数据服务按 id 读取助手记录 |
| 请求构造 | `AiService.ts` | `getProviderAndModel` 再次按 `request.assistantId` 读取助手 |
| 参数构建 | `assembleSystemPrompt.ts` | `buildAgentParams` 直接读取助手提示词 |
| 消息快照字段 | `src/main/data/db/schemas/message.ts:39-41`、`src/shared/data/types/message.ts:423-429` | 快照字段定义 |
| 快照写入 | `PersistentChatContextProvider.ts:39-55,246` | `buildAssistantMessageSnapshot` 写入点 |
| 重新生成分支 | `modelResolution.ts:57-68` | `resolvePersistentSiblingsGroupId` 解析兄弟分组 id |

重新生成会在原用户消息下建立新的兄弟回复，旧回复仍可查看。前端入口见 `src/renderer/pages/home/hooks/useChatWriteActions.ts`，活动路径与持久化见 [会话与消息管理](../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md)。

另外，"从历史节点开新分支"采用持久化空 user 叶子（`reserveBranch`/`fill-reserved`），该语义属会话与消息管理类目。

本快照未找到开场白字段（`ConversationGreeting.tsx` 只是空会话占位组件，不落库）和提示词块分组/组级开关（`assistant.prompt` 是单文本；`prompt` 表是独立"用户提示词片段"，非分组机制）。

## 4. 模型与输出偏好

### 4.1 AssistantSettings 字段

```typescript
interface AssistantSettings {
  // ——推理参数——
  temperature: number           // 默认 1.0
  enableTemperature: boolean    // false = 使用模型默认值，字段仍存储但不发送
  topP: number                  // 默认 1
  enableTopP: boolean           // false = 使用模型默认值
  maxTokens: number             // 默认 4096
  enableMaxTokens: boolean      // false = 使用模型默认值
  streamOutput: boolean         // 默认 true
  reasoning_effort: 'default' | 'low' | 'medium' | 'high' | ... // 推理强度

  // ——工具使用——
  mcpMode: 'disabled' | 'auto' | 'manual'
  maxToolCalls: number          // 默认 100（合法范围 1-1000，`assistant.ts:31-35,108`）
  enableMaxToolCalls: boolean   // 默认 true

  // ——上下文来源——
  enableWebSearch: boolean      // 默认 false
  enableGenerateImage: boolean  // 默认 false；需要 Settings 里配置画图模型

  // ——自定义参数——
  customParameters: Array<
    | { name: string; type: 'string';  value: string  }
    | { name: string; type: 'number';  value: number  }
    | { name: string; type: 'boolean'; value: boolean }
    | { name: string; type: 'json';    value: unknown }
  >
}
```

`enable*` 标志的语义：`false` 时字段值保留在数据库，但构建 API 请求时不传入，让模型使用自己的默认值；`true` 时才将存储值发送给 API。这个模式消除了"禁用时字段需要变为 null"的问题。

`customParameters` 支持任意键值对，适合传递 provider 专有参数，例如 `top_k`、`repetition_penalty`；字符串、数字、布尔与 JSON 四种类型各有对应的 UI 组件（文本框、数字微调、开关、JSON 编辑器）。

### 4.2 MCP 工具模式

`mcpMode` 控制 MCP 服务器如何参与请求：
- `disabled`：本次请求不使用任何 MCP 工具；
- `auto`：使用助手 `mcpServerIds` 列表中的服务器；
- `manual`：用户手动选择 MCP 服务器。

`mcpServerIds` 存储的是有序列表，决定工具集的优先级。

## 5. 工具与外部能力

### 5.1 知识库

助手绑定和本轮选择共同限定知识工具的检索范围。模型先搜索候选，再决定是否读取命中原文。详见 [检索增强与认知编排](../检索增强与认知编排/Cherry-Studio-检索增强与认知编排调查笔记.md)。

### 5.2 Web 搜索

助手的联网开关参与搜索工具选择，具体服务由桌面端搜索设置提供。联网还影响系统提示中的图片说明和日期上下文。

### 5.3 图像生成

`enableGenerateImage: true` 注入 `generate_image` 工具；依赖 Settings 中的 "画图模型" 配置（`defaultEmbeddingModel` 同层级的专用画图模型设置）。

### 5.4 Agent 会话

Agent 配置声明运行时类型，会话服务按类型选择驱动。内建的 Claude Code 和 Pi Durable 各有原生循环，本地 Agent 由外部程序的预设适配器连接。类型定义见 `src/shared/data/api/schemas/agents.ts:53-54`，注册见 `src/main/ai/runtime/registerDrivers.ts:255-258`。

Agent 的提示词还包括工作区和插件上下文。构造器把角色指令、记忆及当前目录等内容分段组合，对可编辑段应用覆盖值。封闭环境和系统工作区跳过插件上下文采集，其他工作区可以按实际路径查询插件。见 `src/main/ai/agents/prompt/buildAgentPrompt.ts:102-104,145-182`。

## 6. 内置角色方向

默认普通助手与内建 Cherry Assistant 分属两个实体。后者随应用提供多语言指令、技能和运行时类型，资源清单选择 Pi Durable。宿主在代码中按内建角色授予工具与知识范围，角色描述文件只负责内容。见 `resources/builtin-agents/cherry-assistant/agent.json:1-26` 和 `src/main/ai/agents/builtin/builtinAgentCapabilities.ts:63-110`。

## 7. 导入与兼容性

助手导出支持单个对象和多条记录。导出项包含名称、图标、分组、提示词、描述及有序快捷短语。导入器接受单个对象或数组，规范化为可编辑草稿。这个格式主要迁移角色内容，目标端的模型、知识库和 MCP 绑定需要按本机资源选择。见 `src/renderer/utils/assistantTransfer.ts:78-163`。

## 8. 当前角色能力边界

Agent 可持久化推理强度。更新配置时可以传入会话实际选中的模型作为校验依据，否则回到 Agent 的模型。运行时类型和推理强度分别决定驱动及模型参数。见 `src/shared/data/api/schemas/agents.ts:75-83,270-290`。

Prompt 可按 Assistant 或 Agent 目标建立可见性绑定，配置对象仍由资源目录和数据服务持久化。

Global Memory 的范围说明与概览文档明确了记忆的归属边界，但本次未运行验证跨会话召回的实际效果。依据：`src/shared/ai/agentRuntimeCapabilities.ts`、`src/shared/ai/piModelCompatibility.ts`、`src/renderer/pages/settings/PromptSettings.tsx`、`src/main/data/services/PromptService.ts`、`docs/dev/references/memory/overview.md`。

## 9. 主要源码依据

- `cherry-studio/src/shared/data/types/assistant.ts`：`AssistantSchema`、`AssistantSettingsSchema`、`DEFAULT_ASSISTANT_SETTINGS`。
- `cherry-studio/src/main/data/db/schemas/assistant.ts`：数据库表定义及 `AssistantSettings` 存储策略。
- `src/main/data/db/seeding/seeders/defaultAssistantSeeder.ts`：默认助手种子逻辑。
- `src/shared/data/presets/defaultAssistant.ts`：默认助手预设数据。
- `src/main/ai/runtime/aiSdk/params/assembleSystemPrompt.ts`：提示词装配逻辑。
- `src/main/ai/runtime/aiSdk/params/buildAgentParams.ts`：API 参数构建总控。
- `src/main/ai/agentSession/AgentSessionRuntimeService.ts`：Agent Session 运行时。
- `cherry-studio/src/renderer/types/assistant.ts`：渲染层类型（含 `LegacyAssistant` 废弃类型）。

## 10. 调查边界

本篇关注"助手配置模型"，未展开 MCP 执行位置、审批链路、工具注册表和 Claude Code Agent 的权限细节；这些内容参见 [Cherry-Studio-Agent工具调查笔记.md](../Agent工具/Cherry-Studio-Agent工具调查笔记.md)。
