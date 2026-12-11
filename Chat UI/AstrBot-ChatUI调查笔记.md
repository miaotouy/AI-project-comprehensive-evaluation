# AstrBot Chat UI调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：仓库自带 WebChat 的导航、输入、语音、模型选择、生成反馈、消息动作、线程、工作台与现场恢复；静态确认
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 的 WebChat 由会话侧栏、消息区、输入区和辅助工作台组成，可作为独立聊天页面或嵌入 Dashboard。当前界面将配置发现、侧线程、文件和插件视图放到聊天现场，运行中的回复由服务持有，刷新后可重新订阅。主页面见 `dashboard/src/components/chat/Chat.vue`。

会话与消息数据来自服务，草稿、模型偏好、侧栏宽度和工作台布局保存在按用户隔离的浏览器偏好中。当前消息、连接和临时附件由前端组合式状态管理。

## 用户主链

```text
进入聊天 -> 选择/新建会话或项目
  -> 恢复草稿、模型与布局 -> 输入文字/附件/语音
  -> 配置模型与会话档案 -> 提交
  -> 显示流式正文、工具、思考、错误与用量
  -> 停止、重试、编辑、引用或创建侧线程
  -> 工作台查看文件和插件视图 -> 切换/刷新后恢复
```

独立聊天包装与页面路由见 `dashboard/src/components/chat/StandaloneChat.vue` 和 `dashboard/src/router/chatNavigation.ts`。

## 页面结构、导航与配置发现

会话侧栏支持折叠与拖动宽度，项目用于组织会话；会话列表滚动加载，标题可在聊天页头原位编辑。Dashboard 导航与聊天侧栏可组合，移动断点调整导航和辅助面板布局。事件与状态见 `dashboard/src/components/chat/Chat.vue`。

首次设置有独立分步组件，串联模型、平台与工具发现。它消费实际配置状态决定流程，具体页面由路由与聊天工作区承载。入口组件位于 `dashboard/src/components/onboarding/`；实际首次启动分支尚未运行。

## Composer、草稿与语音

输入区提供文字、附件、命令建议、引用和录音。录音区分“转写成文本”和“发送音频”两种模式，前者调用后端 STT，后者保留音频附件后提交。实现见 `dashboard/src/components/chat/ChatInput.vue` 与 `dashboard/src/composables/useChatVoice.ts`。

草稿按当前用户与会话保存，新建会话使用全局草稿槽；页面对文本变化延迟写入，切换和卸载时补写。附件暂存与录音运行态由组件持有。保存契约见 `dashboard/src/utils/chatDraftStorage.ts`。

文件进入上传服务并转成附件引用，支持分片上传和安全文件名；上传完成与发送为两个阶段，失败反馈保留可行动信息。后端见 `astrbot/dashboard/services/chat_service.py:upload_init、upload_chunk、upload_complete`。

## 发送前选择与作用域

模型菜单显示实际模型名称并提供 Provider/模型选择，配置档案选择器控制会话配置。全局默认与会话选择分别保存在浏览器偏好和后端会话绑定，提交时传入显式选择。组件见 `dashboard/src/components/chat/ProviderModelMenu.vue` 与 `ConfigSelector.vue`。

人格、知识库、插件与工具的实际准入由有效会话配置和运行时构建器决定。选择器状态和运行准备事件可分别用于查看当前偏好与实际执行结果。

## 生成、错误与停止

消息组合器按会话管理连接和活动生成，处理普通增量、工具调用、结果、思考、用量、快照及终态。页面切换可以保留其他会话的运行状态，重新打开会话读取 active runs 并恢复订阅。实现见 `dashboard/src/composables/useMessages.ts:restoreNextActiveRun、startResumeStream`。

停止按钮调用服务端停止接口；关闭前端连接只清理本地订阅。服务端继续持有生产任务，刷新后可恢复仍在运行的任务。两条操作在 `dashboard/src/composables/useMessages.ts:stopSession、cleanupConnections` 分开实现。

错误卡按模型配置错误、连接或执行错误显示描述，配置错误提供跳转动作，详细错误可折叠查看。实现见 `dashboard/src/components/chat/message_list_comps/ChatErrorCard.vue`。

## 消息、搜索与侧线程

| 操作 | 用户路径与服务契约 |
|---|---|
| 复制与引用 | 消息操作栏取正文或选区，引用进入输入区 |
| 编辑用户输入 | 服务检查历史能力，回退对应上下文后重新提交 |
| 重生成 | 消息菜单选择重试/模型，服务按历史位置准备请求 |
| 侧线程 | 从助手文本选区创建，右侧线程面板展示并继续聊天 |
| 图片、音频与文件 | 媒体预览、播放或鉴权下载 |
| 搜索与定位 | 列表和查询入口读取服务结果；已加载消息支持定位滚动 |

前端消息动作根据服务返回能力启用，历史上下文不可用时有原因反馈。分支和线程的数据语义见[会话笔记](../会话与消息管理/AstrBot-会话与消息管理调查笔记.md)。

## 工作台与状态恢复

工作台以标签页打开插件视图，可调整宽度、展开、切换与关闭，视图 iframe 依据当前标签承载。布局偏好按用户和会话保存，聊天历史中的视图记录由后端提供。机制见 `dashboard/src/composables/useChatWorkbench.ts` 与 `dashboard/src/components/chat/ChatWorkbench.vue`。

统一偏好记录包含版本、用户、全局项与会话项，并迁移旧键；存储失败时仍允许使用聊天。实现见 `dashboard/src/utils/chatPreferences.ts:chatPreferences`。跨设备同步需区分浏览器本地偏好与服务端数据。

## 键盘路径与未验证事项

侧栏和工作台分隔条绑定方向键，标签页有选择状态与键盘处理，输入区绑定提交动作。代码可确认这些入口；真实焦点顺序、录音权限、触屏、响应式布局和读屏表现尚未运行观察。

未运行多会话并发、刷新重连、历史编辑、语音上传和工作台常驻恢复。全应用主题、动画与桌面宿主桥见[界面基础设施](../应用界面基础设施/AstrBot-应用界面基础设施调查笔记.md)。

## 关键源码索引

- `dashboard/src/composables/useConversations.ts`：会话列表与选择。
- `dashboard/src/composables/useMessages.ts`：流式、历史与消息动作。
- `dashboard/src/components/chat/ThreadPanel.vue`：线程聊天。
- `astrbot/dashboard/services/chat_service.py`：操作权限与活动任务。
