# AIO Hub 对话请求与上下文调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面生成命令、上下文管道、媒体准备、工具交接、压缩、流式、取消与最终回写；编译规则和检索算法见相邻笔记
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

一次聊天生成是后台接受的独立任务。窗口提交目标会话版本、分支、输入与模式，后台解析保存态角色、构建工具投递计划、调度路径并执行模型循环。上下文、模型流、审批、压缩和持久化具有各自所有者；窗口按游标观察任务，离开页面后后台仍可工作。依据：`src/backend/chat/generation-runtime.ts:ChatGenerationRuntime`、`src/backend/chat/generation-session-runtime.ts`。

## 完整主链

```text
输入组件 → 前端发送协调 → chat.submitGeneration
→ generationCommand 校验 → 会话接受事务与回执
→ 路径排队/合并 → pipeline.createScope
→ 读取角色、渠道、用户档案和上下文设置
→ 编译历史、规则、知识与媒体，检查最终预算
→ single-node-runtime → Provider 请求
→ 有序文本/思考流 → 工具批次、审批和继续生成
→ 最终化、保存会话及任务终态 → 窗口快照/游标重放
```

主要入口：`src/backend/chat/generation-runtime.ts:submit/accept/execute`；协议与输入校验：`src/backend/chat/generation-command.ts`；最终请求执行：`src/backend/chat/single-node-runtime.ts`。

## 1. 接受、调度与执行范围

命令包含发送、回复、续写、重解析等模式。后台验证目标节点、启停状态和可执行角色，读取会话与角色的保存版本，并把任务身份、用户输入、会话变更和操作回执联系起来。等待请求返回与后台接受成功是两个阶段，重复投递可通过操作回执识别。依据：`generation-runtime.ts:accept`、`generation-session-runtime.ts:accept`。

调度按目标路径判断冲突；无冲突分支可并行。同一忙碌路径上的新输入可逐条回复，也可合并为后续一次生成。准备占位与真正开始请求分开处理，失败调度会结算为可观察终态。依据：`src/backend/chat/generation-queue.ts`、`generation-runtime.ts:pump`。

## 2. 上下文输入与处理器

每个执行作用域读取目标角色、Profile、用户档案、管道设置和外部能力端口，形成此次请求使用的配置快照。令牌计算、图片/PDF/OCR、Recall 和附件读取由后台资源作用域提供，并随取消与释放回收。依据：`src/backend/chat/pipeline-runtime.ts:createScope`、`src/background-runtime/context/services.ts`。

基础列表提供 11 个处理器，VCP 模块另行提供上下文处理器和预设来源。后台将它们与扩展合并，再以保存的启用列表过滤、按配置顺序排序。因此实际运行顺序由会话执行时读取的管道决定。见 `src/backend/chat/pipeline/processor-list.ts:getContextProcessorList` 和 `src/backend/chat/pipeline-runtime.ts:217-226`。

| 阶段职责 | 对最终请求的作用 |
|---|---|
| 历史与规则 | 沿目标路径取启用消息，应用摘要遮罩、正则、预设、世界书及变量 |
| 工具计划 | 决定文本说明、原生声明、混合调用或上游自管，并抑制重复工具宏 |
| 外部知识 | Recall 占位符召回；显式 Knowledge 引用先执行授权检索再形成请求材料 |
| 媒体准备 | 读取附件，转换图片/PDF、转写和 OCR，按模型能力整理最终内容 |
| 预算 | 计算文本、媒体和工具声明成本，保留协议完整性并检查装配后容量 |

依据：`src/backend/chat/pipeline/processors/`、`src/backend/chat/execution/tool-plan.ts`。具体规则展开见 [上下文编译笔记](../上下文编译与提示词工程/AIO-Hub-上下文编译与提示词工程调查笔记.md)。

## 3. 请求、重试与流式结果

单节点运行时将编译结果交给后台模型服务，再由渠道解析、Key 管理、Adapter 和传输层构造 Provider 请求。文本、思考、原生工具调用与 Provider 用量采用统一结果契约；原生工具历史还需保留调用 ID、结果和供应商思考状态，以便续轮。依据：`src/backend/chat/single-node-runtime.ts`、`src/llm-apis/execution/modelServices.ts`。

聊天层重试、空回复恢复和渠道故障转移分别组织。工具执行后回复落空，可使用既有工具结果发起补答；空回复诊断区分协议完成、正文、思考和工具结果，避免把上游实际返回的过程段落误判为无结果。依据：`src/backend/chat/execution/tool-reply-recovery.ts`、`empty-response-diagnostics.ts`。

流式消费按稳定内容块 ID 和偏移写入后台日志，再更新会话节点。窗口观察器维护游标及已应用版本，重连后补读；最终事件与会话保存负责完成收口。依据：`src/backend/chat/response-runtime.ts`、`generation-journal.ts`。

视觉工具成功后，执行器按历史来源找回当前任务的截图。具备视觉能力的模型在续轮收到一条用户角色的图片消息，图片顺序与成功回执一致。截图只用于当前执行，持久化作品另走交付路径。见 `src/backend/chat/execution/single-node-executor.ts:468-499` 与 [生成式输出与运行时](../生成式输出与运行时/AIO-Hub-生成式输出与运行时调查笔记.md)。

## 4. 工具循环与消费方

工具投递由本轮渠道、模型能力、角色配置和 VCP 分布式暴露状态共同决定。文本模式使用 VCP 标记；原生模式为四种协议生成声明，并将工具结果作为对应协议历史回注。VCP 上游可以持有解析/循环，AIO 本地执行仅负责被授权的回调方法。依据：`src/backend/chat/execution/tool-plan.ts:resolveChatToolPlan`、`native-tools.ts`。

本地循环由后台编排器驱动，默认最多 20 次工具迭代，默认串行执行。审批、领域授权、取消和工具结果留存在后台任务中，窗口仅提交允许/拒绝动作。详见 [Agent 工具笔记](../Agent工具/AIO-Hub-Agent工具调查笔记.md)，入口为 `src/backend/chat/execution/chat-orchestrator.ts`。

## 5. 压缩与继续生成

手动或阈值压缩由后台接受独立压缩任务；同一会话存在活动压缩时，重复身份返回已有接受结果，其余请求收到忙碌状态。摘要节点记录覆盖范围并遮罩旧历史，原树可回看。依据：`src/backend/chat/compression-runtime.ts:ChatCompressionRuntime`、`execution/context-compressor.ts`。

按比例压缩时，后台以可用输入预算乘以百分比并向下取整，百分比限制在 1 到 100，缺省取 80%。固定阈值缺省为 80,000 Token。摘要优先使用显式绑定，未指定时沿用当前绑定。已选渠道被停用、渠道消失或模型被移除时，摘要准备会报出具体原因并停止。见 `src/shared/chat/context-compression-threshold.ts:7-24` 和 `src/backend/chat/execution/compression-summary.ts:50-64,156-162`。

启用压缩后，本地文本或原生工具计划可提供 `context_compact`，模型提交非空交接正文，且该调用须独占批次。后台保存摘要检查点并重建上下文后继续任务；容量触发的异步摘要则由同一生成所有者管理，提交前复查源节点版本。VCP 托管循环另有请求边界交接。依据：`src/backend/chat/execution/agent-compaction.ts`、`agent-compaction-runtime.ts`。

摘要优先复用实际发送时保留的上下文材料，匹配角色、物理模型绑定和源节点版本；缓存只保留最近四个会话。命中材料仍需按摘要模型和输出预算组装，失效时重建，实际 Provider 缓存命中由服务端用量确认。依据：`src/backend/chat/execution/compression-context-cache.ts:CompressionContextCache`、`compression-summary.ts`。

## 6. 取消、退出与可观测性

停止按目标任务/节点定位，后台取消模型请求、等待中的工具及相关资源，再保存终态和部分结果。窗口观察中断只影响反馈；后台退出和归档恢复则会协调活动所有者，重启后活动生成明确标记中断。依据：`src/backend/chat/generation-session-runtime.ts:cancel`、`src/backend/chat/generation-journal.ts:recover`。

上下文预览也在后台使用同一管道与工具计划；媒体预览显示装配后实际携带的内容，原生声明另行计入预算。实际请求通过快照记录器保留有限来源映射和变换；本地估算、Provider 用量、缓存使用与性能统计分别呈现。依据：`src/backend/chat/context-runtime.ts:ChatContextRuntime`、`execution/request-snapshot-recorder.ts`。

执行器在组装前自动申请记录批次，成功后跟踪各阶段来源，在请求发送时捕获实际内容，响应后补充用量并提交。列表先读取尝试摘要，选择某次尝试才按 ID 加载详情。这样可以逐次区分工具续轮、重试和前缀变化。见 `src/backend/chat/execution/single-node-executor.ts:242-250,894-911,1263-1335` 与 `src/tools/llm-chat/services/requestSnapshots.ts:53-70`。

## 设计取舍与未验证事项

后台所有权使生成独立于具体窗口，同时要求版本化命令、任务日志和游标恢复。预览与发送共用构建器，但两次调用的配置、附件与外部查询时点可不同；实际快照用于追溯已发送内容。

未运行真实模型、附件准备、并行分支、VCP 托管交接、压缩竞态或退出恢复。各平台网络、视觉与性能表现需在目标宿主观察；移动端执行链超出本篇范围。

## 关键源码索引

- `src/backend/chat/generation-runtime.ts`：接受与调度。
- `src/backend/chat/pipeline-runtime.ts`：上下文执行作用域。
- `src/backend/chat/single-node-runtime.ts`：模型、流式与压缩交接。
- `src/backend/chat/execution/chat-orchestrator.ts`：本地工具循环。
- `src/backend/chat/generation-session-runtime.ts`：保存、取消与任务所有权。
- `src/backend/chat/knowledge-reference.ts`：上下文输入与处理器的补充入口。
- `packages/llm-core/src/`：请求、重试与流式结果的补充入口。
- `src/backend/chat/execution/single-node-executor.ts`：请求、重试与流式结果的补充入口。
- `src/tools/llm-chat/services/backendGenerationObserver.ts`：请求、重试与流式结果的补充入口。
- `src/backend/chat/vcp-stream-handoff.ts`：压缩与继续生成的补充入口。
- `src/backend/chat/token-runtime.ts`：取消、退出与可观测性的补充入口。
