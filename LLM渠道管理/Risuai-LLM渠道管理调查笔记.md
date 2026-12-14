# Risuai LLM 渠道管理调查笔记

> 调查对象：`https://github.com/kwaroran/Risuai`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`b50f29ab63d644626fd90c065f037d786da30056`（分支：`main`）
>
> 调查方式：静态核对模型目录、模型参数、协议分发与网络适配；按差异检查 OpenAI 目录、Anthropic 流式解码以及 Tauri 转发
>
> 调查范围：渠道实体模型；配置文件、CLI、TUI、Web、桌面端的查看、新增、编辑、复制、启停、删除、导入、导出和连接测试；凭据、模型目录、协议 Adapter、运行时选择、重试与 fallback、可观测性；不包含消息与上下文构建（对话请求类目）、模型选择器的聊天工作流（Chat UI 类目）与角色配置
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Risuai 没有 Provider 实体表或渠道实例对象。Provider 只是模型条目上的分类标签；运行时使用的是模型 ID 和全局 Database 字段组合出的连接参数。Endpoint 被内置模型条目、反向代理字段或自定义模型记录承载，凭据存放在同一个 Database 对象中。这里的 botPreset 是整组聊天设置的快照，不能当作 Provider 或渠道实例。

当前快照的关键结论：

- 模型目录来自三层：内置模型以静态数组写在源码里，启动时按开关拉取 Google、Anthropic、OpenAI 目录合并进内存，设置页再按需拉取 OpenRouter、NanoGPT、Ollama、Horde 目录；远端结果不写回配置文件；
- 协议适配集中在请求层的格式分发：每个 LLM 格式枚举值对应一个 Adapter 函数，OpenAI 兼容协议是主干；Custom API 条目可以切换格式，复用 Anthropic、Gemini、Responses 的 Adapter；
- 凭据以明文字符串存于 `database.bin`（Tauri）或 IndexedDB（Web），界面只提供开关控制的输入掩码；请求日志、云同步与备份都会携带完整凭据；
- 失败处理分三层：同模型重试（默认 2 次）、按任务模式分离的模型 fallback 候选链、工具调用链重试；没有多 Key、Key 轮换、熔断或健康状态，也没有健康感知的跨渠道 failover；
- 管理入口只有应用内设置 UI；本次未找到项目内 CLI 或 TUI。Web 和 Tauri 桌面复用同一套 Svelte 组件，桌面端没有另一套 Provider 管理面板；设置页的实时目录加载与请求体预览（Preview Body）承担部分验证作用，独立的连接测试入口本次未找到。
- “启停”对 Provider 和模型条目均不适用：模型目录没有 enabled 字段，当前模型通过 aiModel 与 subModel 两个槽位选择，清空槽位只表示不使用该槽位；botPreset 也没有启用状态。

## 术语定义

按项目实际含义定义概念，避免与横向对比术语混用：

| 术语 | Risuai 中的含义 |
|---|---|
| Provider | `LLMModel.provider` 上的枚举分类（`LLMProvider`），是模型目录分组标签，不是用户可创建、编辑、复制、删除或启停的实体 |
| 渠道 / Endpoint | 无独立实体。由模型 ID 决定协议与默认 URL，用户级 URL 字段（`forceReplaceUrl`、`customModels[].url`、`ollamaURL` 等）覆盖端点；同一服务的多连接靠全局字段或多个自定义模型条目表达 |
| 模型 | `LLMModel` 条目（ID、Provider、格式、能力 flags、参数、Tokenizer、内部 ID、endpoint、keyIdentifier），是选择与请求构造的最小单位 |
| 凭据 | `Database` 中的字符串字段（API Key、Token、Header 值等），无独立存储 |
| botPreset | `botPresets` 中的命名聊天配置快照，可保存、切换、复制、删除、导入和导出；包含模型选择及部分 URL/凭据字段，但不是独立渠道记录 |

## 总体调用链

```text
用户发送 -> process/index.svelte.ts 组装 formated 消息
  -> requestChatData(arg, 'model')
       fallback 链循环：fallbackModels['model'] + 末尾 ''（同模型重试）
  -> requestChatDataMain
       由 modelInfo.format 分发到 Adapter
  -> requestOpenAI / requestClaude / requestGoogleCloudVertex
     / requestOoba / requestOllama / requestHorde / requestPlugin ...
  -> globalFetch / fetchNative 平台路由
       Tauri: invoke streamed_fetch（Rust 发起 HTTP）
       Web:   自托管或 hub 的 /proxy2 转发（risu-url / risu-header）
       或:    plain fetch / local_network 直连
  -> 流式或 JSON 响应 -> 解析 -> 消息落库
```

## 1. Provider、渠道与 Endpoint 数据模型

`LLMProvider` 枚举共 17 个值，定义在 `src/ts/model/types.ts:34-53`：

```text
OpenAI / Anthropic / GoogleCloud / VertexAI / AsIs / Mistral / NovelList / Cohere / NovelAI /
WebLLM / Horde / AWS / DeepSeek / DeepInfra / Echo / NanoGPT / Ollama
```

OpenRouter、Ooba、Kobold、NovelList、Plugin、Custom API 等不占用独立枚举值，统一标记为 `AsIs`，说明该枚举是模型分类标签而不是渠道注册表。

模型条目是请求构造的最小单位，由一组字段描述（`src/ts/model/types.ts:104-118`）。其中 format 决定使用哪个协议 Adapter，endpoint 可覆盖默认请求 URL，keyIdentifier 决定从 `OaiCompAPIKeys` 取哪一把 Key；provider 记录 Provider 归类，flags 声明能力位，parameters 限定采样参数白名单，tokenizer 与 internalID 保存分词器和内部 ID。

多端点表达方式有三种：

- 内置条目复制：构建 `LLMModels` 时，每个 OpenAI 兼容模型会自动多出一个 `-response-api` 变体，每个 Google 模型会自动多出一个 `-vertex` 变体，变体靠模型 ID 后缀区分（`src/ts/model/modellist.ts:586-611`）；
- Custom API 单例：模型 ID `reverse_proxy` 的端点、协议格式、请求模型名与 Key 全部取自全局 Database 字段，分别由 `forceReplaceUrl`（Base URL）、`customAPIFormat`（协议格式）、`customProxyRequestModel`（请求模型名）、`proxyKey`（Key）提供（同文件第 558-567 行）；
- 自定义模型数组：`db.customModels` 的每条记录以 `xcustom:::<uuid>` 为 ID，独立携带 url、key、format、tokenizer、flags 与 params，可在设置页增删改（`src/lib/Setting/Pages/Advanced/CustomModelsSettings.svelte:174-188`）。

插件模型是第四类来源：插件调用 `addProvider` 注册回调后，系统自动生成 ID 为 `pluginmodel:::<name>` 的条目，写进插件侧的 Provider 元数据存储（`src/ts/plugins/apiV3/v3.svelte.ts:682-709`）。同一个 Provider 实例（例如一个 OpenRouter 账号）不能创建多条独立连接，需要另起时只能借助 `customModels` 或 `reverse_proxy` 条目；内置 Provider 条目全局只有一份。

## 2. 配置生命周期、管理入口与持久化

全部配置（含凭据）是唯一的 `Database` 对象，由 `setDatabase()` 在加载时对缺失字段逐个补默认值并执行字段级迁移（`src/ts/storage/database.svelte.ts:30-722`），"默认配置"与"用户配置"的合并就是这次启动补齐，没有独立的默认配置层。

持久化使用自定义分块格式：`RisuSaveEncoder` 把数据库按 root、preset、modules、loadouts、plugins、pluginStorage、每个角色独立块打包为 msgpack + 可选 gzip，写入 `database.bin`（`src/ts/storage/risuSave.ts:124-326`）。

`saveDb()` 用 Svelte 5 的 `$effect` 监听数据库变化，500ms 防抖后写主文件并同时生成 `dbbackup-<时间戳>.bin`，最多保留 20 份（`src/ts/globalApi.svelte.ts:292-529`）；损坏时启动流程按时间倒序尝试恢复备份（`src/ts/bootstrap.ts:89-153`）。

Web 端同一文件存 IndexedDB（localforage），Tauri 端存 AppData 目录；启用账号同步后改经 `/api/account/write` 上传同一份 `database.bin`（`src/ts/storage/accountStorage.ts:22-58`）。

### 2.1 各对象的操作边界

| 对象 | 查看 | 新增/编辑 | 复制 | 启停 | 删除 | 导入/导出 | 连接测试 |
|---|---|---|---|---|---|---|---|
| Provider 标签 | 模型选择器按 Provider 分组显示 | 不适用；由源码静态表、动态目录或插件注册产生 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 |
| 已有模型条目 | Web/Tauri 的模型选择器可选择和查看名称 | 本次未找到对内置条目的字段编辑入口 | 本次未找到条目复制入口 | 不适用；选择 `aiModel`/`subModel` 只是激活槽位 | 本次未找到删除入口 | 本次未找到单条内置模型导入/导出 | 不适用；无独立测试按钮 |
| `customModels` 模型条目 | Advanced > Custom Models 展开查看 | 可新增；可编辑名称、请求模型名、URL、Tokenizer、格式、Key、附加参数和能力 flags | 本次未找到复制按钮 | 不适用；没有 enabled 字段 | 可删除，也可上下移动排序 | 本次未找到单条自定义模型导入/导出 | 不适用；Preview Body 仅对部分格式可用 |
| `botPresets` | 预设弹窗查看名称、切换当前项；编辑模式可改名称 | 加号按 `presetTemplate` 新建；Bot Settings 的当前设置保存回当前预设；编辑模式只直接编辑名称 | 有复制按钮 | 不适用；没有启用字段 | 可删除，但至少保留一项 | 支持 JSON 与 `.risup`/`.risupreset` 导入导出；导出会清空预设中的 Key 和 URL | 不适用；预设弹窗没有测试动作 |

上表是源码入口的静态结论，按钮是否成功完成保存、不同设备上的文件选择器表现和实际错误提示未运行验证。尤其要区分“已有模型条目可被选择”和“可编辑 Provider”：`ModelList.svelte` 只改变绑定的模型 ID；它没有修改内置模型表的操作。

自定义模型的新增记录使用 `xcustom:::<uuid>` ID，编辑器直接修改 `DBState.db.customModels`，删除使用数组删除；因此它是用户可管理的模型条目集合，仍不是 Provider CRUD。它有 URL、Key、协议格式和能力 flags，但没有独立启用状态（`src/lib/Setting/Pages/Advanced/CustomModelsSettings.svelte:34-188`）。

botPreset 的生命周期不同：新建和导入都是向 `botPresets` 追加快照，复制先保存当前预设再深拷贝目标项并追加 “Copy”；切换把快照字段写回全局 Database，删除时切换到第一个预设并删除目标项。快照包含 `aiModel`、`subModel`、代理 URL/Key、请求模型名、fallback 与生成参数等字段，但不包含 `customModels` 这一独立数组（`src/ts/storage/database.svelte.ts:2036-2275, 2291-2504`）。

### 2.2 配置文件、Web、桌面、CLI 与 TUI

下表按入口归纳操作覆盖；“不适用”表示该入口或对象没有对应生命周期，“未找到”表示本次源码搜索没有找到专用操作。底层文件可手工改写，正式管理能力以产品入口为准。

| 入口 | 查看 | 新增/编辑 | 复制 | 启停 | 删除 | 导入/导出 | 连接测试 |
|---|---|---|---|---|---|---|---|
| 配置文件 | 可由 RisuSave 解码逻辑读取 `database.bin`；不是人类可读 Provider 表 | 手工改二进制格式不是产品入口；源码确认启动补默认值和迁移 | 未找到专用复制格式 | 不适用；无 enabled 字段 | 手工改文件可改变数组/字段，但未找到专用删除命令 | `database.bin`、备份和数据库同步可整体搬运；未找到渠道级格式 | 不适用；文件读写不发探测请求 |
| CLI | 未找到渠道查看命令 | 未找到渠道新增/编辑命令 | 未找到 | 未找到；没有模型/Provider enabled 状态 | 未找到 | 未找到 | 未找到 |
| TUI | 未找到渠道查看界面 | 未找到 | 未找到 | 未找到 | 未找到 | 未找到 | 未找到 |
| Web 设置 UI | 可查看 Provider 分组、内置模型、动态目录、自定义模型和 botPreset | 可编辑全局 Database 字段、新增/编辑 `customModels` 和 botPreset | 只有 botPreset 复制 | 不适用 | 可删 `customModels` 和 botPreset；内置模型/Provider 无删除入口 | botPreset 支持 JSON/`.risup`/`.risupreset`；设置报告是脱敏后的整体报告 | 未找到独立测试；目录拉取和 Preview Body 仅为间接验证 |
| Tauri 桌面设置 UI | 与 Web 使用同一 Svelte 设置组件 | 与 Web 相同 | 与 Web 相同 | 与 Web 相同 | 与 Web 相同 | 与 Web 相同，文件落 AppData/本地文件系统 | 与 Web 相同；真实请求经 Tauri 网络命令 |

- **配置文件**：`database.bin` 是 RisuSave 自定义的分块文件，由应用自身读取和写入，没有供用户逐条编辑 Provider 的文本结构。应用启动时读取它、补齐默认值并执行迁移；保存时写入主文件和最多 20 份带时间戳备份。源码提供备份恢复能力，面向 CLI/TUI 的配置文件编辑命令本次未找到（`src/ts/storage/risuSave.ts`、`src/ts/globalApi.svelte.ts:292-529`）。
- **Web**：设置组件直接绑定 `DBState.db`；主数据库落在 IndexedDB，预设 JSON/`.risup` 导入导出通过浏览器文件 API 完成。Web 端没有独立服务端 Provider CRUD API，服务端主要承担代理和数据库同步路径。
- **桌面端**：Tauri WebView 使用同一套设置组件和生命周期操作，主数据库改存 Tauri AppData 下的数据库文件；Tauri Rust 命令主要提供文件、网络和运行环境能力，没有发现独立的渠道管理命令或 TUI。桌面与 Web 的 UI 操作覆盖因此相同，持久化位置和请求网络路径不同。
- **CLI/TUI**：`package.json` 只有 Vite、检查、测试、Node server 和 Tauri 等脚本；在源码、脚本和 Tauri 命令中未找到 `process.argv`、命令解析器、交互式终端 UI 或渠道管理子命令。本次结论是“未找到项目内 CLI/TUI”，不是断言外部脚本不能直接修改文件。

已有模型与新建模型的差异也只发生在模型条目类型上：内置条目只能在选择器中被选用，不能从设置页改写；新建 `customModels` 条目先得到空白记录，保存后与已有自定义条目使用同一编辑器和删除路径。botPreset 则没有“已有渠道/新建渠道”的语义：新建的是整组设置快照，复制和导入都追加快照，切换后才把快照字段投影到全局 Database。

版本迁移分两级：`setDatabase` 的字段级默认值补齐，以及 `checkNewFormat` 按 `formatversion` 逐级升级（`src/ts/storage/database.svelte.ts:30-722`、`src/ts/bootstrap.ts:335-507`）。默认模型和默认 botPreset 在数据库缺字段时写入；动态远端模型目录不写回配置文件。

## 3. 凭据、Header 与代理边界

### 3.1 静态存储：全库明文

API Key 与其他秘密是 `Database` 接口上的普通字符串字段，没有任何独立凭据存储。代表性字段如下（完整清单见 `database.svelte.ts:805-1211`）：

| 类别 | 字段 |
|---|---|
| 模型服务 Key | `openAIKey`、`claudeAPIKey`、`openrouterKey`、`mistralKey`、`cohereAPIKey`、`nanogptKey`、`ollamaApiKey`、`deepseek` 等按 keyIdentifier 索引的 `OaiCompAPIKeys` |
| 自定义/代理 | `proxyKey`、`customModels[].key`、`mancerHeader`、`hordeConfig.apiKey` |
| 特殊协议 | `novelai.token`、`novellistAPI`、`google.accessToken`、`vertexPrivateKey`（Vertex 服务账号私钥） |
| OAuth 与刷新 | `authRefreshes`（URL、clientSecret、refreshToken 等） |

`database.bin` 与 `dbbackup-*.bin` 只有 msgpack 打包与可选 gzip 压缩，没有字段加密；Web 端 IndexedDB 同此。启动流程与保存流程均无 OS Keychain、DPAPI 或主密钥参与。

### 3.2 云同步与备份边界

凭据会随数据库进入多条同步/备份路径：

- 账号同步：`AccountStorage` 把整份 `database.bin` 上传到 hub 的账号写入路径 `/api/account/write`（`src/ts/storage/accountStorage.ts:48-58`）；
- Google Drive 备份：`backupDrive` 以压缩方式编码整份数据库后上传，这一步只有压缩（`src/ts/drive/drive.ts:186-193`）；
- Kei 自动备份：`saveDbKei` 每 5 分钟把整个数据库对象序列化成 JSON 发给备份服务器（`src/ts/kei/backup.ts:83-103`）；
- 本地备份 `.risudat`：只在账号模式且运行于 risuai.xyz 时，用 `sv.risuai.xyz/cryptokey` 下发的临时密钥加密数据库块，并写入加密元数据文件（`src/ts/drive/backuplocal.ts:161-174`）；非账号模式与其它来源的备份为明文。

因此"加密"只出现在一条条件性的备份路径上，属于传输与备份保护，不是磁盘静态加密。

### 3.3 进程间传递与日志

Tauri 桌面端的凭据全部由前端 webview 持有，HTTP 请求交 Rust 侧的 `streamed_fetch` 命令发起，headers 以 JSON 字符串传入（`src-tauri/src/main.rs:433-567`）。Web 端请求经 hub 或自托管 Node 服务的 `/proxy2` 转发：目标 URL 与含 Authorization 的完整 headers 分别装进 risu-url、risu-header 两个请求头，服务端解包后原样转发上游（`server/node/server.cjs:742-821`）。Web 运行模式下，凭据完整经过第三方中转进程。

请求日志把 headers 与 body 原样记进内存数组 `fetchLog`，最多保留 20 条，流式请求也在发出前先写入日志再返回，这段逻辑位于 `src/ts/globalApi.svelte.ts:650-777, 1780-1791`。这些记录可以通过 DevTool 侧栏或设置页的 Show Log 以 Markdown 展示和复制（`src/lib/Setting/Pages/Advanced/SettingsExportButtons.svelte:12-19`），API Key 因此在日志中可见，没有脱敏。插件要读取日志，需先获得 `fetchLogs` 权限（`src/ts/plugins/apiV3/v3.svelte.ts:569-605`）。

### 3.4 导出与前端可见性

"Export Settings for Bug Report" 导出时删除键名含 key、proxy、hypa 的字段、URL 类字段，以及 customModels、authRefreshes 等键，Preset 导出同样清空 Key 与 URL（`src/lib/Setting/Pages/Advanced/SettingsExportButtons.svelte:43-58`）。设置页输入框的掩码由默认开启的 `hideApiKey` 开关控制，只作用于显示，明文数据始终绑定在数据库对象 DBState.db 上（`src/lib/Setting/Pages/BotSettings.svelte:403-408`）。掩码只覆盖设置页 UI，前端任意代码都能读到全部凭据。

## 4. 模型目录与能力元数据

内置 OpenAI 目录含 GPT-5.6、Sol、Terra、Luna 四个条目，均走 OpenAI 兼容格式并声明图像输入、流式和 developer 角色。只有声明对应能力的模型才显示 Max 推理档；请求参数转换遇到旧模型时按能力选择 XHigh 或 High（`src/ts/model/providers/openai.ts:1-71`、`src/ts/process/request/shared.ts:149-176`）。这些是客户端目录和参数契约，服务侧可用性待实测。

模型目录有三层来源：

1. 静态内置表：内置模型写在源码的 `LLMModels` 数组里，覆盖 OpenAI、Anthropic、Google、DeepSeek、DeepInfra、Mistral、Cohere、NovelAI 和 Ollama（本地、云两个条目），以及 WebLLM、Kobold、NovelList 和 ooba、mancer、openrouter、custom、reverse_proxy、echo_model 等特殊条目（`src/ts/model/modellist.ts:44-578`）。其中 Gemini Flash 3.7 条目使用 GoogleCloud 格式，声明图像、音频、视频、流式、思考和首条 system prompt 能力，在 Vertex 请求中与 3.5/3.6 Flash 一样固定走 global endpoint（`src/ts/model/providers/google.ts:4-17`、`src/ts/process/request/google.ts:412-417`）；
2. 动态注册：启动时若开启 `dynamicModelRegistry` 开关，`registerModelDynamic` 会按 Provider 分别拉取远端目录——Google 取 v1beta/models，Anthropic 与 OpenAI 取 /v1/models（OpenAI 只收 gpt- 开头的条目）。
   拉到的条目以 `dynamic_<provider>_<id>` 命名追加到内存数组（`src/ts/model/modellist.ts:613-770`，启动入口 `src/ts/bootstrap.ts:255`）；
3. 设置页实时拉取：设置页打开时按需请求四类远端目录——OpenRouter（含价格、context、缓存价与推理价元数据，`src/ts/model/openrouter.ts:51-106`）、NanoGPT（模型与订阅目录）、Ollama 的 /api/tags 与 Horde 的 status/models（结果放在模块级内存缓存里）；四类目录的模块定位见关键源码索引。

元数据以能力位 `LLMFlags`（27 个值，`types.ts:3-32`）与参数白名单 `parameters` 表达，直接驱动请求行为：`reformater` 按 flags 决定 system prompt 处理、角色交替要求与首条 user 补齐（`request.ts:348-432`）。

凭据与采样参数同样取自模型条目：`keyIdentifier` 决定取哪把 Key，`endpoint` 覆盖默认 URL，`parameters` 决定 `applyParameters` 注入哪些采样参数（`shared.ts:137-342`）。

未知模型 ID 在模型信息查询中回退为 OpenAI 兼容的通用条目；带前缀的 ID 各有专门的条目来源：`hf:::` 指向 WebLLM，`horde:::` 指向 Horde，`xcustom:::` 指向自定义条目，`pluginmodel:::` 指向插件目录（`src/ts/model/modellist.ts:775-870`）。

远端目录不落盘：动态注册只在每次启动执行一次，设置页目录每次打开实时拉取，失败静默返回空列表；模型条目全部在内存数组中，没有上下文长度、价格等元数据的持久化缓存。

## 5. Adapter、协议与请求组装

Anthropic 的一条 HTTP 流读取路径使用增量 UTF-8 解码后才累计文本并按换行拆分事件，保留跨字节块的字符（`src/ts/process/request/anthropic.ts:987-1008`）。Tauri 的普通请求和流式命令共用一个 HTTP 客户端；响应头采用统一的 JSON 转换，响应头的值按字节映射为 Latin-1 字符后再转交前端（`src-tauri/src/main.rs:30-93,442-451`）。

协议适配集中在请求层：`requestChatDataMain` 按 `modelInfo.format` 的 `LLMFormat` 枚举值（24 个）switch 分发到各 Adapter 函数（`src/ts/process/request/request.ts:484-528`）。各 Adapter 内部自行组装 URL、Header、请求体与流式解析：

| 格式族 | Adapter 与要点 |
|---|---|
| OpenAI 兼容（chat/completions、legacy instruct、Responses API） | `src/ts/process/request/openAI/requests.ts`：URL 由模型 endpoint、`reverse_proxy` 的 `forceReplaceUrl`（自动补全 `/v1/chat/completions`）、OpenRouter/NanoGPT 专用 URL 依次决定（512-541）；headers 含 Authorization、keyIdentifier 覆盖、X-Title/X-Provider/X-Proxy-Risu（547-576）；body 支持 route/provider fallback 参数、thinking、tools、multiGen、response_format |
| Anthropic | `src/ts/process/request/anthropic.ts`：`/v1/messages` + `x-api-key`；AWS Bedrock 分支用 SigV4 签名并把 Key 按 `accessKey:secret:region` 拆解（392-553）；支持 thinking/adaptive 模式 |
| Google / Vertex | `src/ts/process/request/google.ts`：`generativelanguage.googleapis.com` 的 key 查询参数，或 Vertex 的 JWT 换 token（511-521）后走 aiplatform URL（531-563）；RESOURCE_EXHAUSTED 进入重发路径 |
| NAI / NovelList / Cohere / Kobold / Ooba / OobaLegacy | `request.ts` 内实现，各自原生 payload 与流（NAI 用 `api.novelai.net`，Ooba 新版走 `/v1/completions` 或 WebSocket，Kobold 走 `/api/v1/generate`） |
| Horde | 异步提交 + 每 2 秒轮询状态，匿名 Key `0000000000` 兜底（`request.ts:1360-1467`） |
| Ollama | `ollama` SDK，本地走 `ollamaURL`，云端走 `ollama.com` 并注入 Bearer Key；云端还可切换为 OpenAI 兼容/Responses/Anthropic 格式复用对应 Adapter（`request.ts:1118-1228`） |
| WebLLM / Plugin / Echo | 浏览器内 transformers.js、插件回调、纯回显 |

底层网络在 `globalFetch` / `fetchNative` 统一（`globalApi.svelte.ts:681-740, 1713-1968`）：Tauri 走 `streamed_fetch`，Web 走 `/proxy2`。

直连与局域网分流也在这里：`usePlainFetch` 可强制直连，局域网地址在 `localNetworkMode` 下走 `local_network` 路由（Node 端还有 ProxyJobWs 通道），并按模型类型附加可选的 `requestTimeoutMs`（`src/ts/process/request/openAI/shared.ts:9-21`）。

自定义 Header 与 Body 字段通过附加参数注入：`applyAdditionalParameters` 支持 `header::` 前缀、`json::` 值、`{{none}}` 删除标记与类型推断（`shared.ts:79-135`），Custom API 与自定义模型均可使用。

## 6. 运行时选择、绑定与路由

运行时有两个全局模型槽 `aiModel` / `subModel`，各辅助任务（memory、emotion、translate、otherAx）可在 `seperateModels` 中单独覆盖（`request.ts:440-447`）；`requestChatDataMain` 的取值优先级是 staticModel（fallback 传入）> 主/子模型槽 > 按模式分离的模型。

`reverse_proxy` 与 `xcustom:::` 模型在分发前把 URL、Key、格式从数据库字段解析进请求参数（`request.ts:468-478`）。模型 ID 决定 Provider、格式、端点和凭据，没有别名、语义路由或负载均衡；会话与角色不保存渠道引用（该部分属相邻类目）。

## 7. 重试、模型 fallback 与故障转移

### 7.1 请求层：同模型重试 + 模型候选链

`requestChatData` 是唯一的通用失败处理层（`request.ts:205-346`）。它先取当前任务模式对应的 `fallbackModels[mode]` 候选列表，追加空字符串表示"当前模型本身"，然后对每个候选做内层重试：

- 内层重试计数超过 `requestRetrys` 上限（默认 2，设置页可调 0–20）时，循环推进到下一个 fallback 候选；
- 请求失败且被标记为服务端错误时先等待 1 秒；开启防过载（`antiServerOverloads`）后每次计数只加 0.5，实际重试次数随之翻倍（两个开关的阈值见 `advancedSettingsData.ts:47-48, 207`）；
- 响应成功但内容为空、且空响应回退开关（`fallbackWhenBlankResponse`）打开时，立即推进候选；
- 响应成功但命中 `banCharacterset` 禁用脚本时，留在同一模型上重发；
- 部分 Adapter 返回 `noRetry`，例如 Horde 判定任务不可能、Kobold 等场景，此时直接放弃；
- 插件模型（`custom`、`pluginmodel:::`）不参与候选推进。

fallback 候选是任意模型 ID，设置 UI 在 `PromptSettings.svelte:313-334` 按模式分别配置，因此候选链可以跨 Provider（例如主模型是 OpenAI、候选是 DeepSeek 或 OpenRouter 条目），这是用户静态配置的模型 fallback，不是健康感知的自动 failover；推进候选会完整重发同一请求，存在重复生成与计费的可能（影响未实测）。

### 7.2 工具调用链与 Google 过载路径

工具调用循环在三个 Adapter 内分别实现：OpenAI 兼容与 Responses API 的循环分别在 `src/ts/process/request/openAI/requests.ts:821-828, 1292` 与 `src/ts/process/request/openAI/responses.ts:564, 775`，Google 的循环与递归重发路径 fallBackGemini 都在 `src/ts/process/request/google.ts:589-614, 912-919`，三者共用同一个 `requestRetrys` 计数。Google 遇到 RESOURCE_EXHAUSTED 时走递归重发，开启防过载后递归重发同一请求；静态代码中没有深度上限，终止条件只取决于 abort 信号与错误是否仍命中重发条件（推断）。

### 7.3 多 Key 与健康状态

本次未找到任何多 Key 结构：每个 Provider 一个字符串 Key 字段，`OaiCompAPIKeys` 是按 keyIdentifier 索引的单值映射。没有 Key 轮询、失败计数、熔断、冷却或恢复，也没有按渠道持久化的健康表；连接测试结果与请求结果都不参与后续选路。

## 8. 连接检测与可观测性

设置页没有独立的"测试连接"按钮（本次未找到）；隐式检测是模型目录加载——OpenRouter/NanoGPT/Ollama 目录在设置页渲染时实时请求，失败静默返回空列表（`BotSettings.svelte:267, 362, 387`）。请求体预览（Preview Body / 预览提示词）复用真实组装逻辑但不发送，OpenAI 兼容、Ollama、Kobold、Cohere 等支持，NAI、Horde、WebLLM、插件不支持（各 Adapter 内的 `previewBody` 分支）。可观测性由内存请求日志承担：`fetchLog` 保留最近 20 条请求的 URL、headers、body、响应与状态码（含凭据，见 3.3），消息对象内会记录生成模型字符串（`process/index.svelte.ts:1533-1573`）。没有用量、成本或延迟统计面板。

## 9. 设计取舍与已确认边界

- 单 `Database` 对象同时承载配置与凭据，读写简单、无隔离层，代价是同步、备份与日志都会自然携带全部 Key；
- 模型 ID 即渠道引用，多连接靠条目复制与自定义条目表达，新增 Provider 不需要实体表，但同一服务的多条独立连接需要手工维护自定义条目；
- `customAPIFormat` 让一个 URL 可切换四种协议族，Custom API 复用完整 Adapter 逻辑；
- Web 版强制经 hub/自托管 `/proxy2` 中转，localhost 直连被浏览器策略阻止（`globalApi.svelte.ts:690-696`），凭据因此完整经过中转进程；
- fallback 链按任务模式分离且候选为任意模型 ID，是本项目唯一的故障转移机制，触发条件是错误类型与空响应，不是健康状态；
- 对上游聚合服务（OpenRouter route/provider、NanoGPT X-Provider）的控制以请求字段形式传递给上游，与 SillyTavern 的做法一致，本地不复制上游路由器。

## 10. 未验证事项

- 未运行应用：设置页交互、掩码显示效果、模型网格加载与目录失败时的实际表现；
- `/proxy2` 经官方 hub 中转时的服务端日志与留存策略（自托管 Node 服务可自行验证）；
- Google `fallBackGemini` 递归路径在持续过载时的实际深度与终止行为；
- `requestRetrys` 与 fallback 推进对计费、重复生成的实测影响；
- `sv.risuai.xyz/cryptokey` 的密钥发放与管理机制；
- 各 Provider 设置 UI 只读了关键区段，未逐项核对全部输入项与提示文案。

## 11. 关键源码索引

- Provider/Format/Flags 枚举与模型类型：`src/ts/model/types.ts`
- 内置模型表与动态注册：`src/ts/model/modellist.ts`
- 远端目录：`src/ts/model/openrouter.ts:51-106`、`src/ts/model/nanogpt.ts:162-192`、`src/ts/model/ollama.ts:23-45`、`src/ts/horde/getModels.ts:19-44`
- 数据库定义、默认值与迁移：`src/ts/storage/database.svelte.ts`
- 保存格式与备份：`src/ts/storage/risuSave.ts`、`src/ts/globalApi.svelte.ts`
- 请求入口与 fallback 链：`src/ts/process/request/request.ts`
- 协议 Adapter：`src/ts/process/request/openAI/requests.ts`、`openAI/responses.ts`、`anthropic.ts`、`google.ts`、`shared.ts`
- 网络路由与日志：`src/ts/globalApi.svelte.ts`、`src/ts/network/localNetwork.ts`
- Node 中转：`server/node/server.cjs`
- Tauri 请求：`src-tauri/src/main.rs`
- 插件 Provider：`src/ts/plugins/apiV3/v3.svelte.ts`
- 设置 UI：`src/lib/Setting/Pages/BotSettings.svelte`、`Advanced/CustomModelsSettings.svelte`、`Advanced/SettingsExportButtons.svelte`、`PromptSettings.svelte`
- 云同步与备份：`src/ts/storage/accountStorage.ts`、`src/ts/drive/drive.ts`、`src/ts/drive/backuplocal.ts`、`src/ts/kei/backup.ts`
