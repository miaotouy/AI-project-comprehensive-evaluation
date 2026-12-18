# Cherry Studio Chat 调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`9ef321d34e58aaabea2e9d241e43ba3d4c4f0036`（分支：`main`）
>
> 调查方式：按旧至新提交定向核对工作台、会话树、运行时和消息投影的交接；细节以同项目专项笔记为依据
>
> 调查范围：桌面聊天的工作台、会话和生成主链；模型协议、独立文件与媒体由相邻专项覆盖
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Cherry Studio 的普通聊天和 Agent 工作台共享 Composer 和消息列表能力，分别绑定 Topic 与 Agent Session。普通聊天从产品消息树重建模型上下文，可平行生成多个模型回复；Agent 会话把产品分支映射到选定 harness 的上下文，运行后将原生事件投影回产品消息。两者由同一个主进程流管理器准入并分发。

定时任务也会产生 Agent 对话。每次执行都有独立的后台会话。选择沿用已有对话时，任务从可分叉的回复取得上下文，执行过程留在后台。只有产生报告时，目标对话才收到交接消息。详见 [会话与消息管理](../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md)。

## 端到端主链

1. 用户选择会话、编辑草稿并发出请求。桌面列表以 Topic 或 Session 为定位单位，自定义分组仅改变列表组织；分支切换改的是该会话的活动路径。
2. 主进程按 Topic 锁等待前一回合终态并选取上下文提供者。普通 Topic 读取分支历史并为选定模型写入占位；Agent 按分支所有权选择原生上下文，交给 Claude Code、Pi Durable 或本地 Agent 驱动。
3. 流管理器并行分派同轮的模型执行，统一处理订阅、完成或停止。普通聊天累积 SDK 流；Agent 可直接提供消息快照及增量。消息列表接收投影，完成后的消息写回各自持久层。`src/main/ai/streamManager/AiStreamManager.ts:588-638,2383-2517`。
4. 消息内部可以交付传统 Markdown、附件或工具结果。Inline UI 是一条可交互的工具结果路径：表单完成后，提交进入当前对话的普通发送链。Agent 工作区文件另由工作区视图负责。

## 核心对象与状态权威

- **Topic / Agent Session**：活动节点和分组引用分别表达聊天路径与列表组织。Agent 另绑定工作区及原生运行上下文。
- **执行尝试与消息**：主进程按 Topic 及执行身份合并增量，丢弃不属于当前尝试的更新；持久化完成后，数据库提供可重读的消息路径。
- **预览与交互**：HTML Artifact 和 Inline UI 都可在消息里投影。前者来自模型文本，后者来自工具输入；Agent 工作区文件以磁盘为事实源。

## 专项导航

| 调查问题 | 入口 |
| --- | --- |
| 会话列表、分组、Composer、键盘操作 | [Chat UI](<../Chat UI/Cherry-Studio-ChatUI调查笔记.md>) |
| 树、分支身份、搜索与持久化 | [会话与消息管理](../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md) |
| 准入、上下文、排队和流投影 | [对话请求与上下文](../对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md) |
| 运行时、MCP 与审批 | [Agent 工具](../Agent工具/Cherry-Studio-Agent工具调查笔记.md) |
| Inline UI、HTML 预览和工作区文件 | [生成式输出与运行时](../生成式输出与运行时/Cherry-Studio-生成式输出与运行时调查笔记.md) |
| 角色配置与渠道选择 | [Agent 角色](../Agent角色/Cherry-Studio-Agent角色配置调查笔记.md)、[LLM 渠道](../LLM渠道管理/Cherry-Studio-LLM渠道管理调查笔记.md) |
| 消息 DOM、Markdown 与通用工具卡 | [消息渲染器](../消息渲染器/Cherry-Studio-消息渲染调查笔记.md) |
| 交付文件、分享及已调查能力 | [对话导出与分享](../对话导出与分享/Cherry-Studio-对话导出与分享调查笔记.md)、[已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md) |

## 未验证事项

多模型出错或中止的实际时序、Agent 分支的原生重新连接、会话间切换与拖放的视觉及键盘效果待运行验证。

## 关键源码索引

- `src/main/ai/streamManager/context/dispatch.ts`：工作台请求与上下文路由。
- `src/main/ai/streamManager/TopicMessageProjection.ts`：消息和运行状态投影。
- `src/main/ai/runtime/registerDrivers.ts:255-258`：Agent 工作台驱动。
- `src/renderer/components/chat/messages/MessageListProvider.tsx`：消息列表状态和动作契约。
