# AIO Hub Chat 概览

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：追踪桌面源码，并在同版本 Windows Tauri 主窗口用随附 CLI 和窗口截图核对既有回复。现场观察限于下文标明的操作与结果。
>
> 调查范围：桌面聊天的对象、任务、上下文、界面与持久化交接；移动端仅记录独立入口
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AIO Hub 的聊天采用树形消息、共享 Bun 生成后台与窗口状态投影。用户可以沿不同分支生成、排队、压缩和调用工具；后台接受任务后持有模型与工具执行，窗口负责观察、阅读和操作。会话事实源是 SQLite，消息正文是按出现顺序保存的文本/思考内容块。依据：`src/backend/chat/generation-runtime.ts:ChatGenerationRuntime`、`src/backend/chat/repository.ts:SessionRepository`。

## 系统边界与端到端主链

桌面支持 Electron 与 Tauri 宿主，均使用 Vue 工作台和共享业务后台。mobile 有独立聊天实现；桌面后台的持久化、任务恢复结论仅覆盖桌面链路。

```text
聊天工作台组织输入、角色与目标分支
→ 提交版本化生成命令
→ 后台接受任务，提交会话变更、任务与操作回执
→ 按目标路径调度，读取保存态角色及渠道配置
→ 上下文管道 → 模型调用 → 工具执行/审批 → 继续生成
→ 后台保存有序流、消息及终态
→ 窗口按游标读取事件与快照，投影消息树和富文本
```

主入口为 `src/backend/chat/generation-runtime.ts:submit`；写入与运行归属见 `generation-session-runtime.ts`；窗口观察见 `src/tools/llm-chat/services/backendGenerationObserver.ts`。

## 核心对象与状态权威

| 对象 | 所有者及作用 |
|---|---|
| 会话索引与消息树 | 后台仓储持久化；前端按需加载详情 |
| 当前阅读路径与草稿 | 窗口 store 管理，提交时携带目标节点 |
| 生成任务 | 后台接受、调度、取消和结算，任务具有独立身份与回执 |
| 流式内容 | 后台有序内容块与事件；前端游标重放后交给渲染器 |
| 工具任务与审批 | 后台工具运行时持有；聊天和审批界面读取同一任务状态 |
| 压缩摘要 | 会话树内的摘要节点与遮罩关系，另有后台压缩任务 |

新建聊天首先产生内存草稿，首条消息进入发送流程后物化为仓储对象。已保存会话的索引、正文、生成日志与操作回执共同形成恢复基础。依据：`src/tools/llm-chat/stores/session/sessionLifecycleManager.ts`、`src/backend/chat/generation-journal.ts`。

## 主要能力与边界

- **分支与并发**：树上保存父子关系与分支记忆；调度按目标路径处理冲突，独立路径可并行。排队支持分别回复与合并回复，见 `src/backend/chat/generation-queue.ts`。
- **工具与协议**：文本工具使用 VCP 表示；模型原生工具支持四类 Provider 协议。实际消费方可为 AIO 或 VCP 上游，见 `src/backend/chat/execution/tool-plan.ts`。
- **压缩**：手动/阈值压缩与 Agent 主动交接共存，摘要替代后续请求中的旧历史，原树节点仍可回看。见 `src/backend/chat/compression-runtime.ts`、`agent-compaction-runtime.ts`。
- **工作区与作品**。会话工作区文件可经预览工具交付到消息正文。在 Windows Tauri 的既有回复中，展开过程可以分辨两次预览，收起后仍可看到一份交互式海岛作品。独立画布另有跨轮编辑和整批审查，见 [生成式输出与运行时](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md)。
- **后台连续性**：观察窗口离开与后台终止是两个生命周期；后台重启会将活动生成标记中断。流式历史可重读，模型网络调用的自动续跑尚无此项承诺，见 `generation-journal.ts:recover`。

## 专项导航

- [会话与消息管理](../会话与消息管理/AIO-Hub-会话与消息管理调查笔记.md)：SQLite、分支、迁移、搜索与缓存。
- [对话请求与上下文](../对话请求与上下文/AIO-Hub-对话请求与上下文调查笔记.md)：接受命令、上下文、生成循环、取消和恢复。
- [Chat UI](<../Chat UI/AIO-Hub-ChatUI调查笔记.md>)、[消息渲染器](../消息渲染器/AIO-Hub-消息渲染器调查笔记.md)：工作台和有序内容块投影。
- [角色](../Agent角色/AIO-Hub-Agent角色配置调查笔记.md)、[工具](../Agent工具/AIO-Hub-Agent工具调查笔记.md)、[渠道](../LLM渠道管理/AIO-Hub-LLM渠道管理调查笔记.md)：运行配置、授权与模型路由。
- [上下文编译](../上下文编译与提示词工程/AIO-Hub-上下文编译与提示词工程调查笔记.md)、[检索](../检索增强与认知编排/AIO-Hub-检索增强与认知编排调查笔记.md)：预设、宏及外部知识。
- [导出与分享](../对话导出与分享/AIO-Hub-对话导出与分享调查笔记.md)、[生成式输出](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md)：内容交付与画布对象。

## 未验证事项

运行观察限于已完成回复的阅读、工具分组和作品显示。并发生成、窗口退出、重启恢复、Provider 兼容、键盘和移动端表现仍待实测。

## 关键源码索引

- `src/shared/chat/types/message.ts:ChatMessageNode`：结论摘要的补充入口。
