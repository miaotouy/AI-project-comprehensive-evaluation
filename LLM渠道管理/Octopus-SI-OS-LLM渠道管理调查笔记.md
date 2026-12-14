# Octopus-SI-OS LLM 渠道管理调查笔记

> 调查对象：`https://github.com/miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：对照架构文档，静态追踪桌面配置、终端选型、运行绑定及 Provider 进程；对照 OpenCodex 桥的调用方和锁定依赖
>
> 调查范围：以 Custom OpenAI-compatible 为主样本，对照原生 Codex 的进程、账号与目录；提示词组装细节、语音 Provider 和其他协议的字段映射另属专项
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

- **渠道配置的单位是已安装的 Provider 接口。** Custom OpenAI-compatible 提供一组服务地址、API Key 和上游 Model ID。任务可各自拥有运行接口和模型绑定，并共用源接口的连接配置。Endpoint 在这条路径中是连接参数，未建模为同一渠道下可增删的一组实例。
- **本地选择与上游请求各有一个模型名。** 用户为任务选择目录中的 `custom-model`；Provider 在发起请求时，把该标识映射为连接设置中填写的上游模型名。修改上游模型名和为任务选择 Provider 是不同层次的操作。
- **通用 HTTP 渠道也使用 Codex App Server。** 它保留 Codex 的线程及回合接口，将模型传输指向本机 OpenCodex 桥，由桥转成上游 Chat Completions。原生 Codex 路径由 Codex CLI 子进程负责模型传输和账号衔接。

## 系统边界与主链路

```text
Applications 安装 Provider 包 → 填写连接字段 → Home 私有配置文件
    → Agent／任务选择 Provider 与模型 → 生成运行接口并写入 checkpoint 绑定
    → Provider 消费已准入的账本 movement → Codex App Server 发起回合
    → 本机 OpenCodex 桥转为上游 HTTP 请求 → 响应转回 Codex 事件
    → Provider 输出交回运行时 → 客户端读取回合文本、用量和状态
```

架构文档把 Provider、外部消息入口与工具都称为接口。本文用「渠道」指用户连接的模型 Provider；产品文档里的 chat channel 指消息入口。Application 是安装和配置入口，Provider 是有描述符与运行进程声明的接口，Endpoint 是请求地址，凭据归源接口管理。Agent 模板存储 Provider、模型和推理选项，项目及 Worker 权限决定这些选项能否被采用；本文检查的 Custom 配置以接口 ID 寻址，账号、连接和生成设置分属不同层次。架构的工作分界见 `docs/architecture.md:292-355`，模板绑定见 `app/electron/projection/agentTemplates.cjs:450-489`。

## 配置入口、生命周期与凭据

| 入口 | 已确认的操作与行为 |
|---|---|
| 桌面 Applications | 从目录查看并安装现有应用包，可修复或在允许移除时卸载。安装后才能录入连接字段；详情可以查看配置状态、设置、替换或清除值。连接或重连负责录入，断开路径清除本地已保存字段。项目可用范围通过项目权限配置，与安装、断开和卸载分别管理。见 `app/src/components/ApplicationsView.tsx:653-703`、`:746-863`。 |
| 配置文件 | Provider 描述符和 life 声明随包安装；活跃 Home 按接口 ID 存一份私有环境文档。自定义源接口本身只有一组连接字段；在 Applications 列表和 Custom manifest 内未找到新增同类 Endpoint 实例或复制渠道的操作。 |
| CLI 与 TUI | CLI `setup` 可安装选中 Provider 所需的包并处理账号或 API Key；检查的通用 setup 分支只处理认证环境键，Custom 还需给定 URL 和上游模型名。`models`、建 Agent 与发消息选项可以查询或传入允许的模型；TUI 用 `/model` 选择模型和推理级别。CLI 命令分发与 TUI 命令表里未找到对等的渠道 CRUD、私有连接导入导出或连接测试入口。设置入口见 `app/cli/setup.cjs:383-446`。 |
| 导入、导出与迁移 | 桌面 Setup 文件迁移工作区、能力及可选的模型选择；模型部分携带 Provider ID、目录模型 ID 和可选推理设置，连接字段在目标 Home 单独填写。此次复查的是 `.octopus-setup.json`，渠道私有连接数据的独立迁移、卸载后凭据去留和整目录备份处理待核实。见 `app/src/onboarding/setupFile.ts:30-96`、`:163-200`。 |
| 浏览器与本地服务 | 已追踪的管理入口是 Electron 渲染器经 IPC 到主进程，以及终端客户端；独立 Web 管理端未纳入验证。目标模型服务可以在本地或远端运行，模型流量由本机桥发出。 |

Custom 的连接表单声明三个必填字段：API Key、Server URL、Model ID。表单根据包声明把输入交给 Electron 主进程；主进程按已安装应用和 life 声明校验允许编辑的变量名，拒绝与启动环境冲突的写入，并检查读到的版本再提交。值以明文 JSON 保存到 `<OCTOPUS_HOME>/interfaces/world_provider_custom/environment.json`。目录和文件会检查类型和权限（所有者专用权限检查适用于 Unix）。写入用权限为 `0600` 的临时文件原子替换；清掉最后一个值时删除文档。

已有值在界面上只呈现配置状态和来源，编辑时需要重新输入替换值。证据见 `registry/interface/world_provider_custom/application.json:13-39` 及私有配置源码索引。

描述符提供变量名、静态策略和协议参数；私有文档和启动环境提供实际连接值。如果两处有同名同值，运行时可继续；值不一致会拒绝采用。运行接口的描述符为 life 绑定源接口私有目录，运行时读取已声明的字段，并在协调 life 进程时把源配置纳入变更检测。故同一源接口下的多个任务可以共享连接配置，但界面保存后正在运行的回合何时被影响，仍需实测。证据见 `crates/octopus-interface-transport/src/interface_life.rs:2454-2494`、`:2788-2822` 及 `crates/octopus-interface-transport/src/lib.rs:642-695`。

API Key 随桥启动配置通过私有 stdin 传入，配置字节写完后清零；Rust 显式阻止把该凭据变量加入桥进程的环境白名单。桥把 Key 组装成 Bearer Header。Custom 的静态 Header 表为空，表单也没有任意 Header 或代理字段；HTTP、HTTPS、ALL 和 NO_PROXY 对应的代理环境变量从 life 传到桥。桥有针对部分上游错误摘要和启动错误的脱敏逻辑，尚未逐一检查第三方 stderr 与所有异常文本。证据见 `registry/interface/world_provider_custom/life.json:28-35`、`registry/interface/world_provider_custom/interface.json:2790-2799` 和 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/opencodex.rs:415-490`、`:1219-1279`。

## 模型目录、选择与运行绑定

**目录是声明，连接中填写的是映射。** Custom 的描述符给客户端一个 `custom-model` 条目，声明推理级别与工具支持；桥给 Codex 的模型目录还声明 400,000 token 的上下文窗口和 95% 的有效窗口比例。这些是本地目录元数据，上游实际支持的上下文、模态、工具与推理能力需由目标服务确认。客户端目录优先调用 Provider 自带的元数据模块，Custom 走描述符分支，按允许模型过滤；本机桥暴露的 `/v1/models` 也从已授权的 slug 生成。这两条路径均没有对 Custom 服务发起模型列表查询；Custom 目录段也未见价格字段。证据见 `app/electron/clientProviderMetadata.cjs:63-90`、`registry/interface/world_provider_custom/interface.json:2410-2459`、`:2586-2650`。

**选型先定 Provider，再核对模型。** 以终端路径为例，新任务可显式指定 Provider 与模型，省略时取 Agent 模板；续接任务沿用现有 Provider，显式传入另一个会被拒绝。规划器读取选定 Provider 描述符，用当前项目与 Worker 形成的模型集合筛目录；若请求省略模型，取描述符默认模型，显式值不在目录或推理级别越界则报错。生成的运行接口记录这次选择，输入 checkpoint 指向该接口。模型名与 Provider ID 分开存，源 Provider 的可用列表负责准入。见 `app/cli/client.cjs:177-209`、`registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/provider_resolution.rs:3-125` 和同目录 `identity.rs:33-46`。

**发起回合还会再核对一次。** Provider 用 invocation 中新形成的模型权限校验描述符选中的 slug。Custom 由私有配置读取用户的上游 Model ID，为单一 slug 建映射；桥检查传入的 slug 后，才将它换成上游标识。缺少配置或模型越界时返回错误。这个别名用于同一个 Endpoint 的协议翻译。证据见 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/opencodex.rs:402-421`、`:896-924`。

原生 Codex／ChatGPT 账号路径的服务档位随模型目录返回，客户端以所选模型的可用档位和默认值生成选项。显式档位仍需与当前模型匹配。账号刚完成登录或切换时，配额和会话读取通过稳定账号包装做有限重读，避免把暂态结果当作最终账号状态。见 `app/electron/chatgptSignIn.cjs` 的 `withStableAccount`；模型目录见同文件的 `readModels`，以及 `app/src/components/chat/chatWorkspaceCapabilities.ts` 的档位解析。

## 请求与返回：从本机 Responses 到上游 Chat Completions

1. **Provider 接住运行时交付。** 运行记录的输入 checkpoint 绑定任务专属 Provider 接口。Provider life 从账本读取已经准入的 movement，在处理回合前检查当前模型和工具路由。它启动 OpenCodex 桥与受控的 Codex App Server；后者按生成的配置向桥的环回地址发 Responses 请求。见 `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/chat_run_record.rs:177-205` 与 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/opencodex.rs:502-541`。
2. **桥组装上游请求。** Responses 端点解析请求并应用模型名映射，再把上下文交给 OpenAI Chat Adapter。桥为 Adapter 提供连接配置与请求预算，并处理 Adapter 返回的生成事件。Adapter 内部对 Header、消息字段和 URL 的具体编码需按锁定包版本复核。

   桥在发出请求前核对目标与配置地址同源。Custom 允许私有网络目的地；Rust 接受 HTTP 和 HTTPS，拒绝地址中带用户名密码、查询串或片段。见桥 `src/main.ts:899-923` 及 Provider 包 `src/opencodex.rs:927-975`。
3. **桥把目标协议的输出转回 Responses。** 上游成功响应受字节预算约束，Adapter 将流译成文本片段、工具调用、结束状态及可得的用量事件，桥以 Responses SSE 或非流式 JSON 返回 App Server。Provider 消费 App Server 的线程／回合通知，将文本增量、token 用量和完成状态送回上游 checkpoint，客户端从运行记录及事件投影呈现。见桥 `src/main.ts:588-635`、`:929-952`，以及 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/handler/drain_events.rs:75-110`、`:309-325`、`:527-565`。

### 与原生 Codex 的对照

| 维度 | Custom OpenAI-compatible | 原生 Codex／ChatGPT 账号路径 |
|---|---|---|
| 进程与依赖 | Provider life、Codex App Server、OpenCodex 桥；自定义服务须能处理选用的 Chat Completions 请求。 | Provider life 直接接 Codex CLI 的 App Server 子进程，通过标准输入输出交换 RPC；模型连接交由 Codex CLI，无需桥。 |
| 连接与认证 | 使用源接口私有环境值或已声明的启动变量，需要 Server URL、Model ID 和 Key。 | 桌面账号模块走 Codex 登录和账号读取；原生接口声明机器 Codex auth 文件入口，账号文件与 Octopus Home 分域。 |
| 模型发现 | 静态目录只暴露一个 slug，由用户配置上游标识。 | 桌面元数据模块调用本机 Codex 的 `model/list`，客户端再按接口允许的模型过滤。 |

原生与桥接分支见 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/life/main_loop.rs:886-931`；原生描述符、元数据和目录 RPC 分别见 `registry/interface/world_provider_codex/interface.json:3055-3069`、`:3139-3144`、同包 `client-metadata.cjs:3-27` 和 `app/electron/chatgptSignIn.cjs:523-554`。

## 失败、健康与可观测性

| 层次 | 已确认的处理 |
|---|---|
| 连接状态 | Custom manifest 只声明表单字段。Applications 的状态由必填值是否齐全、私有配置是否冲突得出；这里没有真实模型请求或远端鉴权探测。桥就绪检查会构造 Adapter；本机 `/health` 只返回桥已就绪。两者与正式回合是不同检查。见 `app/src/components/applications/applicationModel.ts:132-167` 和桥 `src/main.ts:1010-1040`。 |
| 超时及上游错误 | Custom 声明 600 秒请求超时参数、64 MiB 响应上限。桥在建立上游调用时设时限，拿到事件流后交由流停滞控制；上游 HTTP 错误在桥层翻译，401、429 分别有认证、限流或配额的处理，限流提示可吸收服务给出的重试时间。见桥 `src/main.ts:704-769`、`:840-896`。 |
| 同渠道重试 | Provider life 按形成后的 `max_attempts` 对可重试的连接和传输失败退避，结合交付记录恢复；Custom 描述符默认尝试预算为 5。该准入处读取 `max_in_flight`，为零时拒绝派发。App Server 到本机桥另有请求／流重试配置；桥对特定的空完成还有一次同 Adapter 的续尝试。多个层次的重试可产生额外上游请求，实际重复生成或费用取决于失败位置与服务计量。life 的派发和退避见源码索引；其余两层见 Provider 包 `src/config.rs:1144-1158` 和桥 `src/main.ts:769-804`。 |
| 多 Key 与故障转移 | Custom 的配置只解析一个 Key、一条模型映射及一个目标地址。核对 Custom 描述符、Provider 连接分支与桥的错误处理后，本路径未见 Key 轮换、按 Key 持久化健康、冷却／熔断池或跨渠道接管。运行接口绑定具体 Provider，Codex 驱动收到把选中模型换为另一个模型的重路由事件时拒绝继续。见 Provider 包 `src/handler/context_assembly.rs:688-707`。 |
| 日志与用量 | Provider life 记录连接及传输失败和尝试次数，桥返回归一化错误；正式回合可产生 token 用量和回合状态。桌面原生 Codex 另有账号配额展示。Custom 配置页面只呈现连接配置状态；在该页、桥错误响应和回合用量路径中，本次未找到面向 Custom 的逐请求成本账单或独立延迟面板。 |

## 设计取舍与未验证事项

- 渠道复用发生在源接口及其私有配置层，运行接口与模型权限则按任务绑定。共享连接方便集中更新；Custom 的真实上游模型和 URL 也是这份共享值的一部分。运行描述符保存目录 slug，连接地址在进程启动时从相应配置解析。编辑后影响进行中回合的时序还需实测。
- HTTP 渠道复用 Codex 的回合协议和事件输出，代价是本机桥接的进程依赖与两段协议转换。上游支持哪些可选参数、不同模型的工具兼容性和实际性能，需在具体服务上测量。
- 本次未启动客户端、CLI 或 Provider，未使用真实凭据、模型配额或代理，也未验证目标服务的请求计量。README 对 Gemini 4／Neon 的优先推荐和主动性描述属于项目叙述；本文能确认的是目录、用户选择及权限共同约束的静态调用链。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 位置 | 用途 |
|---|---|
| `registry/interface/world_provider_custom/{application,interface,life}.json` | 查表单来源、模型 slug、HTTP 配置、进程与环境声明。 |
| `app/electron/projection/privateConfiguration.cjs` | 查私有配置的状态投影（13–61 行）、权限检查及写入（197–443 行）。 |
| `app/cli/index.cjs:133-298` 与 `docs/cli.md:67-93` | 查 CLI 命令分发及 TUI 模型操作。 |
| `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/provider_interface.rs:5-189` | 查源描述符如何生成任务运行接口并绑定凭据归属。 |
| `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/life/turn_driver.rs` | 查连接退避（261–330 行）、传输失败及交付恢复（445–532 行）。上文「Provider 包」指该文件所在的 Rust 包。 |
| `registry/interface/world_provider_codex/packages/octopus-provider-codex/opencodex-bridge/src/main.ts` | 查环回 Responses 入口、Adapter 组装、上游请求和返回翻译。上文「桥」均指此包。 |
| `registry/interface/world_provider_codex/packages/octopus-provider-codex/opencodex-bridge/upstream.json` | 当前锁定 `@bitkyc08/opencodex@2.100.11`；包内线协议字段的已核对证据止于代码快照 `e21d88b6ae536da3f701c9debe73f15807b3fdd6` 对应 2.100.1 的调查范围，当前只确认本仓桥接入口和依赖锁定。 |
