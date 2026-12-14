# Octopus-SI-OS 生成式输出与运行时调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：静态追踪 Home 授权与工具目录、账本投影、桌面渲染和客户端回执；复查架构资料、协议和仓库测试用例
>
> 调查范围：Home agent 发布 Widget 的对象、版本、运行时、交互和恢复；Extension 安装、一般 run 和其他投影面仅记录职责交界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Home agent 通过一次结构化工具调用发布完整的 Widget 文档。系统按当前 run 的授权准入并交付制品；桌面端从账本还原文档、选择当前版本，再挂到 Home 舞台。相同文档 ID 可以继续发布新版本，用户则能移动、缩放、隐藏和恢复卡片。文档版本保存在交付记录里，布局与显隐是本地客户端状态。

同一协议有两种运行方式：原生轨将声明树解释为宿主组件（G2）；沙箱轨将 HTML、CSS 和 JavaScript 放进受限 iframe（G3）。持久 Widget 具备按 ID 续更、查询清单和控制显隐的活对象特征；运行实例内的输入与脚本状态仍是局部状态。模型可以得到客户端操作回执，但普通 Widget 点击和工具回执走不同路径。

## 系统边界与主链

```text
Home run 的投递约定和实际授权
  → client.mcp / tools/call / publish_widget（完整文档）
  → artifact.send → Home presentation checkpoint → 制品交付写入账本
  → Electron 读取制品投影 → 客户端准入、版本选择 → Home 绑定范围筛选
  → 左右舞台的 Widget / Window → 原生组件树或 sandbox iframe

模型查询或控制：list_widgets / set_widget → 客户端读写状态 → 关联回执 → 原工具调用
```

Home 是持续使用的 run；一般 run 记录执行及其 checkpoint。Widget 则是 Home 从有明确投递地址的制品中读出的展示对象，发布一张卡片沿用现有 run。Home 的建模器给模型提供精确的 System presentation 地址，并在接收模板中把文档交给 Home 的客户端接口和文本模型接口。两条交付共享同一个发布来源；客户端按自己的接收地址筛选。见 `docs/architecture.md:171-182,579-603` 和 `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/home_outputs.rs:114-151,233-252`。

Extension 可贡献同样的 surface 文档，因而复用渲染器；它的事实源是客户端 Extension 包及其安装、配置和审核状态。自定义包从客户端目录发现，审核对应包版本后安装，配置可给特定数据源开通宿主读取。已发布 Widget 的事实源是制品交付记录，客户端把它显示为已准入的 `published` 对象，清单仍标记为未安装（`app/src/client-surfaces/homeWidgetControls.ts:39-73`）。Client Lab 还有独立的本地文件读取入口，Administrator 从账本取发布文档。见 `docs/client.md:347-375` 和 `app/src/client-surfaces/useClientSurfaceDocuments.ts:94-97`。

Widget 也可由后台 Home 整理任务发布或维护。Codex Pack 提供可安装的 Home Curation 触发项，以 Home 无操作者消息活动为条件；它使用自己的角色和任务，随后沿 Home 的 Widget 制品路径投影。时钟模板初始关闭，是否纳入安装与启用由触发配置决定。见 `app/distribution/local-packages/packs/codex.json` 和 `registry/interface/world_home_curation/activation.json`。

## 发布、身份与版本

**发布以整份结构化文档为单位。** `publish_widget` 接收投递地址和 `document`；模型自由文本与流式 token 不参与识别。工具目录声明客户端文档的 JSON Schema，MCP 适配器在发射前校验参数，再把文档以 `client.surface.document` 送交现有制品发射路径，检查目标接口在当前授权内。工具声明见 `registry/tool/client.mcp/tool.json:124-159,1531-1536`。

入参校验失败直接返回错误，制品被拒会进入 MCP 工具错误；发布成功返回制品准入结果。是否实际挂载还取决于客户端读取、准入和当前显示状态。见系统房间包的 `src/client_mcp.rs:148-159,191-235` 和 `src/artifact_send.rs:70-110`（目录见文末）。

| 层次 | 身份或状态 | 用途 |
| --- | --- | --- |
| 文档 | `octopus.client_surface`、协议版本 1；文档 ID、整数 `revision`、发行通道 | 确定逻辑对象、更新顺序和可进入的客户端配置；文档还声明目标、渲染轨及可选数据和动作 |
| 制品交付 | 制品 ID、run、发送与接收接口、账本序号、交付时间 | 定位可复查的来源和投影范围；交付时间也用于计算相对寿命 |
| 客户端 | 逻辑布局键；序列化文档内容的摘要 | 跨版本沿用布局；同一逻辑对象的展示实例与显隐设置按内容摘要区分 |

Electron 查询优先按制品标签索引读取，索引不可用时刷新账本投影；只收录已准入的接口制品移动。它读出 payload，序列化并计算内容摘要，保留交付元数据。见 `app/electron/projection/clientSurfaces.cjs:11-73`。

客户端再次做 schema 和语义准入，Administrator 只展示 stable 文档。注册表按 run、接收接口和文档 ID 分组，选最高版本。同版本同内容的重复交付取最早一条，同版本内容冲突、当前版本无效或存在较新的不可读交付时，受影响的对象或范围停止展示，旧版不会自动补位。Home 再匹配绑定的 run 与接收接口，仅取 Widget 和 Window 目标。见 `app/src/client-surfaces/documentRegistry.ts:19-89,126-130` 及 `app/src/client-surfaces/homePresentation.ts:62-94`。

后续回合可沿用 ID、递增版本，整文发布替换；投影 generation 变化时客户端合并刷新请求并重读快照。Home 舞台按左右槽位挂载，使用带摘要的键重建实例，所以源码更新可以沿用卡片布局，但会重置实例内的临时交互状态。文档协议另有工作区和 worker environment 表面；它们各自有目标和入口。本次只走通 Home 舞台的投影，跨窗口同步未验证。Widget 控制菜单提供显隐操作，源码编辑在这条工具链上表现为模型整文发布；在发布目录、Home 菜单和版本选择器中未找到补丁、共同编辑或历史版本切换入口。见 `app/src/client-surfaces/useClientSurfaceDocuments.ts:34-97` 和 `app/src/components/voice/VoiceView.tsx:285-310,601-625,1080-1099`。

## 运行与交互

| 运行轨 | 渲染与数据 | 交互边界 |
| --- | --- | --- |
| 原生 | React 递归解释声明树，提供文字、表格、指标、图表、图片、视频和表单控件等。静态图像走嵌入数据；独立的视频节点可引用契约允许的 HTTPS 地址。 | 按钮发声明动作；输入组件保留本地状态，并在提交时向宿主传递所声明的动作及输入详情。模型提供组件数据，执行的是宿主组件。 |
| 沙箱 | Electron renderer 中的 `srcDoc` iframe 只启用 `allow-scripts`，使用独立来源和 CSP。HTML、CSS 和脚本随文档提供，可在帧内操作 DOM、绘制和动画。 | CSP 限制外部资源、网络连接、表单及嵌套帧，iframe 无同源宿主 DOM 和 Electron 桥。帧内代码接收注入的数据快照，可报告尺寸、脚本错误或请求已声明的动作。 |

声明的数据源由宿主按允许的只读投影方法读取，结果与文档字面数据一起进入渲染上下文。读取由访问配置和数据源组合确定资源身份，账本更新触发同一资源刷新；显示数据可变化，文档版本保持原样。读取失败会反馈来源错误，沙箱只读取宿主提供的上下文。安装态 Extension 还可使用经宿主配置的来源。见 `app/src/client-surfaces/ClientSurfaceRenderer.tsx` 的 `useProjectionSurfaceData`。

表面指南（`app/client-surfaces/README.md`）在 sandbox 段落只介绍了 resize 通道；当前实现另处理脚本异常及声明动作。父窗口先核对消息来自当前 iframe，再把高度限制在 80–1600 像素；动作消息只交动作 ID，宿主从已准入的文档读取对应动作和参数。见 `app/src/client-surfaces/ClientSurfaceRenderer.tsx:1248-1305`。

Renderer 再给事件加上文档修订与交付来源。Home 可用它切到活动视图，Shell 可执行已注册命令或打开可见表面；未知动作给出提示。在这条事件处理链中，点击或输入没有自动转为模型消息。见 `app/src/components/voice/VoiceView.tsx:444-448` 与 `app/src/components/shell/OperatorShell.tsx:2549-2577`。

## 持久化、寿命与模型回流

**可恢复的是文档和客户端布局状态。** 重开同一 Home 时，从账本和制品恢复当前文档，从本地存储读回位置、尺寸与显隐（`app/src/client-surfaces/ClientSurfaceRenderer.tsx:806-807`、`app/src/client-surfaces/useHomeSurfaceDocuments.ts:40-87`）。隐藏可从菜单恢复；已发布 Widget 的移除也是本地呈现标记，不删除账本中的制品。同 ID 的新内容沿用布局，但具有不同摘要，先前版本的隐藏或移除状态不会自动继承。所读的 Home 菜单和工具目录未见 Widget 专用的分享、导出或迁移入口。新旧版本的身份及移除逻辑见 `app/src/client-surfaces/homePresentation.ts:42-48,81-94` 和 `app/src/client-surfaces/homeWidgetControls.ts:102-140`。

**过期控制展示时间。** 省略寿命时文档持续参与选版和显示；暂态 Widget 可设 UTC 到期点，或设以账本交付时间为起点、最长 24 小时的相对寿命。重复投递同版本同内容不会延长原寿命。Hook 为最近到期点安排唤醒，因而离场不依赖新账本事件；Home 保留短暂退场实例后卸载，沙箱帧及其宿主消息监听随之撤除。计时和退场逻辑见 `app/src/client-surfaces/useHomeSurfaceDocuments.ts:8-28` 和 `app/src/components/voice/VoiceView.tsx:332-355`。

当前文档先选版再查过期，最新版本退场不会露出旧版。客户端限制单 Home 的活跃投递文档最多 32 个，超额时拒绝展示这一组，保留 Extension 来源。文档体积、原生树深度、展开后的节点量也受准入限制。这些是文档和渲染数量边界，浏览器脚本的 CPU 或内存配额未在此链验证。见 `app/src/client-surfaces/homePresentation.ts:62-94` 和 `app/electron/clientSurfaceDocumentSemantics.mjs:1-103`。

**模型有两种回读。** 发布文档经精确模板也交给 Home 的文本模型接口；MCP 的制品列表和读取仅查当前 run 已绑定的制品，契约见 `registry/tool/client.mcp/tool.json:30-89`。

对客户端现状，模型用 `list_widgets` 查当前清单、来源和显隐，再用 `set_widget` 带 Widget ID 与刚读到的摘要请求变更。客户端重读投影，先检查目标是否唯一、摘要是否仍匹配，再写显隐状态并按库存回读确认；同批请求按项写入，源码未见跨条目的事务回滚。见 `app/src/client-surfaces/homeWidgetControls.ts:82-140`。

`inspect_client` 另可查看运行问题及指定来源预览，供模型诊断，范围限于客户端记录与允许读取的来源。见 `app/src/extensions/clientInventory.ts:86-158`。

控制请求带关联标识发到 Home 客户端；客户端持久化处理游标与中间回执，随后提交 `client.action.result`。系统房间出口等待同一 run 内与原调用和请求匹配的完成回执，再把它填进这次 MCP 结果。超时或执行前已停止时有明确故障返回，客户端中途退出时保留“效果待确认”的语义。`docs/client.md:369-374` 将回报描述为 Home 回合结束时，当前工具实现则在原调用内等待；模型可拿到结果后继续同一回合。普通显示和交互应与此路径区分：发布工具返回准入回执，帧内状态未在所读的 UI 动作分发链中被记录成模型回执。见 `app/src/shell/useAdmittedClientActions.ts:135-234` 和 `registry/worker_environment_kind/system_room/packages/octopus-system-room-tool-runtime/src/lib.rs:21-103`。

## 验证范围

仓库已有投影、会话隔离和版本失败用例。`app/scripts/test-home-widget-projection.cjs` 覆盖交付来源、不可读记录与原生输出；`app/scripts/test-home-widgets.cjs` 覆盖同版本冲突、重复交付的寿命、隐藏后重挂载与刷新。系统房间的 `tests/tool_process_lifecycle.rs:429` 起覆盖 MCP 制品作用域、发布准入及控制请求的等待交接。

本次为静态调查，未运行上述测试、Electron 或实际模型回合。沙箱对不同平台浏览器行为的约束、复杂脚本负载、媒体资源回收，以及模型供应商如何消费其绑定的制品均未做实测。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 入口 | 路径 |
| --- | --- |
| Home 投递约定和接收模板 | `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/home_outputs.rs` |
| 系统房间的 MCP 查表、校验与发射 | `registry/worker_environment_kind/system_room/packages/octopus-system-room-env/src/client_mcp.rs`（同目录 `artifact_send.rs`） |
| 文档 schema 与投影 | `app/schemas/client_surface_document.schema.json`；`app/electron/projection/clientSurfaces.cjs` |
| 版本选择与 Home 显示规则 | `app/src/client-surfaces/documentRegistry.ts`；`app/src/client-surfaces/homePresentation.ts` |
| 双轨解释、数据与动作桥 | `app/src/client-surfaces/ClientSurfaceRenderer.tsx` |
