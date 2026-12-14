# Pi Chat 概览

> 调查对象：`https://github.com/earendil-works/pi`（重点 `packages/coding-agent/src/core/`、`packages/agent/src/`）
>
> 调查更新日期：2026-12-11
>
> 代码快照：`ff33ef42c4bd762cecd6958e3aabbc8e684ceb05`（分支：`main`）；另标快照的小节单独取证，其余小节对应本行
>
> 调查方式：只读源码梳理 AgentSession、SessionManager、agent-loop 与交互模式的事件流；未运行交互会话；p4 等专题采用源码增量定向追踪
>
> 调查范围：会话/消息数据模型、生命周期与持久化、发送与流式主链路、上下文构建与压缩、分支与重试、列表检索、Agent/模型/工具绑定、核心 UI 交互；RPC/服务端模式的会话通道只说明调用关系；p4 的首发及会话投影见独立小节
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Pi 是命令行编码 Agent，对话能力由 `packages/coding-agent` 的 `AgentSession`（会话编排）与 `packages/agent` 的 `Agent`/`agentLoop`（LLM 工具循环）共同实现，交互层为 TUI（键盘工作流）与 print/json 两种非交互模式：

1. **会话是 JSONL 追加型树**：每个会话一个 `.jsonl` 文件（`~/.pi/agent/sessions/<编码cwd>/`），记录带 `id/parentId` 形成树，`leafId` 指针标识当前位置；分支只移动指针不修改历史（`core/session-manager.ts:844-854`）。
2. **消息是分块内容模型**：`AgentMessage` 区分 user/assistant/toolResult 与 custom/bashExecution/compactionSummary/branchSummary；assistant 内容是 `text/thinking/toolCall` 块数组，流式事件逐块上报。
3. **落盘在 message_end**：首条 user 或 assistant 消息即创建文件并写出缓存条目，此后追加；单纯启动设置留内存（[实现](../../pi/packages/coding-agent/src/core/session-manager.ts#L1161-L1206)）。
4. **主链路**：`session.prompt()`（扩展命令/钩子/skill 展开）→ `agent.prompt()` → `agentLoop` 驱动“流式生成—工具执行—结果回注”直到 `agent_end`（`packages/agent/src/agent-loop.ts:47` 的 agentLoop，内部 `runAgentLoop` :111）。

## 产品表面与系统边界

- **产品表面**：终端 TUI（底部多行 editor、`/` 命令与 fuzzy autocomplete、Ctrl+P 模型循环、状态行指示 Working/Retry/Compaction、可选 OSC 9;4 进度条）；fullscreen 视图支持 transcript 搜索（Ctrl+Shift+F）、半页/单行滚动、鼠标多击选词/选行与 Windows 右键粘贴；另有 print/json 非交互模式与 RPC 服务模式（RPC 仅从调用关系推断）。
- **系统边界**：模型推理由外部 provider 经 `packages/ai` 完成；会话事实源是磁盘 JSONL；单会话单 agent 循环，运行中可投递 steer/followUp，无多会话并行 UI；`bash` 执行内建于工具循环。

## 端到端聊天主链

```text
TUI 输入（interactive-mode.ts）
  -> AgentSession.prompt()（core/agent-session.ts:1116）
     扩展命令 / input 钩子 / skill+模板展开 / 模型认证校验 / 预压缩检查
  -> Agent.prompt()（packages/agent/src/agent.ts）
  -> runAgentLoop（`packages/agent/src/agent-loop.ts:111`）
     内层：streamAssistantResponse -> 工具执行（并行/顺序）-> ToolResultMessage
     外层：steer/followUp 队列排空 -> agent_end
  -> AgentSession._handleAgentEvent（agent-session.ts:610-681）
     扩展事件 -> 用户监听 -> message_end 落盘 -> 自动压缩/自动重试判定
  -> TUI requestRender 节流渲染（message_update 全量重建 assistant 组件）
```

## 核心对象与状态权威

- **SessionEntry 树**（`session-manager.ts:144-153`）：记录对话、设置、摘要、扩展与上下文编辑等条目类型，`custom` 不参与 LLM 上下文，`custom_message` 参与并控制 TUI 显示：
  - `message`、`thinking_level_change`、`model_change`、`compaction`
  - `branch_summary`、`custom`、`custom_message`
  - `label`、`session_info`、`context_edit`、`usage`
- **AgentMessage/AssistantMessage**（`packages/ai/src/types.ts:415-430`）：含 `content` 块数组、usage、stopReason、errorMessage；工具结果以独立 `ToolResultMessage` 成消息。
- **权威源**：磁盘 JSONL（`SessionManager` 追加写）；`leafId` 是分支位置权威指针；模型/thinking level 与会话级工具启用集（默认 `[read, bash, edit, write]`）绑定在会话状态；UI 状态行只是投影。

## 专项导航

- 会话与消息管理：[`../会话与消息管理/Pi-会话与消息管理调查笔记.md`](../会话与消息管理/Pi-会话与消息管理调查笔记.md)
- 对话请求与上下文：[`../对话请求与上下文/Pi-对话请求与上下文调查笔记.md`](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)
- Chat UI：[`<../Chat UI/Pi-ChatUI调查笔记.md>`](<../Chat UI/Pi-ChatUI调查笔记.md>)
- 消息渲染：[`../消息渲染器/Pi-消息渲染器调查笔记.md`](../消息渲染器/Pi-消息渲染器调查笔记.md)
- 横向对比：[`../会话与消息管理/会话与消息管理横向对比.md`](../会话与消息管理/会话与消息管理横向对比.md)、[`../对话请求与上下文/对话请求与上下文横向对比.md`](../对话请求与上下文/对话请求与上下文横向对比.md)、[`<../Chat UI/ChatUI横向对比.md>`](<../Chat UI/ChatUI横向对比.md>)；跨层综合结论见 [`../Chat/Chat横向对比.md`](../Chat/Chat横向对比.md)

## 关键能力与已确认边界

- 支持：
  - 分支：`branch`/`createBranchedSession`/`forkFrom`/`branchWithSummary` 四个入口，`/tree` 树导航与 label 书签；
  - 压缩与重试：`contextTokens > contextWindow - reserveTokens` 触发 compaction 自动压缩（默认 reserve 16384 / keepRecent 20000），溢出后“压缩+自动重试”，自动重试带 sleep 退避；
  - 运行中投递：steer/followUp；
  - 会话管理：删除（trash 优先）、HTML/JSONL 导出与 gist 分享；
  - 检索：列表并发扫描（上限 10）与 fuzzy/re: 搜索、fullscreen transcript 搜索与半页/单行滚动（Chat UI 笔记 §1/§4）。
- 历史采用追加存储，分支内的上下文编辑可以替换或排除模型所见内容。压缩重写请求上下文，旧条目仍可回溯；普通扩展条目、命令输出与扩展可见消息各有独立的可见和上下文规则。
- 续写通过分支或新消息完成。消息级全文检索见于 p2 的 SQLite FTS5 插件；CLI/TUI 的会话选择沿用列表扫描（见会话与消息管理 §5）。

## 未验证事项

- 未运行交互会话：流式节流、滚动、闪烁等视觉行为未实测。
- `estimateTokens` 与真实计费的偏差未验证；压缩后模型侧多轮一致性（thinking signature、cache 语义）未实测。
- RPC 模式（`modes/rpc/`）与 server/client 包会话通道仅从调用关系推断。

## 实验性 durable 聊天表面

默认产品主链仍由 coding-agent 的 JSONL v3 SessionManager 与 AgentSession 驱动。仓库另有 durable 链：`packages/durable` 提供持久 harness（Conversation、Task、Submission），`apps/p2` 是建在 Chord 插件上的应用，Web host 与 TUI host 各一个入口，每个会话一个 fork worker，崩溃后重启并把失败保留到重试，插件覆盖会话、搜索、共享、子代理、终端等（`apps/p2/README.md`、`apps/p2/src/hosts/session-workers.ts`、`packages/durable/README.md`）。

该链把会话事实源扩展到不可变 entry + commit、每 phase 的 checkpoint 与四类存储后端（Memory、JSONL、SQLite、IndexedDB）；它没有替换默认 CLI 的 v3 会话文件，p2 仍自称实验性原型。

## p4 的聊天主链

快照：`eefae9281172171e45e052d3bfbb0b089c1009bd`（main）。

p4 提供由 Chord 插件装配的 Web 聊天工作台，macOS 应用可承载本机 p4；前文的 CLI/TUI 与 JSONL 适用于 coding-agent。p4 首页在用户发送首条消息时，根据当前位置、会话默认值和可用模型创建会话工作区，拿到主对话的发送权限后提交首条消息，提交成功再切换到新会话。会话与输入的创建分两步处理；发送失败时，输入交回草稿。见 `apps/p4/plugins/coding/start-composer.tsx:92-117` 与 `apps/p4/plugins/coding/start-composer.tsx:191-213`。

聊天提交由会话对象用调用者身份生成作者标识，以「发送人＋请求 ID」标记请求，再经会话的 worker 进入 Durable。Durable 打开该会话自己的 SQLite 存储，决定何时推进回合；Transcript 读取会话 feed 的历史与实时视图，负责界面投影。服务端另有 SQLite 存储，用于会话工作区、访问关系等全局信息。见 `apps/p4/plugins/sessions/agent-conversation.ts:101-120`、`apps/p4/plugins/harness/runtime.ts:418-484`；两处存储入口见 [会话与消息管理](../会话与消息管理/Pi-会话与消息管理调查笔记.md)。

p4 连接同一在线会话，各发言人可在输入仍排队时撤回自己的输入；邀请与备份见 [对话导出与分享](../对话导出与分享/Pi-对话导出与分享调查笔记.md)，排队与撤回见 [对话请求与上下文](../对话请求与上下文/Pi-对话请求与上下文调查笔记.md)。本文未验证 p4 的实时重连、并发压测和全文检索覆盖范围。

## 关键源码索引

- `packages/coding-agent/src/core/agent-session.ts:2121`：prompt 主链路；`:1123` 事件处理与落盘
- `packages/coding-agent/src/core/session-manager.ts:988`：会话类；`:1173` 落盘时机；`:1916`/`:1937` 列表
- `packages/agent/src/agent-loop.ts:155-275`：工具循环；`:281-372` 流式转事件
- `packages/coding-agent/src/core/compaction/compaction.ts`：压缩阈值；`core/system-prompt.ts`：system prompt 拼装
- `packages/coding-agent/src/modes/interactive/interactive-mode.ts`：流式 UI 更新；`core/settings-manager.ts`：压缩/重试设置
