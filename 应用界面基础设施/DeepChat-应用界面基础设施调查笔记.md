# DeepChat 应用界面基础设施调查笔记

> 调查对象：`https://github.com/ThinkInAIXYZ/deepchat`
>
> 调查更新日期：2026-11-05
>
> 代码快照：`3db91f876ad903b17215da94cd1a4a6398823dad`（分支：`dev`）
>
> 调查方式：基于当前代码快照进行静态源码核对；从应用装配和公共实现入手，抽样核对业务消费方；依赖内部行为和运行表现单独标注
>
> 调查范围：应用装配、弹窗与浮层、通知与错误反馈、主题、响应式、常见内容交互及项目特有的界面基础设施；聊天业务主链由相邻类目笔记承接
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## Clean 桌面外壳、设置页与编辑器

> 证据：2026-12-11 静态复核 `d19a16a68c795759e8c915503816473b09a76ba4`（分支：`dev`）。本节覆盖以下主链与边界。正文保留旧组件清单、token 行号、通知、无障碍和平台行为等原始证据。

- **外壳与主题**：主聊天和设置外壳采用 Clean 改版中的背景、边框与面板阴影。设置窗使用独立导航区和圆角内容面板，标题栏与侧栏共享背景；应用主题样式依然通过语义变量提供明暗覆盖。见 `src/renderer/settings/App.vue:1-116`、`src/renderer/src/assets/style.css`。
- **共享编辑器**：工作区代码与 trace 通过 `useStreamDiffEditor` 使用 stream-diffs 创建、更新和销毁编辑器。应用仍有独立 settings、floating、browser-overlay、splash 页面入口，仓库布局见 [仓库分布](../仓库分布/DeepChat-仓库分布调查笔记.md)。

## 结论摘要

DeepChat 以 shadcn-vue 和 Reka UI 原始组件为基础，并在少数场景增加 dc-ui 业务壳。弹窗有三种消费方式：主进程发起的全局消息框、业务确认组件和组件内 Dialog；它们共享底层原语，但状态所有者并不相同。

最完整的公共机制是通知系统。渲染层 NotificationManager 处理归一化、聚合、优先级和展示预算，主进程负责跨窗口语义路由，每个窗口再挂载 vue-sonner Host。相比之下，已导出的 DcToast 门面目前没有业务消费。

主题由主进程设置和 Electron nativeTheme 共同持有，渲染层通过带 revision 的 IPC 快照同步。用户配置集中在明暗、字号和正文或代码字体；主色阶、圆角和密度没有用户入口，也没有主题市场、壁纸、导入导出或自定义 CSS。多窗口主题与通知链路已静态确认，视觉时序仍未运行验证。

设置窗的控制中心集中了渠道、定时任务、同步和记忆四块功能，各有自己的页面组件：

- 渠道目录与多阶段新增流程：`ProviderCatalog.vue`、`AddProviderFlow.vue`
- 定时任务列表与详情面板，含投递与调度模板：`cronJobs/`、`CronJobsSettings.vue`
- 同步设置页与独立 store：`TunnelSyncSettings.vue`、`stores/tunnelSync.ts`
- 记忆影响复核与谱系视图：`MemoryImpactReview.vue`、`MemoryLineageSection.vue`

选择组原语位于 `src/dc-ui/components/choice-group/`，Provider 设置页采用分阶段编辑凭据；它们继续使用既有 renderer 到主进程的配置边界，未构成新的全局状态所有者。

应用级无障碍支持现在参与聊天渲染策略：renderer 读取 Electron accessibility support 状态；启用时 ChatPage 关闭消息窗口化，并为消息区、搜索、Mentions、附件和交互面板补齐 region、listbox、live status 与可访问名称。静态代码能确认接线，不能替代真实屏幕阅读器验证。

## 系统边界与总体装配

**界面栈。** Vue 3 + Pinia + @pinia/colada + vue-router（hash history）+ vue-i18n；样式 Tailwind CSS v4 + tailwindcss-animate + tw-animate-css；

组件层 = src/shadcn（shadcn-vue 原始组件，底层 Reka UI reka-ui@^2.10.1）+ src/dc-ui（业务公共壳：DcButton、DcConfirmDialog、DcEmpty、DcSkeleton、DcSheetPanel、StatusPill、InlineError 等）+ 业务组件目录。无 Element Plus/antd/Naive；

无 framer-motion。package.json 依赖确认 Reka UI、vue-sonner、@vueuse/core、@iconify/vue、vue-virtual-scroller、vuedraggable、tippy.js 等在列；这份清单只反映依赖声明，下文的库使用均给出源码接入点。
- **渲染入口装配。** `bootstrap()` 先等待 i18n 实例创建完成，并把 `document.documentElement.dir` 设为 rtl 或 auto；随后调用 createApp，依次装入 Pinia、PiniaColada、router 和 i18n，挂载 `#app` 之后用 setTimeout 预载图标。PiniaColada 的 staleTime 为 30_000、gcTime 为 300_000，注释说明 renderer 数据经 IPC 读取、保持热缓存。装配顺序与参数见 `src/renderer/src/main.ts:14-44`。

  **挂载前没有主题内联脚本**（见第 4 节）。

**应用壳。** App.vue → ChatMainApp.vue。

应用壳依次装入 TooltipProvider、标题栏、侧栏和主路由。路由在启动状态就绪后才渲染；其后统一挂载消息框、MCP 交互弹窗、通知 Host、文本菜单、翻译浮层和 Spotlight 等全局浮层，装配见 `App.vue:537-573`。

工具提示、主题/语言投影、语义通知订阅、快捷键/深链 IPC 也都在壳层接通，相关入口见 `App.vue:381-421,107-126`。

**多窗口与多入口。** 同一 src/renderer/src 代码树被多个入口复用——主聊天窗与设置窗各挂自己的 NotificationHost（`ChatMainApp.vue:560` 与 `src/renderer/settings/App.vue:88`）；

悬浮聊天窗加载的是**同一个 chat-main index.html 的 #/chat 路由**（`src/main/desktop/window/FloatingChatWindow.ts:255-265`，由 tabPresenter 注册 webContents 桥）；

另有 src/renderer/floating（悬浮按钮，自建轻量 Vue 根，`floating/main.ts:19-24`，主题经 floatingButtonAPI 独立拉取）与 src/renderer/browser-overlay（浏览器浮层）两个入口。

主题、语言和设置经主进程事件广播；聊天运行时由主进程权威状态投影到各窗口。窗口内独立缓存完整流式内容，绑定窗口接收流快照，其余窗口通过节流 activity 与状态事件更新最近视图，终态 activity 立即广播（`src/main/events/sessionEventRouter.ts:78-95,160-179`、`src/renderer/src/stores/ui/messageIpc.ts:230-245`）。

**状态所有权概览。** 弹窗分三类——全局确认 MessageDialog 由主进程 DialogService 持状态（Promise map）、renderer dialog store 只做呈现；业务确认对话框状态在页面局部（pendingDeleteMessageId 等）；MCP 采样/许可等系统对话框由各自 Pinia store 持有。

Toast 由 renderer 模块级 NotificationManager 持有（不依赖组件树），主进程语义通知路由持 episode 注册表。主题权威在主进程 settings store，renderer theme store 订阅。UI 偏好（字号、字体、自动滚动等）走主进程 settings 键（DesktopSettings）经 IPC 同步（uiSettingsStore）。

## 1. 界面栈、公共组件与状态所有权

- **shadcn 原始层**（src/shadcn/components/ui/*，49 个目录）：Dialog、AlertDialog、Popover、DropdownMenu、ContextMenu、Tooltip、Sheet、Tabs、Select 等均为 Reka UI 薄封装（例如 `dialog/DialogContent.vue:31-52` 就是 Portal、遮罩、内容、默认关闭按钮和 Tailwind 动画类）。

  Reka UI 内部的 Esc、遮罩点击、focus trap、动画、`data-[state]` 类均属依赖库内部行为，本次未下钻 node_modules，一律标为未核实。
- **dc-ui 业务壳**（src/dc-ui/components，17 个组件目录）：包含按钮、确认框、空态、骨架、侧面板、状态徽标、提示、表单和 DcToast 等公共组件。

其中 DcToast（`src/dc-ui/components/toast/DcToast.ts:19-24`）是 notifyRenderer 的 success、info、warning、error 门面，但**全仓库检索（src 下所有 .vue/.ts）零消费**，仅被自己的 index.ts 引用——属于已导出未接入的过渡组件；

实际业务全部直呼 @renderer-notifications/rendererNotificationPort 的 notifyRenderer（约 33 个文件命中）。

**状态所有权模式。** 通知由 renderer 模块级单例 rendererNotificationManager 持有（`rendererNotificationRuntime.ts:9-13`），命令入口与渲染 viewport 共享同一 store；主题由主进程持有权威状态，renderer Pinia store 订阅投影；

侧栏/侧边面板使用 Pinia store，宽度与折叠态经 useStorage 落 localStorage（见第 5 节）；全局确认对话框由主进程 DialogService 持有状态（见第 2 节）。

## 2. 弹窗、浮层与菜单

### 2.1 三类弹窗消费方式

1. **全局命令式确认 MessageDialog**：主进程 DialogService（`src/main/desktop/dialog.ts:32-66`）的发送入口生成请求（含 nanoid、按钮和可选超时），经 dialog.requested 事件发给当前活动窗口；

renderer 的对话框 store 收事件后驱动 MessageDialog（shadcn AlertDialog 呈现，`MessageDialog.vue:2-49`）。同一窗口同时只有一个 pending 对话框，重复调用会先处理旧请求；

当 timeout 大于 0 且有默认按钮时，倒计时以 100ms 步进，到期自动提交默认键（`stores/dialog.ts:23-34`）；按钮文本默认按 i18n 键翻译。消费方示例：useMessageActions 的删除确认经 DcConfirmDialog（页面内），知识库索引重建等主进程场景经 MessageDialog。
2. **页面内业务确认 DcConfirmDialog**（`src/dc-ui/components/confirm-dialog/DcConfirmDialog.vue:55-90`）：包 shadcn AlertDialog，并用自研异步动作组件封装按钮；

该组件提供 danger 样式、确认文案、忙碌态和禁用确认四项能力。ChatPage 删除消息时的确认框就是它，状态由 useMessageActions 持有，记在 pendingDeleteMessageId 上，入口见 `ChatPage.vue:302-312` 与 `useMessageActions.ts:59`。
3. **组件内 Dialog**：图片全屏查看（`MessageBlockImage.vue:31-63`）、fork 确认（`MessageItemAssistant.vue:202-218`，legacy 路径）等，直接使用 shadcn Dialog 原始件。

### 2.2 层级、Portal 与关闭机制

**Portal。** shadcn DialogContent 经 Portal 投到 body（`dialog/DialogContent.vue:31`）；Spotlight 也自行传送到 body（`SpotlightOverlay.vue:2`）；SidePanel 全屏模式不投 body，而是在布局内提升层级（`ChatSidePanel.vue:167-171`）。

**z-index 契约。** `style.css:134-146` 定义统一堆叠刻度（base 0 < sticky 10 < float 20 < sidepanel 30 < popover 50 < spotlight 90 < modal 100 < toast 1000），并规定 tooltip/popover 使用 popover 层级，不能使用 toast 层级。

shadcn 原始 Dialog 默认 z-50（等价 popover 层级），PromptParamsDialog 显式使用 modal 层级（100）；toast 层级为 1000，由 NotificationHost 消费（`NotificationHost.vue:39`）。

**Esc / 遮罩 / 焦点。** shadcn Dialog/AlertDialog 的 Esc 关闭、遮罩点击、焦点陷阱与归还均来自 Reka UI 默认行为，封装层未覆盖（`dialog/DialogContent.vue` 无 @escape-key-down 等透传），**Reka 内部行为未下钻，不写成已确认事实**。

Spotlight 是自实现：键盘导航由键盘处理器负责（`SpotlightOverlay.vue:201-240`），点击外层关闭，打开时聚焦输入框（同文件 :8、:143-148），无 focus trap（Tab 可穿透，未验证实际影响）。

应用级还有一个 window keydown Esc 处理器，仅用于关闭浮窗聊天窗（`ChatMainApp.vue:424-428` handleEscKey → windowClient.closeFloatingCurrent）。

**浮层嵌套。** ChatPage 的 plan/question 浮层、交互遮罩等是页面内定位元素（`--dc-z-float`/`--dc-z-sticky`），不是 Portal；本次未发现显式的"弹窗内再弹浮层"的重投影机制（对照 Cherry/Hermes 的做法），Reka 嵌套浮层行为未验证。

### 2.3 菜单与右键菜单（两条并行通道）

**原生右键菜单（主进程通道）。** `src/main/desktop/contextMenu.ts` 在每个 tab webContents 上挂 context-menu 事件，用 Electron Menu.buildFromTemplate 弹系统菜单（复制/翻译/问 AI/图片另存等，`contextMenu.ts:46-322`）；

翻译与问 AI 经 contextMenu.translateRequested/contextMenu.askAiRequested 事件发回 renderer，由 `SelectedTextContextMenu.vue:26-35` 转成 window 级 CustomEvent（context-menu-translate-text / context-menu-ask-ai），TranslatePopup 与 ChatPage 事件桥（`useChatPageEventBridge.ts:69,86`）分别消费。

托盘菜单与浮窗按钮菜单同样走主进程 Menu（见第 7 节）。

**Renderer 自绘右键菜单（Reka ContextMenu）。** 消息助手气泡、图片和工作区文件树分别接入该路径（`MessageItemAssistant.vue:1-200`、`ImageActionContextMenu.vue:3-15`、`WorkspaceFileNode.vue:4-45`）。

注意 MessageItemAssistant 的 useLegacyActions 默认值为 `true`（`MessageItemAssistant.vue:367`），因此默认仍走 legacy 行为，不启用 Reka 右键菜单（同文件 :592-597）；

`MessageListRow.vue:36` 显式传 `use-legacy-actions="false"` 才启用 ContextMenu 路径。消息正文选中文本的"复制/引用"等操作在两种路径下的差异未逐一验证。

**下拉菜单。** 业务大量用 shadcn DropdownMenu（侧栏项目分组、ChatStatusBar、ChatTopBar、EmojiPicker 等，约 30+ 文件命中），均为 Reka 薄封装。

## 3. 通知、加载态与错误反馈

### 3.1 Toast/通知：三层结构

1. **渲染层 = vue-sonner Toaster + 自研通知管理层**。

`NotificationHost.vue:44-58` 每窗口挂一个：位置 top-right、visible-toasts: 2、expand: true、gap 10、close-button: false、主题/方向/container-aria-label 透传，主窗口 top offset 96、设置窗 52（:15），宽度 min(356px, calc(100vw - 32px))，样式变量映射到 `--dc-notification-*` 与 `--popover` 等 token（:22-40）。

业务侧经 rendererNotificationPort 的 notifyRenderer 入队（`rendererNotificationPort.ts:5-16`）。
2. **管理层 = NotificationManager**（`src/renderer/services/notifications/notificationManager.ts:64-555`）：请求先归一化，再按 identity 聚合，最后交给仲裁器；同一 identity 的 contract 变化会抛错（:204-251）。

**瞬态仲裁**（`notificationArbitration.ts:23-133`）：单 active + 单 candidate；新通知优先于 active 则抢占（旧 toast 以 preempted 关闭），否则 warning/error 降为 candidate（8s 新鲜度，到期丢弃），success/info 低优先级直接关闭（记录 diagnostic）。

**持久仲裁**（:135-298）：actionable 队列容量 3、TTL 10 分钟、按优先级+顺序排序；progress 按 operationId 单例、可被 actionable 抢占；progress 手动关闭是 suppress 而非移除（:185-196）。

**策略层**（`src/shared/notifications/notificationPolicy.ts:15-36`）：按 success、info、warning、error 分别配置展示预算 2.4s/4s/6s/8s 和最长生命周期 15s/30s/45s/60s；

success/info 无 key 时用 sonner 原生 toast（content: 'native'），带 key 或 warning/error 用托管组件。
3. **呈现层 = SonnerNotificationPresenter**（`sonnerNotificationPresenter.ts:14-72`）：native 内容走 Sonner 原生方法，托管内容走自定义 Toast；warning/error 没有 native 路径（:71）。

ManagedNotificationToast 订阅通知记录（:18-21），按 kind 显示图标和颜色，并提供聚合计数、排队计数、action 按钮及 progress 进度条；

aria 语义按通知重要性分级：error、warning 和 actionable 使用 `role="alert"`，其余使用 `role="status"`；progress 使用 `role="progressbar"`，并有 prefers-reduced-motion 动画关闭处理（:103-107、:178-183、:415-421）。

**默认时长由展示预算 + sonner lifecycle 控制，error/warning 的展示预算为 6s/8s，两者都会自动消失**（与 Cherry 的 error 常驻不同）。

### 3.2 主进程语义通知路由（跨窗口）

- 主进程 WindowNotificationRouter 维护 episode 注册表。MCP、Provider 和数据库修复等语义事件通过 occur/recover 进入路由，再按窗口能力与焦点状态选择 main 或 settings 目标，并通过 IPC 投递。（`src/main/app/composition.ts:671-712`）

  renderer 侧 SemanticNotificationController（`semanticNotificationController.ts:56-114`）把 episode 映射回通知请求，并绑定 action、ack 和 recover；例如 databaseSecurity.repairSuggested 是 retention 为 until-resolved 的 actionable，点动作开设置窗数据库修复页。

  这是 renderer 内通知与"主进程跨窗口定向通知"的唯一对接层。

**系统通知（Electron Notification）是另一条独立通道。** NotificationService 受 notificationsEnabled 开关控制，点击后由主进程广播，renderer 接收事件并跳转到对应会话（`src/main/desktop/notification.ts:14-48`、`useAppIpcRuntime.ts:63-65`、`ChatMainApp.vue:404-419`）。

业务触发点在主进程侧（远程/循环事件等），renderer 不直接发系统通知。

### 3.3 加载、空状态与错误反馈

**聊天首屏加载。** isSessionViewPreparing 时铺 ChatSessionSkeleton（三条伪消息骨架，容器 `aria-hidden="true"`，外层 `role="status" aria-live="polite" aria-busy="true"`），层级为 sticky（`ChatPage.vue:111-122`）。

**历史翻页加载/失败。** 顶部粘性 pill（`ChatPage.vue:53-85`）：isLoadingHistory 显示 common.loading；historyLoadError 显示错误 + 重试按钮（`role="alert"`）。

**通用骨架/空态。** DcSkeleton 与 DcEmpty 是 dc-ui 公共件，后者提供图标、标题、描述和 action slot（`DcSkeleton.vue:33`、`DcEmpty.vue:25-47`）；DcEmpty 在设置/插件页等 11 个文件消费。

Spotlight 空态/加载态用 Spinner + search-x 图标（`SpotlightOverlay.vue:91-107`）。图片加载中在 `MessageBlockImage.vue:23-25` 用 Spinner。

**错误边界。** renderer **未找到**应用级错误处理器、捕获钩子或 window 级错误监听（搜索范围：main.ts、App.vue、ChatMainApp.vue、composables/、foundation/）。

错误反馈是分场景的：消息执行错误走可折叠的 MessageBlockError（带 `aria-expanded/aria-controls`）；设置页表单错误走 DcInlineError；瞬态操作失败走 error toast（33 个消费文件）。

bootstrap 的 catch 只打 console.error（`main.ts:46-48`）。即“组件级错误呈现有、应用级错误边界无”。

**加载中的阻塞反馈。** 发送中 Composer 前置准备条 `role="status" aria-live="polite"` + Spinner（`ChatInputBox.vue:32-41`）；设置页路由切换 aria-busy + Spinner（`settings/App.vue:50-59`）。

## 4. 主题、视觉 token 与持久化

### 4.1 权威源与链路

**主进程权威。** DesktopSettings（`src/main/desktop/settings.ts:47-77`）持 appTheme 键，默认值为 `system`；启动时设置 nativeTheme.themeSource，并在 system 模式监听更新，再广播 config.systemTheme.changed；

setTheme 写设置 + 广播 config.theme.changed（payload 含解析后的 isDark）。渲染层只是订阅者。
- **renderer store**（`src/renderer/src/stores/theme.ts`）：VueUse useDark/useToggle 管 isDark；

  initTheme 特意先注册主题监听再取快照，并用 stateRevision 防止快照返回前事件已更新的竞态（:53-76）；setThemeMode 采用乐观更新并校验 revision（:78-87）。

  cycleTheme 提供 light→dark→system→light 循环。store 默认 themeMode 为 `system`，isDark 初始值来自 VueUse useDark 默认行为（内部实现未下钻）。

**DOM 投影。** applyDocumentAppearance（`src/renderer/src/foundation/appearance/documentAppearance.ts:33-96`）维护 html/body 的明暗类、可选 data-theme、字号类以及 lang/dir；

跨主题切换时加 dc-theme-switching 类一帧（:52-57,85-95），CSS 里该类的规则是 transition: none !important（`style.css:904-910`，注释：避免上百个元素同时触发颜色过渡导致的重绘卡顿）。

聊天窗与设置窗各自监听主题和字号，并以 disableThemeTransition 在首帧禁用过渡（`ChatMainApp.vue:107-126`、`settings/App.vue:626-645`）。

**首屏防闪烁。** 主/设置窗口均 show: false + ready-to-show 才显示（`src/main/desktop/window/index.ts:652,697-707` 与 :1308-1311）；`index.html` 无内联主题脚本；

CSS 提供 @media (prefers-color-scheme: dark) 的 `:root:not(.dark):not([data-theme=...])` 兜底（`style.css:293-345`）——即 system 模式首帧与媒体查询一致；若用户保存的是与系统相反的固定主题，IPC 快照返回前可能有一帧媒体查询色（静态推断，未运行验证）。

### 4.2 视觉 token 与第三方接入

- **token 布局。** 样式入口 `style.css` 的根选择器下铺了两层变量：一层是 shadcn 语义变量，覆盖背景、前景、卡片、浮层、主色、弱化色等；另一层是 `--dc-*` 私有层，按字体族、motion 时长、ease 缓动、模糊、z 刻度和通知四色分组。

  暗色主题由 `.dark` 与 `[data-theme='dark']` 选择器覆写同一批变量；字号缩放由 html 上的 text-* 字号类驱动；`--radius` 系列与 `--animation-*` 供 shadcn 组件使用；@custom-variant dark 也绑定这两个暗色选择器。上述变量定义与覆写集中在 `style.css:16-291`。

**主色阶是静态预设。** `--primary-*` 从 50 到 1000 共 11 级，全部以硬编码 hsl 值写在样式文件中；环形高亮色、图表色板和侧栏主色都直接引用这套色阶。代码中没有动态色阶生成逻辑，设置里也没有 accentColor、primaryColor 这类主色键，用户无法选择主色（2026-08-13 专项核对，见 4.3）。定义位置见 `style.css:41-108`。

**缓动与时长 token。** 缓动 token 在 `--dc-ease-out-` 前缀下分 express 与 soft 两档，取值分别是 cubic-bezier(0.16,1,0.3,1) 与 cubic-bezier(0.22,1,0.36,1)；时长 token 在 `--dc-motion-` 前缀下分 fast、default、slow 三档，依次为 140ms、220ms、320ms。`--animation-*` 变量和组件过渡统一消费这套 token，定义见 `style.css:116-127`。

**字体（双字体体系，正文/代码分离）。** renderer 侧 useFontManager 把设置里的字体栈写到 document.documentElement.style 的 `--dc-font-family` 与 `--dc-code-font-family` 两个变量（`useFontManager.ts:7-10`），正文组件引用前者（`style.css:921`）、代码块引用后者（:950）。

主进程侧 FontSettings（`src/main/desktop/fontSettings.ts`）是权威：fontFamily/codeFontFamily 两个设置键（`settingsStore.ts:32-33`，装配于 `composition.ts:858`，变更经 `settingsRoutes.ts:107-110` 处理）；

getSystemFonts 用 font-list 检测系统字体并缓存（normalizeFontNameValue 去 Regular/Bold 等变体名，:5-21,47-65）；写入前 normalizeStoredFont 做白名单（剔除 `;:{}()[]<>`、引号/反引号/换行，截断 100 字符，:77-91）。

renderer 侧 buildFontStack（`src/renderer/src/lib/fontStack.ts:7-13`）把自定义字体与默认回退栈（正文 Geist 系、代码 JetBrains Mono 系）拼接；

设置 UI `FontSettingsSection.vue`：正文/代码两个 Popover 搜索选择器 + 各字体预览 + 重置按钮 + 系统字体加载态（检测失败时回退内置字体列表，:237-260），系统字体随设置快照下发（`settingsRoutes.ts:242`）。

**第三方接入主题。** vue-sonner Toaster 由 toasterTheme computed 传 theme prop（`ChatMainApp.vue:102-104`，system 模式解析成具体明暗）；Reka 组件通过 Tailwind dark 变体与语义变量自然跟随，无需额外桥接。

### 4.3 主题能力边界（2026-08-13 专项核对）

对照 AIO-Hub 式"笔记遗漏深层主题系统"的核查，逐项确认以下机制**在 DeepChat 中不存在**（源码存在即记，以下均为"本次未找到"结论，检查范围为 src 全树关键词检索 + 设置页外观区表面核对）：

**主题市场/商店/下载与导入导出。** 无 importTheme/exportTheme、无 `theme.json`、无 `themes/` 目录（glob `**/themes/*` 无命中）。主题形态只有内置明暗三态。

**壁纸/背景图设置。** wallpaper/backgroundImage 无命中；仅一处相近但不属于主题设置：悬浮按钮展开壳的本地视觉变量 `--expanded-shell-bg-image`（`src/renderer/floating/FloatingButton.vue:517`、`:570`、`:644`，渐变背景写死在组件样式中）。

**强调色/主色引擎。** 无 accentColor/primaryColor 设置键、无色阶生成逻辑；`--primary-*` 为静态硬编码值（见 4.2）。

**自定义 CSS/用户样式。** customCss/userStyle 无命中，无用户样式注入入口。

**密度/紧凑/圆角设置。** density/compact 命中均为会话压缩（compaction）业务语义；`--radius` 固定 0.75rem（`style.css:110-114`），无用户圆角/密度入口。

**设置页外观表面确认。** `DisplaySettings.vue`（设置-显示页）全部外观项 = 语言、明暗三态主题卡片、系统通知、字号 5 档、字体（正文/代码）、内容保护、悬浮按钮（:9-237），与以上"未找到"结论互为印证。

## 5. 响应式、移动端与窗口适配

**没有断点驱动的侧栏折叠。** useMediaQuery 全项目仅 `McpToolPanel.vue:52` 一处（1024px 面板布局）；侧栏折叠是纯手动开关（`sidebar.ts:7-9` toggleSidebar，窗口图标按钮/快捷键触发），宽度固定 w-12（折叠）/`w-[288px]`（`WindowSideBar.vue:6`），折叠态**不持久化**（内存态）。

**可持久化的侧边面板。** `sidepanel.ts` 用 useStorage 落 localStorage——面板宽度 chat-sidepanel-width（默认 520，clamp 到 `[360, min(960, 62%视口宽)]`，:36-48）、导航宽 workspace-nav-width（[160,360]）、导航折叠 workspace-nav-collapsed（:72-73）；

窗口 resize 时重新 clamp（:90-95）。面板拖动 resize 在 `ChatSidePanel.vue:212-235`（rAF 合并写入 store）。

**窗口最小尺寸。** 几类窗口的尺寸下限并不一致。主聊天窗由 createManagedWindow 创建，没有设置 minWidth 和 minHeight，沿用 800×620 的默认尺寸，可以继续缩小；设置窗把最小宽高定为 900×640；悬浮聊天窗的 minSize 是 460×450。参数位置见 `window/index.ts:650-682,1310-1311` 与 `FloatingChatWindow.ts:33-39`；

远程控制窗 420/380（`src/main/remote/index.ts:2457,2523`）。窗口位置/尺寸经 electron-window-state 持久化（`window/index.ts:622-627` 与设置窗 1295）。

**RTL。** `main.ts:20` 按语言方向设 documentElement.dir；applyDocumentAppearance 同时维护 root.dir；壳内内容区再绑 `:dir="langStore.dir"`（`ChatMainApp.vue:539`），NotificationHost 传 dir prop。

**多窗口差异。** 聊天窗 800 起、设置窗更宽且不可全屏（fullscreenable: false，:1313）；悬浮窗 frame: false, transparent: true, alwaysOnTop, skipTaskbar（`FloatingChatWindow.ts:66-76`）。移动端适配未发现（桌面 Electron 应用，viewport meta 存在但无移动布局路径）。

## 6. 图片、附件、拖放与常见内容交互

**图片查看。** `MessageBlockImage.vue:30-63` 点击缩略图打开 shadcn Dialog 全屏查看（`sm:max-w-[800px]`），带"保存"按钮（:40-48，useImageActions.saveImage → fileClient.saveImage 主进程另存，成功/失败均 toast，`useImageActions.ts:15-36`）；

handleImageDialogOpenAutoFocus 在 open-auto-focus 里 preventDefault 后手动聚焦容器（:260-264，规避 Dialog 默认把焦点放关闭按钮）。**无缩放/旋转/翻转/多图导航**（本次未找到；检查范围：MessageBlockImage、ImageActionContextMenu、useImageActions）。

图片右键菜单 `ImageActionContextMenu.vue`（复制图片/保存，复制走 fileClient.copyImage 主进程写剪贴板，`useImageActions.ts:38-60`）。工具调用的图片预览是另一个组件 `MessageBlockToolCallImagePreview.vue`（内联缩略图 + 同名右键菜单）。

视频/音频块有 MessageBlockVideo/MessageBlockAudio（仅呈现，未发现公共播放器设施）。

**拖放与上传。** Composer 容器监听 dragover 和 drop 事件，把文件交给 useChatInputFiles 处理。文件选择、粘贴和拖放三条入口最终汇入同一个 processIncomingFiles：图片先转成 base64、写入临时文件并估算 token；目录经 fileClient.prepareDirectory 处理；处理失败的文件合并成一条错误 toast，最多列出 3 个文件名。事件绑定见 `ChatInputBox.vue:9-11`，处理逻辑见 `src/renderer/src/components/chat/composables/useChatInputFiles.ts:41-143`。

粘贴事件在 @paste.capture 用 _deepchatHandled 标记防重复处理（:157-165、`ChatInputBox.vue:22`），纯 URL 粘贴另走 clipboardUrlPaste 插入为链接（`ChatInputBox.vue:707-714`）。上传后处理（token 超限、模型能力过滤等）属聊天主链，见 ChatUI 笔记 §3。

**本次未找到窗口级全局拖放区**（拖放反馈仅 Composer 容器本地事件）。

**剪贴板。** 文本复制经 deviceClient.copyText（主进程，`MessageItemAssistant.vue:621` handleSelectionCopy）；图片复制经 fileClient.copyImage；发送中的复制防抖/视觉反馈属消息渲染器范围。剪贴板粘贴（图片/文件）见上文 paste 路径。

**其它公共件。** EmojiPicker（`components/emoji-picker/EmojiPicker.vue`，DropdownMenu 壳，MCP 服务表单消费）；ReferencePreview（消息内引用预览浮层，`--dc-z-popover`）；TranslatePopup（翻译浮层，window 事件驱动，`--dc-z-popover`）。代码块复制/高亮等属消息渲染器类目，不在此展开。

## 7. 扩展调查：桌面集成、无障碍与动画

### 7.1 桌面集成（主进程公共设施）

**托盘。** `src/main/desktop/tray.ts:18-73` 平台图标（mac 模板图/win ico/linux png），菜单 = 打开窗口/检查更新/退出；非 mac 平台单击托盘切换主窗口显隐（:68-72）。托盘无未读数/角标（本次未找到 setBadgeCount/flashFrame）。

**系统通知。** 见 §3.2（`notification.ts`，notificationsEnabled 开关）。

**快捷键。** `src/main/desktop/shortcut.ts`——installApplicationMenu 用应用菜单 accelerator 承载大部分快捷键（新会话/新窗口/搜索/侧栏/工作区/缩放等，:78-188），全局快捷键只有 ShowHideWindow（registerSystemShortcuts :276-284）；

快捷键触发经 appRuntime.shortcutRequested 事件或 SHORTCUT_EVENTS 定向发给聚焦聊天窗，renderer 侧 useAppIpcRuntime 分发（zoom/new conversation/toggle sidebar/toggle workspace/toggle spotlight，`useAppIpcRuntime.ts:35-61`）。

**上下文菜单。** 见 §2.3；`contextMenu.ts` 还负责图片"复制图片地址/另存"（:72-196）。

**深链与开机启动。** deeplink 经 handleStartDeeplink 进入新会话草稿（`ChatMainApp.vue:289-301`）；launchAtLogin 由 DesktopSettings（`settings.ts:130-141`）。

### 7.2 无障碍（静态代码盘点）

- 已有显式语义的位置：ManagedNotificationToast 的 `role="alert"/"status"` 分级与 progressbar 语义（§3.1）；历史加载失败条 `role="alert"`（`ChatPage.vue:68`）；消息滚动区 `role="status" aria-live`（ChatUI 笔记 §9）；

  MessageBlockError 和 ActivityGroup 的折叠使用真实的 `aria-expanded` 与 `aria-controls` 属性；设置路由切换期间标记 `aria-busy`；Spotlight 的结果行用 `data-spotlight-active` 标记当前项，缺少 `aria-activedescendant` 语义，键盘导航为自实现，读屏联动未验证。
- 未核实/未见：Reka 的 Dialog、Tooltip、DropdownMenu 内部焦点管理未继续下钻；useLegacyActions 默认路径下消息右键菜单不可达，键盘等效路径同样缺失，实际影响未验证；应用级 focus trap 策略未发现；全局 prefers-reduced-motion 兜底存在，把 transition 和 animation 压到 1ms，业务组件是否有局部覆盖未逐一核对（`style.css:930-943`）。
- 结论边界：以上均为静态代码观察，不构成 WCAG 合规判断。
- `useAccessibilitySupport` 从桌面桥读取并订阅 accessibility support 状态，默认启用；ChatPage 将其传给列表窗口化开关，因此辅助技术模式下不再卸载视口外消息。入口见 `src/renderer/src/composables/useAccessibilitySupport.ts`、`src/renderer/src/features/chat-page/ChatPage.vue:428,955`。
- Composer 的 Mention 建议采用 listbox/option、`aria-activedescendant` 与状态播报；消息活动组、工具卡、压缩分隔行和工作区计划面板使用成对的 `aria-expanded/aria-controls`。这些是关键路径语义补充，仍未覆盖全应用无障碍审计。

### 7.3 动画与过渡

- **动画基础件。** 项目未引入 framer-motion，package.json 中没有匹配项。过渡效果由三部分组成：tw-animate-css、tailwindcss-animate，以及 Reka 组件依据 `data-[state]` 属性提供的动画类，shadcn 组件再挂上 fade-in 与 zoom-in/out 这类进出场类名。样式入口见 `style.css:2`，组件侧示例见 `dialog/DialogContent.vue:38`。
- `dc-ui/styles/motion.css` 给 Reka tooltip/select/context-menu 统一 transform-origin 变量。
- **业务自定义动画。** Spotlight 用 dc-spotlight-* 一组进出场 transition 控制显隐，时长 80ms，并带 reduced-motion 覆盖；通知 toast 的 spinner 与进度条动画见 §3.1；切换主题时由 dc-theme-switching 类抑制过渡，见 §4.1。这几处都消费 `--dc-motion-*` 时长 token（140/220/320ms）。Spotlight 的实现见 `SpotlightOverlay.vue:336-369`。

## 8. 设计取舍与已确认边界

- **通知双层架构**（renderer 管理层 + 主进程语义路由）：renderer 侧单例 manager 不依赖组件树（命令入口与 viewport 天然共享），主进程路由解决"事件发生在主进程、跨窗口投递"的问题；代价是概念分层较多（request/entry/record/policy/arbiter/presenter）。

**策略即契约。** 同 identity 聚合时 policy 变化直接抛错（`notificationManager.ts:204-216`），progress 值倒退抛错（:218-225）——通知系统对调用方有严格契约，非宽容设计。

**两种 toast 呈现。** 无 key 的 success/info 走 sonner 原生（省资源），warning/error 与带 key 的走托管组件（聚合计数/动作按钮）；sonner 原生呈现的语义（role/aria）依赖库内部未下钻。

**DcToast 是空壳门面。** 定义并导出但全仓库零调用，新旧入口并存（对照 Cherry 的单一 toast 封装）。

**无应用级错误边界。** renderer 未发现 errorHandler/onErrorCaptured/onerror 挂载，错误反馈全部下放到功能场景。

**主窗口无最小尺寸。** createManagedWindow 未设 minWidth/minHeight，与设置窗（900×640）形成对比；聊天页可缩到很小（布局依赖 flex 与 min-w-0）。

**默认主题跟随系统。** appTheme 默认 `system`，原生菜单/对话框也随 nativeTheme 变色（主进程权威的副产品）。

**主题可配置面收窄（2026-08-13 专项核对）。** 明暗三态 + 字号 5 档 + 正文/代码双字体即全部外观选项；主色阶、圆角、密度、壁纸、主题导入导出、自定义 CSS 均无用户入口（见 4.3）。主题体系规模小但链路闭环完整（主进程权威 → 跨窗口广播 → DOM 投影），与 AIO-Hub 式"明暗切换之外还另有一套深层主题外观系统"的情形不同。

**遗留路径并存。** MessageItemAssistant 默认仍走 useLegacyActions，Reka 右键菜单是新路径显式启用；DcToast、legacy actions 说明基础设施迁移过程中新旧并存，但本次无法判断迁移完成度。

## 9. 未验证事项

- Reka UI 内部行为未下钻：Dialog/AlertDialog 的 Esc、遮罩点击、焦点陷阱与归还、Tooltip 键盘触发、`data-[state]` 动画时长；vue-sonner 的堆叠/expand/宽度行为；VueUse useDark/useStorage 的初始化与跨 tab 同步细节（node_modules 未安装，未读源码）。
- 首屏主题闪烁：show:false + ready-to-show 与 CSS 媒体查询兜底的实际效果未运行验证；保存非 system 主题时 IPC 快照前的首帧颜色未实测。
- 原生右键菜单（mac/win 形态）、托盘行为、系统通知点击跳转、全局快捷键冲突提示未运行验证。
- Spotlight 无 focus trap 的实际 Tab 穿透、useLegacyActions 默认路径的键盘可用性、Reka ContextMenu 路径的读屏表现未实测。
- 通知仲裁的抢占/队列/聚合在实际运行中的表现（堆叠像素、展示预算计时、progress 与 actionable 交替）未运行验证。
- 窗口最小尺寸未设主窗口的实际拖拽表现、RTL 布局下的排版未运行验证。
- font-list 系统字体检测在 win/mac/linux 的实际结果（字体名清洗、去重、缓存失效时机）与检测失败时的内置 fallback 列表表现未运行验证；主进程 normalizeStoredFont 白名单的边界行为（如空串、超长、非法字符）未实测。
- 未用 NVDA、JAWS、VoiceOver 等实际运行验证 accessibility support 模式下的消息阅读顺序、焦点移动和 live region 播报。
- 未运行构建与测试；本次所有结论为静态源码核对，依赖库内部一律标为未核实。

## 10. 关键源码索引

- 根装配：`src/renderer/src/main.ts`、`src/renderer/src/App.vue`、`src/renderer/src/apps/chat-main/ChatMainApp.vue:531-575`、`src/renderer/src/router/index.ts`、`src/renderer/settings/App.vue:88`、`src/renderer/settings/main.ts`、`src/renderer/floating/main.ts`、`src/renderer/src/foundation/appearance/documentAppearance.ts`
- 通知：`src/renderer/services/notifications/`、`src/shared/notifications/semanticNotification.ts`、`src/main/notifications/windowNotificationRouter.ts`
- 弹窗与菜单：`src/main/desktop/dialog.ts`、`src/renderer/src/stores/dialog.ts`、`src/dc-ui/components/confirm-dialog/DcConfirmDialog.vue`、`src/renderer/src/components/spotlight/SpotlightOverlay.vue`
- 主题：`src/main/desktop/settings.ts:47-77,83-88`、`src/main/desktop/fontSettings.ts`、`src/main/app/settingsRoutes.ts:107-110`
- 窗口与桌面：`src/main/desktop/window/index.ts:650-710,1290-1330`、`src/main/desktop/window/FloatingChatWindow.ts:22-95,255-265`、`src/main/desktop/tray.ts`、`src/main/desktop/shortcut.ts`、`src/renderer/src/composables/useAppIpcRuntime.ts`
- 响应式：`src/renderer/src/stores/ui/sidepanel.ts`、`src/renderer/src/stores/ui/sidebar.ts`、`src/renderer/src/components/sidepanel/ChatSidePanel.vue:212-235`
- 内容交互：`src/renderer/src/components/message/MessageBlockImage.vue`、`src/renderer/src/composables/useImageActions.ts`、`src/renderer/src/components/chat/composables/useChatInputFiles.ts`、`src/renderer/src/components/chat/ChatInputBox.vue:9-11`
- 加载与空态：`src/renderer/src/features/chat-page/ChatPage.vue:53-122`、`src/renderer/src/components/chat/ChatSessionSkeleton.vue`、`src/dc-ui/components/empty/DcEmpty.vue`、`src/dc-ui/components/skeleton/DcSkeleton.vue`
- 非视觉模式：`src/renderer/src/composables/useAccessibilitySupport.ts`、`src/renderer/src/features/chat-page/ChatPage.vue:428,955`
- 设置窗控制中心：`src/renderer/settings/components/ProviderCatalog.vue`、`AddProviderFlow.vue`、`TunnelSyncSettings.vue`、`cronJobs/`、`MemoryImpactReview.vue`、`MemoryLineageSection.vue`、`ReleaseNotes.vue`、`src/renderer/settings/stores/tunnelSync.ts`
