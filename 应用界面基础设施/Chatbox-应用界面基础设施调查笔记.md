# Chatbox 应用界面基础设施调查笔记

> 调查对象：`https://github.com/chatboxai/chatbox`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`f88d14be8a72c2b93b2dfcf96b281c7e3e691f2a`（分支：`main`）
>
> 调查方式：基于当前代码快照进行静态源码核对；从应用装配和公共实现入手，抽样核对业务消费方；依赖内部行为和运行表现单独标注
>
> 调查范围：应用装配、弹窗与浮层、通知与错误反馈、主题、响应式、常见内容交互及项目特有的界面基础设施；聊天业务主链由相邻类目笔记承接
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Chatbox 的界面基础设施由多套库分工组成。桌面弹窗主要使用 Mantine，移动端抽屉使用 vaul，部分预留组件使用 Radix；AdaptiveModal 负责按屏幕形态选择承载方式，命令式调用再由 nice-modal-react 统一入口。

通知分为 MUI Snackbar 和 sonner 两套系统。主题则同时驱动 MUI、Tailwind 和 Mantine，并叠加品牌色预设、消息字号和全局或会话级背景图。项目没有主题市场、主题文件导入导出或自定义 CSS。

MUI Snackbar 的 action 现已用于归档会话 Undo，失败时可替换为重试反馈；Work Mode 输入区另形成 PendingActionBar 与 QueuedMessagesBar 两个业务级状态表面。它们复用现有 Toast/Popover/Tooltip 基础设施，但状态所有权仍在会话业务层。

弹窗关闭和焦点策略按场景配置，其中部分弹窗为解决 iOS 文本选择问题主动关闭焦点陷阱。错误处理由多层 Sentry ErrorBoundary 覆盖渲染树、路由和单条消息；加载、拖放和复制反馈没有形成同等统一的公共组件层。

## 系统边界与总体装配

**界面栈。** React + TypeScript + Vite，UI 层由多套库分工：
- Mantine：主 UI 库
- MUI：Snackbar、灯箱按钮等
- Tailwind：`darkMode: ['class']`
- `@tanstack/react-router`：路由
- jotai：`overlayStackAtom` 等原子状态

**全局挂载。** MUI Toasts 挂在 `routes/__root.tsx:318`，顶层包 NiceModal.Provider，Mantine Provider 在 `routes/__root.tsx:641-644`。

**错误边界挂载。** `components/common/ErrorBoundary.tsx` 封装 `@sentry/react` 的错误边界，从整棵渲染树的根节点一路包到单条消息，共四层：
- 整棵渲染树最外层（`index.tsx:189`）
- Root 布局（`routes/__root.tsx:706`）
- Root 布局内 `name="main"` 那一层，包住 Outlet 的全部页面内容（`routes/__root.tsx:344`）
- 单条消息（message-item，`src/renderer/components/chat/MessageList.tsx:719-772`）

`session/$sessionId.tsx:295,302` 另有审批胶囊与输入框两个局部边界。

**渲染端组合根。** renderer 启动链收在 `src/renderer/app/`：启动阶段由 bootstrapRenderer 与 runRendererStartup 承担，createRendererApplication 与 renderer-application 组装应用服务与运行时（会话存储、生成运行时、平台适配），native-task-protection 负责原生任务与窗口生命周期保护。UI 组件统一从同一组合根取依赖。

**内置浏览器。** 桌面端有一套独立的内置浏览器子系统，位于 `src/main/built-in-browser/`：controller.ts 管理页面会话的生命周期，其余按页面能力拆成一组 page-* 模块，导航、快照、跟踪、上传、下载、调试、页面操作、操作结果与内容提取各有一个入口。这套能力给 agent 提供可操作的页面视图（导航、快照、点击、上传、下载），再经 main↔renderer 的视图承载呈现给用户；本次未运行验证页面加载、下载与上载的实际行为。

**设置弹窗路由套路由。** 设置弹窗在桌面端与移动端走两套不同的路由实现：

- 桌面端：`modals/Settings.tsx:256-264` 用 createMemoryHistory + createRouter 单独起一套内存路由，外层 URL 的 `?settings=/settings/xxx` 同步进这套内存历史，弹窗内"页面切换"只改内存路由，不影响浏览器地址栏。
- 移动端：屏幕宽度命中 matchMedia(max-width: 640px) 时改走整页路由 `routes/settings/route.tsx`（:115-131）。

同一功能在不同屏幕尺寸下走完全不同的路由策略。

## 1. 界面栈、公共组件与状态所有权

**Overlay 管理。** `components/layout/Overlay.tsx:9-26,42-43` 的 useOverlayManager 维护全局 overlayStackAtom（jotai atom，string id 数组）：每个弹窗挂载时把自己的 useId 塞进栈顶，只有栈顶弹窗才打开 Esc 关闭开关——自制"多层弹窗只有最上层响应 Esc"方案，不依赖 Mantine 自带层级管理。

**命令式弹窗生命周期。** `@ebay/nice-modal-react`（`modals/ConfirmModal.tsx:1`）：业务代码以 Promise 方式调用 show 弹出并等待结果，消费方用 resolve/hide 收尾。

至少 15 个弹窗走这套机制（`modals/*.tsx`）：
- ConfirmModal、MessageEdit、SessionSettings、Welcome
- ExportChat、VibedropPublish、ArtifactPreview、ReportContent
- ThreadNameEdit、ModelEdit、ClearSessionList、AttachLink
- FileParseError、AgentModeRewardClaimSuccess、AppStoreRating

**死状态。** openAboutDialog 与其 setter 定义在 `uiStore.ts:35,90-91`，启动流程条件命中时置位（`routes/__root.tsx:159,216`），但全库没有任何组件读取——"关于"实际是独立路由页（`Sidebar.tsx:184,436,464`），该调用是空调用，与 newSessionState.webBrowsing 死字段同类。

**状态所有权**（浮层、Toast、主题、侧栏等应用级状态的所有者与消费方式）：

| 状态 | 所有者 | 持久化 | 消费/调用方式 |
|---|---|---|---|
| 浮层栈（Esc 只响应最上层） | overlayStackAtom（jotai，`components/layout/Overlay.tsx:6`） | 无 | 弹窗挂载时 useOverlayManager 以 `useId()` 入栈，withOverlayManager 把 closeOnEscape 设为"是否栈顶"（`Overlay.tsx:25,35`） |
| 命令式弹窗生命周期 | `@ebay/nice-modal-react`（`modals/*.tsx`） | 无 | NiceModal.show('xxx') Promise 化等待，`modal.resolve/hide` 收尾 |
| 开关类弹窗（搜索、图片灯箱） | uiStore.openSearchDialog / uiStore.pictureShow（`uiStore.ts:33,49-56`） | 否 | 全局布尔位/对象，`routes/__root.tsx:369,375` 读取后渲染 |
| Toast（MUI Snackbar） | uiStore.toasts（`uiStore.ts:25,64-76`） | 否（partialize 排除，:235-241） | 命令式 toastActions.add(...)（`stores/toastActions.ts:3-5`），`Toasts.tsx` 订阅渲染 |
| Toast（sonner） | 模块内直接调用，无全局 store | 否 | 桌面弹窗版与移动端整页版各挂一个 `<Toaster>`（`modals/Settings.tsx:108`、`routes/settings/route.tsx:140`），非共享单例 |
| 主题 | uiStore.realTheme + useAppTheme（`useAppTheme.ts:14-27`） | `localStorage['initial-theme']`（`uiStore.ts:27`） | Tailwind CSS 变量 / MUI palette / Mantine colorScheme 三套消费方，见第 4 节 |
| 侧栏 | uiStore.showSidebar + sidebarWidth（`uiStore.ts:32,59,215`） | 仅 sidebarWidth 持久化；showSidebar 按屏幕初始化不落盘 | `routes/__root.tsx:299,311-316` 读 showSidebar 决定内容区 padding 让位；宽度经 useSidebarWidth 提供 |
| UI 偏好（widthFull、agent 默认开关等） | uiStore（zustand persist） | ui-store（safeStorage，`uiStore.ts:236-247`） | useUIStore(selector) |
| 会话列表/消息数据 | react-query useInfiniteQuery + 会话 store（`src/renderer/stores/session/`） | 平台存储（桌面/Web=IndexedDB，移动=SQLite 行存储） | useSessionList 扁平化分页结果；staleTime: Infinity 只拉一次 |
| 消息列表滚动控制 | uiStore.messageListElement/messageScrolling/`messageScrollingAtTop/AtBottom`（`uiStore.ts:28-31,106-120`） | 否 | 组件把 ref/状态上报全局 store，供快捷键等外部驱动（`src/renderer/components/chat/MessageList.tsx:495-526,998-1012`） |

## 2. 弹窗、浮层与菜单

弹窗底层是**三套技术栈并存**：

1. **Mantine Modal/Drawer（主力）**：`components/layout/Overlay.tsx:42-43` 用 withOverlayManager 包装后导出为项目内统一的 Modal/Drawer。
2. **vaul（`AdaptiveModal.tsx:5,19-50`）**：移动端同一个 AdaptiveModal 切换成 vaul 的 Drawer.Root，从底部弹出、带手柄（Drawer.Handle）、noBodyStyles 避免 vaul 改 body 样式；`ActionMenu.tsx` 的移动端分支同套用法。
3. **`@radix-ui/react-dialog`（`components/ui/dialog.tsx`）**：shadcn/ui 风格原始 Dialog 封装，独立于前两套，本次阅读范围内未发现聊天相关组件直接引用——未核实具体消费方，可能给 dev 工具或未接入功能预留。

对外统一入口是 AdaptiveModal（`components/common/AdaptiveModal.tsx`），按 `useIsSmallScreen()` 在 Mantine Modal 与 vaul Drawer 间二选一；业务弹窗（设置项、确认框、消息编辑等）基本都经它。

**Esc/遮罩关闭是逐弹窗手工配置**，行为不统一：

- 默认（不传 trapFocus/closeOnEscape/closeOnClickOutside）：Mantine 默认行为，Esc 和点遮罩都能关。

**焦点陷阱关闭。** 消息编辑、会话设置、Copilot 详情与 Copilot 设置这四个弹窗都关掉了 Mantine 的焦点陷阱（`trapFocus={false}`）。改动由一次提交引入，git log -S 可定位到它，提交信息为 "fix: hard to select text on ios when opening a modal"：
- `MessageEdit.tsx:245`
- `SessionSettings.tsx:171`
- `CopilotDetailModal.tsx:118`
- `CopilotSettingsModal.tsx:140`

这是专门为 iOS 上 Modal 内文本无法选中而做的取舍，代价是这四个弹窗打开时 Tab 可跳出到背景内容。

**三个关闭开关同时关掉。** 登录与许可证这类"必须做出选择才能继续"的弹窗关闭了所有意外退出路径：点遮罩不关、Esc 不关、默认关闭按钮也不渲染（`closeOnClickOutside={false}`、`closeOnEscape={false}`、`withCloseButton={false}`）：
- `EmailCodeLoginModal.tsx:74-76`
- `LicenseSelectionModal.tsx:37-39`
- `guide/-components/ActionButton.tsx:147-149`

**`withCloseButton={false}`。** `ArtifactPreview.tsx:104`、`Welcome.tsx:21`、`Settings.tsx:71,88-101`（Settings 用自定义圆形图标按钮替代默认关闭按钮）。

## 3. 通知、加载态与错误反馈

**两套互不相干的 Toast 系统按功能模块分工**：

- **系统一：toastActions + MUI Snackbar（`components/common/Toasts.tsx`）**。

  toastActions.add(content, duration?, action?)（`stores/toastActions.ts:3-5`）往 uiStore.toasts 追加记录，每条在右上角独立渲染一个 MUI Snackbar，自动隐藏时长默认 3000ms（`Toasts.tsx:12-40`）。

  **无堆叠/位移逻辑**——多条同时存在时都锚定同一右上角，理论会互相重叠；toast.action 可选，点击按 settingsPath 跳设置页（`Toasts.tsx:18-32`）。全局挂载 `routes/__root.tsx:318`。
- **系统二：sonner（`packages/toast.ts` + Settings 各子页面）**。

  只在 Settings 弹窗内部触发（知识库文档上传、MCP 管理、Skills 安装等场景），直接用 toast.success/error/warning/info 系列函数（如 `SkillsSpotlight.tsx:436`）。

  载体是底部居中的 sonner Toaster（richColors 模式，z-index 硬编码为 int32 最大值 2147483647），分别挂在 `modals/Settings.tsx:108`（桌面弹窗版）与 `routes/settings/route.tsx:140`（移动端整页版），两处各自挂载、非共享单例。

  `packages/toast.ts:12-40` 的 toastError 还会先按原文展示错误，再异步翻译并用同一 id 原地替换描述——"先出现原文，几百毫秒后追加译文"。

弹右上角 MUI 还是底部居中 sonner，取决于触发代码所在模块而非统一提示系统；两套的 z-index 分别取 MUI 默认值与 int32 最大值。

### 加载、骨架屏与空状态（无公共组件，按场景分散）

**启动页。** 初始化期间渲染 InitPage：居中 "loading..." 文本加可展开的初始化日志，1 秒后挂到 `#log-root`，初始化完成（settings/onboarding 等就绪）后被主应用替换；移动端另有 Capacitor SplashScreen 兜底，初始化失败走 reportError 上报。（`index.tsx:105-199`，日志状态见 initLogAtom）

**公共 Loading 组件仅一个。** `components/icons/Loading.tsx`（四点跳动 SVG，1.25s 周期），用于流式无内容、Mermaid 解析中等行内场景；`components/common` 目录无骨架屏/空状态公共组件（目录清单核对）。

**骨架屏集中在图片创作页。** Mantine Skeleton 全库共 4 处，都在图片创作页的组件目录 `routes/image-creator/-components/` 下，分别用作历史网格、缩略图、生成图画廊与参考图预览的占位：
- `HistoryPanel.tsx:71`：历史网格占位
- `HistoryItem.tsx:161`：缩略图
- `GeneratedImagesGallery.tsx:230`
- `ReferenceImagesPreview.tsx:61`

图片生成中另有 LoadingShimmer（`Shimmer.tsx`，内联 @keyframes 扫光，见第 7 节）。

**会话列表。** 首屏无骨架——useSessionList（react-query useInfiniteQuery）未返回数据时 `SessionList.tsx:148` 整块不渲染；分页加载时底部 SessionListLoadingFooter（`SessionList.tsx:43-49`）显示旋转图标。

**消息列表。** transcript 首窗就绪前可隐藏列表，历史读取在窗口边缘显示进度；单条消息的发送文件、加载网页、重试和准备工具调用由行内指示器呈现。见 `src/renderer/components/chat/MessageList.tsx:947-969,1118-1145`。

**设置页。** 所有子页面静态导入（`modals/Settings.tsx:22-37`），无 Suspense/lazy，页面切换无加载态；子页数据加载各自内联处理（如 `SkillsSpotlight.tsx:557,578` 的加载行、`KnowledgeBaseDocuments.tsx:1057-1062` 的 isLoading 分支与空列表提示）。

**空状态无公共组件。** 各业务自写：
- `SkillsSection.tsx:137`：内联 EmptyState
- `routes/image-creator/-components/EmptyState.tsx`
- copilots 搜索/精选页的 "Loading..." 与空文本（`copilots/search.tsx:68-84`、`copilots/featured.tsx:42-50`）

会话列表与空消息列表都直接渲染空 Virtuoso，无空态提示（新会话页的欢迎卡/建议问题属 Chat UI）。

### 错误边界与全局错误处理（Sentry 驱动，多层嵌套）

**公共组件。** `components/common/ErrorBoundary.tsx:23-67` 包 `@sentry/react` 的 Sentry.ErrorBoundary，showDialog 关闭；默认 fallback DefaultErrorFallback（:74-135）是整屏错误卡，含 "Try Again"/"Reload App"（后者跳转回首页）与可展开错误详情。挂载层级见"系统边界"节。

**上报策略。** beforeCapture 打 tag errorBoundary、error_priority: critical（`ErrorBoundary.tsx:40-49`）；

错误边界错误按策略 100% 上报（:18-21 注释 + `shared/utils/sentry_policy.test.ts:14` 分类为 critical UI errors），普通错误 10% 采样（`sentry_init.ts:8`）。

Sentry.init 仅在 allowReportingAndTracking 开启时执行，设置关闭时 `Sentry.close()` 动态卸载（`sentry_init.ts:14-24,65-76`），fallback 照常显示但不上报。

**window.onerror / unhandledrejection。** 渲染层无显式监听（`src/renderer` 全库 grep 零匹配）；Sentry.init（`sentry_init.ts:25-52`）未关闭默认集成，按 `@sentry/react` 默认行为由 GlobalHandlers 覆盖这两类全局错误——属依赖库默认行为，本次未下钻依赖源码验证。

**主进程。** `main.ts:83-95` 挂 process.on('uncaughtException')，上报 Sentry（handled:false, priority:'critical'）后 flushSentry(2000) 再 process.exit(1)，handlingFatalMainProcessError 防重入；本次未找到 unhandledRejection 监听。

## 4. 主题、视觉 token 与持久化

深色模式的"是否生效"由 uiStore.realTheme（'light'|'dark'）单一状态源决定，但三套消费方的响应方式不同，另有两个独立的"主题输入"维度（界面颜色与字号）和两级背景图能力：

1. **Tailwind / CSS 变量**：realTheme 变化时，useAppTheme 在根元素上切换 dark class 并设置 data-theme 属性（`useAppTheme.ts:49-56`），该 class 对应 Tailwind 的 darkMode class 配置（`tailwind.config.js:3`）。浅色变量写在 globals.css 顶部的根选择器里，深色变量由 `:root[data-mantine-color-scheme="dark"]` 块整组重新赋值 Chatbox 颜色变量，两段位置见 `static/globals.css:27-110,113`。

注意暗色块挂在 data-mantine-color-scheme 选择器（由 Mantine 侧维护，见第 3 点）而不是 data-theme 上；data-theme 的消费面不止滚动条：

| 消费面 | 位置 |
|---|---|
| ToolBar 背景、整组滚动条样式与链接颜色 | `static/index.css:40-154` |
| 消息表格与消息区块的深浅色 | `static/Block.css:120-205,208-223` |
| splash 屏深色样式 | `index.html:54-121` |

2. **MUI**：getThemeDesign 按 realTheme 与 language 生成 palette.mode（`useAppTheme.ts:86-138`），并把深色背景硬编码成 `#242424`——注释写明 MUI 内部处理不了 CSS 变量。该值与 Tailwind 侧的 `--chatbox-background-primary` 相同（`globals.css:139`），两处各自独立取值；ThemeProvider 与 CssBaseline 挂在 `routes/__root.tsx:703-704`。
3. **Mantine**：Provider 的 defaultColorScheme 只决定初始值。运行期由 `useMantineColorScheme().setColorScheme()` 监听 settings.theme，并映射为 dark、light 或 auto；Mantine 再维护 data-mantine-color-scheme 属性，触发全局暗色 token 与 Chatbox 变量桥接。（`routes/__root.tsx:226-236,698-701`）

System 模式下 Mantine 走自带的 auto 监听，与第 1 点 realTheme 驱动的 Tailwind `dark` class 各自独立判定。

**Mantine 主题覆盖层。** `creteMantineTheme` 将 globals.css 的变量映射到 Mantine：定义八组 Chatbox 颜色，统一标题、字号、行高、圆角和间距，并覆盖约 18 类常用组件。Modal、Drawer、Combobox 和 Popover 还各有明确层级，弹窗遮罩复用 Chatbox 的背景遮罩变量。（`src/renderer/theme/mantine-theme.ts`）

业务组件用 `c="chatbox-xxx"`/`color="chatbox-xxx"` 引用的就是这套颜色。useComputedColorScheme 的消费方（按 colorScheme 选择 shiki 代码高亮主题）：
- `HomepageIcon.tsx:5-6`
- `ModelIcon.tsx:24-25`
- `Markdown.tsx:649-650`

**CSS token 全集**（`static/globals.css`）：形状 token 有 radius×7（:7-13）与 spacing×10（:16-24）两组；

颜色侧是 tint×14、border×6、background 25+（五个语义态各带 hover 变体，品牌/灰/成功/错误/警告各有 primary/secondary 衍生色，品牌衍生色用 `color-mix(in srgb, var(--chatbox-brand), ...)` 计算，:61-64,145-148）；

:89-108 把 chatbox 变量映射成 shadcn 语义色（如 `--background`/`--primary`/`--border`/`--ring` 等）；

:174-234 是给 Mantine 的 `--mantine-color-chatbox-{brand,success,error,warning,gray,primary}-{text,filled,light,outline,...}` 桥接层。

Tailwind 侧在 `tailwind.config.js:41-134` 把 chatbox 色系、spacing、borderRadius 全部映射到同名变量。

运行时只有 4 个 token 是动态的——`useAppTheme.ts:58-74` 写入 `--chatbox-background-primary/secondary/tertiary` 与 `--chatbox-brand`，其余 token 是静态浅/深两套。

**品牌色与颜色预设（第四套"主题输入"）**：设置页"界面颜色"取色时先存本地草稿，blur 或变更结束时才提交，格式校验失败回退草稿（控件 `components/common/InterfaceColorInput.tsx`，页面 `routes/settings/general.tsx`）；浅/深两套 interfaceColors（backgroundPrimary/Secondary/Tertiary + brand）与自定义预设 interfaceColorPresets 分别存入 Settings schema（`shared/types/settings.ts:405-410,506,412-416,507`）；

`useAppTheme.ts:32,59-74,94-96` 经 resolveInterfaceBrandColor（`shared/theme-colors.ts:88-90`）把品牌色写入 CSS 变量 `--chatbox-brand`，同时作为 MUI 的 palette.primary.main——品牌色成为 Tailwind 与 MUI 共用的第二个输入源。

规则细节：品牌色不允许 `#ffffff`（isInterfaceBrandColorAllowed，`theme-colors.ts:84-86`，被拒时回退默认品牌色，见 `theme-colors.test.ts:56-58`）。

**颜色预设子体系**：内置三套预设 INTERFACE_COLOR_PRESETS（Default、Claude Classic、Mist Blue，`theme-colors.ts:33-75`），自定义命名预设另支持保存、重命名、删除与套用（`general.tsx:102-161,268-327`）：
- 预设徽章按品牌色用 withColorOpacity 换算成 8 位 hex alpha 后渲染（`theme-colors.ts:110-113`）；
- 套用预设时把浅色与深色两套颜色一并替换（`general.tsx:96-100`）；
- 编辑器提供 "Reset Colors"，把颜色退回当前主题的默认值（`general.tsx:92-94`）。

**字号（唯一标量主题设置）**：滑块 10–22、默认 14（`general.tsx:380-400`，schema `settings.ts:525`）调整 settings.fontSize，随后在 `__root.tsx:691-694` 写入 CSS 变量 `--chatbox-msg-font-size`。该变量只有 `static/Block.css:2` 的消息区块消费——输入框、侧栏等其余界面不随滑块变化。

密度、圆角、字体族没有用户设置项：`--chatbox-radius-*`/`--chatbox-spacing-*` 是静态 token（非用户可调），MUI fontFamily 只有阿拉伯语特判（`useAppTheme.ts:120-124`，配合 `index.css:222-234` 的 Cairo @font-face），Tailwind 侧无字体族覆写。

**背景图（壁纸类能力）**：两级来源叠加——全局背景图（设置页 `routes/settings/chat.tsx:193-246`：上传 jpg/png ≤5MB 存 storage，key 由 StorageKeyGenerator.picture('background-image') 生成，ImageInStorage 预览、移除按钮、透明度滑块 0–100%）与**会话级背景图**（session.backgroundImage，ImageSource = storage-key 或 url，`shared/types/session.ts:382`；

设置于 `modals/SessionSettings.tsx:297-330`，移除时连带删除 storage blob）。

渲染在 BackgroundImageOverlay（`routes/__root.tsx:71-135`）：仅首页与 `/session/*` 页生效（:105），优先级为会话 storage-key → 会话 url → 全局 key（:82-87），按 backgroundImageOpacity 铺底并叠三层渐变遮罩（桌面：顶部 + 侧栏让位区 sidebarWidth×2；

移动端：顶部/底部/工具条三段渐变）。copilot 级背景图由 `CopilotSettingsModal.tsx:78-86` 设置并在新会话继承（`routes/index.tsx:218`）；侧栏抽屉 paper 显式 backgroundImage: 'none'（`Sidebar.tsx:154`）。

**首屏防闪烁链路**：页面在渲染树建立前先同步读出 localStorage 里的 `initial-theme`，把它同时写到 data-theme 与 data-mantine-color-scheme 两个属性上；主题 store 用同一个 key 初始化 realTheme，splash 屏再按 data-theme 切深色样式。三处共用同一个持久化 key：内联脚本在 `index.html:43-52,54-121`，模板副本见 index.ejs:63-67，store 侧见 `uiStore.ts:27`。

**主题来源与存储**：switchTheme 遇到 Theme.System 时向平台层询问"系统当前是否为深色"（`useAppTheme.ts:14-27`），三端的判定来源各不相同：
- 桌面端：转发 Electron 主进程的 nativeTheme.shouldUseDarkColors（`desktop_platform.ts:58-59`、`main.ts:763`）
- 网页端：查 prefers-color-scheme 媒体查询（`web_platform.ts:39-41`）
- 移动端：与网页端相同（`mobile_platform.ts:94-102`）

系统主题的变化同样实时回灌渲染层：桌面主进程把 nativeTheme 的更新事件经 IPC 通道 system-theme-updated 转给渲染进程，渲染进程收到 onSystemThemeChange 后重新执行 switchTheme（发送端 `main.ts:486-488`、订阅端 `desktop_platform.ts:61-63`）；Web 与移动端则监听 prefers-color-scheme 的变化（网页端 `web_platform.ts:42-47`，移动端走同一套媒体查询）。realTheme 由 store 初始化，并沿同一个 initial-theme 键持久化。

**主题市场 / 主题文件导入导出 / 自定义 CSS：本次未找到**。搜索范围：src 全库 grep 下列关键词，外加仓库内 `theme.json` 文件与 `themes/` 目录核对：

```
themeMarket marketplace downloadTheme themeStore importTheme exportTheme customCss userStyle wallpaper
```

marketplace 仅出现在 Skills 插件市场（`components/settings/skills/SkillsSpotlight.tsx` 等），与主题无关；主题分发只搭数据备份的便车——设置整体随备份导出/还原（`src/renderer/components/settings/BackupControls.tsx`，interfaceColors/interfaceColorPresets 在 Settings 项内），不存在独立的主题文件格式。

聊天壁纸启用时，根节点标记激活玻璃表面样式：菜单、弹窗等浮层采用半透明填充和背景模糊，正文流内内容采用半透明填充。Mantine 下拉也接入统一标记；普通界面仍沿用常规配色。与壁纸规则分开，暗色设置页把浮起区块收敛到独立 raised 表面。见 `src/renderer/lib/glass-surface.ts:1-64` 与 `src/renderer/theme/mantine-theme.ts:252-273`。

## 5. 响应式、移动端与窗口适配

统一断点在 `useAppTheme.ts:128-136`（MUI breakpoints.values），注释写明"sm 的值与 tailwindcss 保持一致"——但只对齐了 sm 一档，md/lg/xl 与 Tailwind 默认不一致：

| 档位 | MUI | Tailwind 默认 |
|---|---|---|
| xs | 0 | — |
| sm | 640 | 640 |
| md | 900 | 768 |
| lg | 1200 | 1024 |
| xl | 1536 | 1280 |

`useIsSmallScreen()`（`hooks/useScreenChange.ts:14-18`）即 useMediaQuery(theme.breakpoints.down('sm'))（**< 640px 判定小屏**），是全项目移动端分支唯一判定标准。

另有 `uiStore.ts:10-16` 的 `isSmallScreenViewport()` 用原始 matchMedia('(max-width: 599.95px)') 做初始化同步判断（用于 showSidebar 初始值）——600px 与 640px 两个数字不一致，600px~640px 区间首屏渲染与后续渲染判断存在窄缝，未核实是否有可观察的视觉跳变。

**移动端导航不是底部 Tab Bar，是从左侧滑出的 SwipeableDrawer**（`Sidebar.tsx:138-158`）：小屏为 temporary 变体（覆盖层，点遮罩或滑动关闭），桌面端 persistent 常驻挤压布局、内容区左移让位；keepMounted 保证切换时 DOM 不销毁，disableEnforceFocus 避免侧栏打开时其他弹窗内输入无法点击（:145-146），RTL（阿拉伯语）时锚点切右侧（:139）。全项目 grep 未找到底部 Tab Bar（BottomNavigation/TabBar 零匹配），移动端一级导航全部收在该抽屉。

侧栏宽度 useSidebarWidth（`useScreenChange.ts:30-59`）按 `sm/md/lg/xl` 给 `200/220/240/280`（× scale），小屏默认 240 但被 temporary 变体的 75vw（`Sidebar.tsx:154-156`）覆盖。

输入框的高度另由 useInputBoxHeight 控制：它按同一套断点给出最小与最大高度，取值从 32~192px 到 96~480px（`useScreenChange.ts:61-76`）。

窄屏会话标题栏覆盖在 transcript 上方，列表头留出等高空间，发送与滚动仍由会话列表接管；顶栏透过 mask 展现滚过的内容。见 `src/renderer/components/layout/title-bar-overlay.ts` 与 `src/renderer/components/chat/MessageList.tsx:1107-1137`。

## 6. 图片、附件、拖放与常见内容交互

**图片灯箱**（`pages/PictureDialog.tsx`）接 react-zoom-pan-pinch（:6,166-200），支持滚轮/触控缩放（`minScale=0.1, maxScale=8`）与拖动平移，初次打开时居中。

关闭支持点遮罩、右上角 MUI Fab 与 Esc 三种方式——灯箱是纯 position:fixed div、不经 AdaptiveModal，Esc 由 :70-83 手动监听 keydown；另支持业务方注入 extraButtons（如"设为头像"）与固定"保存"按钮（导出到文件系统，:48-67）。

**代码块复制按钮**（`Markdown.tsx:660,734-741`）：点击后图标从 copy 变 check、颜色从 chatbox-tertiary 变 chatbox-success，`hooks/useCopied.ts:4-20` 在 2000ms 后复位；Tooltip 文案为 "copy"、打开延迟 1000ms。同一 hook 被消息操作栏复制按钮复用。

### 公共拖放：无公共封装，两处各自实现

**输入区（react-dropzone）。** `InputBox.tsx:1319-1332` useDropzone，noClick:true + noKeyboard:true 只承接拖放与粘贴；未解构使用 isDragActive，拖入无任何高亮/遮罩反馈；类型/大小校验失败走 toastActions.add（MUI Snackbar，:1161-1186,1322-1324），数量超限（8 图/20 附件）同样 toast（:1232-1241）。

**知识库上传区（手写）。** `KnowledgeBaseDocuments.tsx:395-456` 手写 `onDragOver/onDragLeave/onDrop`，isDragOver 状态驱动 2px 虚线品牌边框 + 品牌色背景（:766-796）；无效文件、上传成功/部分失败走 sonner toast（:313-321,436）。全库 onDrop/onDragOver 仅此两处（grep 范围 `src/renderer`）。

**拖拽排序只有一处。** 会话列表用 dnd-kit 排序（`SessionList.tsx:1-33,140-230`），鼠标、触摸、键盘三种输入传感器均可（参数见 :57-71）。置顶与普通分组间禁拖（:87-89）；移动端需先进入"调整顺序"模式才可拖（:150-170,203）；排序结果经 reorderSessions 持久化（`stores/sessionActions`）。

### 剪贴板与复制反馈（有公共工具，无全局反馈）

**写入工具。** `packages/navigator.ts:3-10` 的 copyToClipboard 对 navigator.clipboard.writeText 与 copy-to-clipboard 回退**无条件先后各执行一次**（各自 try/catch 吞错）。消费方覆盖代码块复制、消息复制（如 `Message.tsx:367,377`）、侧栏复制会话 ID 与 Mermaid 源码复制等场景。

**反馈。** `hooks/useCopied.ts:4-22` 复制后置 copied 2 秒复位，图标 copy→check；复制按钮之外无全局"已复制"提示（不发 toast）。

**读取。** 导入粘贴场景直接用 navigator.clipboard.readText（`useProviderImport.ts:33`、`CustomServersSection.tsx:125`）。

## 7. 扩展调查：动画与过渡

`package.json` 全文确认**没有安装 framer-motion 或 motion**。动画来源分四类：

1. **tailwindcss-animate**（`tailwind.config.js:118`）：提供一组基于 data-attribute 的进出场工具类，例如 animate-in、fade-in、zoom-in、slide-in-from-*。弹窗、图片灯箱与图片创作页的入场动画都直接复用这些类名，其中弹窗 200ms，灯箱用 animate-in fade-in duration-300（`components/ui/dialog.tsx:20,37`、`pages/PictureDialog.tsx:153`）。
2. **Mantine 自带 transitionProps**：`InputBox.tsx:1754-1755,1832-1835,1927-1928` 给弹出面板配 transition: 'pop' 或 'fade-up'，模型选择器那处显式 duration: 200（:1843）。
3. **vaul 自带弹簧式滑入**：AdaptiveModal/ActionMenu 移动端分支由库内部实现，无额外配置。
4. **手写 SVG/CSS 关键帧**：四点跳动指示器是纯 SVG `<animate>`（1.25s 周期）；图片生成 shimmer 骨架屏是内联 `<style>` 的 @keyframes shimmer-diagonal（3s 周期）；`tailwind.config.js:102-114` 声明 fadeIn（1s ease-out）与 flash（0.5s ease-in-out ×2）两个全局关键帧。

react-virtuoso 消息列表对"新消息进入"无额外过渡动效——虚拟列表挂载/卸载即时，尾部跟随由 Virtuoso 定位；未找到消息卡片首次出现的专门入场动画。

## 8. 设计取舍与已确认边界

**iOS 文本选中的焦点陷阱取舍。** `trapFocus={false}` 由一次提交引入，四个弹窗（MessageEdit、SessionSettings、CopilotDetail、CopilotSettings）打开时键盘 Tab 可穿透到背景——有提交记录可查的明确取舍，同时是已记录的无障碍缺口。

**登录/许可证弹窗关掉了一切意外关闭路径。** 三项关闭开关同时关闭，只能走内部按钮完成流程。

**两套 Toast 并存。** MUI Snackbar 无堆叠位移（多条同锚点会重叠），sonner 自带堆叠；选择哪套取决于触发代码所在模块。

**主题三套机制各管一段。** MUI 与 Tailwind 消费 realTheme（MUI 深色背景硬编码 `#242424`），Mantine 消费 settings.theme（`__root.tsx:189-199` 的 setColorScheme 响应变化，System 模式走 Mantine 自带 auto 监听，与 realTheme 的解析各自独立）；

data-mantine-color-scheme 与 data-theme 两个属性分工不同——前者驱动 `--chatbox-*` 变量（由 Mantine 维护），后者的消费面包括滚动条/ToolBar、消息表格与 splash 屏（`index.css`、`Block.css`、`index.html`），不只是滚动条。

**品牌色禁纯白。** isInterfaceBrandColorAllowed 拒绝 `#ffffff` 品牌色（提交时回退默认），属于防"白色品牌色不可见"的规则约束（`theme-colors.ts:84-90`）。

**字号设置作用域只有消息区块。** `--chatbox-msg-font-size` 只在 `Block.css:2` 消费，输入框/侧栏等其余界面不随滑块变化——"Font Size" 设置实际是"消息字号"设置。

**主题分发搭备份便车。** 无独立主题文件格式/导入导出/主题市场，界面颜色与预设随数据备份的 Settings 项整体导出还原。

**断点对齐不一致。** MUI 断点只把 sm 对齐 Tailwind（640px），初始化判断用 599.95px 与后续 640px 存在窄缝。

**死状态。** uiStore.openAboutDialog 启动流程置位但无消费者，属于重构后遗留的空调用。

**复制双通道双写。** copyToClipboard 不判断 writeText 成败，两条通道无条件都执行（回退通道走旧式 execCommand），意图是最大化兼容；副作用（权限提示、二次写入）未验证。

**拖放无统一封装。** 输入区无拖入高亮、知识库页有手写高亮，同一类交互的反馈不一致；拖拽排序仅会话列表一处（dnd-kit），置顶/普通分组间禁拖、移动端需手动进入排序模式。

**加载态无公共组件。** 骨架屏只服务图片创作页，启动页是纯文本 InitPage，会话列表/设置页无骨架——各场景呈现方式按页面自行决定，无统一惯例。

**错误边界粒度细但 fallback 是整屏样式。** 单条消息也有 message-item 边界，但默认 fallback DefaultErrorFallback 为 min-h-screen 整屏布局（`ErrorBoundary.tsx:78`），嵌套在消息槽位内时的实际表现未运行验证。

## 9. 未验证事项

- Radix Dialog（`components/ui/dialog.tsx`）的具体消费方未定位（本次阅读范围内只见定义文件）。
- MUI Snackbar 多条同锚点重叠的实际视觉效果未运行验证。
- 600px~640px 区间首屏与后续渲染判定不一致是否产生可观察的视觉跳变未运行验证。
- 深色模式（`#242424` 背景、CSS 变量切换）的最终视觉表现、屏幕阅读器对四个 `trapFocus={false}` 弹窗的实际朗读未运行验证。
- `@sentry/react` 默认集成（GlobalHandlers）对 window.onerror/unhandledrejection 的实际接管行为未下钻依赖源码验证；主进程 unhandledRejection 未找到监听。
- 消息级 ErrorBoundary 使用整屏 fallback（min-h-screen）时在小容器内的实际布局表现未运行验证。
- copyToClipboard 双通道无条件双写的实际交互（是否触发权限提示/二次写入）未运行验证。
- 会话列表首屏（react-query 数据未返回时段）直接渲染空 Virtuoso 的可感知时长与空白时长未运行验证。
- Mantine setColorScheme('auto') 时 data-mantine-color-scheme 由 Mantine 内部监听 prefers-color-scheme 维护，与渲染层 switchTheme 的 matchMedia 解析是否完全一致未下钻依赖源码验证；defaultColorScheme 初始值与 setColorScheme 首次触发的收敛时序未运行验证。
- 字号滑块只影响消息区块（`--chatbox-msg-font-size` 仅 `Block.css` 消费）是否为设计预期未验证。
- 全局+会话/copilot 两级背景图叠加三层渐变遮罩的实际视觉效果未运行验证。
- 品牌色 `#ffffff` 被 isInterfaceBrandColorAllowed 拒绝后在取色控件上的用户反馈表现未运行验证。
- `--mantine-color-chatbox-*` 桥接层与 Mantine colors tuple 全部指向同一 CSS 变量的方案，在 hover/disabled 等组件状态下的实际表现未运行验证。

## 10. 关键源码索引

- `src/renderer/components/layout/Overlay.tsx`
- `src/renderer/components/common/AdaptiveModal.tsx`
- `src/renderer/components/common/ErrorBoundary.tsx`
- `src/renderer/components/common/Toasts.tsx`
- `src/renderer/stores/toastActions.ts`
- `src/renderer/stores/uiStore.ts`
- `src/renderer/packages/toast.ts`
- `src/renderer/packages/navigator.ts`
- `src/renderer/hooks/useCopied.ts`
- `src/renderer/index.tsx`
