# Pi 已调查能力汇总

> 汇总对象：`Pi（https://github.com/earendil-works/pi）`
>
> 汇总更新日期：2026-12-11
>
> 依据：文末 13 个类目的 Pi 调查笔记；仓库分布和各笔记明确标注的 p4／CLI 专题依据 `eefae9281172171e45e052d3bfbb0b089c1009bd`，其他 CLI、p2 与 Durable 细节沿用 `ff33ef42c4bd762cecd6958e3aabbc8e684ceb05`（均为 `main`）
>
> 汇总方法：按用户动作、执行者与事实源合并相邻类目结论，区分不同快照和产品入口；专题沿静态源码追踪，仓库分布采用统一统计
>
> 汇总范围：CLI/TUI、p2 旧证据和 p4 会话、渠道、工具、提示词与交付路径；运行环境验证和产品结构与设计基因另行调查
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

Pi 有两条可区分的聊天实现。命令行 `pi` 的 TUI、print/json 与 RPC 属于 coding-agent，默认以 JSONL v3 树保存会话。p4 是另一套 Chord Web 工作台，服务端与会话 worker 分库，由 Durable 推进会话；macOS 有承载本机 p4 的原生宿主，Windows 宿主在该快照连接替身通道。p2 是前一快照调查过的自托管应用，仍保留源码。见 [Chat 调查笔记](../Chat/Pi-Chat调查笔记.md) 与 [仓库分布](../仓库分布/Pi-仓库分布调查笔记.md)。

## p4 与 CLI 专题（2026-12-11 快照）

- **会话与执行**：p4 首发从工作区默认值创建会话，服务端 SQLite 保存索引和访问关系，每会话 worker 打开自己的 SQLite，由 Durable 推进。排队中的输入可由原发送者撤回，编辑会取回到草稿。归档终止当前 harness，恢复后新 worker 接回既有存储。见 [会话与消息管理](../会话与消息管理/Pi-会话与消息管理调查笔记.md) 和 [对话请求与上下文](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。
- **配置与执行能力**：p4 的模型渠道和 MCP 服务是工作区对象。worker 只使用当前会话能取得的实例；MCP 连接由服务端维护，按服务命名空间进入 Code Mode。指令由工作区对象和实际机器的上下文文件共同提供，文件变化后重新读取。见 [LLM 渠道管理](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)、[Agent 工具](../Agent工具/Pi-Agent工具调查笔记.md) 和 [Agent 角色](../Agent角色/Pi-Agent角色配置调查笔记.md)。
- **聊天工作台与终端**：附件先上传，成功后成为文件引用；流式回答复用已稳定的 Markdown 块，提交后整篇解析。会话终端以机器端 PTY 为执行实例，连接断开后仍可重新附着到 kept PTY。见 [Chat UI](<../Chat UI/Pi-ChatUI调查笔记.md>)、[消息渲染器](../消息渲染器/Pi-消息渲染器调查笔记.md) 和 [生成式输出与运行时](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)。
- **共享与备份**：邀请授予在线会话或工作区的对象权限，可到期或撤销；备份分别交付索引与会话库，可在空数据目录恢复另一套 Pi。CLI HTML 交付仍为静态副本，本快照页头汇总了工具、压缩等多种来源的用量。见 [对话导出与分享](../对话导出与分享/Pi-对话导出与分享调查笔记.md)。
- **CLI 请求细节**：输入在异步预处理后可进入同时启动的回合队列；系统提示词刷新实际模型身份；llama.cpp 根据模板能力映射思考开关和档位。见 [对话请求与上下文](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md) 和 [LLM 渠道管理](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

## CLI、p2 与 Durable（2026-11 快照）


### 角色与上下文

- **角色能力（无独立角色实体）**：角色由四条可配置链路在会话启动时按 cwd 解析、每轮请求前拼装进 system prompt——`.pi/SYSTEM.md`/`~/.pi/agent/SYSTEM.md` 整篇替换默认模板、`APPEND_SYSTEM.md` 追加、AGENTS/CLAUDE 上下文文件链（全局 → 祖先目录 → 当前，`AGENTS.override.md` 覆盖仓库版本）、Skills 与 prompts 模板、扩展 `before_agent_start` 每轮改写（优先级最高且仅当轮有效）。文件即配置、零数据库零版本字段，删除文件即失效；无角色复制/导入导出。证据：静态源码确认。链接：[Agent 角色调查笔记](../Agent角色/Pi-Agent角色配置调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。

- **system prompt 拼装与工具可见性**：`buildSystemPrompt` 分自定义/默认模板两形态；Available tools 段只列带一行 snippet 的激活工具，guidelines 按工具集推导（如无 grep/find/ls 时提示用 bash 做文件操作）；skills 生成 XML `<available_skills>` 索引区，全文经 `/skill:name` 注入。system prompt 本体不进会话文件，仅 HTML 导出时快照。证据：静态源码确认。链接：[Agent 角色调查笔记](../Agent角色/Pi-Agent角色配置调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。

- **模型与思考等级会话级绑定**：模型/思考等级存在 `agent.state.model/thinkingLevel`，切换写入 `model_change`/`thinking_level_change` 会话条目；默认 Provider/模型/思考等级来自全局与项目 `settings.json` 深合并，思考等级默认 `"medium"`。生成参数（samplingParams、thinkingBudgets）绑定在模型元数据/设置，不绑定在角色上。证据：静态源码确认。链接：[Agent 角色调查笔记](../Agent角色/Pi-Agent角色配置调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

- **上下文构建、预算与压缩**：上下文从当前叶节点向上回溯，压缩和分支摘要按摘要消息进入请求。系统按字符和块长度估算 token，默认给下一轮保留 16,384 token，压缩时目标保留最近 20,000 token；溢出时最多自动压缩并重试一次。压缩重写请求上下文，旧条目仍可回溯。证据：主链确认（静态源码）。链接：[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[生成式输出与运行时调查笔记](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)。

### 会话与消息

- **会话数据模型（JSONL 追加型树）**：每个会话保存为一个 JSONL 文件，按编码后的工作目录放在 `~/.pi/agent/sessions/` 下的分目录中。文件里的记录都带 id 与 parentId，整份历史构成一棵追加型树；叶子指针 `leafId` 标记当前所在位置，切换分支只移动这个指针，历史条目不增不删。记录类型覆盖对话、设置、摘要、扩展、书签与 context_edit，其中 `custom` 条目不进入 LLM 上下文，`custom_message` 会进入上下文并控制是否显示。消息采用分块内容模型，助手消息由文本、思考与工具调用三类块组成数组。证据：主链确认（静态源码）。链接：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[Chat 调查笔记](../Chat/Pi-Chat调查笔记.md)。

- **持久化时机与事实源**：落盘绑定 `message_end`——首条 user 或 assistant 消息时创建文件，纯启动设置留内存，首轮无回复也保留提示，此后逐条 append；恢复时全量读入内存，读文件时版本落后自动迁移（v1→v2 生成 id/parentId 树，v2→v3 改 hookMessage 角色名）。证据：主链确认（静态源码）。链接：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[生成式输出与运行时调查笔记](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)。

- **分支、fork、clone 与树导航**：分支体系分底层入口与用户命令两层，原始历史一律以追加方式保留，context_edit 能在分支内替换或排除送给模型的投影。底层有四个建分支入口，跨目录复制会在新会话记录来源的 parentSession，并追加一条 branch_summary 摘要条目。

  ```text
  branch / createBranchedSession / forkFrom / branchWithSummary
  ```

  用户命令分工是：`/tree` 打开树形导航（带 label 书签与可选的分支摘要生成），`/fork` 从指定 user 消息开新分支，`/clone` 复制当前会话，`/copy` 复制最后一条助手消息。无独立续写入口，细节见末尾小节。证据：静态源码确认。链接：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)、[Chat 调查笔记](../Chat/Pi-Chat调查笔记.md)。

- **会话列表、检索与搜索**：列表全量扫描 + 并发上限 10、按修改时间倒序；`/resume` 选择器内嵌搜索（fuzzy/短语/`re:` 正则，搜索文本含全部消息文本与 cwd）。消息级搜索的独立实现（扫描器与 SQLite FTS5 后端）本次未接入主路径，细节见末尾小节。证据：静态源码确认。链接：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)。

- **删除、命名与恢复**：删除在 UI 层做文件级删除（trash 优先、unlink 兜底），确认式、当前活动会话不可删；命名写 `session_info` 条目，空字符串清除；中断后 assistant 消息以 `stopReason: "aborted"` 持久化，`/resume` 恢复。`SessionManager` 类本身无删除方法，删除入口只存在于 UI 层。证据：静态源码确认。链接：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)。

- **对话导出与分享（E1/E4/E5 交接侧）**：`/export` 按后缀分流——JSONL 导出把当前分支线性化（重排 parentId，侧枝不进入），HTML 导出嵌入完整树（全条目 + leafId + system prompt + 工具定义，base64 JSON 内嵌的自包含单文件，默认按当前分支渲染、查看器侧栏可切换分支）；`/import` 复制 JSONL 到会话目录续跑（往返可用，分支关系已线性化）；`/share` 优先把带 system prompt 与激活工具 schema 的当前分支 JSONL 上传为 Radius 组织 artifact，缺少 Radius provider 或凭据时才以 `gh gist create --public=false` 回退；`/copy` 复制最后一条助手文本。HTML 端做了输入侧硬化（marked 禁 HTML、scheme 白名单、HTML 转义）。分享治理仍无内容确认、脱敏与本地撤销，外部平台的可见性和留存语义需单独验证。证据：静态源码确认（HTML、Radius 和 Gist 平台行为未运行验证）。链接：[对话导出与分享调查笔记](../对话导出与分享/Pi-对话导出与分享调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)。

- **消息渲染体系（终端组件树）**：渲染是"Markdown 文本 → 终端行"管线——marked 解析（strikethrough + LaTeX 扩展）→ 主题函数着色 → ANSI 感知换行 → 边距填充；代码高亮为 highlight.js scope → 主题函数 → ANSI；消息壳层按 role/类型分派（user/assistant/bashExecution/compactionSummary/branchSummary 等），流式时每 `message_update` 全量重建 assistant 组件；性能策略是 Markdown 按 text+width 缓存 + TUI 16ms 帧节流；终端渲染不产生 HTML，无运行时 HTML 注入面。聊天区是普通 Container 无虚拟化，超长会话渲染成本线性增长。证据：静态源码确认（视觉/滚动行为需运行验证）。链接：[消息渲染器调查笔记](../消息渲染器/Pi-消息渲染器调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)。

### 生成与创作

- **生成任务主链与输入处理**：一次发送从 `AgentSession.prompt()` 进入，输入侧处理按固定顺序走完后交给 `Agent.prompt()`，由 runAgentLoop 驱动执行。

  ```text
  扩展命令 → input 钩子 → /skill:name 展开 → /template 模板展开 → 流式中入队（steer/followUp）
  → 模型与认证校验 → 预压缩检查 → user 消息组装 → before_agent_start → Agent.prompt() → runAgentLoop
  ```

  整条链没有独立的"任务记录"对象，运行状态保存在 Agent 与 AgentSession 上，事件是唯一的对外通道。证据：主链确认（静态源码）。链接：[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)、[Chat 调查笔记](../Chat/Pi-Chat调查笔记.md)。

- **流式协议与对象模型（能力等级 G2）**：模型输出只有 text/thinking/toolCall 三种结构化 part（外加工具结果中的 image），经统一 `AssistantMessageEvent` delta 事件归一化所有 provider；工具调用凭 `toolCallId` 成为 TUI 中可展开/折叠的声明式执行对象（G2），写盘产物凭文件路径成为工作区普通文件。`toolcall_delta` 携带原始 JSON 片段即时解析，输出 token 截断时所有未完成工具调用统一标记错误回注；thinking 被过滤时保留 `thinkingSignature`。聊天对象维持 G2；模型工具脚本另可进入 codemode 的 QuickJS worker，经统一钩子调用工具，脚本运行环境限于这条 codemode 路径。证据：主链确认（静态源码）。链接：[生成式输出与运行时调查笔记](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。

- **文件写入与 diff**：write 全文覆盖（自动建父目录）、edit 精确文本替换（每处 oldText 必须唯一、模糊匹配、保留未改动行原始字节）、bash 在宿主本机 shell 子进程执行（spawn + 进程树终止 + 可选超时 + 输出截断落临时文件）；edit 工具在 TUI 先显示 diff 预览再显示最终 diff，`details.patch` 存标准 unified patch；同文件并发写按 realpath 串行化。模型是文件唯一修改者，无接受/拒绝 diff、无撤销、无 CRDT；基础文件/命令工具无内建操作系统隔离，codemode 另有 QuickJS VM 资源边界；容器化部署效果未运行验证。证据：主链确认（静态源码）。链接：[生成式输出与运行时调查笔记](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。

- **会话恢复与模型回流**：resume/import/fork 后经 `buildSessionContext` 按分支、压缩和 context_edit 恢复当前模型投影，保留原始历史条目；compaction 后旧消息被 `<summary>` 用户消息回流；对象身份=文件路径，绑定到后续回合的是"会话 + 文件路径"。无 artifact ID 类稳定对象句柄。证据：主链确认（静态源码）。链接：[生成式输出与运行时调查笔记](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。

- **停止、重试、steer/followUp**：自动重试用 `settings.retry` 预算（默认 maxRetries 3、指数退避），对最后一个 assistant 错误消息 `continue()` 重跑；溢出类错误不重试走压缩；运行中可投递 steer（当前助手与工具批次结束后注入，本身不取消执行中调用）与 followUp（排队，在自然结束前排空）两种队列；abort 后以 `stopReason: "aborted"` 落盘，`/resume` 恢复。无独立"续写到消息末尾"入口（续写经分支/新消息），细节见末尾小节。证据：主链确认（静态源码）。链接：[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)、[Chat 调查笔记](../Chat/Pi-Chat调查笔记.md)。

### Agent 运行时与外部协作

- **Durable harness（packages/durable）**：`submit()` 先持久化输入再执行，Task 每个 phase 结束存 checkpoint，进程重启后 `resume()` 从最后 checkpoint 继续，等待中的任务睡在存储里；对话是不可变 entry 的记录，工具结果先提交再按序进入 transcript；结果未提交的中断调用默认结算 interrupted，仅存储与当前声明均为 safe 时重跑，外部副作用并非恰好一次。存储后端可在 Memory、JSONL、SQLite、IndexedDB 间替换，只读打开用于另一进程正在驱动的会话。证据：主链确认（静态源码，恢复效果未运行）。链接：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)、[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)。

- **p2 多进程聊天表面**：`apps/p2` 以 Chord 插件搭建，Web host 与 TUI host 各一个入口；每个会话一个 fork 出来的 worker，第一次引用时启动、空闲后停止、崩溃后重启并把失败保留到重试，插件重载时对象与文档仍存活。证据：主链确认（静态源码，未运行跨进程/远端场景）。链接：[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)、[仓库分布调查笔记](../仓库分布/Pi-仓库分布调查笔记.md)。

- **工具系统（内置 + 扩展注册，本地执行模型）**：内置 8 个工具（read/bash/powershell/edit/write/grep/find/ls），扩展经 `registerTool` 注册 `ToolDefinition`（JSON Schema 参数 + prompt snippet + 渲染回调 + 执行函数）；PowerShell 是 Windows 上可选的本地执行工具。默认激活集仍为 [read, bash, edit, write]，但 `defaultTools` 可按全局或项目设置替换内置启动集且不关闭扩展/SDK 自定义工具，`--tools` 再以严格允许名单覆盖；基础工具按启动用户权限执行，连接工具可调用远端 MCP，脚本工具有独立 VM 边界。MCP 客户端包已接入 coding-agent 内建扩展，支持脚本发现、延迟加载、直接暴露与隐藏；p2 有独立 server/worker MCP 装配；细节见末尾小节。证据：主链确认（静态源码）。链接：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)、[仓库分布调查笔记](../仓库分布/Pi-仓库分布调查笔记.md)。

- **工具注入与模型协议**：激活集存于 `agent.state.tools`，每轮把当前工具集快照注入请求，再由各 Adapter 转成 Provider 原生工具格式。read/bash/edit/write 默认请求 strict-prefer JSON schema 采样；Provider 不支持时按兼容策略回退，执行前仍由 pi-schema 编译的校验器做校验与类型转换。扩展加载器拒绝根节点不是 object 的参数 schema。无工具级 token 预算或自动裁剪。证据：主链确认（静态源码）。链接：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。

- **参数校验与编排循环**：执行前统一校验并转换参数；未知工具或校验失败以错误结果回注，循环继续推进。内层处理工具和 steer，外层排空 follow-up。同一批调用默认并行、按原顺序回注，可设为串行；模型因长度截断时，整批工具调用按失败回注。循环无显式迭代上限（源码未发现 maxIterations），终止依赖模型 stopReason 与队列排空。证据：主链确认（静态源码）。链接：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。

- **审批与执行边界**：审批挂在回调钩子上，执行端没有额外的强制拦截环节：`beforeToolCall` 返回 block 时该次调用被拒绝并回注结果，`afterToolCall` 可以改写返回内容，扩展注册的 tool_call 与 tool_result 事件走同一条路径。

  项目信任门决定项目级 `.pi` 设置、资源、扩展与包是否加载。bash 是否执行由工具层判断，只有 shell 路径与命令前缀取自项目设置时，信任门才间接影响运行参数。

  基础工具都在本地执行：文件工具直接调用 fs，bash 拉起子进程并带进程树终止、可选超时与输出截断。MCP 与 codemode 各自还有远端协议与 VM 边界；执行后端可经 `BashOperations` 接口替换（如 SSH 远程），默认实现运行在本机。按工具或风险分级的常驻审批策略本次未发现，细节见末尾小节。证据：主链确认（静态源码）。链接：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。

- **扩展体系（自扩展 Agent harness）**：扩展可注册工具、改写 system prompt（`before_agent_start`）、注入 custom/custom_message 条目、提供 `/xxx` 命令与自定义会话条目；Pi Packages 经 npm/git 安装分享；Skill 是模型可见的文本资源（system prompt 索引 + `/skill:name` 全文注入），不是工具调用。harness SDK 的搜索接口未接入 TUI 主路径，细节见末尾小节。证据：主链确认（静态源码）。链接：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)、[Agent 角色调查笔记](../Agent角色/Pi-Agent角色配置调查笔记.md)、[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)。

- **子 Agent 与多会话边界**：`createAgentSession` 可被扩展用作子 Agent 循环（共享相同工具循环），子 Agent 默认继承分发会话的当前模型与思考等级；单会话单 agent 循环（activeRun 守卫），运行中可投递 steer/followUp。无内置"把当前会话委托给子 Agent"的配置，UI 层面无多 Agent 编排与多会话并行，细节见末尾小节。证据：静态源码确认。链接：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。

### 渠道与调度

- **LLM 渠道与 Provider 管理**：Provider 在代码中注册，每个 Provider 固定一个 id，`providers/all.ts` 构造 40 个，KnownProvider 枚举也是 40 个；Radius 网关是唯一可多实例化的入口，由 radiusProvider 工厂按 id 创建。Endpoint 只是 Model 上的 baseUrl 字段，没有独立实体。

  模型目录由四层信息合并，后一层覆盖前一层：

  1. 构建期的内置目录，由 gitignore 管理
  2. 启动期从 pi.dev 拉取远端目录，按 ETag 叠加
  3. 用户的 `models.json` 定义与 modelOverrides
  4. 扩展注册

  `~/.pi/agent/models.json` 是唯一直接定义 Provider 的持久化入口。TUI 里 `/login` 与 `/logout` 处理凭据，`/model` 做模型选择，`/reload` 重载配置。

  渠道配置编辑器未找到；p2 的 Web 端只有模型选择器与登录页，Provider 定义仍来自 models.json 或扩展，细节见末尾小节。证据：静态源码确认（"未找到"按本次检索范围表述）。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

- **凭据、Header 与安全边界**：凭据按 Provider 一粒存于 `~/.pi/agent/auth.json`（0600 权限 + proper-lockfile 文件锁，每 Provider 一文件记录 api_key 或 oauth access/refresh/expires）；解析优先级为显式 apiKey > 已存凭据 > 环境变量/ambient（AWS profile/ADC），已存凭据刷新失败不回退环境变量；models.json 内嵌凭据支持明文/`$VAR` 插值/`!command` 取值三条路径。凭据静态未加密；`auth print-api-key`/`print-bearer-token` 是显式导出路径，静态存储与日志未见自动脱敏。证据：静态源码确认。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

- **协议适配与请求组装**：`packages/ai/src/api/` 下 11 个协议实现（openai-completions/openai-responses/openai-codex-responses/azure-openai-responses/anthropic-messages/bedrock-converse-stream/google-generative-ai/google-vertex/mistral-conversations/pi-messages/cloudflare-gateway-binding），每个模块导出 `stream`/`streamSimple`；OpenAI-compatible 按 provider 名 + baseUrl 特征自动探测兼容开关（developer role、thinking 格式、cache 控制等），`compat` 可显式覆盖；订阅制标记（GitHub Copilot/Kimi Code/OpenAI Codex/xAI 的 OAuth 标记 isSubscription），footer 只对已知订阅制显示 `(sub)`。证据：静态源码确认。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

- **重试、限流与故障转移**：常规重试分 SDK、消息与会话三层；OpenRouter/Vercel Gateway 把路由策略交给聚合服务。客户端没有通用跨 Provider failover 或多 Key 池，但 Anthropic Messages 可按模型元数据请求服务端 refusal fallback，并按实际返回模型计费；中途切换会被拒绝。上下文溢出走压缩后单次恢复。证据：主链确认（静态源码）。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。

- **模型选择与解析**：选定的模型写进会话状态，以 `model_change` 条目持久化，回放会话时据此恢复。命令行解析由 `resolveCliModel` 负责，支持四种指定方式：

  - `--provider` 与 `--model` 组合
  - `provider/model` 规范引用
  - 裸模型 id：有歧义时报错，或按唯一已认证的 Provider 消歧
  - 部分匹配：优先 alias，其次取日期最新的版本

  `--models` 与作用域支持 glob 模式和 `:thinkingLevel` 后缀。初始模型按以下优先级确定：

  1. CLI 参数
  2. scoped models
  3. 设置中的默认值
  4. 由 `defaultModelPerProvider` 匹配到的首个可用模型
  5. 第一个可用模型

  模型路由交给上游聚合服务执行。证据：静态源码确认。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

- **连接检测与可观测性**：`checkAuth` 检查凭据完整性（存储/环境/命令源），CLI `pi auth check` 返回 ready/not_ready/invalid；用量与成本按模型价格表 `calculateCost` 计算，footer 展示 token/成本、`/session` 输出统计；`packages/telemetry` 是无 exporter、无全局 span 状态的 vendor-neutral 契约包，无会话数据上报路径。无独立真实连接测试入口（checkAuth 不发真实请求），细节见末尾小节。证据：静态源码确认。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)、[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)。

### 独特与差异化能力

以下能力卡保留[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)的证据状态。五个第三批候选中四个已由现有通用类目完整覆盖（归并已有类目），补查新确认的产品面是"会话数据生产与分享"。

- **会话数据生产与分享（研究数据发布候选）**：`主链确认`（仓库内）/ `外部依赖`（HF 发布端）。仓库内贯通 JSONL 会话、HTML/JSONL 导出与 `/share`：优先创建 Radius 组织 artifact，缺少凭据时回退 secret Gist；伴生工具 `badlogic/pi-share-hf` 承担 Hugging Face 发布。发布端未验证。链接：[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)、[对话导出与分享调查笔记](../对话导出与分享/Pi-对话导出与分享调查笔记.md)。

- **已归并到现有类目的能力**（状态：`归并已有类目`，不重复展开）：
  - **自扩展 Agent harness**：扩展系统（registerTool、before_agent_start、custom 条目、Pi Packages）归并 Agent 工具/Agent 角色类目；harness 会话存储抽象已迁到 `packages/durable`，在会话与消息管理笔记 §12 有交接记录。
  - **终端组件树**：pi-tui 差分渲染库是消息渲染器笔记核心内容。
  - **分支会话**：归并会话与消息管理类目（branch/createBranchedSession/forkFrom/branchWithSummary）。
  - **容器化**：README 与 `docs/containerization.md` 的三种模式（Gondolin 扩展、Plain Docker、OpenShell）记录的是部署方式，相关细节见 Agent 工具与生成式输出。
  - 链接：[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)。

## 工程与基础设施摘要

**仓库分布**

- 统一统计：7,386 个跟踪文件，6,416 个源码文件、1,339,212 行；文档 308 份，测试识别 3,308 个文件、679,732 源码行。p4（344,498 行）是最大源码区域，随后为 Chord、coding-agent 和 p2。见 [仓库分布](../仓库分布/Pi-仓库分布调查笔记.md)。

**应用界面基础设施**

- **p4 原生宿主**：macOS 窗口共享本机 Pi 启动对象；Windows 提供 WebView2 与 MSIX 更新链，当前使用替身通道。见 [应用界面基础设施](../应用界面基础设施/Pi-应用界面基础设施调查笔记.md)。

下列 TUI 机制对应 2026-11 快照。

- **自研 TUI 框架**：终端 UI 由 `packages/tui` 自行实现，走差分渲染路线，未使用 Ink、blessed 或 react。库提供 regular 与 fullscreen 两种屏幕模式，用 overlay 栈与单焦点模型管理浮层；常规选择器通过编辑器插槽把编辑器替换成选择器组件显示，真正悬浮的 overlay 只用于 fullscreen 搜索框与扩展 API。渲染按 16ms 最小帧间隔节流，输入路径则立即渲染。
- **反馈、主题与输入基础设施**：反馈统一为三类：聊天区状态文本（`showError` 显示错误、`showWarning` 显示告警、`showStatus` 显示一般状态，连续状态复用末行防止刷屏）、fullscreen flash（相当于 Toast，仅 TuiAltScreen 提供）与 OSC 9;4 终端进度条。

  主题由 JSON token 与全局单例实现，跨模块加载器共享；支持 24 位与 256 色两级终端色彩降级、var 引用与循环检测、`light/dark` 自动模式，自动模式的三级终端主题检测依次为 DSR 996 与 OSC 2031 通知、OSC 11 背景色、COLORFGBG 兜底；自定义主题文件可热重载。主题来源包括内置、`~/.pi/agent/themes` 目录、设置中的 themes 键、`--theme` 参数、npm 包与扩展，共六路；选择时先预览、确认后才持久化。
- **键盘与剪贴板**：键盘由统一注册表管理（TUI 层 + coding-agent 层模块声明合并），支持 `keybindings.json` 用户覆盖与同键冲突检测，组件只经 `keybindings.matches` 消费不硬编码；剪贴板在 native 插件、平台命令与 OSC 52 之间多层回退，图片按 Kitty/iTerm2 能力渲染、无协议时文本替代；终端能力探测保守（tmux/screen 下关闭图片与 OSC 8 超链接）；错误兜底为进程级 uncaughtException 恢复终端与 EIO 紧急退出，渲染层超宽行写 crash log 后 throw，无组件级错误恢复。无主题市场/壁纸/字体/密度/圆角设置。
- **p2 的 Web 界面**：`apps/p2` 用 React 19 与 Chord 插件构建 Web host，Web 端自有组件（如 `ModelPicker.tsx`）与打包流程，与 TUI 不共享组件树。
- 证据状态：静态源码核对（视觉/焦点/键盘/终端能力需运行验证）。链接：[应用界面基础设施调查笔记](../应用界面基础设施/Pi-应用界面基础设施调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)、[消息渲染器调查笔记](../消息渲染器/Pi-消息渲染器调查笔记.md)。

## 已知边界与待验证事项

**声明不符**

- 本汇总无"声明不符"项（0 项）；来源笔记未记载文档/注释与实现不一致且以可执行路径为准的案例。

**暂缓与外部依赖**

- **HF 数据集发布（暂缓）**：`badlogic/pi-share-hf` 不在本仓库，其读取格式、去重与推送行为未验证；研究数据发布闭环完整度依赖仓库外消费事实，本仓库只承担"生产与导出"侧，无法在本仓库验证。来源：[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)、[对话导出与分享调查笔记](../对话导出与分享/Pi-对话导出与分享调查笔记.md)。
- **Radius artifact 与 Gist 平台语义**：Radius 的组织可见 artifact 的实际访问范围、留存和删除路径，以及私密 Gist 回退路径的匿名可访问性、保留期与删除路径，都属于外部平台行为，需实际运行 `/share` 验证。来源：[对话导出与分享调查笔记](../对话导出与分享/Pi-对话导出与分享调查笔记.md)。

**旧快照的 CLI/TUI 与 p2 调查边界**

- MCP 的端到端 OAuth、远端环境与服务器兼容性尚未运行验证；coding-agent 从配置到工具注册、可用性复查、调用与限界回注这条链已在静态源码上走通。来源：[仓库分布调查笔记](../仓库分布/Pi-仓库分布调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。
- 按工具或风险分级的常驻审批策略与确认框式授权 UI。审批只经由 `beforeToolCall` 回调钩子，扩展没有注册钩子时工具直接执行。来源：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)。
- 渠道配置编辑器。TUI 只处理凭据、模型选择与重载；p2 的 Web 端只有模型选择器与登录页，渠道定义仍来自 models.json 或扩展。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。
- 通用客户端侧跨 Provider 自动故障转移、多 Key 池与轮询仍未找到；Anthropic 服务端 refusal fallback 是限定模型与限定协议的例外。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。
- 消息级搜索接入 CLI/TUI 主路径：p2 的搜索插件有 SQLite FTS5 消息检索，CLI/TUI 仍只有会话级扫描；durable 的 `src/search.ts` 做的是工具 BM25 检索。来源：[会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)、[独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)。
- 内置子 Agent 委托配置与 UI 层多 Agent 编排：子 Agent 由扩展经 `createAgentSession` 自建，没有内置委托入口；单会话单 agent 循环，也没有多会话并行 UI。来源：[Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。
- 导出与分享环节没有隐私提示，也没有脱敏：HTML/JSONL 原样携带 system prompt、thinking 全文、bash 命令与输出、文件路径与图片，Radius 分享还附加激活工具 schema；`/share` 之前没有内容确认或警告，来源笔记判断隐私护栏是有意为之还是疏漏、本次无从判断。来源：[对话导出与分享调查笔记](../对话导出与分享/Pi-对话导出与分享调查笔记.md)。
- 以下入口尚未提供：
  - 独立"续写到消息末尾"入口，续写经分支或新消息完成；
  - `/system-prompt` 查看命令；
  - 消息就地编辑，历史按追加方式组织；
  - 独立真实连接测试入口，`checkAuth` 不发真实请求；
  - `/settings` 之外的渠道级配置 UI。

  来源：[对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)、[Agent 角色调查笔记](../Agent角色/Pi-Agent角色配置调查笔记.md)、[LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)。

**尚待运行观察的共性维度**

- 各来源均为静态代码调查，未启动产品、运行测试或提交真实模型请求。p4 的邀请及凭据登录、云备份恢复、远端终端重连与并发仍待目标环境验证。
- TUI 视觉/键盘/焦点/IME/OSC 序列与图片能力/终端模拟器差异需运行验证；流式帧率、闪烁与长会话滚动性能未测量。
- `/share` 端到端 Radius artifact 流程与 Gist 回退流程（后者依赖本机 gh 与 GitHub 账号）、HTML 导出浏览器端行为（template.js）、`estimateTokens` 与真实计费偏差、压缩后模型侧多轮一致性、多实例并发写会话文件、sqlite 后端集成路径均未运行验证。
- 容器化模式（Gondolin/Docker/OpenShell）在仓库内仅有部署文档，未做运行验证；`/trust` 各入口对资源加载的完整影响未逐条验证。
- 与特色贡献统计的衔接：会话数据生产与分享应从 `入口确认` 调整为仓库内 `主链确认`、HF 发布端外部依赖；durable/p2 多进程会话可新增为多表面连续性候选。相关共享统计本任务未修改。

## 来源笔记索引

- [Agent 工具调查笔记](../Agent工具/Pi-Agent工具调查笔记.md)：工具定义/注册/注入/协议/校验/编排/审批/执行边界/结果回注，MCP 内建连接与 codemode 嵌套工具、durable 重放策略。
- [Agent 角色调查笔记](../Agent角色/Pi-Agent角色配置调查笔记.md)：角色数据模型、SYSTEM/AGENTS 文件链、提示词拼装、模型与生成参数、运行时可见性。
- [Chat 调查笔记](../Chat/Pi-Chat调查笔记.md)：端到端聊天主链、核心对象与状态权威、压缩/重试/分支/导出概览与横向对比索引。
- [Chat UI 调查笔记](<../Chat UI/Pi-ChatUI调查笔记.md>)：TUI 工作台、输入区与命令面板、会话选择器与搜索、树导航、fullscreen、状态行、steer/followUp 界面、bash 交互、退出。
- [LLM 渠道管理调查笔记](../LLM渠道管理/Pi-LLM渠道管理调查笔记.md)：Provider/Endpoint/凭据概念模型、配置与各管理入口、协议 Adapter、运行时选路、重试与故障转移、可观测性。
- [仓库分布调查笔记](../仓库分布/Pi-仓库分布调查笔记.md)：仓库形态与量级、语言与文档/测试分布、跨平台组织。
- [会话与消息管理调查笔记](../会话与消息管理/Pi-会话与消息管理调查笔记.md)：会话/消息/分支数据模型、JSONL 持久化与迁移、生命周期、列表搜索、一致性、绑定与导入导出。
- [对话导出与分享调查笔记](../对话导出与分享/Pi-对话导出与分享调查笔记.md)：HTML/JSONL 导出口径、导入往返、Radius artifact 与 Gist 回退分享、HF 发布交接、隐私与安全、测试。
- [对话请求与上下文调查笔记](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)：发送主链路、上下文拼装、token 估算与自动压缩、agentLoop 工具循环、流式事件、abort/重试/steer/followUp。
- [应用界面基础设施调查笔记](../应用界面基础设施/Pi-应用界面基础设施调查笔记.md)：自研 TUI 装配、overlay/浮层、通知与错误反馈、主题 token 体系、响应式、剪贴板/图片/键盘基础设施。
- [消息渲染器调查笔记](../消息渲染器/Pi-消息渲染器调查笔记.md)：终端组件树、事件驱动全量重建、Markdown/代码/LaTeX 管线、工具与附件节点、性能策略与扩展机制。
- [独特功能调查笔记](../独特功能/Pi-独特功能调查笔记.md)：会话数据生产与分享（研究数据发布候选）及归并项盘点、telemetry 契约说明。
- [生成式输出与运行时调查笔记](../生成式输出与运行时/Pi-生成式输出与运行时调查笔记.md)：输出协议与对象模型（G2）、文件写入与 diff、执行环境、持久化恢复、模型回流、生命周期与缺失项。
