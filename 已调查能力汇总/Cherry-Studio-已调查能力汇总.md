# Cherry Studio 已调查能力汇总

> 汇总对象：`Cherry Studio（https://github.com/CherryHQ/cherry-studio）`
>
> 汇总更新日期：2026-12-11
>
> 依据：下列 16 份单项目调查笔记；聊天主链、Agent 工具和外部协作、生成式输出、仓库分布依据 `798ddb1f0fcfb852afacf025b6c4af0adb44e3b3`，其余专题依据 `e2fd716e569c73c1baa4ac226b6b0607792cdb9d`
>
> 汇总方法：按产品表面归并有共同主链的能力，结论沿用各来源的证据范围
>
> 汇总范围：桌面普通聊天、Agent 工作台、外部连接、输出与媒体、特色能力及工程组织；各专题的运行效果待验证
>
> 文档定位：按项目检索已调查能力摘要，不作为横向比较或整改依据

## 项目概览

Cherry Studio 是 Electron 桌面客户端。Home 面向普通模型对话，Agent 工作台将独立执行体连入会话与文件工作区。Code 页面管理第三方 CLI 和本地 Web 执行入口；IM 和配对设备可以从桌面之外与特定 Agent 会话交互。模型、文件和第三方程序各沿自己的接入链运行。

## 目标快照的机制

| 能力 | 已确认的实现 | 来源 |
| --- | --- | --- |
| 桌面对话与自定义会话分组 | 普通 Topic 和 Agent Session 共用交互框架，各自持久化消息树和活动节点。两侧均可用自定义组组织列表，分组与助手或 Agent 归属分开。 | [Chat](../Chat/Cherry-Studio-Chat调查笔记.md)、[Chat UI](<../Chat UI/Cherry-Studio-ChatUI调查笔记.md>)、[会话与消息管理](../会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md) |
| 请求与上下文 | 同一主进程锁协调请求准入和终态。普通对话从分支历史构建请求，支持多模型独立执行；Agent 会话将产品分支映射到 harness 的原生上下文。 | [对话请求与上下文](../对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md) |
| Agent 运行与工具 | 普通 Assistant 的工具循环在 AI SDK，内建 Agent 使用 Claude Code 或 Pi Durable，外部本地程序由独立驱动接入。共享命令策略提供拒绝或单次询问的判断，工具接入与执行隔离依运行时而异。 | [Agent 工具](../Agent工具/Cherry-Studio-Agent工具调查笔记.md) |
| Inline UI、HTML 与文件 | Inline UI 从工具输入绘制图表和表单，提交成为普通用户消息。HTML Artifact 用文本驱动隔离预览；Agent 文件可在工作区编辑；Outputs 从资料面板汇集跨会话交付物，Assistant 绘图也有独立索引。 | [生成式输出与运行时](../生成式输出与运行时/Cherry-Studio-生成式输出与运行时调查笔记.md) |
| 外部执行与远程控制 | Code CLI 可经外部终端启动，DeepSeek Harness 有单独 Web 入口。IM 路由到 Agent 会话；配对设备可使用 LAN 或 Relay，官方 Relay 有账号准入，并可协商点对点传输。 | [外部执行体与应用协作](../外部执行体与应用协作/Cherry-Studio-外部执行体与应用协作调查笔记.md) |
| 工程分布 | Electron 应用与内部包合仓；主进程、渲染进程和 UI 包是主要代码区域。统一统计覆盖 15,343 个 Git 跟踪文件，主语言为 TypeScript。 | [仓库分布](../仓库分布/Cherry-Studio-仓库分布调查笔记.md) |

## 既有专项与证据快照

以下结论来自旧快照的专题调查。具体入口、Provider 目录与跨平台细节以各笔记标注的代码快照为准。

| 专项 | 已调查的机制 | 来源 |
| --- | --- | --- |
| 角色 | Assistant 数据、系统提示词、模型偏好及外部工具配置，和 Agent 会话入口的区别。 | [Agent 角色配置](../Agent角色/Cherry-Studio-Agent角色配置调查笔记.md) |
| 模型渠道 | Provider 实例、端点与适配器路由、模型目录同步、多 Key、连接检查、配置导入与代理。 | [LLM 渠道管理](../LLM渠道管理/Cherry-Studio-LLM渠道管理调查笔记.md) |
| 对话交付 | 从会话与消息抽取内容，交给文本、图片、文档或第三方笔记工具的交付入口。 | [对话导出与分享](../对话导出与分享/Cherry-Studio-对话导出与分享调查笔记.md) |
| 媒体创作 | 绘图、工作流和外部媒体服务，生成任务的状态与产物交付。 | [媒体创作](../媒体创作/Cherry-Studio-媒体创作调查笔记.md) |
| 消息渲染 | UIMessage parts 分派、Markdown、虚拟列表、工具卡和附件投影；Inline UI 的目标快照单独见生成式输出笔记。 | [消息渲染器](../消息渲染器/Cherry-Studio-消息渲染调查笔记.md) |
| 检索增强 | 本地知识库的入库、查询、重排和结果注入，以及相关预算与作用域。 | [检索增强与认知编排](../检索增强与认知编排/Cherry-Studio-检索增强与认知编排调查笔记.md) |
| 桌面外壳 | 窗口、路由、IPC、偏好、主题与界面基础设施。 | [应用界面基础设施](../应用界面基础设施/Cherry-Studio-应用界面基础设施调查笔记.md) |
| 独立功能 | Mini Program、全局搜索、消息翻译、选中文本工具、截图及 OCR、本地语音和 Markdown Notes。 | [独特功能](../独特功能/Cherry-Studio-独特功能调查笔记.md) |

## 验证范围

各项由静态源码或统一统计支持。真实 Provider 的生成及取消、跨设备 Relay 与 P2P 的连接和重连、各 ACP 预设的程序启动与认证、系统权限和沙箱在目标平台的表现，以及拖放和表单的交互效果均待运行验证。
