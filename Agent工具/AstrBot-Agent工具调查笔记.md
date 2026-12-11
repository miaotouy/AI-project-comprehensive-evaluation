# AstrBot Agent工具调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：工具来源、资源选择、原生循环、MCP、Skill、子 Agent、计算机执行域、结果预算和取消；静态调查
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 的原生工具循环由运行时会话托管，工具目录由角色、插件准入和能力设置共同构建。内置工具、插件、MCP 和 Skill 共用本回合请求边界，执行时再分流到本地函数、MCP 服务、委派会话和计算机后端。主链见 `astrbot/core/astr_agent_runtime/main_agent/builder.py:build_main_agent`。

角色选择采用带来源的资源身份，区分插件、MCP、内置工具与本地 Skill。MCP 暴露给模型的名称带服务器命名空间，调用时仍转回服务端原始工具名；目录筛选和真实执行分开承担职责。

## 目录构建与完整主链

```text
Core 解析当前输入允许的插件工具与 Skill
  -> 角色按来源选择资源 -> 插件过滤 -> 添加运行时内置能力
  -> ToolSet 转换为模型协议 -> 模型返回工具调用
  -> 当前目录查找与参数处理 -> FunctionToolExecutor 分流
  -> 结果转换、长结果落盘、图片预算 -> tool 消息和事件
  -> 上下文确认 -> 下一次模型请求 / 回合收口
```

| 来源 | 发现与注入 | 实际执行 |
|---|---|---|
| 插件函数 | 装饰器与插件能力集合，受当前输入和角色筛选 | Python 服务进程中调用 handler |
| 运行时内置 | 按联网、定时、群历史、计算机与委派设置添加 | 内置执行器或对应后端 |
| MCP | 连接后取得服务端 schema，再封装成工具 | stdio、SSE 或 Streamable HTTP 客户端 |
| Skill | 扫描本地、插件、工作区及沙箱资源，生成提示和读取能力 | 后续依赖文件、shell、Python 或沙箱工具 |
| 子 Agent | 复用配置引用或 handoff 工具 | 运行时子会话和委派服务 |

来源身份与同名筛选见 `astrbot/core/resource_settings.py:ResourceRef、resolve_tools`。选择为空值时继承可用资源，显式列表可选择单项或来源分组；最终仍按模型名去重并检查激活状态。

## 协议、解析与参数边界

工具集合提供 OpenAI、Anthropic 和 Google GenAI 的 schema 转换，Provider 将原生工具调用映射回内部结构。完整 schema 与按需展示 schema 两种模式由原生执行配置控制。定义见 `astrbot/core/agent/tool.py:ToolSet`。

工具 schema 在声明时校验其 JSON Schema 结构。调用时 runner 在当前工具集合中查找名称并检查激活状态；插件 handler 的参数按声明属性过滤，Python 调用报告参数不匹配。通用执行路径本次未找到对每次调用参数执行完整 JSON Schema 校验；工具自身、SDK 或服务端可能另有验证。证据见 `astrbot/core/agent/runners/tool_loop_agent_runner.py:_handle_function_tools` 与 `astrbot/core/star/tool_execution.py:call_local_llm_tool`。

## 循环、预算与结果处理

默认最大 128 步、单工具超时 120 秒，工具可声明自己的超时；shell 会话轮询还根据请求等待时间扩大可用窗口。达到步数上限后 runner 尝试最终回复。默认配置见 `astrbot/core/config/agent_runner.py:AGENT_RUNNER_CONFIG_DEFAULTS`。

普通工具调用在当前模型返回的顺序中逐项处理，显式后台工具和后台 handoff 另建任务。runner 记录重复调用并附加收口指令；配置了溢出目录和读取工具后，超过估算 27500 token 的文本转成文件，并保留约 7000 token 预览；图片经缓存、缩放和每批 2 MiB 预算后进入上下文。处理见 `astrbot/core/agent/runners/tool_loop_agent_runner.py:prepare_tool_result、append_tool_result_images`。

本地工具可直接设置平台消息并返回空值。该空值被执行器透传，runner 随即结束循环；直接发送失败仍记录错误并沿该分支收口。具体语义见 `astrbot/core/astr_agent_runtime/tool_executor.py:FunctionToolExecutor._execute_local`。

## MCP 的身份、连接与重试

模型侧工具名称采用服务器命名空间与工具名组合。服务器名或工具名存在字符、长度约束时使用规范化与摘要后缀区分；实际调用保留原始 MCP 名称。实现见 `astrbot/core/agent/mcp_client.py:MCPTool.server_namespace`。

连接层管理会话、超时、关闭与断线重连，调用重连有独立预算。stdio 命令经过允许/拒绝规则和参数检查，允许的解释器或包运行器仍会执行相应代码，执行权限来自 AstrBot 宿主进程。远端服务的资源和业务授权由对应服务负责。

## 授权与执行域

| 场景 | 条件与行为 | 执行边界 |
|---|---|---|
| 插件与普通本地工具 | 输入准入、插件范围、角色选择和激活状态决定暴露 | Python 服务进程权限 |
| Local 计算机工具 | 按调用者 member/admin 解析文件、执行和联网策略 | 默认 member 可访问工作区文件但关闭执行；默认 admin 可执行并访问宿主 |
| 受限 Local 执行 | 允许执行且限制联网或文件范围时，要求操作系统进程隔离 | Linux bubblewrap、macOS Seatbelt、Windows AppContainer 后端 |
| 远端 sandbox | 配置后端并按管理员条件与平台身份取得实例 | 容器/桌面环境、TTL 与会话复用 |

Local 策略与隔离需求见 `astrbot/core/astr_agent_runtime/tools/computer_tools/util.py:LocalPermissionPolicy`。默认值见 `astrbot/core/config/default.py:get_local_permission_defaults`。隔离后端缺失或探测失败时，需要隔离的执行路径报告原因与恢复动作。

本次在工具目录、执行器和计算机策略中确认的是准入与执行权限控制；通用逐次人工审批状态机尚未找到。安全提示和工具调用展示各有职责，权限仍由实际执行路径检查。

## 子 Agent、后台任务与持续性

子 Agent 服务以调用者作用域管理 Agent、任务和交付记录，原生子会话共用对话事件存储；委派输入保留调用者能力和权限，返回结果可交父会话。相关实现见 `astrbot/core/astr_agent_runtime/subagents/service.py:SubAgentService` 与 `astrbot/core/astr_agent_runtime/delegated_session.py`。

后台工具完成后重新唤醒原运行时会话，沿用来源权限、插件限制与停止信号。执行中的任务保留在注册表和运行时内存；持久上下文和子 Agent 记录用于状态恢复，重启时在途执行的结算行为需结合具体服务检查。后台完整生命周期见[后台任务笔记](../主动Agent与后台任务/AstrBot-主动Agent与后台任务调查笔记.md)。

## 设计取舍与未验证事项

统一请求目录便于按角色和来源组合能力；插件进程、stdio 服务、本机受限进程与远端沙箱拥有不同执行边界。Skill 提示、目录过滤与执行权限分层实现，调查时需沿最终执行域分别判断。

未运行恶意参数、MCP 重连、真实进程隔离、后台取消、超长结果和子会话重启。现有测试集中于工具循环、资源选择、会话与沙箱行为，本次未运行测试套件。

## 关键源码索引

- `astrbot/core/agent/tool.py:ToolSchema、FunctionTool、ToolSet`：声明与协议。
- `astrbot/core/astr_agent_runtime/tool_executor.py:FunctionToolExecutor`：实际执行分流。
- `astrbot/core/astr_agent_runtime/computer/computer_client.py`：实例与 Skill 同步。
- `astrbot/core/skills/skill_manager.py:SkillManager`：Skill 来源、目录与导入。
