# DeepSeek-Harness LLM 渠道管理调查笔记

> 调查对象：`https://github.com/deepseek-ai/deepseek-harness`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`（分支：`master`）
>
> 调查方式：按新旧快照差异复核基座装配、渠道注册、凭据与授权服务、模型目录、Web Models 操作，以及请求与重试插件的交接；未调用真实 Provider
>
> 调查范围：渠道配置与绑定、模型目录、协议、认证、运行时路由、失败处理和管理入口；ACP、SDK 外部执行体另记
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

LLM 服务按 Provider route 注册适配器。基座同时装配 DeepSeek 官方 API Key 路线、DeepSeek 账号路线和 pi-ai 适配器；前两条共享 DeepSeek 请求实现，pi-ai 按用户设置或部署插件行提供其他路线。当前 pi-ai 依赖为 1.8.0（npm 范围 `^1.8.0`，工作区有同版本 patch）。构建配置、用户渠道和秘密凭据分别持有，运行时选定路线后，适配器依据该路线解析模型与认证。见 `packages/bundle/base/cordis.patch.yml:117-140,570-579`、`packages/llm/llm-pi-ai/package.json` 与 `pnpm-workspace.yaml:patchedDependencies`。

横向比较时重点区分三件事：部署方可用独立插件行供给路线；pi-ai 已接入支持的目录原生登录，账号授权与手填 Key 走各自入口；pi-ai 错误现在可用线上返回的状态、请求 ID 和退避提示，不再只靠错误文本。

## 注册和配置生命周期

一条路线由 Provider 键寻址，模型选择再附着模型 ID 与推理等级。DeepSeek 官方与账号路线借共用库装配各自连接、模型列表和认证：前者基于 Key 引用，后者通过 DeepSeek 授权服务解析账号会话，且对目的端点有条件。两者在 LLM 目录里分开，传输能力与附件代码可复用。见 `packages/llm/llm-deepseek-api-key/src/index.ts:34-121` 和 `packages/llm/llm-deepseek-account/src/index.ts:27-120`。

pi-ai 路线可以放在适配行自己的 `providers` 字典，也可以通过独立 `llm-pi-ai/provider` 部署行注册。独立行可来自部署 patch 或 bundle；其 schema 在配置提交时校验路线，配置变化时替换注册。冲突按照行在装配树中的先后处理：适配行之前的路线、适配行自己的字典、之后的路线依次覆盖。同名路线的生效配置和设置定位一并切换；最后一条路线撤出后，适配器可保留挂载并退出请求路由。见 `packages/llm/llm-pi-ai/src/provider-row.ts:40-53`、同目录 `registry.ts:107-122` 与 `index.ts:369-395`。

| 入口 | 操作范围与生效层 |
| --- | --- |
| Profile / 部署配置 | 用户设置或 Loader 行预置 Provider、模型、端点与凭据引用；独立路线可随 bundle 或 patch 装配 |
| Web / 桌面 Models | 查看目录，编辑 DeepSeek 模型配置或添加目录、自定义路线；处理模型 ID、能力、推理等级与重试选项，可删除用户路线、探测候选并采用 |
| CLI / headless | 读取 profile、配置与环境；设定运行模型，与图形渠道编辑器分开 |
| TUI | 本次在 CLI 模式及 bundle 入口中未找到对应的渠道管理界面 |

Web Models UI 将配置、凭据状态与 LLM 目录合并展示。保存时经 Remote 写该路线对应的设置 namespace，并带预期 revision；版本冲突提示重新读取。Key 写入经凭据接口，和路线配置保存分开。探测接口返回可供采用的候选，和正式生成请求分开。凭据与配置变化使客户端重新读快照。见 `packages/client/ui-settings-models/src/client/operations.ts:76-97`、同目录 `ModelsSection.tsx` 与 `store.ts`。

## 认证、目录与协议选择

基座使用文件型凭据服务，默认路径为 `$DSH_HOME/.credentials.yaml`。手填 Key 优先读托管文件，其次查进程环境、启动目录和 Harness Home 的 dotenv 层；授权记录另存于同一文档的记录区。写入在跨进程锁下更新目标键，Web 读取配置与掩码状态。见 `packages/credentials/credentials-local/src/index.ts:1-34,167-228`。

- **DeepSeek API Key**：模型设置存 Key 引用，Host 通过授权服务解析托管 Key 或环境；账号路线通过账号授权服务给出请求认证。界面读认证状态，正式流所需 Header 由 Host 组装。
- **pi-ai 手配路线**：可使用凭据引用、手配端点、模型列表和协议字段。原生目录路线可沿 Provider 自带的发现或认证流程，明确配置的端点、Header 与凭据受路线范围约束。
- **pi-ai 原生登录**：挂载授权服务时，适配器为受支持的目录 Provider 注册 API Key 和/或 OAuth 流程，将提示和通知翻译为通用授权交互。返回的凭据以及后续 OAuth 刷新写入共享凭据记录；流程注册先于路线启用。可用方式逐 Provider 决定，例如当前 `openai` 条目排除依赖应用安装 ID 的 OAuth 方式。见 `packages/llm/llm-pi-ai/src/login.ts:24-47,131-172`、同目录 `auth.ts:139-176`。

DeepSeek 目录使用官方模型列表和本地覆盖，并通过认证状态与缓存管理可用模型。pi-ai 目录读取依赖内模型，配置可以覆盖显示、能力、推理等级与模型集合，也可声明独立模型。显式协议配置有四种：

| 协议标识 | 作用 |
| --- | --- |
| `openai-completions` | OpenAI 兼容 Chat Completions |
| `openai-responses` | OpenAI Responses |
| `anthropic-messages` | Anthropic Messages |
| `google-generative-ai` | Gemini Generative AI |

目录 Provider 可以保留其原生请求实现；表格是显式指定协议时的边界。pi-ai 负责对应的传输与目录，DeepSeek-Harness 自己维护会话的路线选择、凭据适配、统一流事件与重试。见 `packages/llm/llm-pi-ai/src/provider.ts:43-64,144-187`、同目录 `models.ts` 与 `adapter.ts`。

## 运行时路由、失败与观察

会话选定 Provider、模型和推理等级后，Agent Loop 用已解析的 LLM 路线准备单步请求。请求仍由 Host 发出，客户端只经控制接口设置或观察。适配器合成模型选项、协议参数与认证，再把 SDK 流转为内部文本、推理、工具和结束事件；路线换绑从下一次请求准备生效。当前复核范围是 LLM 路由注册、配置和 Agent Loop 单步路径，本次未找到多 Key 池、跨 Provider 自动轮转或熔断。

pi-ai 适配器关闭 SDK 自动重试，将请求最后收到的响应交给流错误归一。若能匹配失败响应，归一层提取 HTTP 状态和退避提示，并一并保留请求 ID；缺少对应元数据时仍可用流异常及错误文本归类。Harness 的重试插件从当前路线读策略，在请求恢复点判断是否重试，等待前记录重试事件，等待可取消。可用的服务端建议延迟会受路线策略上限约束；跨路线自动故障转移未在该恢复路径中找到。见 `packages/llm/llm-pi-ai/src/adapter.ts:492-506`、同目录 `stream.ts:119-225` 与 `packages/llm/llm-retry/src/index.ts:191-245`。

模型发现探测沿目录注册的发现入口，认证、可见模型与生成提供不同信号。正式请求错误码、请求 ID、流用量和重试事件可供上层观察；本次未核对真实计费、第三方 OAuth 回调或各家 SDK 对失败响应元数据的覆盖。

## 关键源码索引

- `packages/llm/llm/src/index.ts`：适配器注册、模型解析和发现服务。
- `packages/llm/llm-pi-ai/src/index.ts:apply`：路线合并、适配器及目录挂载。
- `packages/llm/llm-pi-ai/src/login.ts:registerPiAiFlows`：目录登录能力。
- `packages/client/ui-settings-models/src/client/operations.ts:createModelsOperations`：模型设置 Remote 边界。
- `packages/llm/llm-retry/src/index.ts`：以路线为单位的请求恢复。

返回[已调查能力汇总](../已调查能力汇总/DeepSeek-Harness-已调查能力汇总.md#渠道与调度)。
