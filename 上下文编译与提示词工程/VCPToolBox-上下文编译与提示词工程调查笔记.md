# VCPToolBox 上下文编译与提示词工程调查笔记

> 调查对象：`https://github.com/lioensky/VCPToolBox`
>
> 调查更新日期：2026-12-15
>
> 代码快照：`3f98d0af9223bd9e72b5a92eef3afbf8f658dabb`（分支：`main`）
>
> 调查方式：核对模型参数传入、托盘配置、预处理顺序和日记注入，结合仓库现有托盘测试
>
> 调查范围：托盘、预处理顺序和日记声明按本页快照，其他变量、预设与角色拆分沿用 018cd7fa 的静态证据
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

VCPToolBox 的上下文编译发生在单次 HTTP 请求内。客户端提交的消息先经过上下文裁剪、VCPTavern 预设注入、权限受限的占位符展开和按序插件预处理，随后经检测器与角色拆分，才成为首次上游请求的 messages；处理后的数组也会写回本次请求体（`modules/chatCompletionHandler.js:809-1148`）。

- 已确认的规则对象包括 VCPTavern 预设触发器、系统消息中的 Agent/Toolbox 与其他动态占位符、以及插件注册的 messagePreprocessors；原笔记未确认它们的通用持久化 schema、版本、启停字段或导入导出语义。
- 选择边界并不统一：VCPTavern 触发器只从 system 消息发现；Agent/Toolbox 只可由 system 或特定系统前缀 user 消息展开；RAG、时间线和折叠器也各自限定可信载体与触发器。不能将任意消息中的同名文本视为可执行规则。
- 已确认的初始请求顺序是：裁剪与若干顶层标记消费，VCPTavern 注入，逐条变量解析，多模态和其他插件预处理，检测器及 Role Divider，最后构造上游 body。插件排序由保存的优先顺序加上未列项的名称排序决定。
- 请求层、模型循环消息层与客户端显示层各自承载不同内容。预处理后的数组进入首次上游请求；工具循环维护独立消息数组；推理字段包装和 VCP 工具信息仅改变客户端 SSE/JSON 或响应内容，不会成为模型下一轮上下文。
- 可解释表面以首次 fetch 前的内存快照和可选 ChatLog 为主。前者只覆盖首次请求，后者默认关闭；原笔记未确认规则命中列表、变量展开差异或编辑器预览是否存在。
- SAR 模型规则现支持正向匹配与排除匹配；Detector/SuperDetector 也从纯字符串替换扩展为可选 `/pattern/flags` 正则。两者仍处于变量展开后的消息编译阶段，不产生新的规则执行器或跨请求状态（`modules/sarPromptManager.js:112-128`、`modules/messageProcessor.js:608-642`）。

## 系统边界与规则编译主链

本专题将可编辑或配置驱动、且会改变消息数组、上游输入或客户端消息投影的预设、占位符和预处理器视为规则编译对象。外部客户端持有会话导航和提交历史；OneRing 另可按 Agent 持久化消息及回合状态，其写入与恢复边界见[会话与消息管理](../会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md)。

```text
客户端 messages
  -> 字符数裁剪与顶层标记消费
  -> VCPTavern 预设注入
  -> 逐条变量、Agent/Toolbox 及动态占位符展开
  -> 多模态处理器与已排序的插件 messagePreprocessors
  -> Detector/SuperDetector 与 Role Divider
  -> processedMessages 写入 originalBody.messages
  -> 首次上游请求和 finalContextStore 快照
  -> 如触发 VCP 工具循环：独立循环 messages 追加 assistant 正文和工具 payload
  -> SSE/JSON 的推理包装与 VCP 信息投影
```

该主链的已确认入口是 `ChatCompletionHandler.handle()`；最终首次请求使用处理后的 `originalBody.messages` 构造，工具递归则以独立循环数组重新请求（`modules/chatCompletionHandler.js:644-1148`；`modules/handlers/streamHandler.js:429-709`）。

## 1. 规则对象、权威源与作用域

VCPTavern 通过 system 消息中的 `{{VCPTavern::Preset...}}` 触发预设。触发器仅从 system 消息查找，处理时会删除触发器本身及其他消息里残留的同名触发器；预设可按 embed、relative、depth 三种方式把文本或新消息对象并入数组（`Plugin/VCPTavern/VCPTavern.js:239-250,291-310,419-580`）。原笔记确认预设声明可限制允许展开的运行时占位符，且仅标为伪系统消息的文本可以展开；嵌套消息对象会递归处理（`Plugin/VCPTavern/VCPTavern.js:155-242,397-640`）。

通用变量处理按单条消息进行。Agent 与 Toolbox 只允许在 system，或以 `[系统提示:]`、`[系统邀请指令:]` 开头的 user 消息中展开；一次请求至多展开一个 Agent，重名 Toolbox 至多展开一次。时间、环境、SAR、日记/知识库、动态工具及插件描述等属于同一后续占位符处理阶段（`modules/messageProcessor.js:153-248,601-871`）。

SAR 规则的模型条件共有四种：精确匹配、子串匹配，以及二者对应的排除模式。排除模式在模型未命中名单时注入内容；模型列表为空时四种模式均不命中。管理页与后端使用同一组字面量，保存后的配置由文件 watcher 重新加载（`modules/sarPromptManager.js:92-128`、`AdminPanel-Vue/src/views/SarPromptEditor.vue:92-168`）。

原笔记还确认三种以系统或可信系统载体为边界的插件规则：RAGDiaryPlugin 处理 system 或系统前缀 user 中的日记本/知识库占位符；VCPTimeLine 只采用首个可信载体中的一次时间线声明；ContextFoldingV2 需要 system 中的激活占位符。这些规则直接改写本次消息数组，而不是维护独立会话历史（相关实现见 `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:1135-1419`、`Plugin/VCPTimeLine/VCPTimeLine.js:372-416`、`Plugin/ContextFoldingV2/ContextFoldingV2.js:164-290`）。

规则对象的保存位置、schema、版本字段、启停状态以及导入导出语义，原笔记没有已确认事实。占位符出现在消息文本中只说明该文本带有标记；是否命中或展开取决于它所在的载体以及后续插件处理阶段。

### 记忆思维托盘：先搬运，再由后续插件消费

MemoryThinkingTray 只从 system 消息提取完整的记忆思维区，合并后加系统提示前缀。请求处理器把模型名传入插件，插件按模型名做忽略大小写的子串匹配，使用首条角色和深度都有效的规则。见 `modules/chatCompletionHandler.js:1114,1250-1253` 和 `Plugin/MemoryThinkingTray/MemoryThinkingTray.js:112-144`。

| 随仓配置下的条件 | 合并消息角色 | 从末尾计算的深度 |
|---|---|---|
| 模型名包含 `gpt-6` | system | 2 |
| 缺少模型名、规则解析失败或无匹配 | user | 3 |

默认值见 `Plugin/MemoryThinkingTray/plugin-manifest.json:17-31`。部署可覆盖角色、深度与模型规则。深度为零时追加到末尾，深度过大时止于连续系统前缀之后。落点若在工具结果序列内，会前移到该序列之前。

若任一托盘区解析失败，整批保留原消息。搬运成功时复制数组附带的请求元数据，可选缓存断点默认关闭。日记与时间线插件在搬运后识别各自的声明。见 `Plugin/MemoryThinkingTray/MemoryThinkingTray.js:148-178`。

OneRing 主流程未触发时保留原数组，避免无故删去托盘产生的伪系统 user 块；但独立 OneRingMemo 收尾仍可消费自己的占位符（`Plugin/OneRing/OneRing.js:955-998`）。

## 2. 选择条件、优先级与编译顺序

初始请求的固定阶段顺序如下：

1. 若提交 `contextTokenLimit`，先按字符数估算裁剪消息；system、系统提示前缀 user 与最后两条消息受到保留规则保护。
2. 消费连续顶层 system 中的 `[[VCPToolUse=Forbidden]]`，并识别 TransBase64 标记以决定后续多模态处理。
3. 执行 VCPTavern 注入；若请求使用语义路由模型，再从注入后的消息选择真实后端模型并应用相关设置。
4. 深拷贝各消息，执行变量及可授权对象展开。
5. VCPTavern 已优先执行，其余阶段按保存顺序遍历，捕获在静态文本注入之前，托盘在记忆检索之前。多模态处理器只在媒体条件满足时运行，位置固定在静态文本注入之后、记忆托盘之前。完整顺序见下方流程。
6. 清理或还原 TransBase64+，运行 Detector/SuperDetector，最后按开关运行 Role Divider。Detector 字段若采用 `/pattern/flags` 形式则按正则替换；正则无效时记录警告并退回普通字符串替换，替换文本允许为空（`modules/messageProcessor.js:608-642`）。

```text
VCPTavern → CapturePreprocessor → 静态插件占位符注入
  → 选定多模态处理器 → MemoryThinkingTray → RAGDiaryPlugin
  → VCPTimeLine → ChromeBridge → OpenHerPersona → OneRing → ContextFoldingV2
```

顺序见 `preprocessor_order.json:1-13`，实际调度见 `modules/chatCompletionHandler.js:1222-1253`。预设插入的内容可以继续参与变量解析和插件处理。初始裁剪与最终出站预算的关系见[对话请求与上下文](../对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md)。

插件管理器优先使用保存的顺序，实际参与的插件还取决于部署加载情况。

各插件自己的命中条件进一步限制其效果。RAGDiaryPlugin 无占位符时会提前返回；VCPTimeLine 仅接受一次声明并清空其他同名占位符；ContextFoldingV2 按 assistant 历史块深度、向量相似度、已有摘要和阈值决定是否用摘要替换内容。OneRing 则把触发器改成系统通知，并可追加上下文或时间标记、在数组附加元数据（`Plugin/OneRing/OneRing.js:929-950`）。

## 3. 请求层编译与模型可见结果

Role Divider 是请求层最后的已确认结构化变换之一：它可识别角色分隔标签并拆出新消息，同时保护工具请求和 DailyNote 标记块不被拆开。处理结束后，`processedMessages` 赋回 `originalBody.messages`，首次上游 body 从该对象复制构造，因而此时的预设注入、占位符替换、检索文本、折叠结果和角色拆分都属于模型可见输入（`modules/roleDivider.js:11-27,101-121,383-399`；`modules/chatCompletionHandler.js:1098-1148`）。

日记插件接收搬运后的声明，以最近真实用户消息和助手回复形成查询。RiverMemo 的结果与元思考文本分别替换对应声明，冷库门控查询无结果时填空。后续折叠插件还可以用已有摘要替换满足条件的助手历史。详见[检索增强与认知编排](../检索增强与认知编排/VCPToolBox-检索增强与认知编排调查笔记.md)。

本快照的折叠与裁剪多了一层可选判断。工具描述折叠在 embedding 出候选后可由 JEV 做第二阶段筛选，原则是先保证不漏、再削减过滥，只移除候选、不新增（`modules/messageProcessor.js:642`）；上下文裁剪则在请求带 token 上限时，由 JEV 给每条可删消息打“对继续当前任务是否还有用”的概率，按概率升序删除，块与块之间并发请求，候选过多时直接退回位置规则（`modules/contextManager.js:143-163`）。两者都默认关闭，且 Key 缺失、超时或返回异常时一律保留原结果。

这类判断只改变哪些内容进入本次请求，不改变消息的角色、顺序契约与持久化边界；它们属于请求层改写，与会话存储无关。

依据：[messageProcessor.js:36,642](../../VCPToolBox/modules/messageProcessor.js)、[contextManager.js:143-163](../../VCPToolBox/modules/contextManager.js)、[jevScorer.js:7](../../VCPToolBox/modules/jevScorer.js)。

首次 fetch 前，处理后的请求会写入 `finalContextStore`，最多保留五组并附带 token 统计摘要。这是调试快照，而非会话事实源，也不包含之后的 VCP 工具递归回合（`modules/finalContextStore.js:10-19,40-133,288-301`）。

## 4. 消息生命周期变换与交接

初始编译的结果只在本次请求内写回请求 body，不会由服务端持久化为会话消息。首次模型响应后，流式与非流式处理器都创建独立的循环上下文：将 assistant 正文追加到该数组，执行 VCP 工具后再追加带 `<!-- VCP_TOOL_PAYLOAD -->` 的 user 工具结果，并以这份数组再次 POST。此后模型读取的是循环数组，不是客户端的原始会话或首次快照（`modules/handlers/streamHandler.js:68,429-439,580-688`；`modules/handlers/nonStreamHandler.js:306,422-444,507-518`）。

工具循环内的 assistant 正文可再次经过启用的 Role Divider 分支。`RAGMemoRefresh` 开启时，追加工具 payload 前还会刷新历史中的 RAG 块，但查询使用最近真实 user，明确跳过工具 payload 和系统前缀 user。该机制是递归请求前的消息更新，不构成跨请求写回（`modules/chatCompletionHandler.js:531-625`）。

原笔记确认流式与非流式完成时都只构造响应内容；非流式会把面向客户端的会话文本写到内存响应 body。结合已读聊天入口，本次未找到服务端把规则编译结果、模型输出或工具循环消息写入会话存储的路径。

## 5. 显示层投影与消息渲染器交接

推理字段与模型正文分流。工具循环和 OneRing 只读取模型 `message.content`；推理字段单独保存，不会混入工具解析或后续模型上下文。只有当模型匹配推理转正文配置时，响应适配器才在发给客户端的 SSE/JSON 中将推理内容包为 `<think>` 或 `<thinking>`；内部循环仍使用原始正文（`modules/reasoningContentAdapter.js:41-49,128-138`；`modules/handlers/streamHandler.js:158-218`）。

VCP 工具结果汇总、成功或失败摘要同样只写入客户端输出。模型下一轮接收的是独立的 `VCP_TOOL_PAYLOAD`，而不是 `vcpInfoHandler.streamVcpInfo()` 生成的显示文本；关闭 `SHOW_VCP_OUTPUT` 时，`mark_history` 仍可强制显示单次调用（`modules/vcpInfoHandler.js:96-153`；`modules/handlers/streamHandler.js:594-663`）。

因此，推理包装与 VCP 信息属于已确认的显示层投影；权威请求消息与模型递归历史由单独保存的推理字段和 `VCP_TOOL_PAYLOAD` 承载。原笔记未覆盖客户端 Markdown、DOM 渲染或这些投影在具体前端的展示实现。

## 6. 调试、预览与可解释性

`finalContextStore` 提供首次上游请求前的有限内存快照及 token 统计，最多五组；它能用于查看初始编译后的请求，但不能代表工具递归中的后续消息。启用 `CHAT_LOG_ENABLED` 后，ChatLog 会异步写入初始请求以及每轮 request、toolCalls、response；该日志默认关闭，也不构成会话持久化（`server.js:371,478-499`；流式记录点见 `modules/handlers/streamHandler.js:413-738`）。

原笔记没有确认可展示规则命中、变量逐项展开、预设差异、编辑器预览或完整最终递归消息数组的专门调试界面。上述快照和日志是否在运行时完整反映异步插件及所有组合，仍需运行验证。

管理面已能编辑 SAR 的四种模型匹配模式，但页面只展示配置语义，不计算或展示某次请求的实际命中 trace；它不能替代最终请求快照（`AdminPanel-Vue/src/views/SarPromptEditor.vue:92-168`）。

## 7. 失败、更新与已确认边界

本次已确认的编译收口主要是按条件跳过或清理：RAGDiaryPlugin 在无占位符时早退，VCPTimeLine 清空多余同名占位符，ContextFoldingV2 从最终 system 文本移除激活开关；Role Divider 保护工具和 DailyNote 块以避免拆分。VCPTavern 的残留触发器也会被删除。这些是具体处理路径，不能推出所有规则解析、变量缺失、脚本异常或循环替换都有统一错误模型。

关于规则更新，本次唯一已确认事实是多模态纯文本 tag 列表来自热加载的 `multiModalConfigStore`，它会影响自动强制翻译判定（`modules/chatCompletionHandler.js:676-687,949-970`）。预设、插件配置和其他规则对象更新后何时生效，以及版本迁移和导入导出行为，原笔记未覆盖。

## 8. 未验证事项

- 未运行真实上游模型，未取得各插件组合、VCPTavern 作用点和嵌套消息展开后的最终 messages 快照。
- 未验证实际预设命中、允许名单、深度与 relative 插入相互作用，以及异步折叠结果何时进入请求。
- 未确认规则对象的存储位置、schema、版本、启停状态、导入导出和编辑器交互。
- 未确认安装环境中未列入 `preprocessor_order.json` 的插件集合及其实际完整排序。
- 未运行验证推理包装、工具信息投影、ChatLog 与 `finalContextStore` 在流式、中断和上游错误情形下的可见内容。

## 9. 关键源码索引

- `modules/chatCompletionHandler.js:644-1148`：初始请求的裁剪、预设、变量、预处理器、检测与最终请求构造主链。
- `modules/messageProcessor.js:153-248,575-599,601-871`：Agent/Toolbox 权限边界、检测器和其他占位符展开。
- `Plugin/VCPTavern/VCPTavern.js:155-242,239-250,291-310,314-640`：预设触发、时间变量、允许展开边界和注入方式。
- `Plugin.js:881-904` 与 `preprocessor_order.json`：预处理器排序。
- `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js:1135-1419`、`Plugin/VCPTimeLine/VCPTimeLine.js:372-416`、`Plugin/ContextFoldingV2/ContextFoldingV2.js:164-290`、`Plugin/OneRing/OneRing.js:929-950`：插件选择条件及消息数组变换。
- `modules/roleDivider.js:11-27,101-121,383-399`：角色拆分及受保护文本块。
- `modules/handlers/streamHandler.js`、`modules/handlers/nonStreamHandler.js`：工具递归消息与客户端输出的分流。
- `modules/reasoningContentAdapter.js`、`modules/vcpInfoHandler.js`：推理和工具信息的显示层投影。
- `modules/finalContextStore.js`、`server.js:371,478-499`：首次请求快照与可选 ChatLog。
