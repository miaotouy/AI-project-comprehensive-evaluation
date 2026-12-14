# Codex 应用界面基础设施调查笔记

> 调查对象：`https://github.com/openai/codex`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`a68d0012f437afaee6e69b76f502a746cb943a36`（分支：`main`）
>
> 调查方式：对 `codex-rs/tui` 与其配置层做静态源码调查，从渲染循环、事件循环、底部面板、浮层栈、通知后端、主题解析、键位系统等公共实现入手，再抽样核对聊天控件与审批视图的消费方式；终端交互、视觉与性能未运行验证
>
> 调查范围：TUI 的界面栈与装配、浮层与覆盖层、通知与状态反馈、主题与配色、终端适配与宽度策略、剪贴板/链接/图片等通用内容交互、动画与无障碍基础设施；明确排除：聊天业务主链（会话提交、生成调度）、消息内容排版细节、审批业务语义、桌面端 Web 应用界面、IDE 扩展界面
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Codex 没有 Web、桌面或移动端图形界面基础设施，本笔记覆盖的是**终端 TUI 的应用级公共设施**：`ratatui` + `crossterm` 之上自建的终端抽象、渲染循环、事件循环、底部面板与浮层栈、通知通道、主题与键位系统。下文用终端语义对应本类目常用的浏览器概念：浮层对应 view stack 与 overlay，Toast 对应终端通知加状态行，CSS token 对应语法主题与终端调色板探测，断点对应宽度守卫与 resize reflow。

最关键的取舍有两条。其一是**历史写入终端自身的滚动回滚区**，界面只保留底部一块动态视口，因此“布局”必须能预先测量高度（自研 `Renderable` 提供 `desired_height`），不能像全屏 TUI 那样先画后裁。其二是**界面与运行时通过 app-server 协议解耦**：TUI 只是 v2 JSON-RPC 客户端，同一套界面既能连进程内嵌服务，也能连本地守护进程或远端端点。

主题由 syntect 语法主题加终端能力适配组成，颜色取自终端自身的调色板，应用侧没有一套品牌色 token：启动时一次性探测键盘协议、设备属性、光标位置与终端前景/背景色，据此决定明暗默认主题、颜色级别和降级策略。通知走终端通知协议（OSC 9 或 BEL），并默认只在终端失焦时发出。

## 系统边界与总体装配

**界面栈。** 三层外部依赖分工明确：ratatui 负责缓冲与布局，crossterm 负责输入与终端控制，unicode-width 负责显示宽度（`codex-rs/tui/Cargo.toml:91-144`）。在此之上有一个从 ratatui 终端派生并改造的自定义终端，保留帧缓冲差分绘制，但增加了视口、光标状态与图片占位管理（`tui/src/custom_terminal.rs:1-32`、`357-400`、`578`）。

**三者分工。**

| 层 | 职责 | 入口 |
|---|---|---|
| `App` | 拥有终端、后端会话、覆盖层、线程切换与全局事件分派 | `tui/src/app/startup.rs:1699-1952` |
| `ChatWidget` | 单个会话的 transcript、状态行、底部面板与通知编排 | `tui/src/chatwidget/rendering.rs:647-664` |
| `BottomPane` | 输入框与浮层栈，决定按键先给浮层还是输入框 | `tui/src/bottom_pane/mod.rs:312-366` |

**渲染循环由请求驱动，而不是固定帧率刷新。** 任何需要重绘的组件调用 `FrameRequester::schedule_frame`（立即）或 `schedule_frame_in`（延迟）；后台任务把请求合并成最早截止时间，并以 120 FPS 上限节流后广播一次 draw 事件（`tui/src/tui/frame_requester.rs:36-62`、`70-127`）。动画、提示过期和光标闪烁都靠这条通道，而不是忙轮询。

**事件循环是一个多路 `select!`。** 主循环同时等待：应用事件队列、当前线程事件、终端输入流、后端通知、重连任务、尺寸稳定检查、限流刷新与绘制请求；分支上带条件守卫，用于在启动、离线与线程切换期间暂停某些来源（`tui/src/app/startup.rs:1699-2066`）。终端事件被归一化为八类：按键、粘贴、鼠标、尺寸、绘制、恢复、获得焦点、失去焦点（`tui/src/tui.rs:676-699`），其中尺寸与绘制分开，使尺寸变化可以走独立的 reflow 逻辑。

**运行时解耦。** 后端目标有三种取值：内嵌、本地守护进程、远端端点（`tui/src/lib.rs:351-361`）。会话封装层负责全部类型化 JSON-RPC 调用，把请求/响应管线挡在应用与聊天控件之外（`tui/src/app_server_session.rs:1-4`）。这意味着界面基础设施不持有执行语义，换后端不影响渲染与输入路径。

**布局契约是自研 trait。** 它要求实现者同时给出渲染入口与期望高度，另可选提供滚动渲染、光标位置与光标样式（`tui/src/render/renderable.rs:16-32`）。列布局、弹性布局与内边距等组合件都实现同一契约，因此“先测量再分配”可以在任意深度进行，这是内联视口能安全扩张与收缩的前提。

## 1. 界面栈、公共组件与状态所有权

TUI 把单线程界面状态集中到 `ThreadView`：消息 cell、应用自有滚动区、原生终端历史和聊天输入在同一对象中。应用负责把后端与线程标识映射到视图；复用视图前检查事件来源是否仍匹配。这个边界使多个线程可以各自保留阅读位置，同时共用同一个外壳（`codex-rs/tui/src/app/thread_views.rs:44-118,206-280`）。

**公共组件是 trait 加小结构体，而不是组件库。** 除布局契约外，还有浮层视图、不可变历史单元、选择列表行三种基础契约。列表、选择器、多选器、审批浮层与配置面板都实现浮层视图契约，由底部面板统一调度（`tui/src/bottom_pane/bottom_pane_view.rs:16-60`）。

**状态所有权按“谁的生命周期长”切分。**

- 应用级偏好写入用户 `config.toml` 的 `[tui]` 段：主题名、状态行项目、终端标题项目、动画与特效开关、键位映射、备用屏模式、通知设置（`config/src/types.rs:1097-1171`）。
- 会话级 UI 状态（当前线程、滚动位置、浮层栈、待发通知、选中项）由 `App` 与 `ChatWidget` 持有，不进配置文件。
- 终端能力（前景/背景色、颜色级别、键盘增强、图片协议、滚动回滚策略）在启动探测后缓存为进程级只读状态，供各处查询。
- 渲染缓存（按宽度、内容修订与主题修订为键的高度缓存）挂在具体卡片上，宽度或主题变化即失效（`tui/src/chatwidget/rendering.rs:606-629`）。

**多会话复用同一套设施。** 一个 TUI 进程内可以有多个后端会话（主线程、侧会话、子代理线程），每个 `ChatWidget` 共享渲染、输入与通知基础设施，切换线程时清空或重放历史（`tui/src/tui.rs:1470-1500`）。这里没有跨窗口同步问题，等价能力是“同一进程内多会话”。

## 2. 弹窗、浮层与菜单

`/config` 的通用设置表可以把当前选择交给专用编辑器。同一个设置壳保留入口、键位和可用状态；具体页面负责加载、编辑与写回。例如 Model providers 在读取连接的服务端时显示等待状态，随后交给选项列表、详情或编辑表单，连接错误回到设置页。见 `codex-rs/tui/src/config_panel/mod.rs:102-214,440-451`、`codex-rs/tui/src/app/provider.rs:98-185`。

**底部面板是唯一的浮层宿主。** 它持有输入框与一个 `Vec<Box<dyn BottomPaneView>>` 栈：栈顶接收按键，下层保留为背景，居中视图会把前一层当作背景绘制（`tui/src/bottom_pane/mod.rs:1-23`、`293-305`）。输入框在浮层打开期间不销毁，关闭后保留草稿（同文件 `299-301`）。

**模态浮层分两档，另有一类轻量浮层。** 一种是内联呈现，让视图占用底部区域；另一种居中呈现，把下层留作背景（`tui/src/bottom_pane/bottom_pane_view.rs:16-30`）。除此之外，输入框自带建议菜单（斜杠命令、提及、文件、技能），它有隐藏、贴输入框上方、覆盖输入框三种摆放方式，覆盖模式会先清屏再绘制（`tui/src/bottom_pane/chat_composer/footer_state.rs:66`、`tui/src/bottom_pane/chat_composer.rs:4691-4743`）。这是唯一的锚点式浮层，且只在输入框矩形内活动。

**全局覆盖层另有一套。** Transcript、静态分页器和分析视图构成 `Overlay` 枚举，由 `App` 持有，可临时接管整屏（`tui/src/pager_overlay.rs:45-50`、`tui/src/tui.rs:1324-1412`）。备用屏启用时进入覆盖层会切到备用屏，`alternate_screen = never` 时覆盖层留在内联屏。进入时保存内联视口位置，退出时恢复并让视口失效重绘，避免差分基线错位。

**关闭语义由各视图自己实现。** 基类只提供 `handle_key_event` 与 `ViewCompletion`（接受/取消），Esc、Enter、遮罩“点击”都不存在统一钩子；审批浮层把选项与快捷键一起构造，拒绝、批准、会话内批准各自绑定键位（`tui/src/bottom_pane/approval_overlay.rs:208-278`、`1035-1052`）。因此不同浮层的取消路径可以不一致，这是实现事实而非缺陷判断。

**按键优先级有明确分层。** 底部面板先给浮层，再给输入框；未消费的 Ctrl+C/Ctrl+D 才上抛给 `ChatWidget` 决定“中断”还是“两次确认退出”。浮层插入、替换、关闭都会使待完成的组合键失效（`tui/src/bottom_pane/mod.rs:7-20`）。

**审批支持排队。** 多个审批请求按到达顺序排队，当前请求完成后自动前进；外部已解决的请求会从队列里剔除（`approval_overlay.rs:208-263`）。

## 3. 通知、加载态与错误反馈

**通知分三层，各有不同载体。**

| 层 | 载体 | 适用范围 |
|---|---|---|
| 桌面上报 | OSC 9、OSC 777 或 BEL，经终端转发到系统通知中心 | 回合完成、等待审批、等待回答、计划确认 |
| 终端状态协议 | OSC 7501 生命周期状态，iTerm2 另发 OSC 21337 | 阻塞原因、活动文本、需要用户注意 |
| 界面内状态 | 状态行、内联横幅、底部提示行 | 进行中、错误、快捷键提示 |

桌面通知后端按终端识别结果选择：Ghostty、iTerm2、Kitty、Warp、WezTerm 等支持 OSC 9，其余退回 BEL；另有显式的 OSC 777 通知方式，正文中的分号会被替换为全角，避免破坏字段分隔（`tui/src/notifications/mod.rs:13-80`、`tui/src/notifications/osc.rs:14-72`）。发送前检查聚焦状态与用户配置，默认只在终端失焦时通知；发送失败会永久禁用通知后端，避免每次重试刷日志（`tui/src/tui.rs:1243-1269`）。通知按优先级合并：低优先级请求不会挤掉已排队的更高优先级通知（`tui/src/chatwidget/notifications.rs:5-27`）。

**加载态是单行进度加可选细节。** `StatusIndicatorWidget` 渲染动画头（默认“Working”）、已用时长、可选中断提示与最多若干行细节；动画关闭时退化为静态圆点（`tui/src/status_indicator_widget.rs:1-10`、`55-80`、`219-310`）。细节溢出会截断并加省略号，钩子活动在自己的行或剩余空间里显示，避免挤掉后台进程控制区。

**错误反馈没有独立错误边界。** 终端程序没有崩溃边界的概念，替代物是：启动阶段的预检与恢复路径、运行期的错误消息卡片、以及把致命错误写入 transcript 后正常退出。本次未找到“组件级降级 UI”这类机制（检索范围：`tui/src` 中 `ErrorBoundary`、`catch_unwind` 相关命名）。

## 4. 主题、视觉 token 与持久化

**主题的本质是语法高亮主题，不是 UI 配色表。** 权威源是 syntect 的 tmTheme 格式：内置约三十套，另支持在用户主题目录放自定义文件；当前主题保存在进程级共享锁中，可在运行期整体替换（`tui/src/render/highlight.rs:1-30`、`106-158`、`200-242`）。配置里的 `[tui] theme` 为空时，按终端背景亮度自动在浅色 Latte 与深色 Mocha 之间选择。

**终端配色是被探测出来的。** 启动探测一次性发出键盘协议查询、设备属性查询、光标位置查询与 OSC 10/11 前景/背景色查询，再把未消费的字节回灌给 crossterm 输入缓冲（`codex-rs/tui/src/terminal_capabilities/terminal_probe.rs:340-399`）。若终端不回答颜色查询，`default_bg()` 为空，界面退到 ANSI 安全色而不是猜测 RGB。

**颜色使用受能力分级约束。** 样式模块把颜色解析成 truecolor、256 色或 16 色三档；低档位下不做 RGB 混合，改用语义色（如成功绿、失败红），并在“浅色背景或背景未知”时把黄色警告降级为默认前景，避免在浅色主题下不可见（`tui/src/style.rs:1-84`）。语义强调色在 truecolor/256 色下可从主题 scope 取色，再经对比度修正。

**没有首屏防闪问题，但有首帧一致性成本。** 终端没有“先白屏再上色”的阶段；因为默认主题依赖背景探测，探测结果决定第一帧用浅色还是深色主题。探测带超时并允许缺失字段，缺失时按深色默认。

**`/theme` 选择器是主题的编辑入口。** 列表包含内置与自定义主题，导航时即时替换运行期主题做预览，取消时恢复打开前的快照，确认后把 `[tui] theme` 写回用户配置；写入失败会回滚到配置中的主题并报错（`tui/src/theme_picker.rs:1-25`、`tui/src/app/event_dispatch.rs:4341-4371`）。宽终端用“列表 + 侧栏预览”，窄终端退化为“列表 + 四行堆叠预览”（`theme_picker.rs:1-15`）。

**状态行与终端标题是可配置的展示面。** 状态行项目（模型、目录、Git 分支、上下文余量、限流、版本等）按用户给定的顺序渲染，缺失数据自动跳过；终端标题同理，并在写入前剥离控制字符、双向文本控制符与冗余空白，GNU Screen 下强制转 ASCII（`tui/src/terminal_title.rs:1-30`、`tui/src/bottom_pane/status_line_setup.rs:1-60`）。

## 5. 响应式、窗口适配与终端能力

**没有断点，只有宽度守卫。** 终端宽度不会触发“移动端布局”；各渲染路径在预留固定列（项目符号、序号、前缀）后计算可用宽度，若剩余宽度不为正则返回 `None` 并退化为“只画前缀”，而不是在零宽下继续折行（`tui/src/width.rs:1-68`）。需要并排的地方按可用宽度动态切换，例如主题选择器只有在侧栏至少 44 列、列表至少 40 列时才并排。

**会话区可以是带内缩进的子矩形。** 自有 transcript 每帧重算自己的会话矩形：没有外部内缩时按停靠布局取焦点面板的位置，有外部内缩时把剩余区域当作背景重绘（`tui/src/app/owned_transcript.rs:332-498`）。因此同一个 transcript 组件既能占满整屏，也能嵌在分栏里作为一侧。

**尺寸变化走重排而非重绘。** 屏幕变大或变小时，内联视口可能移动或改变高度；实现先根据“底部对齐”与终端是否缩高决定是否滚动回滚区，再清空受影响区域并让 transcript 依据源文本按新宽度重建（`tui/src/tui.rs:1532-1572`、`tui/src/app/resize_reflow.rs:286-311`、`466-512`）。代码明确避免“先滚再重排”，因为那会把历史写进错误的行。

**滚动回滚区按终端分类。** 标准终端、Zellij 与 Windows Terminal 走不同插入策略；Windows Terminal 直接当全屏处理，Zellij 在终端换行策略下也退化为全屏插入（`tui/src/tui/scrollback.rs:17-30`）。历史行最终由转义序列写进终端滚动回滚区，而不是由 ratatui 渲染（`tui/src/insert_history.rs:1-5`）。

**备用屏是可配置的。** `[tui] alternate_screen` 支持 `auto/always/never`，`never` 时只保留内联视口并保留用户滚动历史（`config/src/types.rs:1092-1104`）。覆盖层仍可临时进入备用屏，退出后恢复内联视口。

**终端能力决定可选特性。** 图片预览需要 Kitty 图形或 Sixel 协议，缺失时给出明确不可用原因；tmux 下图像能力被判定为受限（`tui/src/pets/image_protocol.rs:24-38`）。鼠标捕获默认只在“拥有屏幕”时开启，其余交给终端处理选择与链接点击（`tui/src/tui.rs:701-720`）。

## 6. 内容交互：剪贴板、粘贴、链接与外部编辑器

**复制是三级路由。** 优先本机剪贴板；失败或环境要求时尝试 tmux 缓冲；再失败走 OSC 52 让终端代为写入（`tui/src/clipboard_copy/worker.rs:276`、`505`）。OSC 52 有原始字节上限，超限仍尝试本机路径；经 GNU screen 透传时会切成有界的 passthrough 片段，保证一条完整 OSC 52 能跨片段到达（`tui/src/clipboard_copy/routing_tests.rs:47-221`、`:177`）。选区复制与“复制即选”由配置控制，Linux 还额外支持 primary selection。

**粘贴有独立状态机。** 括号粘贴的大段文本会被识别为“粘贴脉冲”，避免逐字符触发自动补全、提及解析与快捷键；输入框在脉冲窗口内按原样插入（`tui/src/bottom_pane/paste_burst.rs`、`tui/src/bottom_pane/AGENTS.md` 所述状态机约定）。右键粘贴另有平台相关策略，可由配置关闭。

**链接以 OSC 8 语义超链接携带。** 超链接注释与可见文本分离：布局只测量纯文本，真正写入终端缓冲或回滚区时才注入转义序列，因此不会影响宽度计算与折行（`tui/src/terminal_hyperlinks.rs:1-11`、`673-690`）。超长目标保留为普通文本，非 Web 目标不生成 OSC 8。

**图片预览是布局的一等公民。** 全屏 transcript 中的图片会占用预留行，切换或滚动时先清理旧图形再绘制文本；图形的清理与重绘顺序在差分绘制内显式处理（`tui/src/custom_terminal.rs:418-494`、`tui/src/transcript_image.rs:1-13`）。 输入框侧的草稿缩略图条只保留两次绘制之间可见的光栅，按文本区引用顺序排布，附件编号与提交顺序相互独立（`tui/src/transcript_image/composer.rs:1-2`）。解码侧有明确上限：单文件超过 32 MiB 直接放弃，解码前用分配上限校验尺寸，按 EXIF 方向旋转后再做缩略，失败时退化为无图而不是阻塞输入（`tui/src/transcript_image.rs:79-107`）。

**外部编辑器是逃生通道。** 长文本编辑可交给 `$VISUAL`/`$EDITOR`；调用期间把终端交接给子进程（`with_restored`，保留屏幕），返回后恢复 TUI 并回填草稿（`tui/src/app/input.rs:471-511`）。

## 7. 扩展调查

### 动画与 reduced-motion

动画被收敛到单一模式开关：由总开关与细分特效（星空、微光、欢迎页、推理强度、进度、标题闪烁）共同决定；每个动效都必须给出静止替代，例如旋转指示器在减弱模式下返回固定圆点，微光文本退化为普通文本（`tui/src/motion.rs:19-74`、`config/src/tui_effects.rs:11-36`）。动效通过帧请求器自调度，不存在全局动画时钟。

### 无障碍

终端没有 ARIA，等价机制是：可配置键位加可见快捷键提示、屏幕阅读器探测与静态降级。启动时用一次带 450ms 超时的宿主探测判断是否存在屏幕阅读器，命中则把动画默认值写进用户配置并立即按 reduced-motion 运行（`tui/src/screen_reader.rs:1-30`）。选择列表与浮层都由按键驱动，没有鼠标专属路径；但“读屏能否正确朗读终端内容”取决于终端与辅助技术组合，代码不能证明合规。

### 设置与键位框架

键位是“配置上下文 × 动作”的二维表，解析顺序为“上下文绑定 → global 回退 → 内置默认”，并在解析期完成语法校验、显式解绑与同路径冲突检测（`tui/src/keymap.rs:1-30`、`tui/src/keymap/bindings.rs:15-48`、`131-133`）。上下文包括 global、chat、composer、editor、Vim 各模式、pager、list、agents、approval（`bindings.rs:15-30`）。运行期使用不可变快照，配置变化后必须整体替换，否则提示与实际按键会漂移。键位编辑器本身是一个浮层，提供逐动作改键、冲突提示与恢复默认。

### 桌面与系统集成

集成面只有终端协议：桌面通知（OSC 9、OSC 777、BEL）、终端标题（OSC 0/2）、会话状态（OSC 7501、iTerm2 21337）、超链接（OSC 8）、剪贴板（OSC 52）、图片（Kitty/Sixel）。本次未找到托盘、原生菜单、窗口管理或多窗口协调代码，这些概念在终端形态下不适用。清屏时界面保留 transcript 历史，只追加一条清除标记，并让它参与重排（`tui/src/app/history_ui.rs:193-199`、`tui/src/app/resize_reflow.rs:584`）。

## 8. 设计取舍与已确认边界

**历史归终端，界面只管一屏。** 这是全篇多条结论的根源：卡片必须可测量、宽度变化必须重排、覆盖层必须能恢复内联视口、复制必须能处理回滚区内容。换来的好处是用户可以用终端自身的搜索、选择和滚动。

**浮层以“替换输入区”为主，锚点式浮层只服务于输入建议。** 因此不存在 z-index、Portal、滚动锁定与焦点陷阱；代价是没有任意锚点的右键菜单或通用 Popover。

**主题只有一套来源。** 语法主题同时决定代码高亮与界面强调色，语义色（成功/失败/警告）另由能力分级推导；没有独立的品牌色 token 或密度变量。

**通知是尽力而为。** 终端不一定支持 OSC 9 或 BEL，发送失败即静默禁用；没有站内通知中心、未读计数或历史列表。

**能力探测集中在启动。** 键盘协议、颜色、光标位置、图片协议、滚动回滚策略都在启动阶段判定，运行期不再重探；好处是零抖动，代价是终端复用同一 TTY 或中途切换多路复用器时可能沿用旧判断。

**界面与运行时通过协议解耦，但界面只有一种实现。** 同一套 TUI 可以连内嵌服务、本地守护进程或远端端点，说明协议边界清晰；但也意味着界面层无法访问进程内状态，所有交互都必须走请求/通知。

## 9. 未验证事项

- 120 FPS 节流、绘制合并与 reflow 在真实终端中的流畅度与输入延迟，未做运行测量。
- 终端探测在 tmux、SSH、Windows Terminal、Zellij 等组合下的实际返回值与降级效果，未逐一运行验证。
- 内联视口在终端缩放到极小尺寸、以及切换备用屏再返回时的视觉表现，未运行观察。
- 剪贴板三级路由（本机/tmux/OSC 52）在各类终端与远程会话中的成功率，未实测。
- 图片协议（Kitty/Sixel）在滚动、覆盖层切换与回车换行时的清除是否彻底，未实测。
- 屏幕阅读器探测的准确率与 reduced-motion 默认值写盘行为，未在真实辅助技术环境验证。
- 键位冲突检测只覆盖同一输入路径；跨浮层实际是否会出现“同一按键两种行为”，未运行穷举。
- 桌面通知在各终端转发到系统通知中心后的呈现与去重，未验证。

## 10. 关键源码索引

- `codex-rs/tui/src/tui.rs`：终端初始化、绘制、回滚区写入、通知发送、备用屏切换
- `codex-rs/tui/src/tui/frame_requester.rs`：帧请求合并与 120 FPS 节流
- `codex-rs/tui/src/tui/scrollback.rs`：滚动回滚策略
- `codex-rs/tui/src/custom_terminal.rs`：派生终端与差分绘制
- `codex-rs/tui/src/insert_history.rs`：历史行写入回滚区
- `codex-rs/tui/src/app/startup.rs`：主事件循环与启动编排
- `codex-rs/tui/src/app_server_session.rs`、`tui/src/lib.rs`：app-server 客户端与目标选择
- `codex-rs/tui/src/render/renderable.rs`：自研测量/渲染契约
- `codex-rs/tui/src/bottom_pane/mod.rs`、`bottom_pane_view.rs`：输入区与浮层栈
- `codex-rs/tui/src/pager_overlay.rs`：全屏覆盖层
- `codex-rs/tui/src/notifications/`、`chatwidget/notifications.rs`：终端通知后端与合并
- `codex-rs/tui/src/terminal_program_status.rs`、`terminal_title.rs`：终端状态与标题协议
- `codex-rs/tui/src/style.rs`、`render/highlight.rs`、`theme_picker.rs`：主题解析与选择器
- `codex-rs/config/src/types.rs`、`config/src/tui_effects.rs`：`[tui]` 配置与特效开关
- `codex-rs/tui/src/keymap.rs`、`keymap/bindings.rs`：键位解析与上下文
- `codex-rs/tui/src/motion.rs`、`screen_reader.rs`：动画与无障碍降级
- `codex-rs/tui/src/width.rs`、`app/resize_reflow.rs`：宽度守卫与重排
- `codex-rs/tui/src/clipboard_copy/`、`bottom_pane/paste_burst.rs`、`terminal_hyperlinks.rs`：剪贴板、粘贴与链接
- `codex-rs/tui/src/terminal_probe.rs`、`pets/image_protocol.rs`：终端能力探测
