# AIO Hub Agent 工具调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：追踪桌面源码，并在同版本 Windows Tauri 主窗口用随附 CLI 和窗口截图核对既有回复。现场观察限于下文标明的操作与结果。
>
> 调查范围：桌面后台工具注册、发现、文本/原生协议、校验、循环、审批、执行、结果、子 Agent、Skill 与 VCP 接入
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

工具服务、任务和审批由共享 Bun 后台拥有，窗口通过 RPC 查询和操作。模型可见目录由后台读取保存态角色后筛选，执行时再次按已接受身份与权限检查。文本工具使用 VCP 协议，原生工具支持 OpenAI Chat Completions、Responses、Anthropic Messages 和 Gemini generateContent；两条表示路径汇入同一后台工具执行体系。依据：`src/backend/services.ts:BackendServices`、`src/backend/tools/discovery.ts:BackendToolDiscovery`。

## 系统边界与完整主链

```text
后台注册服务与动态方法
→ 读取保存态角色、工具和方法开关
→ 为当前渠道解析投递计划
→ 文本定义/原生声明进入模型请求
→ 解析调用身份和参数
→ 后台接受工具任务并校验权限
→ 人工、自动或模型仲裁审批
→ 后台方法/宿主端口/插件/远端执行
→ 保存任务结果 → 回注模型 → 下一轮或终止
```

注册入口见 `src/backend/services.ts:registry.register`，本地聊天循环见 `src/backend/chat/execution/chat-orchestrator.ts`。经 VCP 上游托管的解析和循环由外部服务持有，AIO 负责被注册方法的本地执行与授权。

## 1. 工具来源与目录

后台注册表保存服务身份、方法元数据、执行器和生命周期。内置服务覆盖文件、进程、角色、知识、Recall、画布、媒体、子 Agent 等；插件、Skill 和 VCP 桥接产生扩展目录。前端工具定义负责导航和展示，模型目录以后台注册结果为依据。依据：`src/backend/tools/registry.ts:BackendToolRegistry`、`src/backend/services.ts`。

动态方法在描述目录时按当前配置生成，例如媒体方法读取已绑定模型，Skill 读取已启用技能及访问授权。角色引用可携带预期版本，后台解析保存版本，拒绝过期角色配置；工具总开关、工具开关、方法开关及领域访问共同决定可发现集合。依据：`src/backend/tools/discovery.ts:createScope`、`agent-policy.ts:resolveSavedAgent`。

默认工具总开关关闭，新发现工具默认关闭，自动批准默认关闭。工具协议字段仍为 VCP 文本协议标识；本轮投递方式另由工具格式配置决定，两者分别负责文本语法与模型请求表示。默认值见 `src/shared/agents/types.ts:DEFAULT_TOOL_CALL_CONFIG`。

## 2. 投递协议与调用校验

界面提供自动、VCP 文本、模型原生三种格式选择。自动模式依据渠道消费方、模型工具能力与 Adapter 能力选择路径；显式原生模式遇到能力冲突时给出配置错误。完整决策见 `src/backend/chat/execution/tool-plan.ts:resolveChatToolPlan`。

| 运行场景 | 目录与调用处理 |
|---|---|
| AIO 本地文本 | 工具说明注入提示词，VCP 标记解析后在本地执行 |
| AIO 原生 | 方法转为 Provider 原生声明，调用 ID 和结构化结果进入后续历史 |
| VCP 分布式文本 | 需要确认本轮方法已在 VCP 注册，上游解析并分派 |
| VCP 混合 | AIO 原生函数与上游 VCP 文本工具共同参与 |
| 上游自管 | AIO 按托管计划观察上游过程，工具执行取决于上游 |

精确运行标签见 `src/shared/chat/tool-delivery.ts:ChatToolTransport`。原生声明由工具 ID、方法及哈希生成稳定函数名；解析器核对当前声明表、唯一调用 ID、JSON 对象、参数白名单与字段类型，未声明方法得到错误结果。依据：`src/backend/chat/execution/native-tools.ts:createNativeToolPlan`。

后台任务接受与执行仍检查调用来源、方法可用性、参数和领域权限。发现目录的筛选用于模型可见性，最终副作用边界在后台服务及宿主端口。依据：`src/backend/tools/runtime.ts:BackendToolRuntime`、`src/backend/tools/types.ts`。

## 3. 编排、并发与取消

本地编排器执行“模型—工具批次—结果—继续生成”，默认工具迭代上限为 20，默认串行；并行开关影响同一批次的方法执行。普通方法默认执行时长为 30 秒，方法级默认值与领域计时可以覆盖，媒体和子 Agent 等使用领域生命周期。依据：`src/shared/agents/types.ts:DEFAULT_TOOL_CALL_CONFIG`、`src/backend/chat/tool-cycle-runtime.ts`。

取消通过任务身份到达后台，批次运行时取消并等待相关工具结束，再完成聊天结算。后台服务关闭还会排空活动调用；网络请求、宿主进程和领域任务各自实现具体取消。依据：`src/backend/chat/tool-cycle-runtime.ts:createScope`、`src/backend/tools/runtime.ts`。

## 4. 审批与领域授权

| 条件 | 行为与边界 |
|---|---|
| 手动模式 | 等待用户批准或拒绝 |
| 自动模式 | 根据角色保存的工具/方法自动批准配置判断 |
| 全部通过 | 角色启用后可直接通过工具与领域权限请求，仍经过方法参数与可用性检查 |
| 模型仲裁 | 独立审批模型读取任务上下文、最近用户意图和动作细节；不可用时转人工 |
| 人工超时 | 默认无限等待；启用超时后到期拒绝 |

依据：`src/shared/agents/types.ts:ToolCallConfig`、`src/backend/tools/runtime.ts`。审批决议关联任务和审批 ID，迟到超时与过期决议需核对当前待处理请求。

进程工具还管理工作目录、可执行目标、参数和角色进程规则；命令按当前系统账户权限运行。文件工具检查真实路径与授权根，画布写入以候选和版本管理。通用工具批准与领域权限是分层检查，作用点见 `src/backend/tools/process.ts`、`src/backend/file-operator/runtime.ts`。

## 5. 结果回注与恢复

工具任务保存状态、审批与审计、结果、错误和恢复信息，聊天另存调用与结果引用。文本模式格式化为可读工具消息；原生模式保留 Provider 调用/结果关系及必要思考状态。结果预算按方法和消费面组织，媒体二进制通过资产引用处理。依据：`src/backend/tools/runtime.ts`、`src/backend/chat/execution/native-tools.ts`。

后台任务记录可供新窗口查询，窗口关闭与后台停止分开处理；后台重启时遗留活动任务需要明确结算，具体恢复取决于工具领域。会话流重放与工具副作用再次执行也有各自身份，回放 UI 读取已保存结果。依据：`src/backend/tools/storage.ts`、`src/backend/tools/runtime.ts:initialize`。

## 6. 子 Agent、Skill、插件与 VCP

- **子 Agent**：后台创建独立子会话并提交同一生成系统，支持同步等待、后台任务、状态/活动查询、追加消息和取消。任务记录调用者、父会话、会话身份和执行车道，已有会话按车道串行。依据：`src/backend/sub-agents/runtime.ts:SubAgentRuntime`、`tool.ts`。
- **Skill**：角色绑定决定可见技能，模型可读指令、资源及目录，执行公开脚本；创建/更新另有授权。脚本使用保存的引擎和环境并继承宿主账户权限。依据：`src/backend/skills/agent-tool.ts`、`src/background-runtime/skills/skill-manager.ts`。
- **插件**：后台持有加载与调用生命周期，原生或 sidecar 插件通过宿主端口执行。插件具有独立信任边界，详见 `src/backend/plugins/runtime.ts`。
- **VCP**：后台维护分布式连接、目录注册和回调授权；需要角色上下文的方法要求已验证回调，执行前复查暴露与方法启用状态。依据：`src/backend/vcp/runtime.ts`、`src/backend/vcp/tools.ts:BackendVcpTools`。

### 视觉工具的可用条件

聊天后台要求选中的物理模型支持看图、角色启用工具、历史加载器参与管道，且本地执行器拥有工具续轮。虚拟渠道和 VCP 文本渠道走各自的执行路径。宿主还要提供可用的视觉预览服务。见 `src/backend/visual-previews.ts:canDeliverPreviews` 和 `src/backend/chat/generation-runtime.ts:162-176`。

文件工具读取会话工作区并绑定成功的预览，画布工具则截取当前工作稿或项目。两者都能把图片送入后续模型请求。画布的整批接受和放弃属于用户方法，目录标记及执行端同时限制模型调用。见 `src/backend/canvas/tool.ts:381-408` 和 [生成式输出与运行时](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md)。

Windows Tauri 的既有工具记录中，两次“预览聊天作品”都显示规则自动放行和执行完成。结果包含交互模式、实际预览宽度、嵌入标记和页面告警。后台先确认截图宽度有效，再绑定快照并把告警附在回执中。完整截图另由本轮执行保存，模型一侧的接收效果尚未复现。见 `src/backend/file-operator/render-preview.ts:211-231` 和 `src/backend/visual-previews.ts:113-120`。

### 其他接入边界

本次检查后台注册、工具发现及协议执行入口，未找到内置 MCP 目录获取与调用主链；外部桥接插件可自行接入的范围尚未验证。

## 设计取舍与未验证事项

统一后台使 UI、模型与分布式回调共享任务和审批事实源；文本与原生两种表示则需要维持一致的目录、历史与错误语义。工具身份、保存态角色、通用审批和领域权限分别承担不同判断。

现场复查了已完成调用的展示与结果，未重新发起工具调用。原生四协议往返、仲裁与审批决策、进程取消、Skill 超时、VCP 断线竞争、子 Agent 多层委派和插件隔离尚未实测。

## 关键源码索引

- `src/backend/services.ts`：后台工具装配。
- `src/backend/tools/discovery.ts`、`src/backend/tools/runtime.ts`：目录与任务执行。
- `src/backend/chat/execution/tool-plan.ts`、`src/backend/chat/execution/native-tools.ts`：投递和原生调用。
- `src/backend/tools/approval-policy.ts`：模型仲裁与人工等待。
- `src/backend/sub-agents/runtime.ts`：委派生命周期。
- `src/backend/tools/approval-policy.ts:BackendToolApprovalPolicy`：审批与领域授权的补充入口。
- `src/backend/canvas/tool.ts`：审批与领域授权的补充入口。
- `src/backend/chat/generation-journal.ts:recover`：结果回注与恢复的补充入口。
- `src/backend/sub-agents/journal.ts`：子任务身份与状态持久化。
