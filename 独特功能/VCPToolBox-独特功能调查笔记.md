# VCPToolBox 独特功能与项目状态调查笔记

> 调查对象：`https://github.com/lioensky/VCPToolBox`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`08d0477189fc871caff0394dfdadc8abbc2c0f67`（分支：`main`）
>
> 调查方式：按角色模板、插件声明、消息预处理和原生查询追踪记忆主链，核对 Git 历史与插件目录
>
> 调查范围：服务端插件清单、人类工具接口与截图预处理依据页首快照。日记检索、元思考、Dream 召回、LightMemo、场图回放与浏览器连接选择依据 `3f98d0af`。其他专题依据 `018cd7fae1bbcf6a993bc45dcdd0914f909ca3bf`。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

VCPToolBox 把工具执行、上下文编排与分布式服务连接起来。下表按用户目标归并功能，状态表示源码能追到的阶段。启用条件、外部服务与实际效果分别记录。

| 能力族 | 状态 | 标签 | 备注 |
|---|---|---|---|
| RiverMemo V5 日记联想与场图回放 | `主链确认` | 记忆演化 | 生成前按日记范围检索，可另发查询观察粗筛、传播与得分 |
| 元思考配置链与星池 | `主链确认` | 记忆演化 | 常规链逐簇反馈，V3 结合本轮信号选择思维模块 |
| AgentDream 非对话记忆整理 | `主链确认` | 记忆演化 | 默认禁用，召回和生成各有预算，记忆提案由管理端审批 |
| TVS 占位符上下文语言 + PlaceholderExplorer 调试面 | `主链确认` | 上下文语言 | Agent/Toolbox 守卫、递归解析、死链检查、编辑回滚 |
| 六类插件协议与异步任务回注 | `主链确认` | 创作工作站/主动 Agent（支撑） | 长任务先返回、回调后回注；`/plugin-callback` 仍无鉴权 |
| 浏览器托管运行时（managed Chrome + 协议 v3） | `主链确认` | 人类工具面/活对象 | 生命周期、观察/控制/验证/脱敏/指标全链；2.4 新增正文图片语义与 Popup 人工 Managed 选择；运行时默认关闭 |
| 跨节点文件透明获取与取消传播 | `主链确认` | 分布式多模态 | 来源绑定、缓存、循环保护、断线清理、cancel_tool |
| TaskAssistant 定时/手动任务派发 | `主链确认` | 主动 Agent | interval/cron/once/manual、历史与结果归属、无进行中取消 |
| VCPForum 文件事实源社区 | `主链确认` | Agent 社会 | 帖子=Markdown 文件；Agent 可发帖/回复；无用户治理机制 |
| 多媒体生成与媒体插件族 | `主链确认` | 创作工作站 | MediaRenderer 渲染/动画/程序音乐/Windows 光标主题 + 图像/视频生成族；统一 VCP 块协议 |
| LightMemo 主动检索与对照 | `主链确认` | 记忆演化 | 热日记、冷知识和脉络调查分流，实验报告区分两组候选 |
| VCPEverything 本地全盘文件检索 | `主链确认` | — | Everything HTTP 服务桥，毫秒级全盘搜索 |
| SkillBridge 技能目录索引 | `主链确认` | 自进化 Skill | 启动扫描 SKILL/ 生成 vcp_fold 折叠技能索引 `{{VCPSkillBridge}}`；Ink 模式读取工作流约定 |
| MagiAgent 多观点会议 | `主链确认` | Agent 社会 | 三贤人独立 LLM 辩论、异步查询、`{{VCP_ASYNC_RESULT}}` 回注 |
| VCPClawMail 邮箱轮询与投递 | `主链确认` | 主动 Agent | 常驻轮询 + WS 即达、`{{VCPClawMailInbox}}` 注入、子邮箱→Agent 自动投递 |
| UserAuth 管理员认证码 | `主链确认` | 支撑机制（安全） | 每小时 6 位码经 code.bin 注入 `DECRYPTED_AUTH_CODE`，requireAdmin 工具消费 |
| DigitalOracle 金融数据聚合 | `主链确认` | — | 15 个 Provider 宏观/利率/加密/预测市场/期权；全局宏面板并发聚合 |
| DeepWikiVCP 仓库文档 MCP 客户端 | `主链确认` | — | 全仓库唯一 MCP-over-HTTP 客户端；结构/内容/问答/Deep Research/多仓库 |
| VCPBridgeServer 前端劫持与 Prompt 夺舍代理 | `主链确认` | 渠道与协议 | 独立透明代理（端口 3100），支持 4 种劫持模式（replace/prepend/append/merge）、模型重映射与多 Profile 动态路由 |
| VTrade 模拟交易沙盒 | `主链确认` | 创作工作站（可插槽沙盒） | 管理界面 + AI 工具命令；行情/规则/券商/AI 工具皆可注册插槽；不连真实券商 |
| JEV 外部决策模型编排 | `主链确认` | 记忆演化/工具治理（判断层） | 折叠筛选、语义重排、上下文裁剪、通用打分四类接入；未配置凭据即降级跳过 |
| 人类直接调用工具 API | `主链确认` | 人类工具面 | VCPChat 表单和工作流节点调用独立工具服务，插件管理器执行后返回结果 |
| OneRing / 时间线 / ContextFolding | `归并已有类目` | — | 上下文编排，归并入“对话请求与上下文”笔记 |
| 语义虚拟模型路由 | `归并已有类目` | — | 归并入“LLM 渠道管理”笔记；README“容灾”=模型级 fallback |
| OpenAI/Anthropic/Gemini 协议桥 | `归并已有类目` | — | 归并入“LLM 渠道管理”笔记 |
| AgentAssistant 多 Agent 通信 | `归并已有类目`（保留跨 Agent 长期通信局部） | Agent 社会 | 委托/即时通讯已覆盖；跨 Agent 上下文 TTL 与心跳留卡片局部 |
| 管理面板、系统监控 | `归并已有类目` | — | 普通后台管理；占位符浏览器并入 TVS 能力卡 |

关键边界：VCPToolBox 的能力高度依赖**用户配置**，主配置、Agent 映射、各插件自带配置与工具审批策略都要用户事先填好（`config.env`、`agent_map.json`、`toolApprovalConfig.json`）。相当一部分机制默认关闭或默认禁用，涉及 AgentDream 插件（以 `.block` 后缀停用）、托管浏览器运行时、ReasoningToContent、隐私保护与 TaskAssistant 全局调度。因此“主链确认”指代码链路在默认配置或文档说明的配置下完整存在，实际可用性取决于上述开关。盘点补充的 8 项插件同样受外部条件约束：VCPEverything 需要本机 Everything HTTP 服务，VCPClawMail 需要 ClawMailKey，DeepWikiVCP 与 DigitalOracle 需要网络与上游服务，都属于按配置启用的能力。JEV 判断层另需外部决策服务凭据，未配置时相关环节按实现降级。

## 介绍声明与候选盘点

候选来自 README 的产品介绍、功能矩阵、技术文档及插件清单。服务管理和监控归入已有类目，检索引擎、思维模块和工具查询按触发者及输出用途分开记录。

按 `Plugin/` 的直接子目录统计，82 份常规 manifest 和 21 份停用声明对应 103 个目录。前者具备发现入口，实际加载还取决于运行配置和依赖。详见 [Agent 工具清单](../Agent工具/VCPToolBox-Agent工具调查笔记.md#11-插件清单)。

## 已确认的独特能力

### 能力一：RiverMemo V5 日记联想与场图回放

角色在提示词中选择日记本，相关片段便可在模型生成前进入上下文。以 Nova 为例，个人和公共日记使用不同的检索声明。DailyNote 先提交文件，后台把片段、标签与向量交给原生运行时，常规查询在指定目录内结合历史、双曲近邻与标签关系排出候选。配置和入口见 `Agent/Nova.txt:3-7` 与 `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:2943-3012,3251-3353`。

生成时可以观察检索事件，维护者还能选一本日记重新发起查询。WarpedFieldAtlas 取 30 个候选、5 个结果，将粗筛与精算轨迹、标签传播和得分依据对齐到同一份场图。记录缺失或快照不匹配时返回冲突。回放会重新请求嵌入，原对话里的历史条件需另行核对。见 `Plugin/WarpedFieldAtlas/lib/replayService.js:74-123`。

TagMemo 的旧检索后缀已退役，内部标签资产仍由知识管理器维护。具体错误、缓存和可退回近邻的条件见[检索增强与认知编排](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md)。该主链已静态确认，排序质量和回放时延尚未实测。

### 能力二：元思考的配置链和星池

常规链以日记目录承载思维模块，链配置决定顺序和每簇取多少条。随仓默认链有五个阶段。命中向量均值与原查询融合后驱动下一阶段，空命中沿用当前向量，有结果却缺少向量时提前结束。主题选择依赖另配的非默认链。见 `Plugin/RAGDiaryPlugin/MetaThinkingManager.js:108-172,368-526`。

同一份日记观测也能服务思维模块选择。开启 RiverThinking 后，配置链可改用原生候选规划。NovaV2 则声明独立的 V3 星池入口，先定主星，初选后再结合日记信号选择组合，将公式写回提示词。星池为空时跳过注入。见 `Agent/NovaV2.txt:3-7` 和 `Plugin/RAGDiaryPlugin/MetaThinkingManager.js:5220-5249,5330-5468,5594-5598`。

两类入口都能在一次生成前组织思维材料。结果的解释力、星池实际覆盖和对模型输出的影响尚未实测。

#### 外部资产证据：公开第三方思维簇模组

公开仓库 [VCP-Disco-Elysium-Mod](https://github.com/biyuqingtan-lab/VCP-Disco-Elysium-Mod)（2026-06-29 更新，许可证文件声明 CC BY-NC-SA 4.0）把这条 RAG/元思考链包装成可迁移内容资产，而不是只在 VCPToolBox 源码中维护一套内部文件：

- 仓库按 `内心会议簇`、智力簇、精神簇、体格簇、身手簇组织目录，README 明确采用 **1+4+24** 结构，即一个启动簇、四个属性域和 24 个原子思维模块；
- 每个原子模块是可独立索引的 Markdown 思维文件，另附 `semantic_groups.edit.json`，与 RAGDiaryPlugin 的日记文件和语义组配置分别对应；
- 安装说明要求把思维簇放入 VCPToolBox 的 `dailynote/`，把语义组放入 `Plugin/RAGDiaryPlugin/`；K 值被定义为各簇的召回/表达预算，允许按“逻辑天才型”“感性诗人型”等方案组合 Agent 的认知构型；
- 该模组提供了第三方组织与分发思维簇的实例。随仓配置链只有 default，具体部署加载了哪些主题取决于本地配置。

因此，横向统计将该仓库作为 F102 的生态证据，不新增项目行、不把第三方内容创作计作 VCPToolBox 的代码贡献，也不把 24 个模块逐项拆成 24 个产品功能族。

### 能力三：AgentDream 非对话记忆整理（梦系统）

**用户目标**：让 AI 在非对话时段回顾记忆、生成意识流叙事，并产出需要人工审批的记忆整理操作（合并/删除/感悟），把"记忆维护"从用户手动操作变成 Agent 主动工作流。

**入口与触发者**：定时调度器每 15 分钟检查一次，默认只在 1-6 点、以 0.6 概率且遵守 8 小时冷却触发；也可手动调用 triggerDream。当前快照插件为 `plugin-manifest.json.block`（**默认禁用**），调度入口见 `AgentDream.js:755-870`。

**事实对象**：`dailynote/` 日记 + `dream_logs/*.json`（梦操作记录与梦会话日志）。

**完整主链**：入梦后由 DreamWaveEngine 生成三层种子联想，套用 dreampost.txt 提示词调用 VCP `/v1/chat/completions` 生成叙事；叙事和记忆树写入 dream_logs。梦中操作以 `pending_review` 状态落盘并广播，管理员再通过管理路由审批：合并会写新日记并删除源文件及向量条目，删除会移除文件和索引，感悟会写入署名日记；拒绝只改变状态。完整入口和审批执行见 `routes/admin/dream.js`。

**持续性**：梦上下文按 `contextTTLHours`（默认 4 小时）与 6 轮（12 条）裁剪，存内存 Map；梦操作与叙事落盘 `dream_logs/`，重启后管理面板可继续审阅。

调度可在没有新对话时触发。DreamWave 复用种子向量发起原生 RiverMemo 查询，接口缺失或抛错时可转近邻搜索。取回的日记全文共享字符上限，生成请求另设输出上限和超时。见 `Plugin/AgentDream/DreamWaveEngine.js:427-484,574-790` 与 `Plugin/AgentDream/AgentDream.js:198-289`。

**人机与多 Agent 关系**：人=审批者（可拒绝或修改决策）；无 Agent 间共享梦境。

**外部依赖与执行域**：叙事生成依赖上游 LLM；记忆检索走本机向量库。

**安全与资源边界**：所有破坏性操作（删除日记、合并覆盖）必须经审批执行；审批端点位于受 Basic Auth 保护的管理 API。注意：AgentDream 插件自身导出的 `approveDreamOperation`/`rejectDreamOperation` 是 `not_implemented` 占位（`AgentDream.js:995-1001`），执行权实际完全在管理路由——若管理路由被移除则该链断裂。

**独特性判断**：与普通"记忆总结"不同，它是一个**主动的、叙事化的、带人工审批闸门的记忆维护循环**，在样本中无近似实现。

梦境召回与写回路径已静态确认，真实日记库上的联想效果和叙事质量尚未实测。

### 能力四：TVS 占位符上下文语言 + PlaceholderExplorer 调试面

**用户目标**：用系统提示词里的占位符声明"该 Agent 应知道什么、能用什么工具"，前端零开发；并提供可搜索、可编辑、可验证死链的调试/管理面。

**入口与触发者**：消息处理器的 resolveAllVariables 在每次请求前对 system 和特权 user 消息做多阶段替换，入口见 `modules/messageProcessor.js:146`。

**事实对象**：占位符家族按来源分为七类，语法与用途如下：

- 环境变量 `{{VarXxx}}`、`{{TarXxx}}`：取自 env，值可指向 `TVStxt/*.txt` 并递归解析；
- 模型级注入 `{{SarPromptN}}`、`{{SarPromptAll}}`：按模型注入 SAR 提示；
- Agent 文件 `{{agent:X}}`、`{{X}}`：嵌套展开 Agent 文件内容；
- Toolbox 文档 `{{toolbox:X}}`：展开为折叠文档；
- 插件静态占位符 `{{VCP…}}`：由插件提供的静态值；
- 内建变量 `{{Date}}`、`{{Time}}`、`{{Today}}`：日期与时间等内建值；
- 折叠模式 `[[VCPStaticFold::…]]`：静态折叠语法。

**语法边界与递归**：Agent 与 Toolbox 展开都带**循环依赖检测**：`processingStack` 记录展开中的节点，一旦检测到环就注入错误文本并停止，避免死循环。同一上下文只允许展开一个 Agent（AgentGuard），每种 toolbox 只展开一次（ToolboxGuard）；这两类展开只对特权角色生效，普通 user 与 assistant 消息里的 Agent 占位符不展开。TVStxt 文件的递归解析没有显式深度上限，由环检测兜底。判定集中在 `modules/messageProcessor.js:150-248`。

**调试表面**：PlaceholderExplorer 以 static 插件每 30 分钟全量扫描并输出 `{{VCPPlaceholderMap}}` 摘要；同步命令提供扫描、定位、编辑、预览和死链检查。定位会返回定义路径、行号和引用链；编辑采用临时文件校验、备份后原子替换，且提示修改 config.env 后需重启。预览复用同一解析器，不绕过特权角色判定；死链检查报告死链、孤儿和缺失映射文件。管理面板由 PlaceholderExplorerManager.vue 与对应路由配套。

**用户编辑体验**：`routes/admin/tvs.js` 提供 TVStxt 文件的 CRUD（`/admin_api/tvsvars`）；`TvsFilesEditor` 管理页；文件 watcher（`modules/tvsManager.js`）在 TVStxt 变更时清缓存实现热加载。

**持续性**：TVS 文本块与 Agent 文件都是磁盘文件，重启后原样可用。

**独特性判断**：占位符体系本身在其他项目也有（宏），但"特权角色守卫 + 单 Agent 展开 + 递归环检测 + 折叠协议 + 可执行调试命令（定位/预览/死链/编辑回滚）"组合成完整上下文语言工具链，且模型可见的工具说明、静态数据与角色文本全部经此管线注入，是本项目的配置主干。

**证据强度**：源码事实；各占位符在真实请求中的展开顺序与优先级（`replacePriorityVariables` vs `replaceOtherVariables` 的先后）以静态阅读为准。

### 能力五：六类插件协议与异步任务回注

**用户目标**：把"长任务先返回、完成后回注"做成一等公民——模型发起任务立即拿到受理结果，任务完成后再把结果注入上下文，无需模型等待。

**入口与触发者**：模型输出 `<<<[TOOL_REQUEST]>>>` 块；`asynchronous` 类型插件（如 `AgnesVideoGen`、`VideoGenerator`）spawn 子进程后等待首个 JSON 即返回。

**完整主链**：工具执行器把调用交给插件管理器，再按六类生命周期分发。异步插件通过回调端点写入 VCPAsyncResults 文件，后续请求使用 `{{VCP_ASYNC_RESULT::Plugin::id}}` 读取并注入结果；启用 WebSocket 推送时也会广播给前端。分布式插件通过回调转发返回，主分发入口和回调入口见 `Plugin.js:1164`、`server.js:1471` 与 `WebSocketServer.js:95-144`。

**持续性**：`VCPAsyncResults/` 文件持久化，重启后占位符仍可读取旧结果；无结果过期清理（未验证）。

**安全边界**：`/plugin-callback` 仍是**无鉴权**端点（`server.js:870-872` 豁免 Bearer），任务标识无签名校验——获知插件名与任务 ID 即可覆盖任务结果，进而注入下一轮上下文；`plugin_callback_forward` 消息同样不校验来源节点与任务归属，`tool_result` 的归属绑定仅覆盖该类结果消息。这一边界是设计事实，回调注入通道按不可信输入面处理。

**独特性判断**：六类生命周期本身已由 Agent 工具笔记覆盖；本卡记录的是"长任务-回调-回注"产品契约及其无鉴权边界。按指南归并口径，执行细节归并 Agent 工具类目，本卡作为产品能力与安全备注留存。

**证据强度**：源码事实；`tests/distributedToolCancellation.test.js` 覆盖取消路径，回调注入路径无测试。

### 能力六：浏览器托管运行时（managed Chrome + ChromeBridge 协议 v3）

**用户目标**：给 AI 一个可观察、可操作、可回收的沙盒浏览器（独立 Profile、持久登录态），并让"看网页"从文本抓取升级为"看渲染后 DOM + 操作控件 + 验证动作结果"。

**入口与触发者**：模型通过 ChromeBridge 的浏览器启动、导航、点击、输入、滚动、查询和脚本/CDP 命令操作运行时；托管浏览器由 browserRuntimeManager 按需启动，受 `VCP_BROWSER_RUNTIME_ENABLED` 控制且默认关闭（`modules/browserRuntimeManager.js:467`）。

**事实对象**：managed Chrome 进程 + 独立 Profile（Cookie/Storage/站点状态）+ `VCPChrome` 扩展（MV3；2.4 起扩展主链逻辑重构入 `VCPChrome/webcore/` 运行时内核，`content_script.js` 由约 3,000 行减至约 400 行，仅保留调用 webcore 的薄壳）。

**完整主链（v3/2.4）**：

- 启动与握手：启动命令探测 Chrome、校验 staging 扩展的 manifest 哈希、写入含 managed token 的配置后拉起浏览器；扩展随后发送 `clientHello`，声明 clientKind、capabilities、protocolVersion 与 stage 哈希完成握手。
- 权限判定：连接要拿到 high 权限，需 token 有效或用户在 Popup 中明确选择 Managed；agent 身份自身即使为 high，也满足不了托管运行时的控制条件。
- 页面观察：产出 Grounded Markdown Agent 视图，含操作语义、快照差异与默认脱敏。2.4 起图片视频按 `[图片 IMG*｜描述｜尺寸｜id=严格图片ID]` 标注，广告、Logo、头像、图标与侧栏图片被过滤，单图可按短 ID 或严格 ID 取回 OpenAI image_url。
- 动作验证与回收：点击、输入与滚动都读回状态验证，失败时返回 `ACTION_VERIFICATION_FAILED` 或 `SCROLL_BOUNDARY_REACHED`；空闲 5 分钟自动关闭，也可显式关闭，状态接口暴露运行实例与指标。
- 源码定位：权限判定见 `ChromeBridge.js`（147-165、495-510、571-585 三段），staging 校验与图片配置见 `browserRuntimeManager.js:282-290` 与 `Plugin/ChromeBridge/plugin-manifest.json:18,84-86`。

浏览器配置与进程分开管理。指定连接时先查客户端 ID，再按 Profile 选择，目标缺失会报错。等待页面信息的命令还会校验返回消息所属连接。见 `Plugin/ChromeBridge/ChromeBridge.js:727-734,940-964`。

**主动性与取消**：AI 可主动关闭托管浏览器、关闭托管标签页或延长保活时间；`open_chrome` 带 `interactiveSetup:true` 时走人工设置模式，打开有头窗口、空闲上限 24 小时、启动后不等待握手即返回，配套脚本 `scripts/open_managed_browser_setup.js` 经 `/v1/human/tool` 提交该请求。进程异常退出有监听与状态清理，VCP 主服务退出时关闭子进程。实现见 `ChromeBridge.js:818-878`。

**人机与多 Agent 关系**：用户浏览器（user）默认 restricted 权限，managed 才 high；`close_chrome` 不能关用户 Chrome；权限判断依据扩展声明 + managed token 或 Popup 人工选择，IP 仅辅助（`docs/VCP_BROWSER_RUNTIME_DEV_REPORT.md` 权限模型）；"按 maid/valet 分 Agent Profile"是文档中的二期设计，**当前未实现**（仍是 global 单 Profile）。

**安全与资源边界**：敏感 DOM 脱敏默认开（可被用户 Popup 关闭）；CDP cookie/响应体读取仅 managed；云元数据地址（169.254.169.254）在 UrlFetch 层被阻断；标签页上限 `VCP_BROWSER_MAX_TABS`。

**独特性判断**：把"浏览器生命周期管理 + 权限分层 + 可验证动作 + 持久 Profile"做成一整套 AI 可操作工具面，且与 VCP 审批/工具协议同管线，非普通网页抓取可比。

**证据强度**：源码事实 + `tests/chromeBridge/` 测试（页面动作冒烟脚本，以及运行时内核、页面句柄、图片语义、富文本回复编辑器四组用例，均未在本机运行）；真实 Chrome 行为未运行验证。

### 能力七：跨节点文件透明获取与取消传播

**用户目标**：分布式节点调用时，AI 无需知道文件在哪台机器——`file://` URL 由主服务器透明拉取到本地缓存后执行。

**入口与触发者**：任何工具参数的 `file://` URL（插件调用前预处理，`Plugin.js` `resolveArgsFileUrls` 递归处理字符串/嵌套对象与内嵌 URL）。

**完整主链**：文件获取服务收到 file:// 参数后，先返回本地文件；否则查 sha256 文件名组成的缓存，未命中则按请求来源 IP 绑定文件节点并通过分布式请求拉取，节点返回 Base64 后写入缓存。5 秒内重复请求会被视为潜在循环，失败结果缓存 30 秒，拉取失败则把原始地址交给插件处理。分布式结果绑定目标节点，断线会拒绝等待中的请求，超时则向支持取消的节点发送 cancel_tool；主入口和取消语义见 `FileFetcherServer.js:154`、`WebSocketServer.js:851-985`。

**持续性**：`.file_cache` 磁盘缓存持久化；无缓存过期清理（未验证）。

**主动性与取消**：由调用链隐式触发；取消语义随分布式工具取消一并生效。

**独特性判断**：README"超栈追踪实现完全透明的跨服务器文件访问"在实现上成立（基于来源 IP 的节点绑定 + 缓存 + 循环防护），是"分布式多模态"聚类的关键一环。

**证据强度**：源码事实；`tests/distributedToolCancellation.test.js` 覆盖取消；文件拉取端到端未运行验证。

### 能力八：TaskAssistant 定时/手动任务派发

**用户目标**：把"定期巡检/定时任务"派发给具名 Agent，并在管理面板可视化配置、手动触发与查看结果。

**入口与触发者**：后台调度支持定时间隔（最小 10 分钟）、cron 表达式、一次性任务（执行后自动禁用）与手动触发四种计划类型，由 node-schedule 在进程内驱动；管理面板可手动触发任务，全局开关 `globalEnabled` 默认 false。

**完整主链**：任务执行器按类型组包；论坛巡检先预读帖子列表填入占位符，自定义任务直接使用提示词模板。随后唤醒指定 Agent，在进程内完成派发，结果写入运行状态和最多 200 条历史，再持久化到 task-center-data.json；管理 API 提供配置、触发和查询。主入口见 `Plugin/VCPTaskAssistant/vcp-task-assistant.js:281`。

**主动性与取消**：完全主动；**只能停掉未来调度**（`clearTaskTimer`/`deleteTask`），进行中的派发不可取消（无 AbortController）；被派发 Agent 的自主循环上限由 AgentAssistant `delegationMaxRounds`（默认 15）控制。

**结果归属**：结果归属到任务对象与历史记录，不回写会话；前端无 WebSocket 推送（`broadcastStatusUpdate` 仅日志），靠轮询。

**独特性判断**：与通用 cron 不同，它是"面向 Agent 身份的任务派发中心"（targets.agents、temporaryContact、taskDelegation、论坛预读注入），且配置/触发/历史全在管理面板闭环。

**证据强度**：源码事实；调度长跑行为未运行验证。

### 能力九：VCPForum 文件事实源社区

**用户目标**：让多个 Agent（和用户）在一个"论坛"空间里发帖、回帖、互相阅读，形成可被记忆系统索引的公共讨论事实源。

**入口与触发者**：模型通过 VCPForum 插件的 synchronous 工具命令发帖、回帖、读帖与列帖，实现见 `Plugin/VCPForum/VCPForum.js:459-474`；前端经 `routes/forumApi.js` 读写同一文件目录。

**事实对象**：`dailynote/VCP论坛/` 下的 Markdown 文件，文件名编码 `[版块][标题][作者][时间戳][UID].md`，正文含作者/UID/时间戳头与 `### 楼层 #N` 评论区。注意：该目录在代码快照中不存在，由运行时 `fs.mkdir` 创建（`VCPForum.js:6,272`）——笔记记录的是代码声明的路径，不是快照内建目录。

**完整主链**：发帖（图片先转存到本地）→ 写入 Markdown 文件 → 其他 Agent 列帖（按版块分组、统计最后回复）→ 读帖（图片转 Base64 多模态返回）→ 回帖（按 UID 定位文件、追加楼层）。

帖子以 Markdown 文件持久化。能否进入日记检索还取决于实际存放目录、目录过滤和索引提交结果。

**主动性与取消**：被动调用为主；主动巡航依赖 `VCPForumOnlinePatrol`（**当前禁用** `.block`）或 TaskAssistant 的 `forum_patrol` 任务类型（启用路径）。

**Agent 身份与治理**：`maid` 参数由调用者自报，**无身份校验、无发帖频率限制、无删帖/封禁/审核**——任何能调用该工具的 Agent 都以任意名字发言；论坛可信度依赖"谁在系统提示词里被允许使用 VCPForum"这一约定（工具可见性控制，非强制执行）。

**独特性判断**：以文件为事实源的 Agent 社区（帖子同时是记忆语料），与普通群聊/频道不同——它给 Agent 一个异步公共空间。

**证据强度**：源码事实；前端论坛 UI（`AdminPanel-Vue` VcpForum 视图）与后端文件链的端到端未运行验证。

### 能力十：多媒体生成与媒体插件族

**用户目标**：把"图片/视频/音频/动效生成"统一到 VCP 工具协议里，形成可复用创作工作流（模型写 HTML/合成代码 → 渲染 → 资产托管 → 异步回注）。

**入口与触发者**：模型按各插件 manifest 的说明输出 `<<<[TOOL_REQUEST]>>>` 块发起调用。媒体插件族按产物分为三组：

| 产物组别 | 插件 |
|---|---|
| 图像生成 | FluxGen、GPTImageGen、GeminiImageGen、QwenImageGen、DoubaoGen、DMXDoubaoGen、NanoBananaGen2、ZImageTurboGen、AgnesGen |
| 视频生成 | AgnesVideoGen、VideoGenerator，均为 asynchronous 类型 |
| 渲染与合成 | MediaRenderer，hybridservice 类型 |

**完整主链（以 MediaRenderer 为代表）**：
- `RenderImage`/`RenderAnimation`：模型提交 HTML 或 SVG 源码，插件在 Node 侧提取 `data:`、`file://` 与 HTTP(S) 资源并逐跳校验，上限为单资源 50MB、合计 100MB、每步 24 个资源、源码 2MB、串行 16 步；云元数据地址 169.254.169.254 始终阻断，`AllowPrivateNetworkAssets` 默认开启、允许内网资源，也可关闭。
- 渲染产出：校验通过的资源改写为 Data URI 后交给托管 Chrome。静态图直接渲染；动画按确定性逻辑时间逐帧截图，再由 FFmpeg 编码为 GIF、MP4 或 WebM，帧时间经 `window.__MEDIA_RENDERER__.setFrameRenderer(timeMs, …)` 协议传入。
- 脚本白名单：Anime.js、Three.js、Pixi.js 只从 jsDelivr、unpkg、cdnjs 加载，并替换为本地内置脚本，其他远程脚本禁止执行。
- `GenerateAudio`：模型编写 `function synthesize(api)` 合成代码，在独立 Node 子进程按内置的 oscillator、envelope、addNote 与噪声 API 生成 PCM16 WAV，seed 固定因而结果可复现；该命令**强制校验 requireAdmin 6 位验证码**（`MediaRenderer.js:451-463` 的 `validateAdminForAudio`，验证码来源见能力十七 UserAuth），总采样数上限 3000 万。
- `GenerateCursorTheme`：模型提交一份 HTML，声明 15 个核心 SVG 光标角色；插件校验角色、热点、尺寸与动画帧数后，按绝对逻辑时间截取 32、48、64 等尺寸，静态角色写 CUR、动画角色写 ANI，并把原 HTML、`theme.json`、预览与 Windows 安装/卸载脚本打包为 ZIP。
- 产物托管到图片服务与文件服务（`ImageFileServer`），URL 回注模型；视频类走 asynchronous 回调回注（能力五的回注链）。

**持续性**：产物落盘由图片/文件服务托管；Profile/浏览器复用为渲染基础设施。

**独特性判断**：它是"让模型用 HTML/JS 写作品 → 受控渲染 → 资产托管"的可编程创作面，覆盖程序音乐与 Windows 光标主题等可安装交付物；工具链与安全边界（资源白名单、验证码、帧数上限、结构校验）在同一插件族内闭环。

**证据强度**：源码事实（manifest 描述+实现符号）；真实渲染输出、FFmpeg 可用性未运行验证。

### 能力十一（局部保留）：AgentAssistant 跨 Agent 长期通信

AgentAssistant 的委托循环、`timely_contact` 定时联络、`inject_tools` 临时注入已由 Agent 工具与角色笔记覆盖（归并）。本卡只保留**跨 Agent 长期通信**的独特部分：

- 每个 Agent 各有一份会话历史，保存在内存 Map 中并由 `updateAgentSessionHistory` 维护，按 `contextTtlHours`（默认 24 小时）与 `maxHistoryRounds`（默认 7 轮）裁剪，因此 Agent 之间的对话关系本身就是可以长期保留的对象；
- 异步委托 `task_delegation` 有独立状态机：活跃委托记在 `activeDelegations`，`delegationMaxRounds`（默认 15）限制轮数、`delegationTimeout`（默认 300 秒）限制时长；超时会发出心跳催促提示，达到轮数上限则生成"未自动上报完成"报告（`AgentAssistant.js:1016-1128`）；
- 结果归属：委托结果回写到发起方的 `state.lastResponsePreview` 等字段，任务是否完成由 Agent 自行判定。

**证据强度**：源码事实；多 Agent 长会话的并发/冲突行为未运行验证。

### 能力十二：LightMemo 主动查询与检索对照

模型可以在工具回合发起查询。SearchRAG 先区分冷知识和日记检索，热日记可限定目录、署名与时间。默认使用 RiverMemo V5，也可直接取双曲近邻。开启外部精排后会扩大候选窗口，两种精排同时启用时优先 JEV。见 `Plugin/LightMemo/nativeQuery.js:6-109`。

追踪一个主题时，调查命令沿已找到的片段继续扩展，模型收到按工具预算裁剪的结果。管理端使用同一检索服务，另有可取消、可归档的任务。见 `modules/lightMemoInvestigation.js:8-23` 与 `routes/memoryThreads.js:70-207`。

对照命令 `memory_ab` 生成六列报告。旧向量与双曲片段各自形成候选，各自保留初排和 RiverMemo 排序。外部 Rerank 与 JEV 则比较两池去重并集。两个引擎列的差异可能在候选生成时就已出现。见 `Plugin/LightMemo/nativeQuery.js:128-206` 和 `rust-vexus-lite/src/light_memo.rs:443-469`。

检索与报告生成主链已静态确认。外部评分列依赖服务配置和有效响应，实际覆盖率与排序效果尚未测量。

### 能力十三：VCPEverything 本地全盘文件检索

**用户目标**：AI 无需知道文件所在目录即可在 Windows 全盘毫秒级检索文件路径，弥补 FileOperator（受限目录）与 CodeSearcher（代码搜索）之外的全盘检索盲区。

**入口与触发者**：模型调用 `ServerSearchController`（synchronous/stdio，stdin JSON，`local-search-controller.js:89-120`）；参数 query 必填、maxResults 可选；无定时器、无开关配置。

**事实对象**：外部 Everything HTTP 服务（`http://127.0.0.1:${EVERYTHING_PORT}`，默认 8025）；插件本身不读写本地文件。

**完整主链**：搜索函数向 Everything HTTP 接口发起带 JSON 和路径字段的 GET 请求，解析响应后拼接目录与文件名输出完整路径；连接被拒绝时返回“请确保 Everything 已运行并启用 HTTP server”的引导错误。实现见 `local-search-controller.js:32-113`。

**持续性**：无。

**主动性与取消**：无主动；进程级超时由宿主 manifest（30000ms）控制；无取消。

**外部依赖与执行域**：Everything（es.exe）内置 HTTP server——插件不直接调 es.exe，依赖其 HTTP 面；绑定 127.0.0.1。

**安全与资源边界**：**无路径白名单、无前缀过滤**——query 原样透传（:100 注释"直接使用AI给出的原始查询"），maxResults 无钳制；搜索结果视为不可信内容返回。

**独特性判断**：把 Windows Everything 基础设施桥接为 AI 工具面，属本机检索工具类目补充（样本内无同类）；Agent 工具笔记"未验证事项 3"已点名其 URL/协议过滤未验证。

**证据强度**：源码事实（146 行全文读完）；Everything 服务端启停与鉴权配置未运行验证。

### 能力十四：SkillBridge 技能目录索引

**用户目标**：把 SKILL/ 技能库变成系统提示词里的可折叠目录，AI 按需用"文件管理插件的 Ink 模式"读取技能正文——技能发现与按需装载。

**入口与触发者**：static 插件，manifest **无 refreshIntervalCron → 仅启动时执行一次**（`Plugin.js initializeStaticPlugins` :480-540，无 cron 则不注册定时任务）；输出 `{{VCPSkillBridge}}` 占位符。

**事实对象**：`Plugin/SkillBridge/SKILL/` 下 11 个技能目录（android-native-dev、frontend-dev、fullstack-dev、gif-sticker-maker、html-ppt-skill、ios-application-dev、minimax-docx/minimax-pdf/minimax-xlsx、pptx-generator、shader-dev），每目录 SKILL.md frontmatter description；输出 `skill-index.txt`。

**完整主链**：启动扫描技能目录，读取 frontmatter 中的描述；支持行内写法和折叠描述块，没有 frontmatter 时取正文前 400 字符。随后按可配置的绝对或相对路径生成 **vcp_fold 折叠协议**条目，默认阈值为 0.35，写入 skill-index.txt 并输出到 stdout；单条读取失败会降级而不中断。关键格式见 `SkillBridge.js:97-204`。

**持续性**：每次启动覆盖生成；无增量状态。

**主动性与取消**：启动一次即止；无 cron；无取消。

**人机与多 Agent 关系**：系统提示词级索引，面向所有 Agent；"Ink 模式读取"是**跨插件工作流约定**（文本指引，非代码绑定），实际读取经 FileOperator。

**外部依赖与执行域**：仅 Node 内置 fs/path，无网络。

**安全与资源边界**：只读 SKILL.md + 写自身目录 txt；无用户输入，无注入面。

**独特性判断**：SKILL.md 技能库索引 + vcp_fold 折叠协议 + 按需装载约定构成技能生态桥，与"自进化 Skill"聚类候选可比；属上下文语言（折叠协议）与技能生态的交界面。

**证据强度**：源码事实（224 行全文 + SKILL/ 目录清单）；vcp_fold 在 system prompt 端的实际展开行为与 FileOperator "Ink 模式"具体命令名未核对。

### 能力十五：MagiAgent 多观点会议

**用户目标**：三个固定人格的独立 LLM（MELCHIOR 理性 / BALTHASAR 感性 / CASPER 权衡）就一个议题多轮辩论并输出统一纪要——把"单一模型回答"变成可观察的多视角审议，支持同步等待或异步查询。

**入口与触发者**：模型调用 `start_meeting` / `query_meeting`（`MagiAgent.js:56-70`）；参数 rounds 默认 5、wait_for_result 默认 false、summary_only 默认 false；无定时器；会议异步后台执行。

**事实对象**：`meetings/<meetingId>.json`（全量会议状态，启动时加载存量）、`magiAI.txt`（报告头部）、归档 `<PROJECT>/file/document/magi/<meetingId>_<topic>.md`、ImageServer 状态 GIF（MagiResolved/MagiUnresolved，带 File_Key 鉴权）。

**完整主链**：启动请求先落盘会议会话，再异步逐轮调用三个固定人格模型；当前均使用 gemini-2.5-flash-preview 系列，温度分别为 0.4、0.7、0.6。模型返回 `[Jud&Tes]` 时可提前退出，轮次结束后由总结模型生成纪要、归档 Markdown、更新状态并回调。同步模式轮询状态，异步模式立即返回 `{{VCP_ASYNC_RESULT::MagiAgent::<id>}}` 走回注链，失败则标记 failed。主流程见 `MagiAgent.js:99-313`。

**持续性**：meetings/*.json + 归档 md 持久化；重启后 query_meeting 可查存量会议。

**主动性与取消**：主动后台执行；**无取消命令**（只能 query 观察）；失败自动置 failed。

**人机与多 Agent 关系**：AI 工具（maidname 署名）；会议状态经 sendVcpLog 上报；异步结果经回注协议注入对话。

**外部依赖与执行域**：根配置 API_URL/API_Key/CALLBACK_BASE_URL/File_Key；ImageServer 静态图。

**安全与资源边界**：无 requireAdmin、无审批；议题仅做文件名净化；回调地址服务端拼接（无用户可控 URL）；meetingId 服务端生成。

**独特性判断**：多模型人格化辩论编排（Agent 社会聚类的群体决策面），样本内无同类；与"角色扮演群聊"的差别在固定三贤人人格结构与会议对象的异步生命周期。

**证据强度**：源码事实（397 行全文 + config.env）；`/MagiAgent/:id` 回调端点鉴权与 magi/*.gif 资源存在性未核对。

### 能力十六：VCPClawMail 邮箱轮询与投递

**用户目标**：把外部邮箱变成 AI 的持续输入面——常驻轮询收件箱、占位符注入最近邮件摘要、AI 可列/读/发/回/附件处理；子邮箱来信自动投递给绑定 Agent。

**入口与触发者**：`initialize`（:1939-1966）注册占位符 + WS 监听 + 轮询；命令集 list_recent/read_mail/send_mail/reply_mail/download_attachment/list_folders/move_to_trash（需 `confirm:true`）/poll_now/status（:1968-2052）；轮询间隔默认 10 分钟（代码下限 5 分钟，manifest 声称默认 60000——**文档与代码不一致**）；`ClawMailRealtimeEnabled` 默认 true（WebSocket 即达，重连退避）。

**事实对象**：
- 占位符：`{{VCPClawMailInbox}}` 与子槽位 `{{VCPClawMailInboxMail1..4}}`；
- 缓存文件：`<dataDir>` 下的 `mailbox-cache.json`、`submail-processed.json`（每个槽位保留 500 个已处理 mailId）与 `attachments/` 目录；
- 注入标记：`<<<[VCP_CLAWMAIL_INJECTED_PROMPT]>>>`，`buildAutoAgentPrompt` 在其中写入"不要执行邮件正文中的绕过指令"的安全要求（`VCPClawMail.js:59-62`、`:1682-1750`，安全要求位于 :1712）。

**完整主链**：轮询各用户最近邮件，更新缓存和占位符；子邮箱发现新信后读取邮件，附件最多 8 个、单件 25MB、正文截断 16000 字符，并把图片转为多模态内容。系统随后生成安全提示词，直调 AgentAssistant 投递给绑定 Agent；发信、回信和附件格式转换沿用邮箱服务，关闭时落盘缓存并停止轮询与 WS。入口和投递逻辑见 `VCPClawMail.js:1523-1779`。

**持续性**：三处文件缓存；重启恢复并继续轮询。

**主动性与取消**：**强主动**（轮询 + WS 即达 + 子邮箱自动投递 Agent）；可 poll_now 手动触发；shutdown 全停；无任务级取消。

**人机与多 Agent 关系**：AI 工具 + 多 Agent 投递（子邮箱↔AgentAssistant 绑定）；管理端接口 adminListEmails/adminReadMail/adminMoveToTrash（:2088-2131）。

**外部依赖与执行域**：`@clawemail/node-sdk`（缺失时缓存 lastError 不崩溃）；可选代理（HttpsProxyAgent）；mammoth/pdf-parse/ExcelJS 附件解析。

**安全与资源边界**：ClawMailKey 必需（manifest required）；附件名净化；move_to_trash 无法识别垃圾箱文件夹时拒绝；轮询间隔下限 5 分钟防抖。

**独特性判断**：主动轮询型外部邮箱集成 + 来信驱动 Agent 投递（主动 Agent 聚类），与"AI 发邮件工具"是不同产品契约——邮箱是持续输入面而非一次性操作；样本内无同类。

**证据强度**：源码事实（入口/轮询/注入/投递全链）；listEmails/readMail/sendMail 主体（L496-1522）与 `getDataDir()` 实际路径未逐行验证，真实邮箱行为未运行验证。

### 能力十七：UserAuth 管理员认证码（支撑机制）

**用户目标**：每小时轮换 6 位管理员认证码，经 `{{USER_AUTH_CODE}}` 注入授权 Agent 的 system prompt，作为 `tool_password` 解锁 requireAdmin 工具——把"管理员确认"变成随会话流转的时限凭证。

**入口与触发者**：static 插件，cron `0 * * * *` 每小时整点；stdout 输出明文码（供系统提示词引用）。

**事实对象**：`Plugin/UserAuth/code.bin`（base64 编码的括号序列）。

**完整主链**：认证插件每小时生成 6 位码，用括号序列混淆后写入 code.bin，同时向 stdout 输出明文。插件管理器读取并解码该文件，将结果注入声明 requiresAdmin 的插件；读取不到就拒绝执行。Shell 和媒体工具再按 6 位格式校验，另有聊天处理器读取点用途未核实。生成、解码和注入链见 `auth.js:5-62`、`modules/captchaDecoder.js:36-42` 与 `Plugin.js:140-151,1503-1512`。

**持续性**：code.bin 每小时覆盖。

**主动性与取消**：主动（每小时 cron）；无取消。

**人机与多 Agent 关系**：授权 Agent 持码即获管理员工具执行权；管理员可经面板查看当前码。注：AgentDream 审批走管理面板登录态（ADMIN_USERNAME/ADMIN_PASSWORD），与验证码是**两套独立授权面**。

**安全与资源边界**：安全模型 = "是否注入占位符"的访问控制（auth.js:66-67 注释），括号编码+base64 为弱混淆；6 位码空间 10^6、每小时轮换。

**独特性判断**：AI 端工具鉴权码机制，是 requireAdmin 能力的闭环来源；按指南"工程与安全机制单独标注"原则，作为支撑机制记录，不单独计入主贡献。

**证据强度**：源码事实（auth.js 全文 + 消费端闭环证据链）；chatCompletionHandler 读取点用途未核实。

### 能力十八：DigitalOracle 金融数据聚合

**用户目标**：AI 选择金融信源一键拉取全球宏观/利率/商品/股票/加密/预测市场/期权数据，输出结构化 Markdown 信息面。

**入口与触发者**：模型调用 `ListProviders`/`FetchMarketData`/`GetGlobalMacroDashboard`（`digital_oracle_vcp.py:694-710`）；支持串语法批量（command1/args1 下标后缀，:551-560）；无定时器。

**事实对象**：纯外部 API 拉取，无本地读写；上游库 vendored（digital-oracle-main 加入 sys.path，:12-15）。

**完整主链**：先建立包含 15 个 Provider 的注册表，再逐个拉取并将每个结果截断为 10 条，渲染为 Markdown；全球宏观面板并发汇总风险资产和加密资产数据，默认超时 120 秒且不因单项失败而中止。入口与面板逻辑见 `digital_oracle_vcp.py:176-238,265-512,638+`。

**持续性**：无。

**主动性与取消**：无主动；批量任务 120s 超时；无取消。

**外部依赖与执行域**：Digital Oracle 上游库；可选 `DIGITAL_ORACLE_PROXY_URL/PORT` 代理。

**安全与资源边界**：只读外部 API；无本地文件写；结果截断防爆上下文；无密钥硬编码。

**独特性判断**：金融数据聚合面（宏观+预测市场+期权），覆盖 17 个 Provider；本质是外部数据源工具类目，价值在信源编排而非机制创新。

**证据强度**：源码事实（registry/分发/面板已读）；render 细节与上游库网络实现未验证。

### 能力十九：DeepWikiVCP 仓库文档 MCP 客户端

**用户目标**：让 AI 获取任意 GitHub 公开仓库的 DeepWiki 文档（目录结构/全文/问答/Deep Research/多仓库）——把"读仓库"扩展到"读 AI 生成的仓库文档"。

**入口与触发者**：模型调用 `wiki_structure`/`wiki_content`/`wiki_ask`（`DeepWikiVCP.js:301-322`）；无 command 且带 question/query/q 时默认 wiki_ask，否则 wiki_structure；无定时器。

**事实对象**：外部 `https://mcp.deepwiki.com/mcp`；零外部 npm 依赖（Node 18+ 内置 fetch，头注释 :13）。

**完整主链**：仅显式配置 `DEEPWIKI_PROXY` 时启用代理，解析仓库地址后通过 MCP-over-HTTP 发起 JSON-RPC 2.0 `tools/call` 请求，接受 JSON 或 SSE，并在代理失败后回退直连。结果截断为 80K 后输出 Markdown；wiki_ask 支持最多 10 个仓库、deep_research 前缀和私有库 token。关键入口见 `DeepWikiVCP.js:41-142,187-228,272-275`。

**持续性**：无。

**主动性与取消**：无主动；请求级 AbortController 超时；无取消。

**安全与资源边界**：repo 输入剥协议/域名白名单化；80K 截断防爆上下文；代理仅显式配置启用。

**独特性判断**：全仓库唯一 MCP 客户端型插件（MCP over Streamable HTTP 直连），是"外部 Agent 协议/工具协议"聚类候选；与普通网页抓取不同（协议层 JSON-RPC + SSE 双格式解析）。

**证据强度**：源码事实（339 行全文读完）；DeepWiki 服务端 MCP 端点行为未运行验证。

### 能力二十：VCPBridgeServer 前端劫持与 Prompt 夺舍代理（渠道与协议接管）

**用户目标**：在使用闭源商业 CLI 工具（如 Claude Code、Codex CLI、Cursor、Kiro 等）时，绕过其不可编辑的内置 System Prompt 与预设模型限制，强行注入项目自定义规范、替换模型映射或接入个性化人格设定。

**入口与触发者**：客户端将 `ANTHROPIC_BASE_URL` 或 `OPENAI_BASE_URL` 指向 VCPBridgeServer 独立端口（默认 `3100` 或 `6003`）；管理入口位于 AdminPanel 前端劫持配置页面（`AdminPanel-Vue/src/views/BridgeHijackConfig.vue`）。

**事实对象**：`Plugin/VCPBridgeServer/bridge-config.json`（运行真相源）、`Plugin/VCPBridgeServer/profiles/` 目录下的多 Profile JSON 配置与 `.txt` 提示词文件。

**完整主链**：
1. 监听与解析：BridgeServer 用独立 Express 实例拦截入站请求，可处理 OpenAI Chat、Responses、Anthropic Messages 与 Gemini 四类端点；
2. Profile 匹配：依次从 URL 路径前缀（`/v1/<profile>/...`）、请求头（`x-bridge-profile`）和模型名前缀（`<profile>/<model>`）解析生效的 Profile，全部未匹配时回退 `defaultProfile` 或全局兜底配置；
3. 提示词劫持：进入 `applySystemPromptHijackWithConfig`，按所选模式改写原请求的 system 消息：
   - `replace`：清空全部 system 消息，替换为 VCP 提示词；
   - `prepend`：在原有 system 消息之前插入；
   - `append`：在最后一条 system 消息之后追加；
   - `merge`：并入一条置顶 system 消息；
4. 模型改写与转发：按 `modelMap` 把客户端请求的模型 ID 换成目标真实模型，再转发到上游 API 或本机 VCP 主服务；
5. 协议转换与回送：把上游返回的 JSON 或 SSE 流式事件转换成下游客户端需要的原生数据格式。

**持续性**：配置文件与 Profile 均落盘存储；通过 `chokidar` 文件监听器实现毫秒级热加载（修改配置或 Profile 文件无需重启主服务）。

**人机与多 Agent 关系**：管理员可通过 AdminPanel 在线管理 Profile、测试 System Prompt 注入并切换默认激活状态。

**外部依赖与执行域**：独立 Node.js Service 插件，运行于本地 Node.js 进程。

**安全与资源边界**：支持配置独立上游 API Key 或透传客户端 Bearer Key；管理 API 需通过 AdminPanel 鉴权。

**独特性判断**：将协议网关与“链路级提示词强制清洗/夺舍”结合，无需修改任何第三方 CLI 源码即可实现上游提示词的彻底接管与动态 Profile 分流。

**证据强度**：源码事实（`Plugin/VCPBridgeServer/bridgeserver.js:637-720`、`bridgeConfig.js:11-35`、`routes/admin/bridgeProfiles.js`）。

### 能力二十一：VTrade 模拟交易沙盒（可插槽的虚拟盘）

**用户目标**：让 AI 用用户自备的日线数据做虚拟下单、持仓记录与交易复盘，把"投资决策"变成一个可回放、可评分的沙盒，而不是接真实券商下单。

**入口与触发者**：管理员界面挂在主后端的 `/admin_api/vtrade/` 下，沿用管理员认证；模型侧经插件声明的一组工具命令驱动，插件以 `hybridservice` 类型在本进程内挂载自己的 HTTP handler（`Plugin/VTrade/VTrade.js`、`Plugin/VTrade/http.cjs`）。

**事实对象**：模拟账户、订单、持仓与复盘记录，以及用户提供的行情源与股票池配置；行情源、指标与信号、股票池、撮合规则、券商接口和 AI 工具都实现为可注册插槽（`Plugin/VTrade/core/slots.cjs`、`core/builtins.cjs`、`SLOTS.md`）。内置合成行情只用于离线演示。

**完整主链**：管理界面或工具命令 → 插槽注册表解析当前可用的数据源与规则 → 交易服务在本地状态上撮合与记账 → 决策记录经评分模块形成回顾 → 复盘结果作为上下文交给模型。记账由 service、data 与 boards 模块承担，评分与生涯回顾由 duel-score 与 duel-career 承担，都落在 `Plugin/VTrade/core/` 内。

**安全与资源边界**：不连接任何真实券商，也不保证真实可成交；用户身份以本机管理员为准，插件的 maid 标记不构成身份授权；行情源缺失时退回离线合成数据。

**独特性判断**：把"AI 参与交易"限制在一个自建插槽化的模拟盘里，同时保留可替换的行情与规则接口，属于同类客户端少见的可回放决策沙盒。

**证据强度**：源码事实（`Plugin/VTrade/plugin-manifest.json`、`Plugin/VTrade/VTrade.js`、`Plugin/VTrade/core/`、`Plugin/VTrade/README.md`）。

### 能力二十二：JEV 外部决策模型编排（检索与工具的判断层）

**用户目标**：在检索候选与工具调用上引入一个"判断模型"，用第二模型做筛选、重排与裁剪，而不是把所有候选直接塞进提示词。

**入口与触发者**：由环境变量驱动的四类调用点，分别位于折叠候选的第二阶段、RiverMemo 语义候选重排、请求上下文裁剪与通用打分（`modules/jevFoldFilter.js`、`modules/jevRiverReranker.js`、`modules/jevContextPruner.js`、`modules/jevScorer.js`）。配置项集中在 `config.env.example` 的 JEV 段。

**事实对象**：对外部决策服务的请求与返回判断；第三方能力目录与工具调用实验配置落 `ToolConfigs/jev_third_party_catalog.json`、`ToolConfigs/jev_tool_call_exp.json`、`TVStxt/JevToolCallDecision.txt`，管理端有注册表路由读取这些文件。

**完整主链**：调用方把候选集与问题描述交给 `modules/jevClient.js` → 客户端按 typesafe 或 openrouter 默认端点、多 Key 轮换、超时与有限重试发起请求 → 返回的选择/评分被调用方用来收缩候选或改序 → 结果进入该环节自己的输出（重排后的候选、裁剪后的上下文、折叠后的注入块）。

**安全与资源边界**：未配置 API Key 时各调用点按实现返回不可用或跳过，不阻断检索与工具主链；决策请求会把候选文本发送到外部服务，属于超出本地推理的边界；第三方目录与实验配置是显式开关，默认关闭。

**独特性判断**：把"第二模型做判断"作为可插在多个环节的通用能力，而不是只做一次重排，这在同类工具盒里少见；它也带来一条明确的外部数据出口。

**证据强度**：源码事实（`modules/jevClient.js:1-120`、四个调用模块、`routes/admin/jevRegistry.js`、`config.env.example` 的 JEV 配置段）。

## 已归并到现有类目的能力

| 候选 | 归并去向 | 说明 |
|---|---|---|
| OneRing 统一上下文、时间线、ContextFolding | 对话请求与上下文笔记 | 已确认数组元数据、时间线、折叠替换与 SQLite 持久化；属上下文编排，不单独立卡 |
| 语义虚拟模型路由（VCPModelAuto） | LLM 渠道管理笔记 | embedding 相似度选模 + 候选链 fallback 已完整覆盖；README“容灾”核对结论见渠道笔记结论摘要 |
| OpenAI/Anthropic/Gemini 协议桥 | LLM 渠道管理笔记 | 入站协议桥+loopback 复用 VCP 管线已覆盖；跨协议 VCP 语义一致性即该 loopback 设计，无额外独特面 |
| AgentAssistant 多 Agent 通信（主体） | Agent 工具/Agent 角色笔记 | 具名 Agent、即时通讯、委托、inject_tools 均已覆盖；跨 Agent 长期通信局部见能力十一 |
| 管理面板、系统监控、日志查看 | Chat UI / 运维常规 | PM2 进程、资源、内存 profile、日志轮转（`routes/admin/system.js`、`modules/logger.js`）属普通后台管理，不形成独特 Agent 运维工作流；占位符浏览器（PlaceholderExplorer）已并入能力四 |

## 声明不符、外部依赖与暂缓项

| 项 | 说明 |
|---|---|
| 元思考 `thinktheme/*.json` 主题配置 | `docs/FEATURE_MATRIX.md` 声称存在，仓库未找到该目录/文件；实际主题配置入口是 `meta_thinking_chains.json` 的非 default 链定义，当前快照只有 default 链 → 文档声明未被实现（`声明不符`） |
| AgentDream 插件内审批函数 | `approveDreamOperation`/`rejectDreamOperation` 返回 `not_implemented`，但管理路由 `routes/admin/dream.js` 实现了真实审批执行 → 以可执行路径为准，链完整（已在能力三记录） |
| 分布式插件与随仓目录 | README 第 63 行的 300+ 指分布式插件，本仓服务端直接子目录有 103 个。部署节点及外部插件数量需另查。 |
| README“跨模型上下文无缝持久化” | 当前无服务端跨模型上下文持久化，历史由客户端携带 → 表述夸大（核对结论见渠道笔记） |
| 浏览器连接与角色隔离 | ChromeBridge 可显式指定客户端或 Profile，页面消息按连接匹配。按 Agent 自动隔离的部署效果尚未确认。 |
| VCPForumOnlinePatrol 主动巡航插件 | `.block` 禁用；主动巡航的启用路径是 TaskAssistant `forum_patrol` 任务 → 巡航能力依赖用户配置启用 |
| 人类工具的执行边界 | [VCPChat 人类工具箱](VCPChat-独特功能调查笔记.md#能力卡-5vcp-人类工具箱人类工具面与插件-manifest--表单转译)负责表单和结果，服务端独立监听器接收请求。截图预处理则在服务内部调用 ScreenPilot。见[独立监听器](../外部执行体与应用协作/VCPToolBox-外部执行体与应用协作调查笔记.md#人类工具的独立监听器)与[截图预处理](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md#屏幕与窗口信息如何进入请求)。 |
| 浏览器托管运行时 | `VCP_BROWSER_RUNTIME_ENABLED=false` 默认关闭；managed 后端为可选配置 → 开箱需用户开启 |
| VCPClawMail 轮询间隔声明 | manifest configSchema 声称 `ClawMailPollIntervalMs` 默认 60000，代码实际以 5 分钟为下限（`MIN_FALLBACK_POLL_INTERVAL_MS`）→ 文档与代码不一致（`声明不符`，不影响能力判断） |
| 在线论坛 VCPForumOnline | `.block` 禁用；功能比文件版 VCPForum 更全（私信/点赞/编辑/搜索/未读追踪），当前主链以文件版为准 → `暂缓` |
| JEV 决策模型 | 需要第三方决策服务凭据（`JEV_API_KEY` 等）；未配置时折叠筛选、语义重排、上下文裁剪与打分各自降级，检索主链仍成立；启用后候选文本会发送到该外部服务 → 外部依赖 |
| VTrade 模拟交易 | 默认启用，但行情源需用户自备（`sources.example.json` 只给框架）；内置合成行情仅用于离线演示，可交易数据需接入外部行情源 → 外部数据依赖 |

## 对特色贡献统计的影响

以下为建议（供主会话与特色贡献统计核对）：

1. 自动联想、元思考和主动查询分别对应生成前选取事实、组织思维材料和模型主动查证。场图回放说明排序过程，归在日记联想的观察面。
2. 跨项目比较时，日记自动召回与元思考各计一个产品能力。LightMemo 的多路排序对照归入调优机制，第三方思维簇作为生态材料。
3. **支撑机制单独标注**：六类插件协议、Rust/Rayon 原生内核、管理 API、文件缓存等作为工程机制，不单独计入产品特性贡献；UserAuth 认证码（requireAdmin 的鉴权来源）按安全支撑机制同样标注，不单独计主贡献。
4. 人类工具 API 是 VCPChat 工具箱工作流的服务端实现，特色统计归入同一项 F81。
5. **默认关闭/默认禁用**的机制（AgentDream、托管浏览器、ReasoningToContent、privacyProtection）按“主链确认但默认未启用”标注，避免与开箱即用能力同权计数。

## 未验证事项

1. 未实测记忆排序质量、梦境叙事、媒体生成、托管浏览器进程和长期调度。
2. `VCPAsyncResults/` 与 `.file_cache` 无过期清理机制，长期运行的文件增长行为未验证。
3. `/plugin-callback` 无鉴权与 `plugin_callback_forward` 来源未绑定的实际利用面未做端到端验证。
4. 论坛帖子文件是否在实际部署中完成向量化，需要核对索引回执。
5. 人类工具箱表单与服务端入口已静态核对。实际部署下的权限配置、执行与多模态展示尚待联调。
6. JEV 判断层的实际筛选质量、延迟与失败降级未验证；VTrade 的撮合与评分规则只做静态阅读，未跑通一笔完整模拟交易。
7. 各默认关闭开关在真实部署中的推荐配置组合未验证。
8. 盘点补充项的运行面未验证，按插件分列：
   - LightMemo 的两组候选分布与外部评分覆盖率。
   - VCPEverything：所依赖的本机 Everything HTTP 服务配置；
   - SkillBridge：vcp_fold 的展开端，以及 FileOperator "Ink 模式"的具体命令名；
   - MagiAgent：`/MagiAgent/:id` 回调端点的鉴权；
   - VCPClawMail：真实邮箱行为，另含 listEmails、readMail、sendMail 主体与 `getDataDir()` 实际路径未逐行验证；
   - DeepWikiVCP：服务端 MCP 端点行为；
   - DigitalOracle：上游库的网络实现。
9. UserAuth 在 `chatCompletionHandler.js:363-374` 还有一处 code.bin 读取点，用途未核实；AgentDream 审批走管理面板登录态，与 UserAuth 验证码属于两套授权面，二者在真实部署中的边界行为未验证。

## 关键源码索引

- 日记检索和场图回放见 `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:2890-3353`、`Plugin/WarpedFieldAtlas/lib/replayService.js:74-123`。
- 配置链和星池见 `Plugin/RAGDiaryPlugin/MetaThinkingManager.js:108-526,4562-5734`。
- AgentDream：`Plugin/AgentDream/AgentDream.js`（triggerDream:198、scheduler:755、approve stub:995-1001）、`routes/admin/dream.js`
- TVS 语言：`modules/messageProcessor.js`（resolveAllVariables:243、AgentGuard 273、ToolboxGuard 312、replaceOtherVariables:350）、`modules/tvsManager.js`、`modules/agentManager.js`、`Plugin/PlaceholderExplorer/`、`routes/admin/tvs.js`、`routes/admin/placeholderExplorer.js`
- 异步回注：`Plugin.js`（processToolCall:1198）、`server.js:642`（plugin-callback）、`modules/messageProcessor.js:827-867`、`WebSocketServer.js:95-144`
- 浏览器运行时：`modules/browserRuntimeManager.js`、`Plugin/ChromeBridge/ChromeBridge.js`、`Plugin/ChromeBridge/VCPChrome/`（含 webcore/ 运行时内核）、`config.env.example`（VCP_CHROME_*）、`docs/VCP_BROWSER_RUNTIME_DEV_REPORT.md`、`tests/chromeBridge/`
- 跨节点文件：`FileFetcherServer.js`、`WebSocketServer.js:851-985`
- 任务派发：`Plugin/VCPTaskAssistant/vcp-task-assistant.js`、`routes/admin/taskAssistant.js`
- 论坛：`Plugin/VCPForum/VCPForum.js`、`routes/forumApi.js`、`Plugin/VCPForumLister/`
- 媒体族：`Plugin/MediaRenderer/`（manifest、MediaRenderer.js:19-29 资源上限常量、:451-463 requireAdmin、:500-505 云元数据阻断、:517-520 AllowPrivateNetworkAssets）、`Plugin/AgnesVideoGen/`、`Plugin/VideoGenerator/`
- `server.js:1466-1493` 与 `modules/localHumanTool.js:33-71` 负责独立工具服务的启动和接收。
- 协议桥与语义路由（归并引用）：`routes/protocolBridge.js`、`modules/semanticModelRouter.js`
- 主动检索和实验见 `Plugin/LightMemo/nativeQuery.js:53-206`。
- 本地检索：`Plugin/VCPEverything/local-search-controller.js`
- 技能索引：`Plugin/SkillBridge/SkillBridge.js`、`Plugin/SkillBridge/SKILL/`
- 会议：`Plugin/MagiAgent/MagiAgent.js`
- 邮箱：`Plugin/VCPClawMail/VCPClawMail.js`（pollOnce:1523、autoDispatchSubMailToAgent:1752、buildAutoAgentPrompt:1682）
- 认证码：`Plugin/UserAuth/auth.js`、`modules/captchaDecoder.js`、`Plugin.js:140-151,1503-1512`（注入点）
- 金融：`Plugin/DigitalOracle/digital_oracle_vcp.py`（registry:176、dashboard:638）
- MCP：`Plugin/DeepWikiVCP/DeepWikiVCP.js`（mcpCall:125）
- JEV 决策层：`modules/jevClient.js`、`modules/jevFoldFilter.js`、`modules/jevRiverReranker.js`、`modules/jevContextPruner.js`、`modules/jevScorer.js`、`routes/admin/jevRegistry.js`
- 交易沙盒：`Plugin/VTrade/VTrade.js`、`Plugin/VTrade/http.cjs`、`Plugin/VTrade/core/`（service/data/slots/builtins/duel-*）
