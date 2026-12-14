# Cherry Studio Chat UI 调查笔记

> 调查对象：`https://github.com/CherryHQ/cherry-studio`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`798ddb1f0fcfb852afacf025b6c4af0adb44e3b3`（分支：`main`）
>
> 调查方式：基于旧至新快照的变更定向复核，重点核对会话自定义分组、排序与移动、模型现场恢复、消息轨键盘导航；界面视觉和操作效果待运行验证
>
> 调查范围：工作台结构、会话导航、Composer 与草稿、发送前配置、生成反馈、消息操作、分支树图导航、搜索、键盘与无障碍、桌面集成；会话数据语义与请求执行分别进入会话与消息管理、对话请求与上下文类目
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

- **Home 和 Agent 两个入口共用同一套"会话壳 + composer + 消息列表"框架**：两个独立组件树遵循同一类型契约，适配器分别注入可选能力，下游组件按存在性判断渲染；入口差异由 `useMessageLeafCapabilities`/`normalInteractionsEnabled` 表达（组件装配见 1.1）。
- **会话单位 Topic 是导航单位**：侧栏列表 + 右侧分支面板（React Flow 树图）+ 消息列表 `< i/N >` 兄弟导航三套入口并存；分支面板看到的是"DB 树 + live overlay"合并结果。
- **两种搜索入口**：会话内先匹配已加载消息，再在 DOM 中高亮，虚拟列表可滚到数据侧已命中的消息。全局搜索走主进程全文索引，可跨会话定位。入口与高亮机制见第 2.3 节。
- **多模型并行**通过 Composer 的"提及模型"多选触发：选中 N 个模型 → 主进程并行 N 个 execution，读侧按兄弟组横向/网格展示（执行语义见对话请求与上下文笔记）。
- **通知与会话状态联动**：持久化会话完成及工具待审批会触发通知，聚焦窗口用 toast，失焦时按助手偏好发系统通知；点击返回对应会话。托盘未读/流式角标与快捷键速查浮层在所查入口中未找到。
- **无障碍**：Topic/Session 列表有完整的 listbox 语义（roving tabindex + `aria-activedescendant`，有测试覆盖）；消息操作栏按钮现在都有 `aria-label`（取自 action 的翻译 label）；Composer 输入区本体仍没有可访问名称（RichEditor 内核支持可选 `ariaLabel`，但 ComposerSurface 未传入）。

## 工作台边界与用户主链

```text
进入 Home 或 Agent 入口（同一套会话壳 + composer + 消息列表框架，适配器注入能力）
  -> Topic 列表选择/新建/重命名/删除，按视图透出分组移动与排序
  -> Composer 组织输入：文本、附件、提及模型、知识库、联网、推理强度、工具面板
  -> 发送 -> 生成反馈（流式 live 层、兄弟组、Topic 行运行指示）
  -> 消息操作：复制/编辑/重新生成/删除/翻译/分支/导出
  -> 分支导航：< i/N > 兄弟切换 + 分支面板树图
  -> 搜索定位（会话内 FindBar / 全局 GlobalSearchPopup）
  -> 再次进入：恢复 Topic 现场（草稿按会话缓存）
```

边界：会话与消息的数据语义（树、指针、锚点）见 `../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md`；提交、上下文拼装、流式执行与最终化见 `../对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md`；消息内容、Markdown、虚拟列表与消息壳的渲染实现见 `../消息渲染器/Cherry-Studio-消息渲染调查笔记.md`（内容渲染类内容一律链接过去，不复制）。弹窗库、Toast 系统、主题 token、断点清单等通用界面盘点不在本笔记范围。

## 1. 页面结构、导航与多窗口

### 1.1 工作台拓扑：一套框架，两套适配器

Home 和 Agent 两个入口共用同一套"会话壳 + composer + 消息列表"框架；共用层是**类型契约**，两个入口各自维护独立的组件树：框架通过 Context Provider（`MessageListProvider`，`MessageListProvider.tsx:77-87`）暴露统一的消息列表状态/动作契约（`MessageListState/Actions/Meta`，契约类型见 `types.ts:282,332` 起），Home 与 Agent 各自用独立的 hook 组装并注入实现（实现位置见下列清单）。消息列表、消息分组、消息壳等渲染组件只读这些 context，不知道自己在哪个入口下（能力注入细节见 6.2；组件装配见消息渲染器笔记"入口与页面适配"）。

两套适配器的实现位置：
- Home：`useHomeMessageListProviderValue`，`src/renderer/pages/home/messages/homeMessageListAdapter.tsx:85`
- Agent：`useAgentMessageListProviderValue`，`src/renderer/pages/agents/messages/agentMessageListAdapter.tsx:142`

工作台外围是窗口级 `AppShell`：标签页栏（`AppShellTabBar`）+ 路由标签（`TabRouter`）+ 侧栏 + 页面区（`AppShell.tsx:185-243`）。

### 1.2 侧栏折叠与窗口宽度：手动命令 + 页面级最小宽度

- 侧栏的展开与折叠由手动命令 `app.sidebar.toggle` 控制，窗口变窄时不会自动收起；未发现由 resize 观察器、媒体查询或 CSS 容器查询驱动的聊天侧栏折叠逻辑（`HomePage.tsx:408`）。测试中的 "Auto collapse pane" 是手动临时折叠命令，同样不改变偏好（`HomePage.test.tsx:1553-1571`）。
- 主窗口最小可缩放宽度随当前路由动态调整：进入聊天/代理工作台时外壳组件立即调用 IPC 把最小尺寸从默认 `MIN_WINDOW_WIDTH=960px`（`src/shared/utils/window.ts:1`）临时放宽到 `SECOND_MIN_WINDOW_WIDTH=520px`（`AppShell.tsx:21-22,137-144`，`window.main.set_minimum_size`），离开时还原——聊天页允许拖得比其他页面更窄。
- 阅读宽度限制是独立机制：`NarrowLayout`（`src/renderer/components/chat/layout/NarrowLayout.tsx`）把消息内容限制在窄排版（`chat.narrow_mode` 偏好，默认 `true`，`preferenceSchemas.ts:615`），是用户可关闭的排版偏好。

## 2. 会话列表、搜索与现场恢复

### 2.1 Topic 列表与生成运行指示

- Topic 列表数据：`/topics` 无限分页（页大小 200）＋置顶段/普通段两段排序，数据侧见会话与消息管理笔记；空状态（`Topics.tsx:1662-1666`）与加载骨架在此只记录存在。
- **运行指示器与聊天主链的交点**：Topic 行右侧的运行指示为跨面板组件 `ConversationRowStatus`（`src/renderer/components/chat/resourceList/base/ConversationRowStatus.tsx:20-51`），按消息运行状态显示不同的徽标/图标，并带 `aria-label` + `role="img"`（`:41`）。状态与视觉对应如下：

  | 状态 | 视觉 |
  | --- | --- |
  | 等待审批 | warning 徽标（`:25-31`） |
  | `pending` | `Loader2` 旋转图标（`:43`） |
  | `error` | `CircleAlert`（`:45`） |
  | 已完成但未读 | 绿色小圆点（`:47`） |

  状态由 topic 的流状态派生：本次完成时间与已读时间不一致、且该行不是当前行时才显示绿色小圆点（`Topics.tsx:1727-1735`、`useTopicStreamStatus.ts:48`）。指示器是绝对定位的 overlay，悬停或聚焦时淡出，把位置让给 pin 与 delete 操作（`ConversationRowStatus.tsx:17-18`）。
- **草稿存在指示**：Topic 行还有一层草稿图标，由 `TopicDraftIndicator` 订阅草稿缓存的按会话存在性查询决定是否出现；当前行与高优先级状态不显示该图标（`Topics.tsx:1890-1912`、`chatDraftCache.ts:50-52`）。

### 2.2 自定义会话分组与拖拽

普通 Topic 与 Agent Session 都有独立的自定义分组。列表可以在原有按助手、Agent 或其他维度分组时叠加展示自定义组；会话也能用行菜单移入或移出分组。分组标题有自己的创建、重命名、删除及重排入口。两类分组按会话类型分别保存。`src/renderer/pages/home/Tabs/components/topics/Topics.tsx:608-700`；`src/renderer/pages/agents/components/sessions/Sessions.tsx:811-886`。

拖放前先识别落点语义：移动会话、移动组标题及改变组内顺序分别处理。会话拖到自定义组时，列表向主进程提交组身份；有位置锚点的移动可以同时更新顺序。列表模式、排序和目标分组共同决定可用落点。`src/renderer/pages/agents/components/sessions/Sessions.tsx:1250-1328,1521-1556`；`src/main/data/services/TopicService.ts:457-520`。

### 2.3 消息搜索工作流

- **入口**：会话内搜索由 `MessageListSearch` 注册成 `chat.message.search` 命令，默认快捷键为 Ctrl+F（`preferenceSchemas.ts:794`）；打开时把当前选中的文本作为初始搜索词，Esc 关闭搜索（`MessageListSearch.tsx:307-316`）。
- **搜索栏 `FindBar`**：输入框（带 `aria-label`）、大小写/整词/包含用户三个开关、`i/N` 计数与上/下/关闭按钮依次排列，Enter 与 Shift+Enter 分别前进和后退（`FindBar.tsx:98-211`）。
- **匹配对象**：先在已加载的消息数据上做粗匹配——文本 part 投影为纯文本、排除 `pending` 状态的 assistant、多模型回复组按整组粒度匹配；再对已挂载的 DOM 求精确 Range，节点过滤会跳过按钮、引用与代码块工具栏（`messageSearch.ts:133-148`、`src/renderer/utils/contentSearch.ts:40-88`、`messageSearchDom.ts:10-18`）。
- **虚拟化窗口外的定位**：窗口外的消息通过粗匹配被找到并滚入视口，折叠的用户消息在导航时自动展开（`MessageListSearch.tsx:337-339`、`messageSearchDom.ts:29-34`）。
- **流式期间的匹配边界**：匹配数据在流式期间被锁存、流结束才重算，live 消息整体排除（`MessageListSearch.tsx:97-102`、`MessageList.tsx:746`）。
- **高亮**：用浏览器原生 CSS Custom Highlight API 设置 `message-search-matches` 与 `message-search-current` 两个高亮组，样式在 `src/renderer/assets/styles/index.css:227-228` 用 `::highlight()` 伪元素定义（`MessageListSearch.tsx:189-244`）。
- **跳转**：先处理卡片、网格等内部滚动容器，再让虚拟列表滚动到该消息所在行（`MessageListSearch.tsx:233-234`、`MessageList.tsx:315-319`）。
- **跨会话全局搜索**：`app.search` 打开全局搜索，分别检索实体和消息内容；选中内容结果会进入对应会话并定位消息。结果适配见 `useGlobalSearchPanelData.ts`。

### 2.4 现场恢复

- 切 Topic/标签页时 Composer 保持挂载（`ChatContent.tsx:47-56` 注释：外层壳先挂框架、消息列表拥有初始加载视图），草稿按会话缓存跨导航保留（3.3）；切换时保留的滚动位置、面板开关等其余局部状态未逐一核实。

## 3. Composer、草稿、附件与快捷输入

### 3.1 输入快捷操作

`ComposerSurface.tsx`（2316 行）基于 TipTap 富文本内核（`RichEditor`，`useRichTextEditorKernel`，`:1739-1785`）实现一套输入快捷操作：

- 发送：根据设置使用 Enter 或 Ctrl/Command/Alt/Shift+Enter 发送，单独 Shift+Enter 在非发送配置下换行。
- 输入历史：输入为空时 ArrowUp/Down 浏览历史（`:1461-1482`），Enter 确认、Escape 关闭；Escape 还能退出展开编辑器（`:1484-1488`）。
- Tab 遍历 prompt variable token（`:1490-1499`）。
- 正文为空时 Backspace 可移除最后附件。
- 另支持文件拖放/粘贴、图片/文件 token、@ 实体引用、slash/工具面板和 follow-up 队列。

### 3.2 附件拖入反馈：绿色虚线高亮

拖拽处理挂在文件拖放 hook 上（`src/renderer/components/composer/paste/useFileDragDrop.ts:102-160`）：文件/文本/文件夹路径分别处理，不支持的拖入类型弹 toast 提示（`:124-131`）。视觉反馈是 2px 绿色虚线边框 + 半透明绿色蒙层（`ComposerSurface.tsx:2165-2167`），颜色取自主题色变量。

### 3.3 草稿与编辑恢复状态机

`ChatComposerInner` 在一个组件内混杂了草稿缓存、输入历史导航、编辑会话恢复（含"编辑消息时保存旧草稿、取消编辑时还原"的完整状态机）、mentioned models、reasoning effort 的乐观更新+回滚、queued followups 等多套独立状态机，用多个 ref 协调（`inputHistoryToolsRef`、`skipDraftCacheWriteForHistoryPreviewRef`、`editingOriginalFilePartsByTokenIdRef`、`savedDraftBeforeEditingRef` 等）（取舍见第 10 节）。

以下两个行为已确认：

- **未发送草稿跨导航保留**：草稿按会话/对话粒度缓存（`chatDraftCache`/`agentDraftCache`），缓存键格式 `chat.composer_draft.<topicId>`、TTL 24 小时、内容含 `text/tokens/files/knowledgeBaseIds/mentionedModelIds/multiSelectMode` 等字段（`chatDraftCache.ts:5-18`）；切换 Topic/标签页后再回来草稿仍在，且 Topic 行有草稿存在指示（2.1）。
- **编辑用户消息可直接保存、不重发**：编辑历史用户消息后提供"仅保存"路径（`editMessage` 写回 parts 到 `PATCH /messages/:id`，`useChatWriteActions.ts:274-294`），不必触发重新生成；"编辑后重发"则走 `forkAndResend` 建兄弟行 + regenerate（`:346-396`）。

## 4. Agent、模型、工具与发送前配置

### 4.1 Agent/模型快速切换

- **选择器**：`ChatConversationControls` 同时提供助手选择器与模型选择器；模型可单选也可多选，已选模型可以移除，移除后恢复助手默认模型（`ChatConversationControls.tsx:132-208`）。
- **"指定模型重新生成"只作用于单次操作**：消息栏的重新生成模型选择器按能力过滤候选模型，选中结果不会改动助手的默认配置（`homeMessageListAdapter.tsx:760-787`）。
- **工具栏**：composer 工具栏支持固定、取消固定、拖拽重排和恢复默认。

重新打开普通 Topic 时，工作台先从当前消息历史取当前路径中最近一条带正文且有可识别模型 ID 的助手回复，并等历史载入后再初始化本会话的选择器；历史模型缺失时回退到运行时当前模型。该恢复作用于打开会话时的单次初始选择。`src/renderer/pages/home/ChatContent.tsx:317-329`；`src/renderer/components/composer/variants/chat/useChatMentionedModels.ts:94-122`。

### 4.2 多模型提及模式：如何触发"多模型同时回复"（UI 侧）

单选提及会同步模型选择器，多选只更新本次随消息提及的模型列表。发送时按该列表传模型 ID，主进程再解析并行执行。`src/renderer/components/composer/variants/chat/useChatMentionedModels.ts`。

### 4.3 发送前配置与请求的交界

四类发送前配置的最终去向见对话请求与上下文笔记，此处只记录各配置在渲染侧的落点：

| 配置 | 渲染侧落点 |
| --- | --- |
| 知识库 | 由 `withKnowledgeScopePart` 生成知识库范围 part 并入请求（`ChatComposer.tsx:1344`） |
| 附件 | 转成 file parts 提交（`ChatComposer.tsx:1365-1368`） |
| 联网开关 | 读取偏好 `assistant.settings.enableWebSearch`，写入请求能力体 `capabilityBody`（`useChatWriteActions.ts:296-301`） |
| 推理强度 | 作为独立字段 `reasoningEffort` 传递（`useChatRuntimeState.ts:290-305`） |

工具面板"要不要显示某工具"由 `ComposerToolRuntimeHost` 与各 `defineTool` 在渲染期决定，实际携带由主进程模型能力判定（同上一节链接）。

## 5. 发送、排队、流式反馈与停止

- **发送入口**：Composer 将提交交给会话发送逻辑，渲染器通过 `ai.stream.open` 请求主进程。请求期间显示发送状态，未获准时显示对应提示。`useConversationTurnController.ts`。
- **排队**：流式期间继续输入会进入 follow-up 队列，条目显示在底部小面板 `QueuedFollowupsDock` 中，可 steer、编辑、删除或暂停（按钮均有 `aria-label`）；topic 空闲时队列自动 drain，reserved-branch 条目在流式期间被禁用（`ChatComposer.tsx:1401-1421`、`QueuedFollowupsDock.tsx:97-165`）。
- **生成反馈**：流式尾部以 live 层渲染，历史层与 live 层的切分由 `useMessageStreamingLayers` 提供的 `streamingLayers` 决定（渲染实现见消息渲染器笔记）；消息区初始加载骨架延迟 160ms 出现以避免闪烁，容器带 `aria-busy`（`MessageListLoading.tsx:4-21`）。
- **暂停/停止**：Composer 提供独立按钮及可访问名称。停止按钮经流取消接口触达执行侧取消信号；按钮与实际任务在各运行时的时序待验证。`ComposerSurface.tsx`。
- **Toast 交点**：Topic 侧导出图片用 `toast.loading({ key, promise, onError })` 再各自 success/error（`Topics.tsx:362` 附近）；复制代码等操作的 toast 反馈属于通用界面盘点，不统计。

## 6. 消息操作、分支与版本导航

### 6.1 消息操作清单与可用性

`messageMenuBarActions.tsx` 集中注册消息操作清单（各操作注册点见下表），每个操作带翻译 label 与可用性判定（如编辑 `:423`、新建分支 `:439`），流式期间部分按钮整体禁用（`messageMenuBarConfig.ts:24` 的 `STREAMING_DISABLED_BUTTON_IDS`）。

| 操作 | 注册点（`messageMenuBarActions.tsx`） |
| --- | --- |
| 编辑 / 复制 / 重新生成 / 指定模型重新生成 | `:291` / `:303` / `:311` / `:322` |
| 翻译 / 点赞 / 保存到笔记/知识库/文件 | `:334` / `:358` / `:370,461-486` |
| 删除 / 更多菜单 / 新建分支 / 多选 | `:382` / `:410` / `:434` / `:448` |
| 导出（图片/Markdown 含 reasoning/Word/Notion/语雀/Obsidian/Joplin/思源） | `:493-571` |
| 复制纯文本/图片 | `:576-587` |

**删除可用性**：消息尚未加载或正在生成时，操作禁用并给出相应提示。入口见 `useChatWriteActions.ts`，各原因的文案映射见 `messageDeleteAvailability.ts`。
**可用性判定机制**：几乎所有 action 的 `availability` 都在判断 `!!actions.xxx`——能力是否出现完全由适配器注入的字段决定（6.2），不是 if/else 页面模式分支。

### 6.2 适配器注入的操作面：共同契约与业务专属能力

- 能力以**可选字段对象**注入：两个 hook 分别组装通用能力（导出、复制、通知等）与按消息的可变能力，`messageListProviderBuilder` 里三个 pick 函数再挑选叶子状态、叶子动作与头部动作，只把实际存在的字段写进 state 与 actions（`useMessageListAdapterCapabilities.ts:30`、`useMessageLeafCapabilities.ts:112`、`messageListProviderBuilder.ts:24-66`）。
- **Home 适配器**（`homeMessageListAdapter.tsx`）：没有只读标志，注入全套写操作，每个写操作都经 `requireChatWrite('xxx')` 从 `ChatWriteContext` 取真实实现（该 context 由 `ChatContent.tsx:265` 注入）；注入清单见本节末尾源码列表（`homeMessageListAdapter.tsx:839-876`）。
- **Agent 适配器**提供用户消息“编辑并重发”、兄弟分支切换与“复制为新会话”。编辑入口只对普通交互模式下、非跨会话投递的用户消息显示，并在编辑忙碌时禁用；复制依据 runtime checkpoint 判断可用性，通过 IPC 创建会话后跳转新现场，子会话另有来源返回入口。编辑会保留原分支，持久化和原生历史语义见[会话与消息管理笔记](../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md)。依据：[agentMessageListAdapter.tsx:412–497](../../cherry-studio/src/renderer/pages/agents/messages/agentMessageListAdapter.tsx#L412-L497)。
- **agent 专属操作**：另多出工作区文件、工具审批与 artifact 面板等入口，分别用于回应工具审批、打开 artifact 文件、打开 agent 工具流，以及在外部应用中打开、按路径打开；相对路径由 `resolveWorkspaceFilePath` 解析到 agent workspace 目录。这些是 agent 运行时才有的概念，Home 侧没有对应实现（`agentMessageListAdapter.tsx:123-137`）。
- **终态兜底**：Agent 侧在回合已结算、消息却没有可见内容时补一条错误提示，避免列表停留在空白或加载状态。入口为 `withTerminalErrorFallback`。
- 总结：入口差异来自两份完全独立的 hook，各自组装一份 `MessageListActions` 对象，字段有没有由各自的业务上下文决定；代码里没有 if/else 判断"我是 Home 还是 Agent"的分支。

**本节末尾源码列表**（各适配器注入的写操作集合）：

- Home 注入的写操作（`homeMessageListAdapter.tsx:839-876`）：

  ```text
  deleteMessage
  deleteMessageGroup(WithConfirm)
  editMessage
  startMessageBranch
  setActiveBranch
  regenerateMessage
  translateMessage
  abortMessageTranslation
  removeMessageTranslation
  renderRegenerateModelPicker
  ```
- Agent 通过独立的 startEditing、setActiveBranch 与 forkSession 提供编辑重发、兄弟切换和复制新会话；普通 regenerate、翻译与代码块直接保存未由该适配器注入（[agentMessageListAdapter.tsx:479–525](../../cherry-studio/src/renderer/pages/agents/messages/agentMessageListAdapter.tsx#L479-L525)）。

### 6.3 分支面板（TopicBranchPanel）：消息树的图形导航

右侧分支面板（`src/renderer/pages/home/components/TopicBranchPanel.tsx`，301 行）把整个 Topic 的消息树渲染成一张 React Flow 图，是"在树上选分支/开分支"的图形入口，与消息列表的 `< i/N >` 兄弟导航并存：

- **数据流**：面板打开后按"拉全量树 → 叠加 live 态 → 生成图"三步组装，三步都由面板组件调度，头部显示 `branchCount` 与 `nodeCount` 统计（`TopicBranchPanel.tsx:63-268`）：
  1. 拉全量树：请求 `/topics/:topicId/tree`，`depth: -1`
  2. 叠加 live 态：`mergeTopicMessageFlowLiveTree` 把流式消息并进树
  3. 出图：`buildTopicMessageFlowGraph` 生成节点与边，`layoutTopicMessageFlowGraph` 计算布局

  "DB 树 + live overlay 合并"的数据侧见会话与消息管理笔记。
- **图构建**（`topicMessageFlowGraph.ts`）：构建器把树响应中的节点与兄弟组去重合并，并回溯活动路径、给边打状态标签、统计叶子数作为分支数（各函数与定位见本节末尾源码列表）。
- **布局**（`topicMessageFlowLayout.ts`）：用 dagre 做 `rankdir: 'TB'` 分层，节点固定 220×112、nodesep 56/ranksep 96；兄弟顺序按（深度, 创建时间, id）强制排序；边样式按状态着色——活动路径 `var(--success)` 加粗 + `animated`、非活动分支淡色虚线、兄弟边普通虚线（各常量与定位见本节末尾源码列表）。awaiting-input 空分支叶子是持久化树节点（`data.isAwaitingInput`），正常参与 dagre 布局。
- **画布**（`TopicMessageFlowCanvas.tsx`）用 React Flow 配置交互：关闭节点连接与拖拽、关闭双击缩放、只挂载可视区域节点，缩放范围 0.08–1.4，空树时渲染空状态。叠加层有右下角按节点角色着色的 `MiniMap`、左下角的 `Controls` 与图例（`TopicMessageFlowCanvas.tsx:208-263`）。
- **视口管理**：初始视口由 `getRootFocusViewport` 把根节点定位在画布顶部；面板在 dock 与 popout 之间切换（`focusKey` 变化）时重新测量容器并复位视口（`TopicMessageFlowCanvas.tsx:90-206`）。
- **节点卡**（`TopicMessageFlowNode.tsx`）：显示 role 徽标（user=success 系、assistant=info 系）、模型短名（取最后一段）、两行摘要、状态圆点（pending/success/error/paused）与时间（MM/DD HH:mm）；`isActive` 节点 ring 高亮、非活动分支 `opacity-55`；Handle 仅装饰（各定位见本节末尾源码列表）。
- **预览卡**：悬停 300ms 后 Popover 打开完整预览卡：按需拉取全量消息，复用主消息区的 `MessageContent` 真实渲染；awaiting-input/上下文边界节点不触发（各定位见本节末尾源码列表）。
- **点击**：节点点击按是否在活动路径上决定定位或切换，分支切换与兄弟版本选择共用活跃路径语义。`TopicBranchPanel.tsx`。
  - 点到 awaiting-input 活动节点：不动作
  - 点到活动路径上的节点：仅定位，不切分支
  - 其他节点：拉该分支最新叶子，切换 active 节点并刷新
- **右键菜单**由 `CommandContextMenu` 承载，菜单项定义在 `getNodeContextMenuItems` 中，共三项（`TopicBranchPanel.tsx:182-294`）：
  - "从这条消息发起新分支"：只对 assistant 节点可见可用，禁用条件只看节点角色
  - "复制分支到新 Topic"：调 `POST /topics/:id/duplicate`，始终可用
  - awaiting-input 叶子的"删除该分支"：调 `DELETE /messages/:id?awaitingInputOnly=true`（服务端守卫见会话与消息管理笔记）
- **分支草稿工作流**：从历史消息开新分支会先保存一个空用户叶子，分支面板显示等待输入；当前回复仍在生成时保持原活动路径。`useTopicBranchActions.ts`。
- **重命名入口**：`topic.rename` 在会话页打开名称输入，确认后更新标题。

**本节末尾源码列表**（分支面板各入口与图构建的定位）：

- `TopicBranchPanel.tsx`：面板打开时按"拉全量树 → 叠加 live 态 → 生成图"三步取数并统计，节点点击、右键菜单与发起分支三个交互入口分别是 `handleNodeSelect`、`getNodeContextMenuItems`、`handleStartNodeBranch`（`TopicBranchPanel.tsx:63-294`）。
- `topicMessageFlowGraph.ts`：构建器负责节点与兄弟组去重合并、回溯活动路径、给边打状态标签，并按叶子数统计分支数（`topicMessageFlowGraph.ts:13-152`）。
- `topicMessageFlowLayout.ts`：dagre 分层、固定节点尺寸与间距、兄弟排序约束、边样式常量（`EDGE_COLORS` 与 `toReactFlowEdge`）都在此文件（`topicMessageFlowLayout.ts:14-205`）。
- `TopicMessageFlowCanvas.tsx`：交互开关、可视区挂载、缩放范围、MiniMap 与 Controls、图例、空状态与视口复位（`TopicMessageFlowCanvas.tsx:90-263`）。
- `TopicMessageFlowNode.tsx`：role 徽标、模型短名、状态圆点、ring 高亮与透明度切换、Handle 装饰，以及预览卡的 Popover 结构与触发条件判断；预览卡按需请求 `GET /messages/:id` 并复用 `MessageContent` 渲染（`TopicMessageFlowNode.tsx:25-294`）。
- 分支相关接口：切换分支用 `GET /topics/:topicId/path?nodeId=` 与 `PUT /topics/:id/active-node`，复制分支用 `POST /topics/:id/duplicate`，删除 awaiting-input 分支用 `DELETE /messages/:id?awaitingInputOnly=true`；新建分支走 `POST /messages/:id/branches`，由 `useTopicBranchActions` 的 `reserveBranch` 封装（`TopicBranchPanel.tsx:91-228`、`useTopicBranchActions.ts:18-31`）。

## 7. 多会话、多模型、群聊与后台生成

- **多模型并行**：Composer 多选模型后，主进程按模型分派执行。读侧将同组回复按模型分桶，通过横向或网格布局和兄弟版本导航展示。`SiblingsContext.ts`。
- **运行标记**：Topic 列表行的 `ConversationRowStatus` 让用户在侧栏看到哪个会话仍在运行、等待审批或已完成未读（2.1）；切换会话/标签页后 Main 进程仍可继续生成（渲染侧 detach 不 abort、release 不拆 reader，见对话请求与上下文笔记）。
- 群聊、子 Agent、后台任务面板的界面区分本次未调查（Agent 会话本身存在独立的会话列表与消息壳，但"多路对话返回对应现场"的完整工作流未展开）。

## 8. Chat UI 状态所有权与同步（含桌面集成）

### 8.1 UI 状态所有权

- **分支草稿已是持久化行**："从历史节点开新分支"走 `useTopicBranchActions.reserveBranch` 持久化空 user 叶子 + `fill-reserved` 填充（6.3；数据侧语义见会话与消息管理笔记）。
- **live branch 前端状态广播**：`TopicMessageFlowLiveState` 仍是纯前端结构，只广播流式中消息；分支面板 dock/popout 时视口按 `focusKey` 复位（6.3 画布）。
- **草稿事实源**：按会话缓存于 cacheService（`chatDraftCache`，24h TTL，3.3）；Topic 行草稿指示订阅同一缓存（2.1）。
- **运行状态事实源**：主进程共享缓存键 `topic.stream.statuses.<topicId>`（`useTopicStreamStatus.ts:36`），"本窗口已读"读收条是另一个跨窗口共享键（`:37-39`）——运行指示是跨窗口一致的，不是窗口本地状态。
- **无全局状态库**：parts 分层、overlay、状态广播等全部用 hook/ref + 共享缓存实现，仓库明确不引入全局状态库（`useStableMessagePartsLayers.ts:5-22` 注释）。

### 8.2 桌面端集成：托盘、通知、快捷键

- **托盘**：mac 上 `TrayService.ts` 按系统明暗主题切换亮、暗两套托盘图标；点击托盘图标的行为由偏好 `feature.quick_assistant.click_tray_to_show` 决定，开启时唤起 QuickAssistant 悬浮窗，关闭时唤起主窗口（`TrayService.ts:29-71`）。
- **托盘无角标**：托盘本身**不显示未读消息数/流式状态角标**，未检索到 `setBadgeCount`/`flashFrame`/`setOverlayIcon` 等角标 API 调用。
- **会话完成与审批通知**：主进程通知服务订阅普通聊天与 Agent 的完成/审批事件，按会话类型和 ID 生成导航目标。持久化会话成功结束才发完成事件，文案取最后一句回复或会话名；审批另用 warning 状态。若有聚焦的完整窗口，只向该窗口发送应用内通知；主/分离窗口均挂载通知消费组件，当前活动标签就是目标会话时抑制 toast，其余 toast 可点击返回目标现场。依据：[ChatStreamLifecycle.ts:71–89](../../cherry-studio/src/main/ai/streamManager/lifecycle/ChatStreamLifecycle.ts#L71-L89)、[NotificationService.ts:49–144](../../cherry-studio/src/main/services/NotificationService.ts#L49-L144)、[ConversationNotificationRuntime.tsx:10–32](../../cherry-studio/src/renderer/components/ConversationNotificationRuntime.tsx#L10-L32)。
- **失焦与系统通知**：无聚焦完整窗口时才读取助手通知偏好，开启后创建 Electron 原生通知；点击经会话导航服务聚焦现有目标或打开对应会话。助手回复完成开关因此有真实执行入口，与只查找渲染层通知调用会得出的结论不同。操作系统通知中心、平台通知权限与点击后的焦点表现尚未运行验证。主进程另在全部系统通知偏好关闭时清 macOS Dock 计数；托盘角标与 Dock 计数是两类表面。依据：[NotificationService.ts:67–86,135–160](../../cherry-studio/src/main/services/NotificationService.ts#L67-L86)。
- **全局快捷键**：`ShortcutService.ts` 按**本地/全局分轨**——带 `global` 标记的快捷键在系统级注册，其余本地快捷键通过窗口的 `webContents.before-input-event` 事件按命令解析拦截，guest webview 的输入同样覆盖；应用失焦时本地快捷键自然不生效（`ShortcutService.ts:44-187`）。
- **冲突处理**：快捷键被其他应用占用时仍记录冲突集合，并经 IPC 广播给渲染层展示提示（`ShortcutService.ts:243-266`）。
- **标签页导航**：`tab.next` 与 `tab.prev` 两个标签页导航快捷键在 `AppShell` 中注册（`AppShell.tsx:100-101`）。
- **速查表缺失**：所查入口中没有独立的"快捷键帮助面板/速查表"浮层，快捷键说明只以"设置 > 快捷键"静态配置页的形式存在（`ShortcutSettings.tsx`，导出在 `:672`）。

## 9. 键盘、焦点、响应式与关键路径可用性

### 9.1 无障碍：列表完整，输入区有缺口

**做得到位的地方**（有代码实证）：

- `ResourceList` 是 Topic 列表与 Agent Session 列表共用的基础组件，实现了标准的 roving tabindex 与 `aria-activedescendant` 模式；方向键、Home、End、Enter 等键盘操作都有测试覆盖，并断言该属性随焦点正确移动，会话导航这条关键路径的键盘可用性由此有保障（`__tests__/ResourceList.test.tsx:611-674`）。
  - 容器带 `role="listbox"`（`ResourceListVirtual.tsx:554,788`）
  - 行带 `role="option"` 与 `aria-selected`（`ResourceList.tsx:416-417`）
- **消息操作栏按钮都有 `aria-label`**：按钮组件显式传入 `aria-label`，取值为 action 的翻译文本，例如"编辑""复制""重新生成"；模型选择器、翻译与更多菜单同样显式传入（`MessageMenuBarToolbarRenderers.tsx:83-107,292-424`，label 来源 `messageMenuBarActions.tsx:291-412`）。
- 折叠交互（用户消息折叠、Thinking 块展开/收起）用真实的 `aria-expanded`/`aria-controls`，且是可聚焦、可键盘触发的 `role="button"`（`MainTextBlock.tsx:291-292`、`ThinkingBlock.tsx:115-129`）——但这两个是消息内容组件，渲染细节见消息渲染器笔记。

**实证的缺失**：

- **Composer 输入区本体没有可访问名称**：富文本输入框基于 TipTap 的可编辑组件，可编辑根节点没有 `aria-label`——富文本内核支持可选 `ariaLabel`（`useRichEditor.ts:43,381-382`），但 `ComposerSurface` 调用内核 hook 时未传入、编辑器属性只有 class/style（`ComposerSurface.tsx:1432-1440,1739-1785`）；输入区本体依赖浏览器/TipTap 默认的可编辑语义。
- 输入区外围工具按钮（暂停、编辑定位、取消编辑、展开高度等）都有可访问名称（`ComposerSurface.tsx:2095-2201`）。

消息回合轨道可接受键盘焦点。方向键、Home 和 End 移动焦点，按钮原生激活跳到对应回合；活动位置提供读屏属性。轨道折叠或不可见时退出焦点与读屏树。`src/renderer/components/chat/messages/list/MessageAnchorLine.tsx:250-273,420-482`。

### 9.2 键盘主链与响应式

- 输入区键盘操作（发送键配置、历史浏览、Tab 遍历变量、Escape）见 3.1；会话列表键盘（listbox）见 9.1；搜索栏键盘（Enter/Shift+Enter/Esc、输入框自动聚焦）见 2.3；分支面板的键盘操作（树图能否用键盘导航）未核实。
- 响应式：无断点驱动的聊天侧栏自动折叠（1.2）；移动端/小屏布局未调查。

## 10. 当前交互补充

- Agent 任务在工作台中新增悬浮进度胶囊，并提供子 Agent 流程的返回导航和更清晰的运行状态。
- 定时任务卡片显示最近运行状态。
- 消息菜单包含“复制为新对话”，多选弹窗支持全选；所有 assistant 消息采用统一编辑入口，消息页脚始终显示 token 用量。
- Composer 支持分别配置发送、换行与 steer 快捷键，草稿以原子快照写入缓存，长文本粘贴不会再由过期快照覆盖；粘贴截图时携带其中的文本。
- 全局搜索输入使用 IME 感知的 debounce，输入法组合过程不发中间查询；结果显示会话所有者与 workspace 上下文。相关入口见 `src/renderer/components/GlobalSearch/useImeAwareDebouncedValue.ts`、`GlobalSearchResults.tsx`。
- 主窗口引入会话标签页：Topic、Agent 会话与文件预览都可以开成标签，新标签插在当前标签右侧，活动标签有独立视觉态；切换标签复用同一路由承载，标签标题随会话改名同步。状态由 `src/renderer/hooks/tab/` 下的 hook 持有，不进入会话数据。
- 多选操作栏新增导出按钮，与单条消息共用同一套文本导出目标；图片类导出仍只支持单条消息或整个 Topic。分支面板的节点菜单新增"删除分支"，删除范围是所选节点到其叶子的一条路径。
- 用户可以直接编辑并重发最后一条用户消息，重发创建新的分支并保留原消息；被编辑过的已签名 reasoning 在重放时降级为普通文本。
- 删除会话先移入回收站，回收站条目可以恢复，超过保留期的条目由后台任务清理。

上述结论覆盖入口、状态来源和事件连接；焦点顺序、屏幕阅读器与各平台窗口行为属于运行验证范围，本轮未执行。依据：`src/renderer/components/composer/ComposerFloatingCapsule.tsx`、`src/renderer/pages/settings/TasksSettings.tsx`、`src/renderer/components/chat/messages/frame/messageMenuBarActions.tsx`、`src/renderer/components/chat/messages/MultiSelectActionPopup.tsx`、`src/renderer/components/GlobalSearch/`。

## 11. 设计取舍与已确认边界

- **`ChatComposer.tsx` 单文件体量大**（约 1859 行）：`ChatComposerInner` 一个组件本体加上闭包状态，混杂了草稿缓存、输入历史导航、编辑会话恢复（含"编辑消息时保存旧草稿、取消编辑时还原"的完整状态机）、mentioned models、reasoning effort 的乐观更新+回滚、queued followups 等多套独立状态机，在同一个函数体内用多个 ref 协调（3.3）。
- **branch draft 的持久化载体**（8.1）：草稿由 `reserveBranch` 持久化为空 user 叶子行，代价是空叶子需要在渲染与删除/填充路径上做派生判断与守卫（数据侧见会话与消息管理笔记）。
- **适配器模式**：Home 与 Agent 各自提供适合本业务的编辑、分支和执行操作，下游按能力存在性显示按钮。理解一个入口需同时追踪适配器与能力 hook，不能以两侧是否共用消息壳判断读写能力。
- **搜索的"数据 + DOM"双轨**（2.3）：粗匹配在已加载数据上、精确高亮在已挂载 DOM 上，虚拟化窗口外的消息可定位但无 DOM 高亮；流式行被排除、未加载页搜不到，由分页与数据匹配的组合决定，数据侧影响见会话与消息管理笔记。
- **桌面集成边界**（8.2）：完成与审批通知可返回会话；托盘未读角标和快捷键速查浮层在所查入口中未找到。
- **类目边界**：本笔记只记录用户工作流与界面状态；树模型与指针语义在会话与消息管理笔记，流式执行与最终化在对话请求与上下文笔记，消息壳与 Markdown 渲染在消息渲染器笔记。

## 12. 未验证事项

- 视觉效果、焦点顺序、键盘可用性、响应式行为、系统通知需要运行验证（本笔记结论主要来自静态代码）。
- 停止/暂停按钮状态与真实任务状态的对应关系、切走 Topic 后任务收口（见对话请求与上下文笔记）。
- 草稿粒度已核实为"按会话缓存、跨导航保留"（3.3）；切换 Topic 保留的滚动位置、分支面板键盘操作仍未核实。
- 移动端布局、QuickAssistant 悬浮窗与主窗口的状态同步未调查。

## 13. 关键源码索引

- `src/renderer/pages/home/Chat.tsx`、`ChatContent.tsx`、`ChatMain.tsx`（命令注册、重命名、搜索挂载）
- `src/renderer/pages/home/Tabs/components/topics/Topics.tsx`（拖拽排序、运行指示、草稿指示、空状态）
- `src/renderer/pages/home/components/TopicBranchPanel.tsx`、`src/renderer/components/chat/flow/{TopicMessageFlowCanvas,TopicMessageFlowNode,topicMessageFlowGraph,topicMessageFlowLayout}.ts(x)`
- `src/renderer/components/composer/variants/ChatComposer.tsx`、`ComposerSurface.tsx`、`chat/ChatConversationControls.tsx`、`chat/useChatMentionedModels.ts`、`chat/chatDraftCache.ts`
- `src/renderer/components/chat/messages/list/MessageListSearch.tsx`、`messageSearch.ts`、`messageSearchDom.ts`、`src/renderer/components/FindBar.tsx`、`src/renderer/utils/contentSearch.ts`（会话内搜索）
- `src/renderer/components/GlobalSearch/GlobalSearchPopup.tsx`、`GlobalSearchPanel.tsx`（全局搜索）
- `src/renderer/components/chat/messages/frame/messageMenuBarActions.tsx`、`MessageMenuBarToolbarRenderers.tsx`
- `src/renderer/pages/home/messages/homeMessageListAdapter.tsx`、`src/renderer/pages/agents/messages/agentMessageListAdapter.tsx`
- `src/renderer/components/chat/messages/MessageListProvider.tsx`、`messageListProviderBuilder.ts`、`hooks/useMessageListAdapterCapabilities.ts`
- `src/renderer/components/chat/resourceList/base/ResourceList.tsx`、`ResourceListVirtual.tsx`、`ConversationRowStatus.tsx`（listbox 键盘语义与运行指示）
- `src/renderer/hooks/SiblingsContext.ts`（`< i/N >` 兄弟导航）
- `src/renderer/components/layout/AppShell.tsx`、`src/renderer/pages/home/HomePage.tsx`（标签页、侧栏、最小宽度）
- `src/main/services/{TrayService,NotificationService,ShortcutService}.ts`（桌面集成）
- [已调查能力汇总](../已调查能力汇总/Cherry-Studio-已调查能力汇总.md)：按能力查找专项。
