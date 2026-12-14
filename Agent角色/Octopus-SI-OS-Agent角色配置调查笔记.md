# Octopus-SI-OS Agent 角色配置调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：静态追踪桌面表单、Electron 声明写入、Rust 任务编排与 Codex Provider 的请求入口，辅以架构文档和随附预设
>
> 调查范围：桌面 Project 下的 Agent 创建、包内预设、任务绑定、能力配置和角色指令生效；Provider 协议细节、工具执行与跨运行调度留在相邻专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

桌面的 Agent 是项目内可复用的任务模板。新建时会复制一份 worker 声明，同时保存名称、图标、模型和能力默认选项。首次发送才创建任务 run；同一个 Agent 可以用于多个任务，各任务有自己的 worker 和 Provider 声明。角色正文由 worker 引用的制品提供，改动 Agent 名称或图标只影响客户端展示。`docs/client.md:190-195`；`app/electron/clientAgentCatalog.cjs:34-62`。

一次请求采用的模型和能力以任务写入的绑定以及运行时形成的授权为准。Agent 能提供默认选项，项目 EE 和 worker 政策决定这些选项能否兑现。角色指令和任务素材由不同方式送入 Codex：选中的角色制品展开为指令，其余角色制品列作参考；绑定的普通文本制品可随回合带入正文。证据见模型上下文包的 `instructions.rs` 及 [对话请求与上下文](../对话请求与上下文/Octopus-SI-OS-对话请求与上下文调查笔记.md)。

## 概念与存储分工

| 对象 | 角色和作用域 | 声明或持久化 |
|---|---|---|
| Client Agent | Project 内可被反复选择的桌面模板，负责展示身份和新任务默认值 | Home 下 `client/agents/catalog.json` 保存展示目录；活动 Registry 的 worker 目录保存 `client_template.json` |
| Worker | 可被 run 采用的 System 接口声明，包含能力上限与所需角色制品 | Registry 中 worker 的 `interface.json` 和 `policy.json`；任务规划时另生成该 run 的专属声明 |
| Persona | 可以随 run 变化的角色内容，作为制品绑定进入上下文 | 架构文档将其归入 run 的绑定制品；例如 Flash worker 的政策把 `artifact-persona-flash` 列为角色制品 |
| EE（Execution Environment） | 承载项目或子目标，并限定其中 run 可获得的权限 | EE 模板及实例的目标、策略收窄；文件系统、浏览器等工具效果则发生在另一类对象 Worker Environment 中 |

Worker 与 EE 的边界见 `docs/contracts/WORKER_TYPES.md` 和 `docs/architecture.md`；Persona 的文档契约见 `docs/contracts/MEMORY_AND_SKILLS.md:279-291`，Flash 示例见 `registry/interface/system_worker_flash/policy.json:76-78`。

展示目录给每个 Agent 分配独立 ID，并记录所属 Project EE、模板 worker ID、名称、图标及创建、更新和删除时间；普通创建还会在 Home 接口的 `octopus_os.json` 中追加对应任务编写配置。客户端配置文件保存 Provider、模型、推理档位、可选服务档位、应用及执行环境种类。目录和客户端配置均使用第 1 版结构；目录和配置各自的摘要用于写入前核对读到的版本，属于并发编辑凭据。`app/electron/clientAgentCatalog.cjs:21-62,124-225`；`app/electron/projection/sidecars.cjs:81-140`。

## 创建、预设与删除

1. **普通创建。** Project 下的对话框使用该项目公开的唯一源 worker 配置。只有一个优选 Provider，或只有一个可用 Provider 时，表单可先填 Provider；用户仍需选定模型。应用和 Worker Environment 初始取该源配置列出的可选项；图标优先使用项目内尚未占用的内置款。提交走 Project 工作区 mutation，由 Electron 核对工作区、源 worker、Provider、模型以及能力选择。`app/src/components/agent/AgentPresetDialog.tsx:88-121,458-493`；`app/electron/projection/agentTemplates.cjs:22-80,441-490`。
2. **写入声明。** 创建事务以操作 ID、Project 和源 worker 派生独立身份，复制接口与政策，再写入客户端配置、Home 的任务编写配置及 Agent 目录。目录作为发布边界。EE 检查遍历当前 Project 到根的策略链：显式限制接口时，要求源 worker 已获准；副本保留 `copy_of` 谱系供运行时识别。这里沿用源 worker 的许可，不向 EE 白名单追加一条 Agent 特权。`app/electron/projection/agentTemplates.cjs:109-126,184-226`；`app/electron/clientAgentCatalog.cjs:65-77`；`crates/octopus-policy/src/lib.rs:624-662`。
3. **使用包内预设。** 已安装的本地应用包可以声明 Agent 配方，包含源 worker、Provider、角色与上下文制品及运行环境选择。添加时按照包和预设 ID 取配方，核对包版本与依赖安装收据，要求配方覆盖源 worker 必需的角色制品，再用所选项目、模型及配方绑定预演任务规划。现有工作区随后走同一个创建事务；Workspace Setup 也调用同一套模板规划。包内预设目前要求应用选择列表为空，普通 Agent 表单仍可配置应用。示例为 Codex 分发包中的 Computer Use 配方。`app/electron/localPackages.cjs:1174-1241`；`app/electron/main.cjs:1964-2016`；`app/electron/projection/workspaceMutations.cjs:84-112`。
4. **编辑与删除。** 编辑保留 ID，更新客户端设置和展示目录；服务端重新从源 worker 取政策，源 Provider 接口政策已经变动时会要求新建 Agent。删除写入目录墓碑并移除客户端配置，保留 worker 声明、任务配置及已有 run；新建任务的选择器只收录尚未删除且仍有配置的 Agent。`app/electron/projection/agentTemplates.cjs:297-410`；`app/src/agentPresets.ts:99-101`。

包配方是已确认的预设交换形态，使用带严格字段校验的 JSON manifest；依赖按活动 Registry 的已安装条目解析。桌面 Agent 表单、工作区 mutation 和角色配置解析器中，本次未找到单条 Agent 的导出、任意文件导入或已有 Agent 的一键复制入口。普通新建所复制的是项目指定源 worker，包预设则复制配方声明的源 worker。旧格式处理方面，已读目录和配置解析器要求当前格式，开发文档要求遇到不兼容持久化格式时通过初始化新 Home 继续。`app/schemas/local_application_pack.schema.json:138-223`；`app/electron/projection/sidecars.cjs:81-140`；`docs/development.md:92-100`。

Workspace Setup 也可携带文件、Skill、普通制品、Agent 和 Trigger。安装先按项目键解析和绑定素材，再发布注册表条目；Agent 按项目和名称回读，缺少条目时走工作区创建入口，安装证明记录已形成的 worker 接口。Math Research 是一套随仓样本。安装入口见 `app/electron/setupWorkspace.cjs` 的 `createSetupAdditions`；随仓模板位于 `app/distribution/setups/math-research/`。

## 从 Agent 到任务：默认项和实际绑定

桌面把活动 Registry 的 worker、Home 任务配置和 Agent 展示目录联表投影，按 Project 与模板 worker 解析角色。选择 Agent 后，合成器一次填入项目、worker、Provider、模型、推理和服务档位，以及应用和环境选项。新任务发送需要可解析的具名 Agent；应用和环境可按任务收窄，Project access 或 Full access 也按任务选择。Provider 与模型仍需通过当次 worker/EE 和模型目录检查。`app/electron/projection/operatorChatContext.cjs:209-254`；`app/src/components/chat/useChatWorkspace.ts:1951-2003,2274-2326`。

首次发送时，桌面把源 worker 配置中的基础上下文与本次应用选择合并，再把接口、制品、工具和环境选择交给任务规划器。规划器按 Project 的 EE 链形成候选能力，生成任务专用的 worker 与 Provider 声明，写入 run 的检查点和绑定；Electron 提交这些声明后再发送消息制品。此后发送到既有 run，沿用该 run 的 worker 与 Provider 接口选择。桌面允许在当前 Provider 内选择已获准的模型和档位；后续提交按当前 run 规划更新专用 Provider 声明。编辑 Agent 的默认值不会通过配置保存入口回写已有 run。`app/src/components/chat/chatWorkspaceCapabilities.ts:259-359`；`registry/interface/world_operator_chat/client/operatorTurns.cjs:253-356,515-553,615-691`。

| 配置层 | 冲突时如何处理 |
|---|---|
| 模板与当次选择 | 选中 Agent 会加载模板默认值；提交使用合成器的明确选择，后者仍受已选 worker 的校验约束。应用和执行环境的任务选择受模板选项限制。 |
| Provider 自身配置 | 规划器使用传入的非空模型、推理档位与服务档位。缺省模型读取 Provider 声明；推理档位按配置模型或模型目录的默认值补齐，缺省服务档位沿用 Provider 声明。桌面 Agent 配置要求明确模型。 |
| 运行时授权 | worker 能力上限、EE 链和 run 声明共同约束可用接口、模型、工具与环境。任务专属 Provider 读取自己的模型配置，Codex 驱动再次验证该模型位于当次形成的允许集合中。 |

默认值解析见 `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/provider_resolution.rs:3-107`；任务专属配置写入与读取见 `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/provider_interface.rs:58-80` 和 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/context_refresh.rs:1734-1768`。桌面 Agent 的表单和持久化字段覆盖模型、推理档位与服务档位；温度、上下文长度、输出格式及凭据属于这组字段之外的配置范围。

## 角色正文、知识与其他资产

**角色指令来自 worker 政策。** 模板继承源 worker 的 `role_artifacts`，任务规划将本 worker 和依赖 worker 的必需制品纳入绑定。运行时检查相应角色制品及其准入引用；Codex Provider 分开处理指令正文与对话历史。其指令选择先取当前 worker 的角色列表，再接 Provider 的指令列表并去重；按选择顺序展开已绑定文本或显式来源，未选正文的制品列为参考。当前 worker 的角色正文和其他 worker 的可读参考因此可以同时存在。展开结果以空行拼合，交给 Provider 的 developer instructions；Persona 随所引用制品参加同一流程。`crates/octopus-app-server/src/spine_root.rs:1138-1199`；`registry/interface/world_provider_codex/packages/octopus-provider-codex/src/handler/operation_catalog.rs:304-321`。

**知识与能力分开形成。** Agent 表单的 Knowledge & memory 和 Applications 共用应用 ID 选择；任务从所选应用增加可访问制品与所需工具绑定，Worker Environments 提供执行所需的环境种类。制品内容能否读取、工具能否执行，还要看任务绑定及运行授权。跨 worker 协作走已获准的 System 接口和显式路由，桌面 Agent 表单的职责是挑选任务默认能力。`app/src/components/agent/AgentPresetDialog.tsx:319-363`；`app/src/components/chat/chatWorkspaceCapabilities.ts:314-359`；`docs/contracts/WORKER_TYPES.md`。

**展示资产与提示词的入口各自独立。** 图标保存内置枚举值，渲染器用对应的章鱼 PNG 蒙版和项目色绘制。查阅 Agent 表单、输入类型和两份持久化结构后，本次未找到上传头像、开场白、快捷回复、用户档案、示例对话、时间插值、自定义占位符或任意系统提示词字段。角色、规则和扩展提示可以出现在绑定的制品文本中；文件输入则从任务消息及附件提交，未经过角色表单。环境变量与敏感配置解析留在 Provider、运行环境相关专题。`app/src/components/agent/AgentPresetLogo.tsx:8-32`；`app/src/agentPresets.ts:22-56`；`app/src/components/chat/useChatWorkspace.ts:2356-2381`。

系统身份由独立的身份制品承载；Persona 仍用于随任务绑定的角色内容。这把系统自身的说明与用户或任务选用的角色资料分开。见 `registry/artifact/artifact-identity/artifact.json` 和 `docs/contracts/ARTIFACTS.md`。

## 运行时可见性与历史语义

新任务界面从 Project 的执行上下文得到可选 Agent、模型、应用和环境。既有任务按 EE 与原模板 worker 回查 Agent 目录，模型及档位从 run 绑定的 Provider 声明读取。投影包含角色制品 ID，已读 Agent 表单展示的是默认能力，实际授权还取决于任务检查点。`app/src/components/chat/useChatWorkspace.ts:3469-3479`；`app/electron/projection/operatorChatEvents.cjs:712-755`。

历史由任务保存原模板引用、任务专用声明与检查点绑定。活动流的名称、图标按当前目录记录解析，在已读任务记录与活动投影中未找到逐消息复制的 Agent 展示或表单快照。由此可区分两层：改名后活动仍能通过同一个 worker 引用关联角色；当次任务的模型和能力则须看任务自身声明及运行记录。`registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/chat_run_record.rs:797-815`；`app/electron/projection/operatorChatEvents.cjs:810-816`。

这一设计让项目内多个 Agent 可以共享同一套角色正文和能力上限，同时各有模型与能力默认值。代价是复查一次模型调用时，需要结合客户端目录、模板 worker、任务记录及当次检查点；Agent 表单单独只能解释模板层。

## 未验证事项

- 调查基于源码，未启动打包桌面端、安装本地包或发起模型请求。模型切换、角色删除之后的界面投影、恢复历史和跨重启行为尚未实测。
- 指令进入模型的请求契约追至 Codex Provider；其他 Provider 如何把相同制品转换为本地协议字段，留待对应请求专题调查。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 位置 | 用途 |
|---|---|
| `app/electron/projection/agentTemplates.cjs` | 新建、编辑、删除及 EE 源 worker 准入检查 |
| `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/topology_plan.rs:331-395,458-482` | 任务 worker、Provider、角色制品与 run 绑定一起规划 |
| `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/handler/driver_receive.rs:409-435,531-542` | 角色指令渲染后进入驱动模型会话的入口 |
| `registry/interface/world_provider_codex/packages/octopus-model-context-render/src/instructions.rs:25-50` | 展开指令、去重及生成可读参考索引 |
