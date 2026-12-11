# AstrBot Agent角色配置调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：人格与运行配置、管理入口、会话覆盖、工具和 Skill 资源选择、提示拼装、子 Agent 配置引用与导入边界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 将人格和 Agent 执行配置分开组织。Persona 管理人格提示、示例对话、工具/Skill 选择和错误回复；运行配置指定 runtime 及其模型、压缩、步数等参数。会话绑定在配置档案上叠加显式覆盖，执行时解析有效人格。实现见 `astrbot/core/persona_mgr.py:PersonaManager.resolve_selected_persona`。

角色的工具和 Skill 选择可以携带来源身份，避免只用显示名指向同名资源。内置运行时、插件能力与角色选择在请求构建阶段汇合，角色自身保存引用，实际工具能力继续受准入和执行权限约束。

## 对象与存储

| 对象 | 内容 | 权威 |
|---|---|---|
| Persona | 名称、提示、示例对话、工具、Skill、错误回复与分组排序 | SQLite Persona 与文件夹记录，管理器维护运行投影 |
| 内联 Agent 配置 | runtime 与 runtime 专属配置 | 配置档案中的 agent 对象 |
| 可复用 Agent 配置 | 稳定配置 ID、名称、描述、启用和执行配置 | AgentConfigRecord 与配置存储 |
| 会话绑定 | 基础配置档案及允许的字段覆盖 | 会话偏好，执行时与当前档案合并 |

可复用执行配置定义见 `astrbot/core/agent/config.py:StoredAgentConfig`。人格数据模型见 `astrbot/core/db/po.py:Persona、PersonaFolder`。

## 完整生效主链

```text
Dashboard / 命令设置人格 -> PersonaManager 保存并刷新
  -> 平台 UMO 解析配置档案与会话覆盖
  -> 原生主会话准备请求 -> resolve_selected_persona
  -> 人格提示、示例对话 -> 来源化工具与 Skill 选择
  -> 工作区、知识库和其他能力 -> 请求钩子 -> Provider
```

人格解析优先读取当前消息作用域中的配置覆盖，或从会话绑定读取覆盖；原生 runtime 使用内嵌 persona 配置，其他 runtime 读取其约定字段。WebChat 的隐式系统默认另有专用人格提示，显式禁用人格的选项会保留其禁用语义。见 `astrbot/core/persona_mgr.py:resolve_selected_persona`。

## 配置生命周期与入口

管理器提供人格创建、编辑、删除、查询、文件夹树、移动与排序。Dashboard 的角色页消费这些接口；平台命令通过会话配置更新当前选择。人格删除和配置绑定对既有对话的影响需分别看持久引用与下次解析。

会话覆盖只接受规定的字段和类型；列表按整体替换，空值可移除覆盖并恢复继承。模型与人格选择集中在会话绑定中，底层保留对话人格字段供兼容读写。实现见 `astrbot/core/session_overrides.py:update_overrides、apply_overrides`。

模型、fallback、压缩和工具步数属于运行配置。默认原生执行最大 128 步、工具超时 120 秒；人格提示和示例对话由 Persona 承担。配置定义见 `astrbot/core/config/agent_runner.py:AGENT_RUNNER_CONFIG_DEFAULTS`。

## 提示、示例与能力拼装

人格提示追加到系统提示的人格区域，预处理后的示例对话插在历史之前。安全模式可把安全指令前置；工作区、知识库、联网和计算机能力随后各自添加内容。角色切换影响之后构建的请求，已写入历史的消息保留原内容。实现见 `astrbot/core/astr_agent_runtime/main_agent/persona.py:apply_persona`。

| 选择形式 | 运行含义 |
|---|---|
| 继承选择 | 使用当前可用且激活的资源 |
| 显式成员 | 按来源与资源名精确解析 |
| 来源分组 | 选取指定插件或 MCP 等来源的可用成员 |
| 旧名称列表 | 经兼容名称查找，精确选择先于同名兼容项 |

工具最终按模型名去重。Skill 按本地、插件、工作区与沙箱来源组织，工作区同名 Skill 有自己的覆盖规则；沙箱预置 Skill 与人格持久选择分开处理。定义见 `astrbot/core/resource_settings.py:SourceSelectionGroup、resolve_tools` 和 `astrbot/core/astr_agent_runtime/main_agent/persona.py:apply_skills`。

## 子 Agent 与配置复用

可复用配置通过 ID 单独寻址，子 Agent 服务据配置选择运行时和执行内容。父级调用者的授权与子任务上下文分别传递，原生子会话拥有独立对话历史。子 Agent 的管理和委派主链见[工具笔记](../Agent工具/AstrBot-Agent工具调查笔记.md)。

## 资产、兼容与运行可见性

Dashboard 提供人格 JSON 导入与导出。导入解析提示、示例和能力选择，名称冲突时附加后缀；导出由人格卡生成 JSON 文件。具体字段见 `dashboard/src/views/persona/PersonaManager.vue` 与 `PersonaCard.vue`。该配置以结构化人格为中心，本次在管理器与请求构建中未找到自动执行角色脚本或远程资源的链路。

运行准备事件和 trace 记录实际人格、模型与工具目录，聊天页面另有选择状态。对话元数据保存人格引用，历史文本和事件保留执行时实际写入的内容；完整人格配置快照需与这些引用区分。

## 设计取舍与未验证事项

人格、执行配置、会话覆盖和能力资源分层，使一个人格可被多种会话配置复用，也要求读者沿有效配置继续追到最终请求。跨来源同名资源通过稳定身份解析，旧名称仍提供兼容入口。

未运行角色导入往返、切换期间排队、缺失资源、插件停用、头像资源加载和多端配置同步。

## 关键源码索引

- `astrbot/core/persona_mgr.py:PersonaManager`：管理与选择。
- `astrbot/core/agent/config_store.py:AgentConfigStore`：可复用执行配置。
- `astrbot/core/resource_settings.py`：资源身份与选择语义。
- `astrbot/core/astr_agent_runtime/main_agent/persona.py`：最终提示和能力拼装。
