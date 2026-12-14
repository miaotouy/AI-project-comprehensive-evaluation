# Jan Chat UI 调查笔记

> 调查对象：`https://github.com/janhq/jan`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`49a84bdeaebdfc0f36c00f252eb638f516a48432`（分支：`main`）
>
> 调查方式：复核 React 路由、统一历史、Composer、对话状态和桌面通知的静态调用链
>
> 调查范围：当前 Web 前端承载的普通 Chat 与 Cowork；TUI 单列在独特功能笔记，实际图形界面和系统行为未运行验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

普通 Chat 与 Cowork 共用侧栏历史和输入组件，各自保留对话路由、回合状态和消息操作。打开已有会话时，侧栏根据线程模式进入对应页面；Cowork 另有工作区、计划与工具进度面板。普通 Chat 通过兄弟版本切换保留旧内容，Cowork 主要沿用户问题回退。桌面用户还可在浏览其他线程或窗口不在前台时接收运行通知。

## 进入工作台与恢复会话

首页提供带模型、附件和工作区选项的输入区。发送普通消息时先创建线程，再把待提交输入交给线程路由；已有线程直接复用该输入区。侧栏统一列出普通线程和 Cowork 记录，按最近活动排序，一条记录只展示一次。普通线程打开 `/threads/$threadId`，Cowork 行打开专用路由；即使从搜索等普通线程入口打开，路由守卫也会把 Cowork 转入它自己的页面。功能关闭或记录不可用时，侧栏和守卫会限制进入。参见 `web-app/src/routes/index.tsx:96-134`、`web-app/src/components/left-sidebar/NavHistory.tsx:158-202,248-290` 与 `web-app/src/routes/threads/$threadId.tsx:534-562`。

会话搜索在 SearchDialog 展示标题索引的结果，可用方向键移动、Enter 打开线程；这里的检索粒度是会话。重命名和删除在侧栏按会话模式派发，普通批量删除保留收藏、项目归属和 Cowork 记录。打开旧 Chat 会从本地消息重新投影活动分支；生成钩子关闭流恢复，页面重载后可以读到已落盘的内容。参见 `web-app/src/containers/dialogs/SearchDialog.tsx`、`web-app/src/hooks/useThreads.ts:265-331` 与 `web-app/src/hooks/use-chat.ts:110-123`。

## 输入、配置与生成反馈

Composer 按页面传入的模型、助手与线程运行状态提供模型切换、附件和发送控制。首页可以预选项目或挂工作目录；普通线程的模型和助手设置由线程上下文承接。Cowork 在同一输入组件之外提供自己的工作区、模型、计划和沙箱控件，运行中在侧面展示文件、变化与任务等进度。参见 `web-app/src/containers/ChatInput.tsx` 和 `web-app/src/containers/CoworkPage.tsx:1680-1885`。

文本草稿由 `usePrompt` 持有，只将当前输入保存到本 WebView 的 sessionStorage；同一页面会话中的刷新可以恢复文本。历史翻阅保留一份临时草稿，输入历史和选择位置留在内存。输入区按会话 id 选择附件和队列；流式期间再发送会入队，队列条目显示在输入框上方，可以取回编辑或移除。参见 `web-app/src/hooks/usePrompt.ts:18-91` 与 `web-app/src/containers/ChatInput.tsx:556-584,671-717,2193-2203`。

普通 Chat 的发送与停止经线程页和 AI SDK 仲裁，流结束后按状态更新错误提示与队列。Cowork 的运行状态按 session id 区分：切换会话后能从历史返回原现场，正常结束时下一条输入仍交给原会话；错误清空队列，手动停止或预算触限时保留待发条目。Cowork 还可以在运行中显示待回答提问和子 Agent 工作。参见 `web-app/src/routes/threads/$threadId.tsx:1417-1452,1982-2031` 与 `web-app/src/containers/CoworkPage.tsx:1113-1161`。

## 消息操作与桌面连续性

普通 Chat 从消息项发起复制、编辑、删除与继续生成，版本导航切换可见兄弟路径；重试生成新版本，继续生成使用当前停止的回复。Cowork 通过回退后重发来处理较早的提问，工作区文件由相应工具单独管理。数据语义见[会话与消息管理笔记](../会话与消息管理/Jan-会话与消息管理调查笔记.md)，界面分发入口见 `web-app/src/routes/threads/$threadId.tsx:2090-2288` 与 `web-app/src/containers/CoworkPage.tsx:1610-1690`。

桌面通知由 Tauri 插件交付。运行收尾和工具等待审批向同一入口报告事件；入口检查用户启用的通知类型、会话是否正处于前台、操作系统权限以及重复事件，再用会话标题发通知。普通 Chat 避免在工具调用中段或等待继续消费队列时发送完成通知；Cowork 在明确结束结果时判断。参见 `web-app/src/lib/runNotifications.ts:30-108`、`web-app/src/hooks/useToolApprovalRequests.ts:87-108`。

## 已确认边界与未验证事项

- 侧栏和输入界面共享组件；Cowork 的独立运行状态、专用面板与路由仍是需要按模式理解的操作面。
- 界面代码绑定会话搜索、提交、停止、编辑和版本切换等入口；键盘焦点顺序、窄屏布局、桌面通知的实际送达及移动端视觉和交互未运行验证。
- 本笔记确认的是应用内的会话切换与恢复。跨设备连续性、独立窗口的实时同步以及恢复未完成回合的实际行为留待运行验证。

## 关键源码索引

| 机制 | 入口 |
| --- | --- |
| 统一历史与打开已有会话 | `web-app/src/components/left-sidebar/NavHistory.tsx`、`web-app/src/lib/threadRouteGuard.ts` |
| 草稿、输入与改写队列 | `web-app/src/hooks/usePrompt.ts`、`web-app/src/containers/ChatInput.tsx` |
| 普通 Chat 与 Cowork 的操作面 | `web-app/src/routes/threads/$threadId.tsx`、`web-app/src/containers/CoworkPage.tsx` |
| 系统通知 | `web-app/src/lib/runNotifications.ts` |
