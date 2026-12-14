# OpenCode LLM 渠道管理调查笔记

> 调查对象：`https://github.com/anomalyco/opencode`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`5e182e053d58bbaf020ec73af63bce84acbf90c0`（分支：`dev`）
>
> 调查方式：静态复查配置、集成与凭据、目录和会话请求的可执行链，结合 TUI 与 App 的管理事件
>
> 调查范围：自定义渠道、模型目录、活动凭据与共享身份、模型路由、协议与失败恢复；各厂商逐项支持、外部控制台和实网登录超出范围
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

OpenCode 将连接、凭据和模型目录分成三层。Integration 管理连接方法与账号，Credential 保存凭据，Provider 汇聚模型与协议配置。一个 Integration 可关联多份凭据；模型请求取活动连接。同一厂商可通过不同 Provider ID 表达多个自定义端点，其模型引用始终带 Provider ID。

本快照复核了两条认证路径：普通 Provider 从 Integration 获取活动连接；配置显式绑定共享身份时，服务在解析模型时获取该身份的当前令牌。模型响应中的原生续接数据按模型和已知凭据检查适用范围，历史文本与普通结果仍可参与后续请求。Rust 终端沿用服务端渠道；独立的 Rust AI 库与这条产品路径分开，见[仓库分布](../仓库分布/OpenCode-仓库分布调查笔记.md)。

## 配置、目录与管理入口

| 层 | 生命周期与可见入口 |
| --- | --- |
| 配置文件 | 可按 Provider ID 添加或覆盖模型包、连接设置和模型定义；模型级配置可覆盖目录默认并单独控显。启用且适配原生 API Key 协议的本地端点，可在缺少认证时显式按无 Key 路径构造。 |
| JS CLI | `auth` 提供登录、查看、切换、移除与凭据导入导出。服务侧凭据接口另有改名操作。 |
| TypeScript TUI | `/connect` 展示可连接集成和账号，按服务下发的认证方法进入连接或账号操作；共享身份已登录时，界面隐藏追加另一账号的入口。 |
| Web / Electron | App 的 Providers 设置管理集成连接与账号；桌面复用该 App。共享身份的退出会影响同一身份关联的其他入口。 |
| Rust 原生终端 | 复用同一服务接口；原生 TUI 与各前端在编辑、复制、导入导出和测试连接上的覆盖差异未逐项对照。 |

配置层会将目录、插件与项目配置装配成可用 Provider；受连接绑定的集成文档只对匹配的活动连接生效。连接变更时可用目录重新求值，托管连接策略参与接口的列表过滤和创建检查（`packages/core/src/config/plugin/provider.ts:33-104,173-213`、`packages/server/src/handlers/integration.ts:26-68`）。

前端入口见 `packages/tui/src/component/dialog-integration.tsx` 和 `packages/app/src/settings/providers/providers.tsx`。

模型目录按 KV 缓存 → 随包快照 → 允许时的网络拉取顺序填充，后续刷新可用 ETag 重新验证。目录归一化模型 ID、能力、模态、上下文及输出上限和价格，视图还能按能力配置保留服务档位与促销价格。模型 ID 属于产品目录；构造适配器时再映射成请求所用名称（`packages/core/src/models-dev.ts:845-861,1120-1188`、`packages/core/src/model-resolver.ts:626-649`）。

## 连接与凭据边界

API Key、OAuth、命令行和外部引用都有对应连接方法，环境变量连接由服务从运行环境探测。使用普通 Provider 时，Integration 找到活动连接，再按连接种类解析 Key 或令牌。保存多份账号后，切换由凭据服务事务完成；OAuth 刷新按凭据加锁并共享运行结果。当前请求只取一个活动连接，本次在凭据选择、解析和会话重试链中未找到按请求轮询、健康冷却分流或跨 Provider 故障转移（`packages/core/src/integration.ts:795-880`、`packages/core/src/credential.ts:117-185,245-260`）。

共享身份由功能开关控制。Provider 显式引用身份时，模型解析读取当前令牌，并展开请求 Header 中的身份引用；未显式指定承载 Header 时使用 Bearer。走这条分支时，已配置的普通 Key 会被覆盖。身份退登后，依赖该连接的模型会从可用目录退场，显式选定其中模型的会话沿授权或模型不可用路径报错（`packages/core/src/model-resolver.ts:586-625`、`packages/core/src/session/runner/model.ts:98-122`）。

持久凭据的值以 JSON 列存入 SQLite，定义层无独立字段加密包装；外部类型存的是引用形态。凭据接口的列表投影包含 `value`，因此原始 API 可见范围应按服务鉴权与响应投影理解，设置页面的文本展示属另一层（`packages/core/src/credential/sql.ts`、`packages/server/src/handlers/credential.ts`）。

CLI 凭据导出保留凭据值；导入跳过已存在的 ID，并保留目标已有集成的活动选择。浏览器与终端把连接选择交给所连服务，模型 HTTP 由服务发出。其他日志与备份出口未逐项复核（`packages/cli/src/commands/handlers/auth/export.ts`、同目录 `import.ts`）。

## 一次生成如何选路并发出请求

1. **先选目录模型。** 会话显式指定模型时按当前目录查找，查不到则报错。没有显式模型时，依次尝试 Agent 配置、该会话上一生成步骤所用模型、服务默认选择。实验性解析钩子可替换同 Provider 内的模型，跨 Provider 替换会被拒绝（`packages/core/src/session/runner/model.ts:98-148`）。
2. **再构造模型对象。** Core 解析变体、凭据、模型与 Provider 设置，然后按包入口的 `model(modelID, settings)` 构造运行对象。常用协议由 `packages/ai` 的内建 Provider 编解码；部分模型仍走 AI SDK 兼容桥。连接和鉴权配置与协议原生参数分开处理（`packages/core/src/model-resolver.ts:378-412`、`packages/core/src/aisdk-provider.ts`）。
3. **最后装配请求并消费流。** 会话请求层将历史、提示与工具定义交给所选模型，步骤执行器消费统一流事件。拟回放的推理签名、原生条目标识与本地工具证明按模型和凭据比较；托管工具结果另按 Provider 格式判断。两侧都有持久凭据 ID 且不同才触发账号过滤；旧消息和以环境变量或身份令牌发起的请求沿用兼容路径（`packages/core/src/session/runner/to-llm-message.ts:222-304`、`packages/core/src/session/history.ts:34-42`）。

## 重试和可观测性

Header 和流块超时由 Provider 设置解析，部分模型族有更长的默认 Header 等待（`packages/core/src/provider.ts:269-305`）。

会话重试根据错误种类与退避策略运行，生成前的重试和已有输出后的重建采用不同结算路径；上下文溢出可走压缩。WebSocket 池参与同一路线上的传输和续接恢复，和跨渠道调度是不同层次。步骤记录用量与失败状态供客户端查询；真实请求延迟、失败后的重试计费及各设置页是否有独立连接探测仍待实测（`packages/core/src/session/runner/step.ts:333-419`、`packages/core/src/model-retry.ts`）。

## 关键源码索引

- `packages/core/src/model-resolver.ts`：目录模型、凭据、变体到运行模型。
- `packages/core/src/integration.ts`、`packages/core/src/credential.ts`：活动连接及账号状态。
- `packages/core/src/session/runner/to-llm-message.ts`：原生续接数据的回放边界。
- [仓库分布](../仓库分布/OpenCode-仓库分布调查笔记.md) · [Agent 工具与执行](../Agent工具/OpenCode-Agent工具调查笔记.md) · [已调查能力汇总](../已调查能力汇总/OpenCode-已调查能力汇总.md)
