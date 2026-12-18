# AIO Hub 上下文编译与提示词工程调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面角色预设、组合编译、宏、锚点、世界书、正则、变量、缓存优化和实发快照；界面编辑与检索算法由相邻类目承接
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

编译规则来自角色、全局设置、用户档案和外部资源。共享预设核心负责组合结构，后台管道负责在目标历史上应用规则、展开宏、放置锚点及格式化；显示正则由消息组件消费。工具投递计划参与预设条件和宏抑制，文本说明与原生声明分别计入模型输入。依据：`packages/agent-preset-core/src/`、`src/backend/chat/pipeline-runtime.ts`。

## 完整编译主链

```text
读取保存态角色、用户档案、管道及规则
→ 选取目标分支的有效历史与摘要
→ 请求正则、组合预设与宏展开
→ 世界书/Recall/变量和动态锚点装配
→ 格式化、媒体准备、预算检查
→ Provider 消息和原生工具声明
→ 来源映射与实发快照
```

基础管道提供 11 个处理器，VCP 模块再提供上下文处理器与预设来源。后台合并模块和插件后，统一应用启停与顺序设置。见 `src/backend/chat/module-contributions.ts:createChatModuleContributions` 和 `src/backend/chat/pipeline-runtime.ts:217-226`。

## 1. 规则对象、权威源与作用域

| 对象 | 所有者及选择条件 |
|---|---|
| 预设消息与组合体 | 角色仓储；启停、片段/组选择和工具条件 |
| 正则预设 | 全局、角色与用户配置；请求/显示阶段、角色、深度和顺序 |
| 世界书 | 后台世界书仓储；角色绑定、关键词/概率等激活规则 |
| Recall 占位符 | 角色集合绑定与占位符参数；结果进入当次请求 |
| 变量与宏 | 后台上下文作用域；历史变量、日期时间、角色和外部能力 |

角色导入导出保存组合能力与资源引用，规则持久化见 `src/backend/agents/repository.ts`、`exports.ts`。

世界书由独立仓储保存，再由请求管道选择与注入，入口见 `src/backend/worldbooks/repository.ts`。

组合预设可表达文本片段、复选/单选组与消息组，核心先校验结构再生成消息贡献。单选冲突、无效组合等错误会阻止该次编译；稳定贡献标识供来源追踪和编辑定位。依据：`packages/agent-preset-core/src/index.ts`。

## 2. 选择、排序与工具条件

请求正则先收集已启用且适用于请求阶段的规则，再按预设优先级及规则顺序排序，最后按消息角色与深度筛选。规则逐项失败会记录诊断并继续，避免单条无效表达式破坏其余规则。依据：`src/backend/chat/pipeline/processors/regex-processor.ts:resolveRawRules`。

预设可锚定历史占位、用户档案和最近用户/助手/消息，也支持深度与周期位置。注入会保护工具交换区间，避免把指令插在调用与结果之间；目标不存在时跳过并保留诊断。依据：`packages/agent-preset-core/src/injection-anchors.ts`、`src/backend/chat/pipeline/processors/injection-assembler.ts`。

整条预设可以按模型或渠道匹配结果切换系统与用户身份。来源必须允许这两种角色，切换后还会按目标角色重建模板。若模块缺失或模板校验失败，本次装配停用该条并留下诊断。见 `src/backend/chat/pipeline/processors/injection-assembler.ts:398-432`。

本轮系统指令在装配时保留独立边界，执行器只给实际为系统身份的消息传递 `turnScopedSystem`。以 Responses 默认路径为例，适配器识别 GPT-6.2 及同系列更高小版本，将带标记的系统指令依次合入顶层 instructions，普通系统消息保留在输入序列。显式要求全部留在输入时则跳过提取。见 `src/backend/chat/execution/single-node-executor.ts:523-524` 和 `packages/llm-core/src/providers/openai-responses.ts:88-125`。

工具条件直接消费本轮投递计划：可用 AIO 工具、含文本工具、仅文本、仅原生分别形成选择条件。原生/混合模式抑制文本工具定义，禁用/上游自管模式抑制相关工具宏，从而使预设内容与实际目录一致。依据：`src/shared/chat/tool-delivery.ts:matchesPresetToolCondition/suppressedToolMacros`。

## 3. 宏、外部注入与缓存

宏引擎在后台作用域读取角色、用户档案、日期时间、工具目录、私有资产和外部占位结果。日期显示可按角色虚拟时间与冻结窗口处理；这仅改变宏输出的时间值，历史时间戳与系统时钟仍由各自数据源负责。依据：`src/backend/chat/macros.ts`、`src/backend/chat/macro-engine/macros/datetime.ts`。

路径宏分别解析会话目录和共享目录。`sessionWorkspace` 在缺少会话标识时展开为空串，`globalWorkspace` 使用共享位置。宏提供路径文本，文件读取权限由执行端检查。见 `src/backend/chat/macro-engine/macros/system.ts:57-79`。

上下文缓存优化把稳定指令、工具说明和动态资料分开安放，减少固定前缀被当回合内容打断。世界书、Recall 和资源内容按资料身份消费；指令和授权仍由预设、系统及执行层承担。依据：`src/backend/chat/context-utils/runtime-context.ts`、`pipeline/processors/recall-processor.ts`。

摘要缓存保存真实请求材料，复用前匹配角色、物理模型绑定和源节点版本，最多保留最近四个会话。它服务摘要组装；Provider 的实际缓存命中及计费仍读取服务端 usage。依据：`src/backend/chat/execution/compression-context-cache.ts`、`compression-summary.ts`。

## 4. 消息生命周期与显示投影

摘要节点保存交接正文与被覆盖范围，后续历史加载按启用摘要应用遮罩，原消息继续存在。模型主动整理上下文通过独占批次的交接工具进入同一检查点体系，后台继续任务。依据：`src/backend/chat/execution/context-compressor.ts`、`agent-compaction.ts`。

变量处理器可在历史推演中更新节点元数据，因而规则消费需要区分“请求材料变化”和“权威消息变化”。显示正则则在 MessageContent 的显示投影上工作，正文及请求构建由各自路径处理。依据：`src/backend/chat/pipeline/processors/variable-processor.ts`、`src/tools/llm-chat/components/message/MessageContent.vue`。

## 5. 预览、原生声明与实发证据

上下文预览在后台重跑相同编译系统，可加入待发送输入，并返回媒体投影、来源及预算明细。预览读取当时配置和外部资源，历史实发则以记录器捕获的请求材料为依据。原生工具声明与文本工具说明分别展示，工具方法成本可按工具汇总。依据：`src/backend/chat/context-runtime.ts`、`src/backend/chat/context-utils/tool-preview-counts.ts`。

实发记录关联请求、尝试、来源消息、处理器变化和最终 Provider 输入，用量保留本地估计与服务端报告。记录有大小及数量预算，超限逐级缩减；捕获与持久化由后台管理，记录与限制见 `src/backend/chat/execution/request-snapshot-recorder.ts`、`src/shared/chat/request-snapshot-limits.ts`。

## 设计取舍与未验证事项

规则对象和编译执行分离，使 UI 编辑、导入包和后台生成共用同一规则语义；请求投影、消息写回和显示变换也因此需要分别追踪。缓存优化只改变材料排列与复用，命中率和质量需通过真实请求观察。

未运行组合预设往返、复杂世界书命中、多分支变量回放、原生工具条件切换、媒体预览或真实 Provider 缓存实验。移动端具体接线与显示交互超出本篇范围。

## 关键源码索引

- `packages/agent-preset-core/src/index.ts`、`packages/agent-preset-core/src/injection-anchors.ts`：结构与锚点。
- `src/backend/chat/pipeline/processors/injection-assembler.ts`：请求装配。
- `src/shared/chat/tool-delivery.ts`：工具条件与宏抑制。
- `src/backend/chat/execution/compression-context-cache.ts`：摘要材料复用。
- `src/backend/chat/context-runtime.ts`：预览与成本投影。
- `src/backend/chat/pipeline/processors/injection-assembler.ts`：宏、外部注入与缓存的补充入口。
- `src/backend/chat/execution/compression-checkpoint.ts`：消息生命周期与显示投影的补充入口。
