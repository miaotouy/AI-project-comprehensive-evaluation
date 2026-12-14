# Dify Agent 工具调查笔记

> 调查对象：`https://github.com/langgenius/dify`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`156d880f1406b5d66e5db44e41686bab15a3d9b4`（分支：`main`）
>
> 调查方式：静态追踪工具 Provider、传统 function-calling、Agent v2 的工具目录、调用限额、执行回调与运行日志
>
> 调查范围：内置、自定义 API、插件、MCP、workflow 工具，以及 Agent v2 的按需媒体读取和运行时旁路；具体插件实现与远端服务兼容性未验证
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Dify 将工具管理、模型可见工具目录和实际调用拆开。传统 Agent 在 API 进程内驱动模型循环，通过 ToolEngine 串行调用并回填 observation。Agent v2 在独立 Python 服务内运行 Pydantic AI 循环：核心工具经内部 API 回到 Dify，插件工具由插件客户端转交 Plugin Daemon。当前快照还为所配置的核心工具和插件工具加入每 run 调用限额，能在执行前区分参数无效、重复调用和配额耗尽；这些结果可进入工具活动记录。

```text
工作区 Provider / Agent 已保存的配置
  -> 解析凭据与参数，生成本轮工具 schema
  -> 模型返回工具调用
  -> 传统路径用 ToolEngine 执行；v2 先校验并预留配置的额度，再交给工具执行端
  -> observation 回填模型，工具活动进入消息或工作流节点记录
```

## 工具来源、可见性与凭据

工作区内置定义、租户 API 工具、插件声明、MCP 远端目录和 Workflow Tool 分别由对应 Provider controller 转成统一工具。ToolManager 根据来源解析运行工具与凭据，执行中心把工具结果物化为 observation、文件等产物（`api/core/tools/tool_manager.py:224-421`）。公开聊天取得的是运行结果；Provider 配置和凭据在服务端解析。

控制台负责注册、更新和删除 Provider。Workflow Tool 服务在保存时串行化与应用发布的竞争，检查名称或来源应用冲突，把来源 workflow 的版本写入工具记录；重新同步时更新版本（`api/services/tools/workflow_tools_manage_service.py:59-219`）。本次在创建和更新的可执行路径中未找到人工输入节点拒绝分支；被调用的子图触发人工暂停时的交付行为仍待验证。

MCP 的管理服务准备认证头和 OAuth 凭据，实际调用由远端 MCP 工具适配器发起。控制台详情、变更和认证入口检查工作区 MCP 管理权限；列表是独立入口，勿把详情的共用权限推及列表（`api/controllers/console/workspace/tool_providers.py:1548-1664`）。远端协议、真实续令牌和网络错误反馈未运行验证。

### Agent v2 的模型工具目录

目录构建从启用项开始。指定单个工具时按声明找目标；Provider 级条目会展开可用工具，并避开已显式选择的同源项。构建器解析 MCP Provider 引用与凭据，把用户填写的固定参数与模型可填写参数分开；声明缺失、凭据无效和模型可见重名各有独立配置错误（`api/core/workflow/nodes/agent_v2/dify_tools_builder.py` 的 `build_layers`）。Provider 范围选择和调用额度作用于不同层：前者确定能看到什么，后者确定本次运行还能执行几次。

## 循环、验证和执行边界

传统 function-calling 将目录交给模型适配层。模型回复包含工具调用时，Runner 按返回顺序处理，写入 thought，再将 observation 包成工具消息带入下一次请求；最后一轮撤掉工具定义以收口。上限按应用的配置值最多取到 99，再加一次收口机会（`api/core/agent/fc_agent_runner.py:138-174`、`:241-357`）。ToolEngine 负责参数与调用交接，并把二进制结果保存成消息文件（`api/core/tools/tool_engine.py` 的 `agent_invoke`）。

Agent v2 用 Pydantic AI 原生工具定义和调用结果驱动循环。运行入口将历史交给模型适配器，默认一小时超时，并给每 run 500 次模型请求的预算；额度按模型请求计数，可以与一轮请求里的多个工具调用并存（`dify-agent/src/dify_agent/runtime/runner.py:342-451`）。工具声明与验证仍经过对应工具层，循环预算和工具调用限额分别计算。

| 调用路径 | 执行位置与交接 |
| --- | --- |
| v2 核心工具 | Python Agent 经受保护的内部接口交回 Dify；服务核对应用租户、解析运行配置，转换执行结果。见 `api/services/agent/tool_inner_service.py` 的 `invoke`。 |
| v2 插件工具 | 工具层整理模型参数、固定参数和文件定位，再经插件客户端请求 daemon。见 `dify-agent/src/dify_agent/layers/dify_plugin/tools_layer.py:147-226`。 |
| MCP、API、Workflow Tool | MCP/API 可进一步跨进程或跨网络；Workflow Tool 通过固定的来源版本作为子图执行。传统路径仍以 ToolEngine 的观察值和文件契约回填。 |
| 带平台 CLI 的沙箱会话 | Python shell 层在有运行授权及隧道时提供 difyctl 集成，Go 程序负责反向代理。它走 CLI/OpenAPI 的资源权限，独立于上述核心/插件工具的逐工具额度。见 `dify-agent-runtime/internal/tunnel/tunnel.go:599-710`。 |

### 每 run 调用额度与工具状态

配置的限额由 Agent 运行端执行。核心工具和插件先校验参数与执行上下文，再向本次运行的额度对象申请预留。额度按稳定工具身份记账，同一工具展开为多个可见名称时可共用一份额度。重复的原生调用 ID 或额度耗尽会返回拒绝 observation，不再派发；派发后工具报告失败仍保留已预留次数。参数在预留前被拒绝则不消耗额度（`dify-agent/src/dify_agent/runtime/tool_call_limits.py:59-144`；工具层调用见 `dify-agent/src/dify_agent/layers/dify_core_tools/layer.py:109-148`）。

停止或超时会关闭新的预留，再封存已有记录。工具活动投影把结果、调用额度和运行终止时悬空的条目收口；历史修复将已中断的调用与后续模型消息配对，便于新一轮继续。预留防止同一 run 的重复派发，已经调用的外部服务仍按其自身契约处理副作用（`dify-agent/src/dify_agent/runtime/runner.py:402-451`）。工作流端的实时、历史投影见 [生成式输出与运行时](../生成式输出与运行时/Dify-生成式输出与运行时调查笔记.md)。

### 文件、媒体与回注预算

传统工具通过 observation 回填世界状态，附件另有消息文件记录。v2 插件产出的文件先作为引用出现；启用媒体层后，模型可经 `read_media` 按需取得受控的多模态内容。读取检查模型模态与文件大小，请求前只保留最近四个活跃媒体条目，较早内容折叠成文本。若模型在首块输出前拒绝该类型的附件，模型适配器可折叠后重试一次（`dify-agent/src/dify_agent/layers/read_media/layer.py:100-202`；`dify-agent/src/dify_agent/adapters/llm/model.py:207-243`）。这个预算针对媒体回注；通用文本 observation 的统一字符或 token 上限仍待逐来源核对。

## 审批与调查边界

工作区权限控制对象管理和凭据，运行端用目录配置及调用额度决定是否派发。就所核对的传统 ToolEngine、v2 核心和插件分支，未发现每次调用须等待用户批准的通用交互。人工输入在图中有独立暂停与恢复对象，CLI 工具的配置准入与普通工具调用分别处理。已核对的 Agent v2 模块注册表也未登记 `ask_human` 延迟工具。

静态证据覆盖从工具发现到模型回注、Agent 循环收口和工作流日志交接。实际模型输出、Plugin Daemon、MCP OAuth、沙箱代理和外部副作用尚未联调；各类工具文本输出上限及服务重启后的完整恢复策略，也留待专项核对。

## 关键源码索引

- `api/core/tools/tool_manager.py`、`api/core/tools/tool_engine.py`：传统工具装配、调用和结果转换。
- `api/controllers/inner_api/agent/tools.py`：Agent v2 核心工具的内部回调入口。
- `dify-agent/src/dify_agent/runtime/runner.py`、`dify-agent/src/dify_agent/layers/tool_call_limits.py`：运行循环、预算和工具额度接入。
- [Dify 已调查能力汇总](../已调查能力汇总/Dify-已调查能力汇总.md)：工具、会话与工作流的能力边界。
