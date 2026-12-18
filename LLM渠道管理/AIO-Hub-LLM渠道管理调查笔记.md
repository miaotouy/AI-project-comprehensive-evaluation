# AIO Hub LLM 渠道管理调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面渠道实体、编辑与导入导出、模型元数据、后台配置与 Key 管理、协议路由、工具通道、网络和诊断；移动端仅记录独立配置入口
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

渠道以 Profile 表达，组合协议身份、端点、多 Key、模型目录及网络策略。桌面配置、凭据版本和 Key 健康由应用后台统一管理；业务请求经模型作用域解析渠道与模型，协议核心和传输分层。虚拟渠道另组织候选及故障转移，工具调用还具有独立的消费方声明。依据：`src/types/llm-profiles.ts:LlmProfile`、`src/llm-apis/configuration/configurationRuntime.ts:LlmConfiguration`。

## 完整主链

```text
设置页编辑或导入 Profile
→ 配置所有者校验、分离凭据并写入版本
→ 后台模型作用域读取一致的渠道配置
→ 解析虚拟/物理候选、操作与 Adapter
→ Key 选择和参数/端点构造
→ 后台网络传输 → Provider
→ 统一响应/用量 → Key 健康、调用日志和诊断
```

UI 入口为 `src/views/Settings/llm-service/LlmServiceSettings.vue`，后台执行入口为 `src/llm-apis/execution/modelServices.ts:createScope`。普通业务通过 `src/composables/useLlmRequest.ts` 选择桌面后台或浏览器降级客户端。

## 1. 配置模型与管理表面

Profile 保存稳定 ID、名称、类型、Base URL、多 API Key、模型、自定义端点/Header、专属选项及网络策略。模型保存能力、上下文/输出预算、Tokenizer、元数据绑定和按操作选择的协议路由。Profile 类型包含直接 Provider、兼容服务、聚合服务、虚拟渠道和 VCP；渠道身份与实际线协议可以分开。依据：`src/types/llm-profiles.ts`。

桌面设置支持新增、编辑、复制、启停、删除、排序、模型获取/手工编辑、连接测试、协议探测以及配置导入导出。导出内容和凭据选项由专门对话框与序列化器处理，导入可识别多种服务配置。依据：`src/views/Settings/llm-service/composables/useProfileEditor.ts`、`src/utils/llm-profile-transfer.ts`。

移动端有独立 Profile store 和设置编辑器；桌面后台所有权与版本语义仅覆盖本篇已追踪的桌面路径。入口见 `mobile/src/tools/llm-api/stores/llmProfiles.ts`、`views/LlmSettingsView.vue`。

## 2. 凭据、版本与恢复

配置所有者把普通结构写入 profiles 文件，将 API Key 等敏感内容抽取到混淆凭据文件，并使用共同凭据版本关联。保存先写凭据再原子写结构；读取时核对版本、主/备份与结构一致性，异常会向上传递。并发修改携带预期版本，同内容保存可保持当前版本。依据：`src/llm-apis/configuration/configurationRuntime.ts:read/save`、`src/utils/llm-secret/vault.ts`。

混淆格式能够由本机代码解码，保护目标是减少可读 JSON 中的直接暴露；系统账户权限、文件 ACL、导出和日志仍各有边界。前端设置需要展示和编辑凭据，因此本篇只确认存储组织与后台写入流程。依据：`src/utils/llm-secret/codec.ts`、`src/views/Settings/llm-service/`。

多 Key 管理在应用作用域保存轮询位置、启停、错误次数、熔断与恢复状态，多个窗口共享同一选择所有者。模型调用报告成功/失败；429 与普通错误按健康策略处理。依据：`src/llm-apis/configuration/keyStateRuntime.ts`、`keyManager.ts`。

聊天传入会话标识且没有显式指定 Key 时，后台以物理渠道和会话为一组，优先复用仍可用的 Key。若触发轮换，下一次选择优先尝试其他可用项。绑定表只保留 Key 指纹与轮换标记，进程内最多 512 组，与渠道健康记录分别维护。见 `src/llm-apis/configuration/keyManager.ts:254-286` 和 `src/llm-apis/execution/modelRequestExecutor.ts:163,858-873`。

## 3. 模型目录、元数据与协议

模型可以从服务端拉取、手工创建或由导入配置提供。元数据在创建、刷新或显式应用预设时写入模型，运行时读取已保存能力。编辑器默认只补齐缺项，按住 Shift 再应用才请求覆盖。批量入口同样读取修饰键。见 `src/views/Settings/llm-service/components/ModelEditDialog.vue:338` 与 `packages/model-metadata-core/src/materialization.ts:materializeModelMetadata`。

执行按操作选择 Adapter，聊天、Responses、Embedding、Rerank、媒体和转写可以使用不同协议或端点。共享核心构造/解析 Provider payload，应用执行器负责 Profile、Key、能力过滤、Inspector 和回调。模型自定义参数先合入，再由显式请求值覆盖。依据：`packages/llm-core/src/model-execution-routing.ts`、`src/llm-apis/execution/modelRequestExecutor.ts`。

调用方可以在每次物理请求发出前检查实际接收渠道和模型。检查失败时返回本地拦截错误，执行器将其标为不可重试，并跳过上游 Key 健康处理。角色图片工具利用这个时点重新读取角色，核对发送的图片仍指向原条目与文件。见 `src/llm-apis/execution/modelRequestExecutor.ts:613,858` 和 `src/backend/agents/image-access.ts:86-105`。

虚拟渠道展开物理候选并在适用失败条件下切换；候选需要满足操作、模型能力和工具协议等约束。原生工具执行会核对实际 Adapter 与本轮声明计划，防止切换后使用不匹配的工具历史。依据：`packages/llm-core/src/virtual-channel.ts`、`src/llm-apis/execution/modelServices.ts`。

Responses 适配器遇到视频输入时，会加入客户端执行的视频读取声明。请求体以本轮的本地视频 ID 引用视频，缺少标识时终止构造。协议入口见 `packages/llm-core/src/providers/openai-responses.ts:167-184,865-870`。真实服务端取帧与兼容性尚未实测。

## 4. 工具通道与 VCP

渠道声明工具调用由 AIO 或上游消费，并记录上游协议及 AIO 分布式暴露状态。VCP 类型和显式声明共同参与本轮路由，连接地址启发式属于兼容来源。路由证据与工具定义是否实际注入分别记录。依据：`src/types/llm-profiles.ts:ChannelToolHandling`、`src/shared/chat/channel-tool-handling.ts`。

| 场景 | 渠道对工具链的影响 |
|---|---|
| AIO 消费调用 | 可选择文本或受支持的原生 Adapter |
| VCP 分布式文本 | 需要确认本轮 AIO 方法已向对应节点完整暴露 |
| VCP 混合 | 物理渠道及适用协议允许 AIO 原生与 VCP 文本并行参与 |
| 上游自管 | AIO 使用托管观察契约，由上游持有调用消费与循环 |
| 虚拟渠道 | 成员通道声明与原生协议需满足一致性约束 |

决策与错误提示见 `src/backend/chat/execution/tool-plan.ts:resolveChatToolPlan`，执行及权限见 [Agent 工具笔记](../Agent工具/AIO-Hub-Agent工具调查笔记.md)。

## 5. 网络、探测与重试层级

桌面通用请求归应用后台 Worker，聊天后台直接持有模型作用域。Bun 传输层以 Node 网络服务发起请求，支持代理、取消、流式分段读取及本地输入展开；宿主仍提供部分原生和浏览器端口。当前桌面默认链的实现依据为 `src/background-runtime/worker.ts:createNodeLlmTransport`、`src/background-runtime/host/network/node-transport.ts`。

渠道保留自动、代理和原生策略，以及证书、HTTP 版本等覆盖项。新渠道默认采用自动策略并协商 HTTP 版本；真实连接行为取决于后台传输实现与配置。端口能力见 `src/llm-apis/transports/capabilities.ts`，编辑默认值见 `src/views/Settings/llm-service/composables/useProfileEditor.ts`。

传输策略与代理地址分别解析。后台组装 HTTP 请求时读取应用代理配置，媒体文件下载也接收代理参数。因此排查生成成功但下载失败时，需要区分模型请求和后续下载。见 `src/background-runtime/host/network/node-transport.ts:64-69` 与 `src/background-runtime/media-generation.ts:26-56`。

连接测试与协议探测使用隔离草稿作用域；探测结果由设置页决定如何应用到模型路由和健康状态。聊天自动重试、同渠道 Key 轮换、虚拟候选切换及异步媒体轮询分属不同层级，实际错误按各自策略收口。依据：`src/llm-apis/execution/modelServices.ts:createProbeScope`、`src/views/Settings/llm-service/probe/channel-probe-service.ts`。

## 6. 诊断、取舍与未验证事项

后台渠道任务、统一调用日志与内部 Inspector 捕获提供任务、尝试、实际执行、用量和协议错误信息；聊天实发快照另保留上下文来源及变化。凭据脱敏、正文捕获开关和记录预算分别控制各诊断面的内容。依据：`src/background-runtime/channel-diagnostics.ts`、`src/backend/llm-call-log/`。

统一所有者便于跨窗口共享 Key 和配置事务，虚拟渠道与工具计划则增加路由一致性约束。未运行真实 Provider、Azure、代理/TLS、HTTP 协商、Key 熔断恢复、导入导出或移动端探测；凭据文件 ACL 与日志泄漏面尚未做运行审计。

## 关键源码索引

- `src/llm-apis/configuration/configurationRuntime.ts`：配置及凭据版本。
- `src/llm-apis/configuration/keyStateRuntime.ts`：应用级 Key 状态。
- `src/llm-apis/execution/modelServices.ts`：保存态模型作用域。
- `src/backend/chat/execution/tool-plan.ts`：工具消费方决策。
- `src/background-runtime/host/network/node-transport.ts`：桌面后台传输。
- `src/utils/llm-config-import/`：配置模型与管理表面的补充入口。
- `src/llm-apis/key-health-policy.ts`：凭据、版本与恢复的补充入口。
- `src/llm-apis/execution/modelRequestExecutor.ts`：模型目录、元数据与协议的补充入口。
- `src/backend/chat/execution/single-node-executor.ts`：网络、探测与重试层级的补充入口。
- `src/backend/llm-inspector/`：诊断、取舍与未验证事项的补充入口。
