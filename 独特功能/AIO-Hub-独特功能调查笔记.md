# AIO Hub 独特功能调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：多工具工作流与后台能力组合；已有专类承接媒体、上下文、角色、工具与画布，保留普通人类工具的独立主链及候选边界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AIO Hub 的特色由本地人类工具、可复用资产、上下文工程和受权 Agent 运行时共同组成。用户可以在专用工作台操作文件、翻译、字幕和 Git，也可以让模型调用后台能力。共享 Bun 后台拥有聊天、工具、VCP、角色及部分文档/媒体工作，普通工具 UI 仍保留自身输入和编辑状态。整体结构见 [仓库分布](../仓库分布/AIO-Hub-仓库分布调查笔记.md)。

本篇重点保留跨类目组合及普通工具工作流。媒体、上下文、角色、工具和画布的完整细节分别由专类笔记承接；这些来源的实现事实均为静态主链确认，真实运行效果另列待验证。

## 候选盘点与调查归属

| 能力族 | 证据状态 | 主要归属 |
|---|---|---|
| 媒体工作站与资产回流 | 主链确认 | 媒体创作 |
| 中央资产、调用检查器 | 主链确认 | 本篇跨工具机制 |
| 快捷动作、宏、组合预设 | 主链确认 | 本篇入口与上下文编译 |
| 自由窗口与角色私有素材 | 主链确认 | 界面基础设施、角色 |
| Skill、子 Agent 与任务中心 | 主链确认 | Agent 工具 |
| VCP 监控、分布式与桥接 | 主链确认 | 外部执行体与应用协作 |
| Recall 与 Knowledge | 主链确认 | 检索增强与认知编排 |
| 正则堆叠、Git 工作台 | 主链确认 | 本篇 |
| 网页蒸馏、窗口自动化 | 主链确认 | 本篇 |
| 实时字幕 OCR、长文与批量文件翻译、弹幕播放 | 主链确认 | 本篇 |
| 内容查重 | 主链确认，辅助机制 | 本篇 |
| 移动端完整工具工作流 | 暂缓 | 尚未逐项调查 |
| 媒体信息提取等其余人类工具 | 入口确认 | 需补具体主链 |

状态按当前执行入口记录。工具定义、UI 或介绍材料本身仅能确认入口；普通工具页是否进入 Agent 目录需检查后台注册与角色授权。

## 1. 跨工具资产与调用可观测性

### 中央资产

**用户目标与入口**：把媒体结果、导入文件和角色/聊天资源组织为可继续使用的本地对象。资产管理页、后台生成结果和工具调用均可进入资产服务。

**主链**：字节或文件进入后台资产管理 → 识别类型、哈希和来源 → 按存储策略查重与写文件 → 更新目录索引及衍生信息 → 画廊/聊天/角色再次引用。目录使用资产文件和 JSONL 等索引组织，索引与来源由共享后台拥有。依据：`src/background-runtime/assets/asset-store.ts:AssetStore`、`asset-manager.ts`。

**持续性与边界**：资产身份独立于生成消息，移除来源与删除文件通过资源管理流程处理；磁盘、文件权限及大规模索引性能仍需运行观察。

### 调用检查器

**主链**：后台模型服务记录请求尝试 → 可选内部捕获整理协议帧与响应 → Inspector 页面读取快照；外部代理入口另有宿主适配。内部记录在 Worker 生命周期内存中保留，默认关闭、数量有界，界面关闭后后台记录仍可继续。依据：`src/backend/llm-inspector/service.ts:InternalInspectorService`、`src/background-runtime/channel-diagnostics.ts`。

统一调用日志、渠道任务诊断和聊天实发快照具有不同保存范围；实际 payload、用量、工具历史与来源分别追溯，避免把任一诊断视图视为全量网络事实源。

## 2. 人类工具工作流

### 正则预设堆叠

**用户目标**：命名、复用和按顺序组合多套替换规则，作用于文本或批量文件。

**主链**：管理预设 → 多选并拖动顺序 → 展平已启用规则 → 文本实时预览或文件批处理 → 保存结果/写回剪贴板。预设、激活项和选择组合分别持久化，具体处理由 JS 引擎和宿主文件能力完成。文件重名时通过追加序号保护原文件。依据：`src/tools/regex-applier/core/presets.ts`、`core/engine.ts`。

此工作台服务用户批处理；聊天正则消费预设的请求/显示规则，两者以作用对象区分。当前后台模型目录中的可调用状态需以 `src/backend/services.ts` 为准，旧注册文件方法清单仅属于历史接口证据。

### Git 与 AI 提交信息

**主链**：读取多仓库状态及本地/上游位置 → 选择暂存文件与 diff → 以仓库专属或全局提示词构建请求 → 后台模型流式生成提交草稿 → 用户确认提交/推送 → 重刷仓库状态。草稿、忙碌和取消控制按仓库隔离，切换仓库保留各自现场。依据：`src/tools/git-committer/composables/useGitCommitterRunner.ts`、`useGitCommitterState.ts`。

多仓库全景可批量暂存、取消暂存和推送；模型生成与真实 Git 副作用是分开的用户动作。实际远端网络、冲突与提交质量待运行验证。

本地同步把两个仓库的当前分支作为一对进行比较，先显示双方独有提交和阻断原因。以 Electron 实现为例，确认时重新比较预览，状态一致才从来源仓库取回指定提交并合并到目标。匹配的上游跟踪引用可以单独刷新，刷新失败时会区分提交已同步的情况。见 `src/tools/git-committer/components/LocalSyncDialog.vue:65-108` 和 `electron/git-local-sync.ts:compareLocal/syncLocal`。

### 长文本与批量文件翻译

**主链**：输入及预设 → 分片 → 顺序上下文翻译或受限并发 → 聚合结果 → 历史、复制及继续处理。上下文模式把上一完成片段的原文/译文作为下一片参考，并发模式分别调度片段；错误与中止保留任务状态。依据：`src/tools/translator/composables/useLongTextTranslator.ts`、`useTranslatorEngine.ts`。

文件工作区先检查文件类型、规划输出位置，再逐文件调度。TXT 用顺序分片，Markdown 和 SRT、WebVTT 字幕将待译片段编号，再把译文放回原文位置。见 `src/tools/translator/composables/useTranslatorBatch.ts:90-163` 和 `core/fileTranslation.ts:createFileTranslator`。

保存时若文件名已被占用，发布逻辑会改选名称。写入失败的译文留在内存中等待重存，队列暂停领取新文件，用户可以重试保存而无须重复调用模型。术语表联动和跨进程恢复尚未验证。见 `src/tools/translator/services/batchFiles.ts:saveTranslation` 与 `src/tools/translator/core/fileQueue.ts:35-86`。

### 实时字幕 OCR

**主链**：选择窗口/区域或视频 → 截图/抽帧 → 图像去重 → OCR → 文本相似合并 → 字幕工作台编辑 → 交给聊天或导出。采样、识别和编辑对象分开，OCR 引擎可复用应用级配置。采样与字幕状态入口见 `src/tools/realtime-subtitle-ocr/composables/useScreenMonitor.ts:useScreenMonitor`、`composables/useSubtitleTimelineStore.ts`，原生捕获与文件能力由宿主提供。

目标窗口、OCR 插件/模型与平台权限决定可用范围；采样延迟、真实识别质量及跨宿主捕获尚未实测。

### 窗口自动化

**主链**：编排动作、变量与子流程 → 解析流程和作用域 → 调用窗口/键鼠/OCR 端口 → 跳转或继续 → 返回执行日志和结果。流程可以组合条件和函数调用，形成面向桌面操作的小型执行语言。依据：`src/tools/window-automator/composables/useFlowExecutor.ts:useFlowExecutor`、`composables/stepExecutors.ts`。

执行权限和真实窗口状态来自本机宿主，工具脚本表达与操作系统隔离分别评价。复杂桌面时序与停止效果待运行观察。

### 弹幕与字幕播放器

**主链**：加载视频和 ASS/B 站弹幕 → 统一时间坐标 → 按视频时钟筛选及绘制；外挂字幕独立解析，ASS/SSA 还可交给 JASSUB。另一模式连接外部播放器状态，以透明覆盖层同步窗口和播放时间。依据：`src/tools/danmaku-player/composables/useDanmakuRenderer.ts`、`composables/useExternalPlayer.ts:useExternalPlayer`。

持久配置保存样式、密度和播放器选项，运行时依赖播放器协议、窗口句柄及系统合成。真实外部播放器跟随、字幕字体和渲染效果未验证。

### 内容查重

**主链**：受限遍历 → 尺寸分桶与采样 → 原始/规范化哈希 → 重复组及代表文件 → diff/清理操作。自定义忽略规则已进入遍历器，扫描取消和参数范围也有执行检查。依据：`src-tauri/src/content_deduplicator.rs:collect_files/scan_content_duplicates`。

结果构造路径确认 exact 和 normalized 两种匹配，相似度阈值参与输入验证；本次在结果分组路径未找到 fuzzy 近似匹配分支。其贡献为规范化查重及工程漏斗，语义近似质量超出当前确认范围。

## 3. 后台组合能力

| 工作流 | 已确认主链与下一步 | 详细来源 |
|---|---|---|
| 子 Agent | 委派 → 独立子会话 → 车道执行 → 活动/追加消息/取消 → 父会话回流；后台持有运行 | [Agent 工具](../Agent工具/AIO-Hub-Agent工具调查笔记.md) |
| Skill | 绑定 → 读指令/资源 → 执行公开脚本或受权维护；继承宿主账户权限 | 同上 |
| VCP | 后台连接 → 目录确认 → 双向调用 → 授权/进度/媒体 → 历史与任务 | [外部协作](../外部执行体与应用协作/AIO-Hub-外部执行体与应用协作调查笔记.md) |
| Recall | 集合绑定 → 占位召回或主动查询/读写 → 上下文/工具结果 | [检索](../检索增强与认知编排/AIO-Hub-检索增强与认知编排调查笔记.md) |
| 媒体 | 模型生成或 ComfyUI 工作流 → 任务回执与资产 → 画廊选择、复用或重取 | [媒体创作](../媒体创作/AIO-Hub-媒体创作调查笔记.md) |
| 画布 | 跨轮工作稿或逐步候选 → 预览与整批或逐步审查 → 项目发布和模型继续维护 | [生成式输出](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md) |

### 网页蒸馏

**主链**：URL/配方/身份 → 后台选择 HTTP、隔离浏览器或云端引擎 → 页面捕获 → 共享清洗算法在受管解析进程运行 → 正文及诊断 → 用户编辑或工具回流。配方与 Cookie 由后台保存，取消及退出排空对应资源。依据：`src/backend/web-distillery/execution.ts`、`local.ts`。

隔离页面与纯解析进程有不同权限；云端引擎依赖外部服务，本地浏览器依赖宿主实现。复杂 SPA、反爬、Cookie 加解密和 macOS 路径尚未运行确认。

### 快捷动作与宏

**主链**：保存动作模板 → 在输入区触发 → 后台展开宏和行级处理 → 插入草稿或发送 → 进入标准聊天生成。动作库、角色和用户上下文共同影响展开结果。依据：`src/backend/quick-actions/repository.ts`、`src/backend/chat/input-completion-runtime.ts`。

宏注册包含时间、变量、工具、资产及知识入口，阶段化展开与组合预设属于 [上下文编译](../上下文编译与提示词工程/AIO-Hub-上下文编译与提示词工程调查笔记.md)；自由窗口及角色私有资产分别归 [界面基础设施](../应用界面基础设施/AIO-Hub-应用界面基础设施调查笔记.md) 与 [角色配置](../Agent角色/AIO-Hub-Agent角色配置调查笔记.md)。

## 贡献归并与未验证事项

媒体、画布、角色和工具等已有专类的能力按工作流归并，资产/Tokenizer/调用诊断作为跨工具机制记录。普通人类工具有独立编辑/批处理闭环，其 Agent 接入状态另按后台目录判断；特色贡献数量需要在统一口径下单独计算。

上述当前主链为静态事实。未启动桌面或移动端，未调用远端模型、执行真实文件批处理、Git 操作、OCR、自动化、播放器或插件。真实性能、跨平台行为和内容质量待观察；尚未逐项调查的人类工具及插件分发路径继续按候选保留。

## 关键源码索引

- `src/background-runtime/assets/asset-store.ts`：共享资产。
- `src/backend/llm-inspector/service.ts`：内部调用捕获。
- `src/tools/git-committer/composables/useGitCommitterRunner.ts`：AI 提交工作流。
- `src/backend/web-distillery/execution.ts`、`src/backend/web-distillery/extraction.ts`：蒸馏执行与解析。
- `src-tauri/src/content_deduplicator.rs`：查重与忽略规则。
- `src/background-runtime/media-generation.ts`：跨工具资产与调用可观测性的补充入口。
- `src/tools/regex-applier/RegexApplier.vue`：人类工具工作流的补充入口。
- `src-tauri/src/regex_file_core.rs`：人类工具工作流的补充入口。
- `src/backend/web-distillery/extraction.ts`：后台组合能力的补充入口。
- `src/backend/web-distillery/cookie-profiles.ts`：后台组合能力的补充入口。
- `src/backend/chat/macros.ts`：后台组合能力的补充入口。
