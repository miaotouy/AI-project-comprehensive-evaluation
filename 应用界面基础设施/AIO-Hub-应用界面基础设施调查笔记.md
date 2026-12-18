# AIO Hub 应用界面基础设施调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面应用装配、工具展示注册、弹窗反馈、主题、设置、窗口与宿主能力；扩展可用性和平台实测待验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Vue 与 Element Plus 提供公共界面，工具展示声明负责导航和视图装配，后台负责工具业务与任务。Electron/Tauri 通过统一平台能力层接入窗口、文件、剪贴板和后台运行时；偏好、浮层与窗口布局各有前端状态，已接受业务任务由后台拥有。依据：`src/main.ts`、`src/services/auto-register.ts`。

## 完整主链与状态归属

```text
宿主启动前端并提供平台桥
→ main/App 装配 Pinia、路由、主题与公共反馈
→ 加载工具展示声明与导航目录
→ 用户打开路由/分离窗口
→ 业务界面读取后台状态并提交动作
→ 公共通知、弹窗与任务面板反馈
→ 偏好及布局保存，业务结果由后台持久化
```

启动见 `src/main.ts`、`src/App.vue`；工具加载见 `src/services/auto-register.ts:autoRegisterServices`。

## 1. 界面注册与宿主边界

前端自动扫描工具展示文件，注册视图、导航信息及排序，并刷新后台工具目录。优先工具可先加载，其余视图延后装配；失败通过公共错误处理提供反馈。业务服务初始化在 Bun 后台进行，展示组件卸载与业务任务停止分开管理。依据：`src/services/auto-register.ts`、`src/presentation/tools.ts`。

平台能力层根据 Electron、Tauri 与浏览器环境提供端口或明确能力状态，业务通过统一接口调用。Electron 窗口使用隔离上下文、sandbox 和关闭 Node 集成的配置，宿主 preload 负责暴露受控接口。依据：`src/platform/core/capabilities.ts`、`src/platform/electron/`。

## 2. 布局、缓存和分离窗口

主布局管理已打开工具与 KeepAlive 集合，切换工具保留页面实例，关闭工具移除相应缓存。业务单例和后台任务具有独立所有者，页面停用时保留的状态由各模块决定。依据：`src/views/MainLayout.vue`。

组件分离窗口机制复用业务组件，保存位置与尺寸，窗口同步总线传递共享状态。聊天、画布和独立输入具有各自窗口用途；窗口重开从持久化偏好和后台快照重建状态。依据：`src/composables/useWindowSyncBus.ts`、`src/tools/web-canvas/composables/useCanvasWindowManager.ts`。

首页用工具路径标识固定磁贴，增删、调整宽度与拖动排序写回应用设置。磁贴按容器宽度改变布局，排序时按路径找到原配置。见 `src/stores/tools.ts:259-298` 和 `src/views/Home/HomeTiles.vue:1-35,308-316`。

模块可以将常用操作放入宿主标题栏。根组件提供目标引用，活动模块通过组合函数读取可用宽度，标题栏将槽内按钮排除在拖窗手势之外。见 `src/composables/useTitleBarSlot.ts:16-30` 与 `src/components/TitleBar.vue:417-456,683`。

## 3. 弹窗、菜单与按需面板

Element Plus 与公共组件共同承载 Dialog、Drawer、Popover 和上下文菜单；业务声明可关闭方式和内容。焦点锁、嵌套 Portal、Esc 和读屏等库内部行为本次未逐项核实。

LazyPanelHost 在首次打开时加载面板，合并并发请求；加载显示状态，失败提供重试，销毁后忽略迟到结果。成功实例由业务显隐管理，任务中心及辅助面板可使用同一加载模式。依据：`src/components/common/LazyPanelHost.vue`。

## 4. 通知、错误与任务反馈

公共消息、错误处理器和通知中心分别承载短反馈、可行动错误与可回看的消息。后台任务面板从任务所有者读取进度与待审批状态，用户操作返回相应业务现场。依据：`src/utils/customMessage.ts`、`src/utils/errorHandler.ts`。

UI 瞬时提示与任务终态分开保存。观察连接失败应显示连接问题并保留已有任务身份，任务错误由后台记录，避免依赖某个弹窗实例承载最终状态。具体示例见 `src/tools/llm-chat/services/backendGenerationObserver.ts`。

## 5. 设置、主题与公共内容交互

设置按分组/页面/模块组织，路由查询参数选择页面，旧模块 ID 保留兼容映射。普通表单与填满剩余区域的 workspace 布局分别服务不同设置任务；窄窗口改变导航形式。依据：`src/config/settings.ts`、`src/views/Settings.vue`。

主题、明暗、强调色、字体及外观偏好由设置状态和 CSS 变量消费；公共组件、编辑器和业务表面各自适配。初始化与同步入口见 `src/utils/themeColors.ts`、`src/composables/useThemeAppearance.ts`。

浮层可以比页面背景更不透明。主题计算卡片和容器底色后，取当前透明通道值与浮层下限的较大值，单独生成浮层背景变量。下限未配置时取 0.85，弹窗和提示气泡共用这套颜色。见 `src/composables/useThemeAppearance.ts:452-461` 与 `src/styles/element-plus.css`。

图片预览、附件、拖放与剪贴板通过公共组件/组合函数和平台端口使用。Electron 文件拖放需要区分宿主原生输入与浏览器事件，去重处理在公共入口完成；外链由宿主 opener 交默认浏览器。依据：`src/composables/useFileDrop.ts`、`src/platform/modules/opener.ts`。

## 设计取舍与未验证事项

展示声明与后台服务分离，使工具页面可以按需装配而保持任务独立；多个宿主也增加原生能力和错误反馈的一致性工作。UI 偏好与业务仓储分别保存，跨窗口同步需按对象所有权理解。

本次未运行弹窗/焦点/键盘、主题首屏、分离窗口位置、拖放、系统通知或跨平台字体。动画、全应用无障碍、极端性能及移动端细节属于尚未开展的扩展调查。

## 关键源码索引

- `src/main.ts`、`src/App.vue`：应用装配。
- `src/services/auto-register.ts`：展示加载。
- `src/platform/core/capabilities.ts`：宿主边界。
- `src/components/common/LazyPanelHost.vue`：按需面板。
- `src/config/settings.ts`、`src/views/Settings.vue`：设置框架。
- `src/backend/services.ts`：界面注册与宿主边界的补充入口。
- `electron/main.ts`：界面注册与宿主边界的补充入口。
- `src/components/notification/NotificationCenter.vue`：通知、错误与任务反馈的补充入口。
- `src/services/background-tasks/`：通知、错误与任务反馈的补充入口。
- `src/views/Settings/general/ThemeAppearanceSettings.vue`：设置、主题与公共内容交互的补充入口。
- `src/tools/rich-text-renderer/utils/externalLinks.ts`：设置、主题与公共内容交互的补充入口。
