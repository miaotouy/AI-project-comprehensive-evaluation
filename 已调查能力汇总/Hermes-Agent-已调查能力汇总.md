# Hermes-Agent 已调查能力汇总

> 汇总对象：`Hermes-Agent`（远端仓库 `https://github.com/NousResearch/hermes-agent`，产品命令 `hermes`）
>
> 汇总更新日期：2026-12-11
>
> 依据：仓库分布、Agent 工具、主动 Agent 与后台任务、对话请求与上下文使用 `46f3e49067d81a3f868177cdbefe7e92fb6f2574`；其余 12 个类目使用 `71736c9f32597bbca9d89cede5aa136e55946b2f`，均为 main（完整清单见文末）
>
> 汇总方法：按功能合并来源，分列两套代码快照的证据；使用 Git 跟踪树统计与静态调用路径
>
> 汇总范围：现有 16 个专题的机制与工程组织；产品结构与设计基因另行调查
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

Hermes Agent 在 CLI、TUI、桌面、Web 与消息网关之间复用 Python Agent 核心。客户端负责交互和展示，规范 Gateway 持有会话运行权威，SQLite 保存输入受理与会话记录。Agent、调度器、前端与文档同仓。来源：[对话请求与上下文](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)、[仓库分布](../仓库分布/Hermes-Agent-仓库分布调查笔记.md)。

## 完成度速览

功能摘要以“主链确认”“静态源码确认”“入口确认”和“归并已有类目”区分证据成熟度。协议契约、同一能力的新增控制面和工程统计不重复计为独立产品能力；声明不符、外部依赖、已回退实现和候选观察也不混入功能能力正文，集中在文末“已知边界与待验证事项”。

**2026-12-11 快照**：仓库分布、工具目录与分发、heartbeat 与 cron、规范 Gateway 的对话请求主链。以下条目以「12 月快照」标注。纯静态证据，目标环境的重连、投递和第三方服务仍待验证。

**11 月快照**：其余专题条目按各篇原有证据强度记录，涵盖交互界面、会话资料、角色、渠道、输出、检索及外部协作。专项未覆盖的实现以来源笔记的范围为准。

## 功能能力摘要

### 角色与上下文

- **分层角色机制**：角色没有独立的配置对象，由多个互补的提示词机制按"身份 → 命名模板 → 全局/会话覆盖 → 运行时注入"的顺序分层叠加，下层提供默认值，上层按需覆盖：

  - 身份：`$HERMES_HOME/SOUL.md` 是主身份文件，文件缺失时回退到硬编码的 `DEFAULT_AGENT_IDENTITY`。
  - 命名模板：personalities 提供具名模板（内置 14 个），用户可按名覆盖。
  - 全局覆盖：`agent.system_prompt` 供用户手动 overlay，人格代码永不写入。
  - 选中名：`display.personality` 保存选中的模板名，并成为权威来源。
  - 渠道覆盖：`ChannelOverride` 在渠道级覆盖。
  - 隔离包：Profile 把上述配置构成完整隔离单元。

  人格文本经 ephemeral system prompt 在运行时追加，不进缓存，也不进轨迹。证据：主链确认（静态源码阅读）。链接：[Agent 角色调查笔记](../Agent角色/Hermes-Agent-Agent角色配置调查笔记.md)、[Chat 调查笔记](../Chat/Hermes-Agent-Chat调查笔记.md)。
- **系统提示词三层拼装与缓存**：`build_system_prompt_parts` 把系统提示词拆成三档，每会话只构建一次并缓存，仅在上下文压缩时重建：

  - stable：身份与指引，字节稳定以保住前缀缓存；
  - context：与工作目录相关，承载上下文文件；
  - volatile：技能索引、记忆与时间戳。

  完整构建结果写入 `system_prompts` hash 去重表，会话行引用 model/model_config 快照。证据：静态源码阅读确认（未运行）。链接：[Agent 角色调查笔记](../Agent角色/Hermes-Agent-Agent角色配置调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)。
- **上下文与预算（12 月快照）**：Agent 绑定当前会话与历史，再合并用户输入、记忆、附件及 Gateway 附注；请求前和工具回合后各有预算处理。来源：[对话请求与上下文](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)。
- **会话级绑定与覆盖优先级**：模型、人格与提示词的绑定粒度都在会话级，`model_override` 等字段按会话保存；模型优先级按"会话 > 渠道 > 全局"解析，运行中用 `/model` 切换会以 `model_switch` 时间线条目写入历史，且不计入 user 轮计数。证据：静态源码阅读确认（未运行）。链接：[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)、[Agent 角色调查笔记](../Agent角色/Hermes-Agent-Agent角色配置调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)。

- **记忆与跨会话检索的三条路径**：内置 `MEMORY.md`/`USER.md` 在下一会话以冻结快照进入系统提示词；可选外部 MemoryProvider 在每轮用户消息前预取上下文并附加到该轮 API sidecar，完成回合后异步写回；`session_search` 则以 SQLite FTS5 搜索会话并返回命中锚点窗口，支持时间边界、整条 lineage 排除和无命中时的 OR 放宽提示。三者均不是统一文档知识库或固定多阶段认知编排。证据：静态源码确认（未运行）。来源：[检索增强与认知编排调查笔记](../检索增强与认知编排/Hermes-Agent-检索增强与认知编排调查笔记.md)。

### 会话与消息

- **状态权威与双 ID 身份**：会话与消息以 SQLite `state.db` 为唯一事实源，进程内的 UI 句柄 sid 与持久化的 `session_key` 分开保存。压缩轮转时，新会话通过 `parent_session_id` 指向父会话，父会话写入结束时间与 compression 结束原因，由此连成轮转链；跨轮转不变的稳定标识是由此派生的只读字段 `_lineage_root_id`，桌面端的 pin、路由匹配与草稿作用域都以它为键。证据：主链确认（静态）。链接：[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)、[Chat 调查笔记](../Chat/Hermes-Agent-Chat调查笔记.md)。
- **会话生命周期（11 月快照）**：会话按需创建，恢复沿压缩谱系找到当前记录；关闭、归档与硬删除是三类操作。来源：[会话与消息管理](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)。
- **输入与恢复（12 月快照）**：规范 Gateway 用稳定输入 ID 受理并排队。兼容桥在规范 owner 可用时可转发合格的纯文本；终态回执可附结构化结果及用量。事件缓冲不足时重新加载会话快照。来源：[对话请求与上下文](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)。
- **消息数据模型与持久化**：`messages` 表一行一条消息，内容字段为 role、content、tool_calls 与 reasoning，另有四个字段决定消息如何保留与回放：

  - `active`：软删除标记；
  - `compacted`：压缩归档标记，归档后仍可搜索；
  - `display_kind`：该行的展示类型；
  - `api_content`：发往 API 的字节保真 sidecar，恢复时原样返回。

  落盘采用"单事务批量 + 内存 marker 去重"的原子配对契约，提交与工具进展都能留下持久记录，增量 flush 用于应对工具杀死进程的场景。证据：静态源码阅读确认（未运行）。链接：[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)。
- **编辑、重试、续写与分支**：编辑以"截断 + 重发"实现，提交截断需要显式 `confirm_truncate`，没有单消息原地编辑或删除的 RPC。三套重试实现共享同一语义：截断到最后一个真实 user turn 后重发；续写没有独立命令，发送普通 prompt 文本 "continue" 即可。分支由 `session.branch` 建立新 session_key 并加 `_branched_from` 标记，标题追加 `#N`；截断重发带归档语义，旧轮次落盘为可搜索的归档行。证据：静态源码阅读确认（未运行）。链接：[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)、[对话请求与上下文调查笔记](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)。
- **标题机制（两段式 + 带来源）**：会话首个 turn 的 prologue 即得 derived 即时标题（确定性派生、无模型调用），后台线程用小模型升级为 llm 标题；标题带 provenance（derived < llm < user），`set_auto_title` 单事务 compare-and-swap 防自动覆盖，用户 `/title` 永不被覆盖；压缩轮转携带标题与 provenance 不变。证据：静态源码阅读确认（未运行）。链接：[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)。
- **列表、分页与搜索**：会话列表由 `list_sessions_rich` 用一次查询完成预览拼接、置顶回填、按压缩链 tip 的最近活跃排序与逻辑去重；REST 接口按 limit/offset 分页，侧栏按 profile 分片翻页。消息搜索走 FTS 四路矩阵，依次是 unicode61 基表、CJK bigram、trigram 与 LIKE 兜底；其中 trigram 会跳过 `role='tool'` 行，这类行约 90% 字节是机器噪声。跨会话检索由 `session_search` 承担，带谱系去重与锚定窗口。证据：静态源码阅读确认（未运行）。链接：[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)、[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- **对话导出与导入**：两条按需快照路径与一条结构化导出子系统，支持 jsonl / md / qmd / html / trace；结构化导出附带由消息时间戳派生、明确标为不完整的文本无关 timing evidence。JSONL 可往返导入，桌面还可只读发现 Claude Code/Codex CLI 会话并作为不可信静态历史导入，不继承凭据、审批或活动工具。E3 图片分享与 E4 对话链接分享未覆盖。证据：静态源码调查确认（未运行）。链接：[对话导出与分享调查笔记](../对话导出与分享/Hermes-Agent-对话导出与分享调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)。

### 生成与创作

- **生成式输出与 Artifact（能力等级 G3）**：桌面渲染器对模型输出流中的代码围栏做事后启发式检测，按 html、svg 与代码等四类的体积和行数门槛判断，并用散文排除与语言黑名单避免误触发；围栏收尾后注册为 artifact 卡片。HTML 运行在带 `sandbox="allow-scripts"` 的 iframe 中，URL 类内容运行在沙箱 webview 中，注册表按版本记录、只驻留内存，以聊天记录为事实源。模型通过 desktop_preview 的 open、close、read 动作操作并读取会话作用域的预览，也能读取终端与磁盘文件。artifact 不能被模型寻址，也不能由用户编辑，没有 notebook、画布或白板形态，细节见末尾小节。证据：主链确认（静态走通）。链接：[生成式输出与运行时调查笔记](../生成式输出与运行时/Hermes-Agent-生成式输出与运行时调查笔记.md)。
- **MEDIA: 媒体输出协议**：模型与工具可通过 `MEDIA:` 加绝对路径这一纯文本标记向平台交付媒体，消息平台把它拦截为原生附件，桌面渲染器把该标记行改写为媒体链接并渲染播放器。递送前先解析路径并确认文件存在；缓存根与操作者白名单根内的文件直接放行。根外文件在默认模式下按拒绝路径表检查；严格模式还要求处于配置的新鲜度窗口内，默认 10 分钟。图像附件另有 sub-2MP 默认 upscale 后处理。证据：静态源码确认（未运行）。链接：[生成式输出与运行时调查笔记](../生成式输出与运行时/Hermes-Agent-生成式输出与运行时调查笔记.md)。
- **消息渲染体系**：四套渲染面共享同一 `tui_gateway` 后端，各自的实现不同：TUI 用自研的 `markdown.tsx` 行状态机解析 Markdown，不依赖第三方库；桌面用 Streamdown 配合 Shiki 与 KaTeX；Web 只做极简辅助渲染；经典 CLI 与 gateway 仅记录边界。流式渲染采用先缓冲后分段的模型：`message.delta` 先累积到 streaming 状态对象，收到 `message.complete` 后定稿并去重。列表层 TUI 自建虚拟化，桌面则用渲染预算配合 `content-visibility`。安全侧有链接协议白名单与 iframe sandbox 隔离，`dangerouslySetInnerHTML` 只用于 3 处 SVG 片段与 artifact 预览。证据：静态源码阅读确认（DOM/视觉未运行验证）。链接：[消息渲染器调查笔记](../消息渲染器/Hermes-Agent-消息渲染器调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)。
- **Composer 与输入（草稿、附件、发送配置）**：草稿按会话持久化在 localStorage，上限 50 条、只存文本，跨窗口靠 storage 事件同步，压缩轮转时随 tip 迁移，附件只驻留内存、不落盘。拖放附件按来源分流：应用内路径转成内联 `@file:` 引用，OS 文件进附件管线，目录转成 `@folder:`，图片转成 base64 缩略图。斜杠命令在客户端侧编目与派发；发送调用 `prompt.submit`，带 1800s 超时、busy 门控、storedId 与 runtimeId 的配对校验，以及会话切换时的 drift 守卫。证据：静态源码阅读确认（未运行）。链接：[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)、[对话请求与上下文调查笔记](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)。
- **语音会话**：桌面 Composer 同时支持传统 STT → Hermes → TTS 与 GPT-Live 全双工前端；实时音频引擎负责麦克风/扬声器和打断，真实任务仍连同近期文本上下文委托给当前 Hermes 会话，由当前模型与工具集执行。证据：静态源码阅读确认（WebRTC 与真实音频未运行）。链接：[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)、[应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)。

### Agent 运行时与外部协作

- **目录与工具执行（12 月快照）**：Python Agent 按工具集、可用性和上下文装配目录。达到阈值时，通过搜索桥延迟加载部分 schema；直接调用本会话的延迟工具也转入同一桥。调用先保存再执行，结果按调用 ID 回到模型。来源：[Agent 工具](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)。
- **代码内核与委派专题（11 月快照）**：代码内核的扩展证据见[生成式输出与运行时](../生成式输出与运行时/Hermes-Agent-生成式输出与运行时调查笔记.md)，委派证据以会话和 Chat UI 笔记为主。
- **子代理委派与实时控制**：`delegate_task` 创建占 DB 行的子会话，子会话拥有独立的 session 与 terminal，并支持结构化输出；当前会话还能按运行代际枚举 live roster、读取有界的 transcript tail，并对子 Agent 执行 steer 或 interrupt。已经结束、来自其他会话或代际失效的子 Agent 不再暴露内容。证据：静态源码阅读确认（未运行）。链接：[Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)。
- **外部执行体与控制面（多表面）**：桌面、TUI 与 Web 复用同一套 Python Agent、profile 数据库与 lineage；常规桌面本地路径连接规范网关，legacy tui_gateway 桥保留原有控制协议，两边方法名相同，受理与恢复契约需要分别看待。`acp_adapter/` 把 Hermes 作为 ACP agent 暴露给 VS Code、Zed、JetBrains 等外部宿主。REST API gateway 提供三类接口：

  - 补全与响应：`/v1/chat/completions`、`/v1/responses`；
  - 运行：`/v1/runs`，配合 SSE 订阅；
  - 会话管理与 cron。

  新客户端接入需经 DM Pairing 的一次性配对码授权，正在运行的 turn 可以被新客户端收养为 adopted running turn。消息平台 gateway 的 20+ 平台为入口确认，逐 adapter 细节见末尾小节。证据：主链确认（静态）/ 消息平台为入口确认。链接：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/Hermes-Agent-外部执行体与应用协作调查笔记.md)、[Chat 调查笔记](../Chat/Hermes-Agent-Chat调查笔记.md)。
- **Connector 与 Vault 边界**：`manage_connections` 统一托管应用和 MCP 的安装、启用与授权，模型只收到后端 operation 终态，不接触授权链接；profile 本地 Vault 用 Fernet 保存登录、支付卡与地址，模型只见 opaque handle 和非秘密元数据，真实字段在服务端按 origin 填入浏览器。证据：静态源码阅读确认（未运行）。链接：[Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)、[应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)。

### 渠道与调度

- **LLM 渠道与 Provider 管理**：Hermes 没有独立的"LLM 渠道"实体，Provider 由声明式 `ProviderProfile` 标识与凭据注册表构成，用户实例化的对象是 `providers:` 与 `custom_providers:` 下的一组端点参数：base_url、key_env 或 api_key、extra_headers；所谓"渠道"即 Provider 标识、一个 base_url 与一份凭据的组合。模型目录分静态表、远端拉取与用户输入三层；协议适配集中在 `agent/transports/`，按 api_mode 注册分发，覆盖 OpenAI 兼容、Anthropic、Responses 与 Bedrock。运行时由 `resolve_runtime_provider` 产出运行时 dict。管理入口在三端并不对称：Desktop 的自定义端点页支持完整 CRUD，CLI、TUI 与 Web 主要管理凭据、模型选择或整个 Profile，本次未找到同等粒度的端点 CRUD 页面。证据：静态源码阅读确认（未运行）。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Hermes-Agent-LLM渠道管理调查笔记.md)。
- **重试、Key 轮换与故障转移**：重试与恢复按层次自内向外叠加：SDK 内建重试、应用层重试、同一 Provider 多 Key 的 credential pool 轮换、跨渠道 fallback 链，最后由会话层恢复主通道。连续编号的环境变量（如 `KEY_2`、`KEY_3`）可以直接播种 Key 池，秘密本身留在环境或 secret manager，`auth.json` 只存引用；发现过程在第一个编号缺口处终止。fallback 重发存在重复计费可能（推断）；设置页探活验证的是凭据与端点连通，聊天可用性由请求链决定。证据：静态源码阅读确认。链接：[LLM 渠道管理调查笔记](../LLM渠道管理/Hermes-Agent-LLM渠道管理调查笔记.md)。

### 独特与差异化能力

以下能力卡保留[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)的能力卡标题与证据状态。四项主能力卡均达主链确认（静态证据）；共同前提是"prompt caching is sacred"——后台机制继承主会话运行时与提示缓存、对主对话零干扰。入口确认未闭合的候选（Tool Gateway、全局紧急停止）与声明/外部依赖边界不在此列，集中在文末"已知边界与待验证事项"。

- **能力一：闭环学习（后台记忆/技能复习 + /refine）**：主会话每积累 N 轮对话或 N 次工具迭代，就触发一次后台 fork 复习；fork 继承父会话的模型配置、凭据与已缓存的系统提示，因此命中同一份提示缓存。后台复习只放行 memory 与 skill_manage 两个工具（由线程级白名单控制），复习结果写入 MEMORY.md、技能目录或外部 provider。`/refine` 是用户显式触发同一 fork 的按需入口；复习失败只做捕获、不向外抛出，按 best-effort 处理。证据：主链确认（静态证据）。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)。
- **能力二：Skill 生命周期（创建-使用中改进-curator 维护）**：`skill_manage` 对模型暴露以 `operations` 批次提交的原子操作，单批最多 20 项，任一项失败则整批回滚；delete 必须独占调用，旧的平铺动作只用于历史重放。使用统计记录在 `.usage.json` 中；curator 采用惰性维护，只归档技能、不执行删除。证据：主链确认（静态证据）。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)。
- **能力三：持久记忆与用户建模**：记忆分两轨：内置的 `MEMORY.md` 与 `USER.md` 文件记忆注入 system prompt 的 volatile 段；外部后端通过 `MemoryProvider` ABC 接入，仓库内置 byterover 与 retaindb，Honcho、Mem0 等经 plugin-catalog 安装，同一时刻至多激活一个。模型写记忆可能被人审的写审批门拦下，用户执行 `/memory approve` 之后才落盘。跨会话用户建模的 dialectic 多轮推理由 Honcho 承担，本仓库只含接入链（建模质量见末尾小节）。证据：主链确认（内置）/ 入口确认（外部 provider）。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)、[Agent 角色调查笔记](../Agent角色/Hermes-Agent-Agent角色配置调查笔记.md)。
- **能力四：研究数据工具链（会话轨迹生产）**：打开 `save_trajectories` 开关（默认关闭）后，每轮会话按 ShareGPT 格式追加为 JSONL，成功与失败分别成文件；`trajectory_compressor.py` 保留首尾、只压缩中间段并替换为摘要。批量生产由 `batch_runner.py`、`mini_swe_runner.py` 与 `datagen-config-examples/` 一套配套组件承担。`hermes sessions export --format trace --upload` 把会话发布为 Hugging Face Agent Trace 数据集，默认私有并强制脱敏。证据：主链确认（保存/压缩）/ 入口确认（批量与数据集）。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)、[对话导出与分享调查笔记](../对话导出与分享/Hermes-Agent-对话导出与分享调查笔记.md)。
- **跨会话检索（session_search）**：FTS5 + 会话谱系去重 + 锚定窗口，属于闭环学习"搜索自己过去对话"的组成件，已并入学习闭环描述；同时是 `_AGENT_LOOP_TOOLS` 四个 agent-level 工具之一。证据：主链确认（静态证据）。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)、[会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)。
- **会话心跳（12 月快照）**：到期的 heartbeat 使用原会话的普通回合。Gateway 将同会话尚未执行的心跳合并，未开始的尝试可退回本次触发记录。来源：[主动 Agent 与后台任务](../主动Agent与后台任务/Hermes-Agent-主动Agent与后台任务调查笔记.md)。
- **目标质量门（`/goal`，候选能力）**：目标循环每次"可能完成"时用 judge 复查，并可配置确定性命令质量门，通过后才允许目标完成；续接提示只是普通用户消息，真实用户消息可抢占。证据：主链确认（静态证据）。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- **终端后端（6 类内建 + 插件后端）**：已归并到 Agent 工具类目：`tools/environments/` 下提供 local、ssh、docker、modal、daytona 与 vercel_sandbox 六种后端，Singularity 与 Apptainer 由插件提供；容器资源上限、execute_code 沙箱与容器风险豁免一并归在该类目。状态：归并已有类目。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- **Cron 与 Inbox（12 月快照）**：调度器按 Profile 领取独立 fire，Agent 工作由 Gateway 执行，调度侧负责落盘和投递。Inbox 指向运行会话；首次回复可切换为普通对话策略并续用其历史。来源：[主动 Agent 与后台任务](../主动Agent与后台任务/Hermes-Agent-主动Agent与后台任务调查笔记.md)。
- **verify-on-stop**：已归并到 Agent 工具类目（回合终止前对候选回复跑 run-recipe 检测与验证）。状态：归并已有类目。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- **委派 / 子 Agent、MCP、插件体系、人格系统**：已归并到 Agent 工具与 Agent 角色类目，本汇总不重写。状态：归并已有类目。链接：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。

## 工程与基础设施摘要

**仓库分布**

- **仓库规模（12 月快照）**：30,786 个 Git 跟踪文件，21,714 个源码文件、5,115,873 行；文档 1,602 份，测试 13,480 个文件、2,778,687 源码行。其中 Python 64.41%、TypeScript 32.16%、JavaScript 1.85%。源码行数最多的是 `tests/`，产品区域以桌面端为首。
- **独立前端与构建（12 月快照）**：Python 运行时由 setuptools 构建；桌面、TUI、Web、共享包和工程测试在 pnpm 工作区，文档站使用独立 npm 安装。来源：[仓库分布](../仓库分布/Hermes-Agent-仓库分布调查笔记.md)。
**应用界面基础设施**

- **三套界面与共享协议**：Electron 桌面、Ink TUI、Web dashboard 三端不共享组件实现，但共享后端皮肤/通知协议和由 Python Pydantic 契约生成的 JSON-RPC TypeScript/OpenRPC 描述；共享代码集中在 `apps/shared` 连接与协议层。证据：静态源码阅读确认。链接：[应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)、[Chat 调查笔记](../Chat/Hermes-Agent-Chat调查笔记.md)。
- **桌面端装配与公共设施**：应用根是贡献注册表驱动的 ContribController，pane / 标题栏 / 快捷键 / 命令面板 / 路由 / 主题全部走同一 area 注册 API，核心与插件同权、插件崩溃按 slot 降级；弹窗基于 Radix，提供专门的 Portal 容器解决弹窗内 Popover 的层级问题；Toast 双栈 + 后端 notice 映射；命令面板 ⌘K 为 Radix Dialog + cmdk 自研排序；多窗口（HUD/旁窗/quick/wake）与多 profile 独立二级 socket。证据：静态源码阅读确认（视觉未运行验证）。链接：[应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)、[Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)。
- **TUI 与 Web 的界面组织**：TUI 以单一 overlayStore 管理流内提示、浮层面板与 widget 模态三类形态，渲染用 Ink fork；Web dashboard 组件来自 `@nous-research/ui`，主题/Profile/SystemActions 走 context，PTY 嵌入真实 TUI。证据：静态源码阅读确认。链接：[应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)。
- **主题体系（三端不同权威源）**：三端主题哲学是"少量种子色 → 派生全部次级 token"（桌面 `--theme-*` → `--ui-*` color-mix、TUI mix 阶梯、Web palette 分层），但权威源各异——桌面按 profile 存于 localStorage、TUI 使用启动缓存和环境检测、Web 以服务端为权威；桌面另有完整 VS Code 主题市场链路（Gallery 查询、VSIX 下载、用户主题注册表），accent 设 WCAG AA 对比护栏。证据：静态源码阅读确认（视觉未运行验证）。链接：[应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)。

## 已知边界与待验证事项

### 声明不符

- README "the only agent with a built-in learning loop" 的强度超出可验证范围，但学习闭环本体在快照中有完整实现（按实现事实记录，不背书宣传强度）。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- agentskills.io 兼容为 README 声明，协议细节未核验。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- Collective Wisdom V1 曾在 `a6ee31f55a` 引入，随后由 `0dcadf6f41` 明确整包回退；独特功能笔记的 11 月快照记录了整包回退后的状态。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。

### 暂缓与外部依赖

- 暂缓：0 项。
- Tool Gateway（入口确认未闭合）：统一路由 Nous 托管后端（firecrawl 搜索、fal-queue 图像、openai-audio TTS/转写、modal 沙箱）的入口与 entitlements 门控已确认，完整凭据/订阅流未验证，依赖外部订阅。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)、[Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)。
- 全局紧急停止 `hermes pause` / `resume`（入口确认）：跨会话全局停止位属安全/可靠性机制，不进入用户可见产品特性统计。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- Honcho 用户建模（入口确认）：dialectic 多轮推理与持久结论在外部 Honcho 服务实现，本仓库只含接入链，建模质量与数据驻留未验证。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。
- 七终端后端中的 serverless 休眠唤醒（入口确认/外部依赖）：Modal/Daytona 的休眠-唤醒语义依赖外部服务，本仓库只验证到环境适配器层。来源：[独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)。

### 未覆盖类目

- 消息平台 gateway 20+ 平台（telegram/discord/whatsapp/slack/钉钉/企业微信/微信/飞书等）为入口确认，安装、endpoint 映射、线程回复与权限未逐 adapter 调查。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/Hermes-Agent-外部执行体与应用协作调查笔记.md)。
- relay connector 为实验性托管 gateway 形态，由外部 connector 拨号接入，标候选观察。来源：[外部执行体与应用协作调查笔记](../外部执行体与应用协作/Hermes-Agent-外部执行体与应用协作调查笔记.md)。
- E3 图片分享与 E4 对话链接分享：本次未找到（检索范围见来源笔记）。来源：[对话导出与分享调查笔记](../对话导出与分享/Hermes-Agent-对话导出与分享调查笔记.md)。
- artifact 注册表对模型不可见：无列出 artifact、读取版本源码、选择版本的模型侧通道；`[Preview: …]` 协议只有消费端、无生产端；无 notebook / 画布 / 白板运行时。来源：[生成式输出与运行时调查笔记](../生成式输出与运行时/Hermes-Agent-生成式输出与运行时调查笔记.md)。
- 检索与记忆：本仓未找到内置文档摄取、切块、Embedding 和向量库主链，也未找到召回结果自动驱动下一阶段查询的宿主协议；外部 MemoryProvider 的检索质量、索引结构、数据驻留和自动演化不在本仓已确认范围。来源：[检索增强与认知编排调查笔记](../检索增强与认知编排/Hermes-Agent-检索增强与认知编排调查笔记.md)。
- `display_type` 参数全树 grep 零命中。来源：[对话请求与上下文调查笔记](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)。
- Kanban 主链和外部适配器的当前运行契约仍待专项核对。Cron 的受理、执行与 Inbox 投递见[主动 Agent 与后台任务](../主动Agent与后台任务/Hermes-Agent-主动Agent与后台任务调查笔记.md)。

### 共性未验证

- 全部 16 篇来源笔记均为静态源码阅读，未运行应用、测试或真实模型请求；均已对齐代码快照 `71736c9f32597bbca9d89cede5aa136e55946b2f`，历史提交只用于确认当前实现的引入或回退来源。
- 本轮同步以路径级定向复核为主（模块归位、插件目录、后端数量、手工合并的插件准入），未逐行重读约 2.6 万提交范围的全部改动；前半组 7 篇由另一任务同步，行号引用统一按模块级定位。
- 未运行验证：运行行为（视觉效果、时序、性能、真实 Provider 流式）、多客户端/多窗口并发、键盘与无障碍、FTS 实际布局、崩溃重放端到端、后台复习 fork 成本、HF 轨迹上传实际行为、VS Code 市场端到端链路。
- 设置页连接测试与真实聊天链路走不同代码路径，测试覆盖的是连通性，真实可用性由聊天链路决定（已确认的工程边界）。来源：[LLM 渠道管理调查笔记](../LLM渠道管理/Hermes-Agent-LLM渠道管理调查笔记.md)。
- 与特色贡献统计的衔接：独特功能笔记建议新增主贡献候选（闭环学习、Skill 生命周期、研究数据工具链、会话心跳 + 目标质量门）与辅助贡献（持久记忆与用户建模），相关归并口径见[特色功能贡献统计](../AI客户端特色功能贡献统计.md)。

## 来源笔记索引

- [Agent 工具调查笔记](../Agent工具/Hermes-Agent-Agent工具调查笔记.md)：工具目录、延迟桥的参数与权限边界、执行和回注。
- [Agent 角色调查笔记](../Agent角色/Hermes-Agent-Agent角色配置调查笔记.md)：分层角色机制、SOUL/personalities/system prompt 拼装、模型/工具/记忆绑定、导入导出、配置 UI 与运行时可见性。
- [Chat 调查笔记](../Chat/Hermes-Agent-Chat调查笔记.md)：跨界面端到端聊天主链、核心对象与状态权威、编辑/中断/崩溃安全、压缩触发、搜索与标题机制。
- [Chat UI 调查笔记](<../Chat UI/Hermes-Agent-ChatUI调查笔记.md>)：桌面工作台页面结构、会话列表与搜索、Composer/草稿/附件、发送与流式反馈、消息操作与分支、状态所有权、键盘与响应式。
- [LLM 渠道管理调查笔记](../LLM渠道管理/Hermes-Agent-LLM渠道管理调查笔记.md)：Provider/端点/凭据概念模型、配置与各平台管理入口、凭据与脱敏、模型目录、transport 适配、运行时解析、多 Key/重试/故障转移、连接检测与可观测性。
- [仓库分布调查笔记](../仓库分布/Hermes-Agent-仓库分布调查笔记.md)：仓库形态与量级、语言分工、文档/测试分布、跨平台与入口组织。
- [会话与消息管理调查笔记](../会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md)：会话/消息/分支数据模型、事实源与持久化、生命周期、编辑重试分支、列表分页搜索、一致性、标题机制、Agent/模型/附件绑定。
- [外部执行体与应用协作调查笔记](../外部执行体与应用协作/Hermes-Agent-外部执行体与应用协作调查笔记.md)：多表面控制（桌面/TUI/Web/ACP/REST/消息平台）、身份与协议映射、执行与回流控制语义、权限与治理边界。
- [对话导出与分享调查笔记](../对话导出与分享/Hermes-Agent-对话导出与分享调查笔记.md)：/save 快照、sessions export 多格式、导入往返、内容口径、隐私安全、分享载体与访问控制。
- [对话请求与上下文调查笔记](../对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md)：提交入口与任务状态机、上下文拼装、预算与压缩、Provider 交接、流式事件、完成/中断/重试/续写、队列与后台生成。
- [应用界面基础设施调查笔记](../应用界面基础设施/Hermes-Agent-应用界面基础设施调查笔记.md)：应用装配、弹窗浮层、通知反馈、主题 token、响应式、桌面集成与浮层细节。
- [消息渲染器调查笔记](../消息渲染器/Hermes-Agent-消息渲染器调查笔记.md)：四套渲染面、输入模型、流式链路、列表窗口化、Markdown/代码/富文本管线、HTML 与安全隔离、性能策略与扩展方式。
- [独特功能调查笔记](../独特功能/Hermes-Agent-独特功能调查笔记.md)：闭环学习、Skill 生命周期、持久记忆与用户建模、研究数据工具链四项能力卡，以及 Tool Gateway、heartbeat/goal/estop 候选与归并项盘点（入口确认与候选明细见"已知边界与待验证事项"）。
- [生成式输出与运行时调查笔记](../生成式输出与运行时/Hermes-Agent-生成式输出与运行时调查笔记.md)：artifact 检测/预览/版本化、MEDIA 协议、模型回流、对象模型、执行环境与安全隔离、持久化与恢复。
- [检索增强与认知编排调查笔记](../检索增强与认知编排/Hermes-Agent-检索增强与认知编排调查笔记.md)：内置与外部记忆、跨会话 FTS5 检索、写回、注入、预算与恢复边界。
