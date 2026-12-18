# AIO Hub Chat UI 调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：追踪桌面源码，并在同版本 Windows Tauri 主窗口用随附 CLI 和窗口截图核对既有回复。现场观察限于下文标明的操作与结果。
>
> 调查范围：桌面工作台、会话与分支导航、输入、发送前配置、队列、后台生成、过程折叠和诊断。运行观察聚焦已完成回复的分组与滚动。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

聊天工作台把角色、会话、消息树、Composer 和辅助面板组成可调整的桌面工作区。用户阅读的是消息树的当前路径，任务由后台执行；UI 通过版本和游标投影生成状态，保留分支、队列、审批与压缩入口。连续紧凑布局还把整轮工具过程折叠成可展开的阅读对象。依据：`src/tools/llm-chat/components/ChatArea.vue`、`services/backendGenerationObserver.ts`。

## 用户主链与状态边界

```text
打开工具或独立窗口
→ 选择角色，创建内存草稿/打开会话
→ 组织文本、附件、快捷动作及模型参数
→ 指定当前分支发送或排队
→ 观察流式、审批、工具和压缩
→ 停止/重试/补答，编辑或切换分支
→ 搜索定位、导出或离开
→ 再次进入读取仓储并补齐任务投影
```

窗口选择、草稿、面板和阅读锚点由前端管理，已接受任务与持久化消息由后台拥有。接口边界见 `src/tools/llm-chat/stores/llmChatStore.ts`、`src/backend/chat/generation-runtime.ts`。

## 1. 工作台、导航与窗口

桌面聊天提供角色区、消息区、会话区及可折叠辅助面板，支持线性阅读和树图探索。工具页与分离窗口复用组件；窗口切换及同步总线传递展示配置，已接受生成无需由当前页面继续持有。依据：`src/tools/llm-chat/components/ChatArea.vue`、`composables/ui/`。

会话侧栏支持创建、收藏整理、搜索、导入导出及删除等动作；跨会话搜索返回节点命中，点击后进入相应分支。消息导航器以不同布局的刻度表示用户提问、回复和摘要，可展开压缩历史回看。依据：`src/tools/llm-chat/components/search/ChatSearchPanel.vue`、`components/message/MessageNavigator.vue`。

完整侧栏和迷你列表共用排序逻辑，默认按最近的用户发言排列。迷你列表把会话运行标记与标题生成状态分开，用户可从列表回到仍在执行的会话。见 `src/tools/llm-chat/composables/sidebar/useSessionList.ts:71-145` 和 `components/message-input/MiniSessionList.vue:179-180`。

## 2. Composer 与发送前配置

输入区组织文本、文件/图片、虚拟文本附件、语音或转写、路径转附件、斜杠命令和快捷动作。附件导入状态参与可发送判断；路径转换保留同一行的说明文字，并为失败项显示原因。实现入口见 `src/tools/llm-chat/components/message-input/`、`composables/input/`。

草稿按会话/草稿状态保存，角色开场白在首次创建时可选择。发送前模型和参数可以来自角色或临时覆盖，UI 同时展示工具启用、思考强度和上下文用量；后台最终解析保存版本。依据：`src/tools/llm-chat/stores/session/sessionLifecycleManager.ts`、`components/message-input/`。

空白聊天区可直接打开交互指南。准备首次对话时，界面先检查草稿对应的角色和已启用渠道中的模型，再引导选择并绑定模型。恢复已就绪且没有当前会话时才开始新草稿。见 `src/tools/llm-chat/components/ChatArea.vue:516-524` 和 `composables/ui/useChatEntryPreparation.ts:30-79`。

拖入文件先经过角色卡识别。遇到酒馆或 AIO 角色卡时，用户可以导入，也可以继续作为普通附件。附件和文本附件都提供前移、后移操作，到达列表端点后相应方向禁用。见 `src/tools/llm-chat/components/message-input/MessageInput.vue:323-357` 和 `components/AttachmentOrderActions.vue:21-34`。

输入 Token 预估的复用依据包含分词器身份、精确/估算状态和注册表版本。纯文本且无宏/附件时，可在相同分词基础的模型间复用；媒体或宏等受渠道影响的输入按模型目标区分。过期计算以序号和取消命令失效，附件未就绪时暂缓统计。依据：`src/tools/llm-chat/composables/input/useChatInputTokenPreview.ts:countingBasis/calculateTokens`。

## 3. 发送、队列与后台反馈

发送前先进入本地提交协调，后台接受后由任务快照表示排队、生成、审批及终态。同一路径忙碌时，可分别回复或合并回复，用户从分支队列面板查看并操作。依据：`src/tools/llm-chat/services/generationSubmissionQueue.ts`、`components/message-input/BranchQueuePanel.vue`。

停止定位到目标生成/节点；流式结束、已停止、失败和空回复分别有状态反馈。工具执行后正文落空提供补答路径，可复用既有工具结果。审批界面读取后台待处理请求，允许/拒绝动作按任务及审批身份提交。依据：`src/tools/llm-chat/stores/session/sessionGenerationManager.ts`、`src/backend/chat/execution/tool-reply-recovery.ts`。

窗口观察失败会保留已接受任务和读取游标，之后继续补读；后台重启则把活动生成标记中断。用户可重进聊天查看已保存内容，后续生成通过新的操作发起。依据：`src/tools/llm-chat/services/backendGenerationObserver.ts:observe`、`src/backend/chat/generation-journal.ts:recover`。

## 4. 消息操作、过程折叠与诊断

消息操作包括编辑、复制、删除、重试、续写、分支选择和导出，动作以具体树节点为目标。重新生成的回复形成兄弟选择，子节点是否已存在参与发送/分支语义和提示。详细数据语义见 [会话笔记](../会话与消息管理/AIO-Hub-会话与消息管理调查笔记.md)，UI 入口见 `src/tools/llm-chat/components/message/`。

连续的静默工具步骤共用一个折叠入口，需单独展示的卡片会切断分组。展开后仍可查看单次调用，组尾统计和操作使用原始消息节点。见 `src/tools/llm-chat/utils/messageProcesses.ts:322-399` 和 `src/tools/llm-chat/components/message/MessageProcess.vue`。

### Tauri 现场观察 · 在长回复里查看工具回执

一条已完成回复有三层展开入口。整轮入口显示耗时，工具组列出方法并把两次预览合并为一项，单次调用卡片分别显示输入、审批状态和结果。展开后可看出两次预览之间还运行了一次脚本。作品和后续正文位于工具组外。

在 1250 × 1114 的窗口视口下，展开一条预览后，过程区可见高度为 400 CSS 像素，内部内容高 670。单独向下滚动过程区约 255 像素，外层消息列表的滚动位置保持在约 15,845。再展开第二条预览，内部内容增至 1,094，可见高度仍为 400。源码将上限设为 400 像素与半个视口高度中的较小值。见 `src/tools/llm-chat/components/message/MessageProcess.vue:96-127,185-189`。

这组结果来自 CLI 对指定滚动容器的操作，原生滚轮到达边界后如何传给外层仍待实测。整轮和工具组各有展开状态，打开某条详情也会参与默认展开判断。见 `src/tools/llm-chat/utils/messageProcesses.ts:293-295,332-349,423-444`。

### 上下文与用量

上下文预览可检查最终媒体、预设和工具声明；用量分析按工具与方法展开，内容分析采用可下钻的矩形树图。预览依赖后台当次构建，实际发送材料通过请求快照追溯。依据：`src/backend/chat/context-runtime.ts`、`src/tools/llm-chat/components/` 中的上下文与用量面板。

输入区用量把工具声明与调用回执分别列出，便于区分开放工具的固定成本和执行历史的增量。自动压缩刻度只在启用自动压缩且触发条件涉及 Token 时显示。见 `src/tools/llm-chat/components/message-input/toolbar/contextUsage.ts:29-39` 和 `src/shared/chat/context-compression-threshold.ts:activeCompressionThreshold`。

## 5. 多会话、子 Agent 与可用性边界

多会话及独立分支可同时存在后台任务，任务状态与当前阅读会话分开。子 Agent 会话和活动可从伴生/任务面板进入，主会话接收任务结果或追加消息；具体执行见 [工具笔记](../Agent工具/AIO-Hub-Agent工具调查笔记.md)。

代码可确认输入快捷键、导航按钮、可操作错误和事件绑定，焦点回收、读屏、真实窗口缩放及跨屏位置需在宿主观察。移动端有独立界面，桌面多窗口同步机制仅覆盖本篇源码范围。

## 未验证事项与关键源码

键盘与焦点顺序、长会话性能、窗口退出与重开、审批超时和移动端流程尚未实测。关键入口如下。

- `src/tools/llm-chat/components/ChatArea.vue`：工作台。
- `src/tools/llm-chat/services/backendGenerationObserver.ts`：任务反馈。
- `src/tools/llm-chat/utils/messageProcesses.ts`：整轮过程折叠。
- `src/tools/llm-chat/composables/input/useChatInputTokenPreview.ts`：输入预算。
- `src/tools/llm-chat/composables/ui/useMessagePresentation.ts`：结论摘要的补充入口。
- `src/composables/useWindowSyncBus.ts`：工作台、导航与窗口的补充入口。
- `src/backend/chat/generation-command.ts`：Composer 与发送前配置的补充入口。
- `src/backend/chat/generation-runtime.ts`：发送、队列与后台反馈的补充入口。
- `src/backend/tools/runtime.ts:resolveApproval`：发送、队列与后台反馈的补充入口。
- `src/tools/llm-chat/components/message/MessageProcess.vue`：消息操作、过程折叠与诊断的补充入口。
