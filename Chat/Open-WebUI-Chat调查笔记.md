# Open WebUI Chat 概览

> 调查对象：`https://github.com/open-webui/open-webui`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`f8e9e6cef585b4bb83029d717ac4bef47ddb2a28`（分支：`main`）
>
> 调查方式：沿 Svelte 聊天页、FastAPI 完成端点、消息模型、run 与 Socket.IO 复核主链，并联系现有专项
>
> 调查范围：普通聊天和 Machine Agent 分流的端到端边界；频道、协作编辑和 Direct Connection 客户端内部留待专项
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Open WebUI 的聊天由 SvelteKit Web 工作台、FastAPI 生成服务和数据库组成。聊天消息由消息表持久化；前端仍操作服务端重建的消息树。普通模型的生成和工具循环由 WebUI 后端驱动；用户选择 Machine Agent 时，后端接入原生 Agent 并把结果投影回同一聊天表面。

## 端到端聊天主链

```text
Web 会话 / 输入区 → 完成端点校验权限并建立回答占位
  → 普通模型选择 Provider、装配上下文与工具，或转交 Machine Agent
  → run 管理任务与在途输出，Socket.IO 发布聊天事件
  → 完成、暂停或取消时保存消息状态
  → 消息表重建历史，工作台按会话和用户恢复视图
```

| 对象 | 权威来源 |
| --- | --- |
| 会话与消息 | 会话行保存归属、配置和当前节点，消息行保存各分支正文与回答输出 |
| 运行中回答 | 服务端 run 注册表；启用 Redis 时可跨 worker 登记与取消，响应快照用于恢复正在生成的结果 |
| 用户界面 | 浏览器保留本窗口草稿；可恢复标签和布局另走视图 API |
| 分享会话 | 普通分享交付独立快照；允许回复的链接可按权限进入源会话 |

## 专项导航

- [会话与消息管理](../会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md)：消息事实源、分支、列表搜索与迁移。
- [对话请求与上下文](../对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md)：模型路由、上下文压缩、run、排队与取消。
- [Chat UI](<../Chat UI/Open-WebUI-ChatUI调查笔记.md>) 与[消息渲染](../消息渲染器/Open-WebUI-消息渲染器调查笔记.md)：工作台、输入和消息交互；渲染细节以其专项快照为准。
- [Agent 工具](../Agent工具/Open-WebUI-Agent工具调查笔记.md)、[Agent 角色](../Agent角色/Open-WebUI-Agent角色配置调查笔记.md)、[LLM 渠道管理](../LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md)：工具、模型配置和渠道接入。
- [对话导出与分享](../对话导出与分享/Open-WebUI-对话导出与分享调查笔记.md)与[生成式输出与运行时](../生成式输出与运行时/Open-WebUI-生成式输出与运行时调查笔记.md)：会话交付与消息扩展表面。

## 关键边界与未验证事项

- 消息树支持重试分支、续写和多模型并排；上下文压缩缩短后续模型请求，原历史仍可浏览。Native Machine Agent 一次选一个执行目标。
- 普通 Provider 回复、原生 Agent 会话、设备端工具与频道消息各有各的执行和持久路径。本文只沿普通聊天以及原生 Agent 的分流接口。
- 服务未启动。多 worker 切换、长会话性能、上游流式协议、Machine Agent 实连及浏览器端界面效果待运行观察。

## 关键源码索引

- `backend/open_webui/main.py:1077-1993`：完成入口与执行分流；`utils/middleware.py`：普通模型上下文与工具循环
- `backend/open_webui/models/chats.py`、`models/chat_messages.py`：会话和消息事实源；`runs.py`、`socket/main.py`：在途状态和输出
- `src/lib/components/chat/Chat.svelte`、`Tabs.svelte` 与 `Messages.svelte`：聊天工作台和渲染交接
