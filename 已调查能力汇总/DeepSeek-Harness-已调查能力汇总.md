# DeepSeek-Harness 已调查能力汇总

> 汇总对象：`DeepSeek-Harness`（远端仓库 `https://github.com/deepseek-ai/deepseek-harness`，产品命令 `dsh`）
>
> 汇总更新日期：2026-12-11
>
> 依据：文末所列 14 篇专题笔记；当前快照 `da0d9842537f4ce472691d53ad9467eaa5a0b0a8`，其余结论按各来源所列快照阅读
>
> 汇总方法：按产品表面和机制归并相邻专题，保留各来源的时间、实现范围与验证状态
>
> 汇总范围：会话、界面、渠道、外部协作、Agent 机制与工程结构；外部平台、应用交互和运行性能沿用来源中的验证边界
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

DeepSeek-Harness 是本地 Host 上运行的 Agent Harness。CLI、Web 和 Electron 用配置组合选择插件，TypeScript / Python SDK 和 ACP 另向程序或外部客户端提供会话入口。Agent Loop 执行模型和工具回合；会话日志记录输入、步骤与输出，客户端按事件派生会话界面。仓库结构和装配见[仓库分布](../仓库分布/DeepSeek-Harness-仓库分布调查笔记.md)与[应用界面基础设施](../应用界面基础设施/DeepSeek-Harness-应用界面基础设施调查笔记.md)。

## 功能能力摘要

### 会话与消息

- **会话、恢复与分叉。** v4 逻辑事件记录会话历史。SessionData 承接创建、恢复、分叉，运行时 Store 发布活动会话；持久化服务在写打开时处理上轮中断收口。基座默认 JSONL。SQLite 是可替换后端，支持按需接管旧 JSONL、共享 fork 前缀与冷归档。普通分叉有独立会话身份；侧聊记录来源并跟随来源面板展示。见[会话与消息管理](../会话与消息管理/DeepSeek-Harness-会话与消息管理调查笔记.md)。
- **工作台与输入。** 每会话的 Lexical 编辑器持有草稿，方向键可召回已加载历史中的人类提示词。启用侧聊插件后，可在主会话发起并在右栏打开旧侧聊；会话回流由 Remote 订阅送到独立客户端对象，再投影为消息与工具卡片。见 [Chat UI](<../Chat UI/DeepSeek-Harness-ChatUI调查笔记.md>)。
- **导出与实时分享。** Web 会话头可复制 Markdown 或下载带附件的 v4 日志 ZIP。实验性 Liveshare 的链接由 Host 和 Relay 持续提供会话，分享可以控制访问、到期、撤销和分叉；通过 Remote 可加入同一工作区的多个源会话。查看与可写档位都允许提示词，差别是查看者驱动的回合能否写入工作区。见[对话导出与分享](../对话导出与分享/DeepSeek-Harness-对话导出与分享调查笔记.md)。

### Agent 运行时与外部协作

- **外部执行与反向控制。** 外部子代理封装 ACP、Claude Code、Codex 与 DSH SDK 等进程，宿主接收激活与完成信号；ACP 服务端则供外部客户端驱动宿主会话。两条路径的进程与工具循环归属不同。SSH 提供宿主工具能力的远程执行域。见[外部执行体与应用协作](../外部执行体与应用协作/DeepSeek-Harness-外部执行体与应用协作调查笔记.md)。
- **业务账号与外部消息。** 飞书等连接器可由本地 CLI 持有账号，Notion 等可经 MCP OAuth 托管，另有 profile 级自定义 MCP 管理面。IM 机器人独立持有平台应用身份；入站按来源规则接纳，持久化投递意图映射到本地会话，出站受可写绑定约束。见[外部执行体与应用协作：对外协作面](../外部执行体与应用协作/DeepSeek-Harness-外部执行体与应用协作调查笔记.md#6-对外协作面)。

### 渠道与调度

- **模型路线。** DeepSeek API Key、DeepSeek 账号和 pi-ai adapter 分别装配。pi-ai 可从模型设置字典或独立部署行注册路由，并提供受支持的目录登录；当前依赖为 1.8.0。显式协议支持 OpenAI Completions / Responses、Anthropic Messages、Gemini Generative AI。Web 可探测模型并采用，失败恢复由宿主按当前路线控制。见 [LLM 渠道管理](../LLM渠道管理/DeepSeek-Harness-LLM渠道管理调查笔记.md)。
- **任务调度。** 早期快照记录了 Host 级 schedule、程序化任务和会话级 goal。适用条件与任务完成语义以[独特功能](../独特功能/DeepSeek-Harness-独特功能调查笔记.md)的相应快照为准。

### 角色、上下文与生成

- **循环与输入恢复。** Agent Loop 在回合内按步骤执行，认领消息后到步骤开启前留有可恢复状态；出错或重启可归还尚未消费的输入。见 [Chat](../Chat/DeepSeek-Harness-Chat调查笔记.md)。
- **请求与上下文。** 按命名 section 提交系统指令增量。切换模型时先按新路线估算压力，需要摘要时默认使用最近实际答复的路线。见[对话请求与上下文](../对话请求与上下文/DeepSeek-Harness-对话请求与上下文调查笔记.md)。
- **生成交付与渲染。** 已完成回答可派生动作卡，用户提交后由宿主执行获准操作，结果随会话保存。文件型 HTML 交付物可单独预览。消息正文以流式 GFM 和收口 TeX 处理，并按围栏语言选择插件视图。见[生成式输出与运行时](../生成式输出与运行时/DeepSeek-Harness-生成式输出与运行时调查笔记.md)和[消息渲染器](../消息渲染器/DeepSeek-Harness-消息渲染器调查笔记.md)。

Preset 角色、工具管线与独特功能在较早快照中有完整专题。角色专题覆盖 preset 和资源绑定；工具专题覆盖注册、审批与 PTC；独特功能专题记录自省与插件安装、计划模式、目标和团队任务板。对应快照见下表。

## 工程与基础设施摘要

- **仓库规模。** 统一脚本识别 25,279 个 Git 跟踪文件；9,885 个源码文件、2,078,694 物理行；6,168 个文档文件；5,593 个测试模式匹配文件、1,169,926 测试源码行。TypeScript / TSX 占 93.5% 的源码行。工作区由包组、应用、原生代码、vendor 和 SDK 等部分组成，IM 源码包独立纳入 workspace。见[仓库分布](../仓库分布/DeepSeek-Harness-仓库分布调查笔记.md)。
- **界面装配。** Web 有 Host 与浏览器插件两棵装配树。React 19 由立即加载的 `ui-react` 行供给；插件可分别选择同源 iframe 脚本环境、包级 CSS 作用域。Host 仍根据连接身份和 Remote 策略授权。见[应用界面基础设施](../应用界面基础设施/DeepSeek-Harness-应用界面基础设施调查笔记.md)。

## 验证边界

来源以代码证据为主。当前专题已追到入口、状态和结果处理；浏览器视觉与键盘、真实 Provider、OAuth / IM / Relay、冷存储迁移、跨平台性能仍需相应环境验证。旧快照的专题结论按表中版本使用。

## 来源笔记索引

| 专题 | 代码快照 |
| --- | --- |
| [仓库分布](../仓库分布/DeepSeek-Harness-仓库分布调查笔记.md)、[会话与消息管理](../会话与消息管理/DeepSeek-Harness-会话与消息管理调查笔记.md)、[对话导出与分享](../对话导出与分享/DeepSeek-Harness-对话导出与分享调查笔记.md) | `da0d9842537f4ce472691d53ad9467eaa5a0b0a8` |
| [Chat UI](<../Chat UI/DeepSeek-Harness-ChatUI调查笔记.md>)、[应用界面基础设施](../应用界面基础设施/DeepSeek-Harness-应用界面基础设施调查笔记.md)、[LLM 渠道管理](../LLM渠道管理/DeepSeek-Harness-LLM渠道管理调查笔记.md)、[外部执行体与应用协作](../外部执行体与应用协作/DeepSeek-Harness-外部执行体与应用协作调查笔记.md) | 同上 |
| [Chat](../Chat/DeepSeek-Harness-Chat调查笔记.md)、[对话请求与上下文](../对话请求与上下文/DeepSeek-Harness-对话请求与上下文调查笔记.md)、[生成式输出与运行时](../生成式输出与运行时/DeepSeek-Harness-生成式输出与运行时调查笔记.md)、[消息渲染器](../消息渲染器/DeepSeek-Harness-消息渲染器调查笔记.md) | 同上 |
| [Agent 角色](../Agent角色/DeepSeek-Harness-Agent角色调查笔记.md)、[Agent 工具](../Agent工具/DeepSeek-Harness-Agent工具调查笔记.md)、[独特功能](../独特功能/DeepSeek-Harness-独特功能调查笔记.md) | `8bd073392eef6f54e921a093b95076248eb08cbb` |
