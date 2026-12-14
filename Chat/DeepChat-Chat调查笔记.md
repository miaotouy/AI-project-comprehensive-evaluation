# DeepChat Chat 概览

> 调查对象：`https://github.com/ThinkInAIXYZ/deepchat`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`d19a16a68c795759e8c915503816473b09a76ba4`（分支：`dev`）
>
> 调查方式：从桌面会话入口追踪 Dim 原生宿主、历史投影与界面消费；静态代码复核
>
> 调查范围：内置 DeepChat 聊天端到端主链、Dim 与桌面数据职责、搜索及相邻功能入口；ACP 另作边界记录
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

DeepChat 的内置聊天由 Electron 主进程接收请求，Dim 原生宿主推进会话分支、模型回合与工具交互，再由桌面把事件投影成消息和结构化块。主窗口沿用 typed IPC、Pinia 和窗口化消息列表。SQLite 消息表承担桌面查询、渲染和索引；原生 Timeline 提供可重放的执行历史（`src/main/app/composition.ts:2400`、`src/main/agent/dim/projectionStore.ts:39-113`）。

## 产品表面与系统边界

主表面为 Electron 桌面聊天。客户端通过 preload 调用聊天和会话 API，主进程在 `SessionTurn` 处理发送、引导、排队和重试等操作，再按会话解析运行时。子 Agent 会话在聊天页只读（`src/renderer/src/features/chat-page/ChatPage.vue:479`）。

ACP 是独立的外部后端，协商与外部线程生命周期由适配器接管（`src/main/agent/manager/directAcpAgentBackend.ts`）。

## 端到端聊天主链

```text
Composer → 聊天 IPC → SessionTurn（会话操作门控）
  → Dim 后端（附件准备、目标绑定、普通发送或引导入口）
  → 原生 app-server：接纳输入 → 分支推进 → 模型 / 工具 / 交互 → Timeline
  → 桌面订阅通知，按 cursor 补读已提交历史 → SQLite transcript / blocks
  → 桌面消息与状态事件 → Pinia → MessageList / assistant 与 user 消息组件
```

普通发送从会话运行时的队列入口提交；遇到需要用户补充选择的附件，先返回准备状态，等用户决定如何处理。接纳后才提升首条消息所在的草稿会话。提交收据与生成完成分开处理，桌面状态根据后续原生事件更新（`src/main/session/turn.ts:139-221`、`src/main/agent/dim/backend.ts:53-144`）。

## 核心对象与状态权威

| 对象 | 职责与权威源 |
| --- | --- |
| 桌面会话 | 应用侧持有会话记录；绑定表关联 Dim 会话、分支、generation 和投影游标。 |
| 原生执行事实 | Rust 宿主装配输入、模型、上下文和存储能力；分支接纳用户输入并提交 Timeline 事件。入口见 `native/dim-host/src/main.rs:50-142`。 |
| 桌面 transcript | 投影事务核对现有绑定，再写入消息、块及游标；reader 跳过已应用事件，按固定上界补齐历史。见 `src/main/agent/dim/sessionConnection.ts:244-265`。 |
| 可见列表 | renderer 消费桌面消息缓存与流式状态，用消息窗口、行高估计及占位元素控制挂载范围。入口见 `src/renderer/src/components/chat/MessageList.vue`。 |

## 专项导航

| 主题 | 调查笔记 |
| --- | --- |
| 会话与消息管理 | [DeepChat 会话与消息管理调查笔记](../会话与消息管理/DeepChat-会话与消息管理调查笔记.md) |
| 对话请求与上下文 | [DeepChat 对话请求与上下文调查笔记](../对话请求与上下文/DeepChat-对话请求与上下文调查笔记.md) |
| Chat UI | [DeepChat ChatUI 调查笔记](<../Chat UI/DeepChat-ChatUI调查笔记.md>) |
| 消息渲染 | [DeepChat 消息渲染器调查笔记](../消息渲染器/DeepChat-消息渲染器调查笔记.md) |
| 对话导出 | [DeepChat 对话导出与分享调查笔记](../对话导出与分享/DeepChat-对话导出与分享调查笔记.md) |
| 运行时与工具 | [生成式输出与运行时](../生成式输出与运行时/DeepChat-生成式输出与运行时调查笔记.md)、[Agent 工具](../Agent工具/DeepChat-Agent工具调查笔记.md) |
| 横向对比 | [会话与消息管理横向对比](../会话与消息管理/会话与消息管理横向对比.md)、[对话请求与上下文横向对比](../对话请求与上下文/对话请求与上下文横向对比.md)、[Chat UI 横向对比](<../Chat UI/ChatUI横向对比.md>) |
| 跨层综合结论 | [Chat 横向对比](../Chat/Chat横向对比.md) |

## 关键能力与已确认边界

- **队列、停止与恢复**：桌面保存提交意图以便核对接纳结果；连接中断且结果未知时走对账，停止接口转发给原生宿主。作用域或 generation 已变更时，旧 reader 的写入会被拒绝（`src/main/agent/dim/sessionRuntime.ts:69-255`、`src/main/agent/dim/projectionStore.ts:39-54`）。
- **压缩与分支**：原生压缩事件单独投影成聊天中的压缩状态；切换作用域由桌面适配层重新绑定并替换展示投影。相关入口分别见 `src/main/agent/dim/messageProjection.ts` 和 `src/main/agent/dim/scopeTransitions.ts`。
- **搜索**：会话内搜索从当前已加载的显示消息提取可搜索文本，DOM 高亮跳过折叠详情和控件；跨会话索引仍是 SQLite FTS5 与文本回退两层（`src/renderer/src/lib/chatSearch.ts`、`src/main/session/data/tables/deepchatSearchDocuments.ts`）。
- **导航与跨会话引用**：消息缩略图复用消息布局，跳转可重试。解析原生会话引用时先同步投影，再在固定游标下读取 transcript，并在读取前后校验作用域（`src/main/agent/dim/sessionReferences.ts`）。
- **导出**：单轮与长图以现场 DOM 为源；文本导出由会话服务读取已结算的 transcript。Nowledge Mem 另外通过插件连接交付。

## 未验证事项

真实 Provider、ACP 子进程、重启后的端到端补投影，以及消息窗口与流式滚动的目标平台表现均未运行验证。专题笔记的证据日期与覆盖范围见各篇元数据。

## 关键源码索引

- `src/main/session/routes.ts`、`src/main/session/turn.ts`：会话路由与统一提交入口。
- `src/main/agent/dim/createDimAgent.ts`：Rust 宿主的桌面装配、作用域与投影回调。
- `native/dim-host/src/inputs.rs`、`native/dim-host/src/storage.rs`：原生输入接纳、历史读取。
- `src/main/agent/dim/desktopProjection.ts`：向 renderer 发布消息、状态与完成事件。
