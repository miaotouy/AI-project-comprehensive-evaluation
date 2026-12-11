# AstrBot 独特功能调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：README 与功能入口盘点，重点覆盖会话计算机环境、主动运行和跨平台语音；通用能力回链既有类目
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 的产品辨识度来自以 IM 会话为中心组合 Agent、计算机环境和主动交付。会话级计算机环境与主动 Agent 已静态走通主链，跨平台语音作为辅助能力；多平台事件、消息投影和工具生态沿既有类目记录。

当前 README 强调内置 harness、插件、平台集成、Agent Sandbox 和 Web ChatUI。插件市场数量属于外部服务声明，本次只核实仓库内扩展机制。介绍依据见 `README.md:Key Features`。

## 候选与归属

| 候选 | 证据状态 | 主链与归属 |
|---|---|---|
| 会话计算机环境 | 主链确认 | Local/远端 booter、文件进出、Skill 同步与实例生命周期 |
| 主动 Agent | 主链确认 | 日程派发、条件唤醒、后台结果重入与平台交付 |
| 语音管道 | 主链确认，辅助贡献 | STT/TTS、WebChat 录音与平台音频组件 |
| 跨 IM 事件与消息投影 | 归并已有类目 | Chat、外部协作、消息渲染 |
| 插件、MCP 与 Skill | 归并已有类目 | 工具注册、资源身份、依赖与服务契约 |
| 插件交互视图与 HTML 预览 | 归并已有类目 | 生成式输出与 Chat UI |

## 能力卡一：会话计算机环境

**用户目标与触发**：模型在聊天过程中执行 shell、Python、文件、浏览器或桌面动作，持续使用同一会话环境。运行时配置决定关闭、Local 或 sandbox，默认关闭；实际调用还解析调用者权限。

```text
本回合工具目录 -> 计算机工具执行检查
  -> get_booter -> Local / 容器或桌面后端
  -> shell、Python、文件系统、GUI、浏览器接口
  -> 文件传入传出、工具结果回注
  -> Skill 同步与扫描 -> 会话复用 / 空闲回收 / 重置
```

实例按会话复用，容器和桌面后端可由 Shipyard、Shipyard Neo、CUA、Boxlite 等实现承载，接口抽象屏蔽后端差异。具体实例与同步入口见 `astrbot/core/astr_agent_runtime/computer/computer_client.py:get_booter、sync_skills_to_active_sandboxes`。

**持续性与用户控制**：环境生命周期由后端与管理器决定，CUA 有空闲回收，远端服务另有 TTL 等配置。内置 sandbox 命令可重置当前目标环境，文件结果可通过消息投递。环境被回收后，下一次按配置建立或取得实例。

**权限与资源**：Local 默认 member 只开放工作区文件且关闭执行；默认 admin 允许宿主执行和联网。启用受限执行时，按操作系统要求进程隔离后端。远端 sandbox 的管理条件、存储、网络和镜像能力取决于所选服务。策略见 `astrbot/core/astr_agent_runtime/tools/computer_tools/util.py:LocalPermissionPolicy`。

**独特性与证据边界**：会话环境、文件进出和 Skill 同步形成一体化工作单元，跨 IM 调用仍回到同一来源。主链为静态源码确认；容器服务和真实桌面操作尚未运行验证。

## 能力卡二：主动 Agent 与后台重入

**用户目标与触发**：让 Agent 按时间执行、在群聊条件成立时参与，或在后台工具完成后继续处理。事实对象分别是日程记录、平台事件和后台任务。

```text
规则到期 / 条件事件 / 后台完成
  -> 唤醒事件携带来源、目标与权限 -> 普通队列和准入
  -> 原生会话独立回合 -> 历史与工具循环
  -> 发送工具向平台交付 -> 回合结果与调度状态
```

日程持久化并在启动时重建调度，后台工具任务在进程内登记。后台回流可固定原运行时会话并继承来源权限，停止信号可阻止后续唤醒。日程派发状态与 Agent 终态分别记录。主链见 `astrbot/core/cron/manager.py` 和 `astrbot/core/agent_wakeup.py:wake_main_agent`。

**控制与取舍**：用户可管理规则和停止当前工作，群管理员有当前群作用域的任务管理路径。时间、后台和概率机制复用普通会话主链，实际任务可靠性仍受进程、平台和服务可用性影响。详细取消、恢复语义见[后台任务笔记](../主动Agent与后台任务/AstrBot-主动Agent与后台任务调查笔记.md)。

**独特性与证据边界**：主动执行可以直接向 IM 线程交付，工具完成后也能返回原会话继续判断。主链静态确认；无人值守长时间运行、重复触发和远端投递尚未验证。

## 能力卡三：跨平台语音管道

**用户目标与触发**：用户发送语音或在 WebChat 录音，系统转写后继续普通对话，回复可转成音频或流式语音。STT、TTS 和聊天模型有独立实例选择。

输入在预处理和语音服务中转为文本或音频内容，输出在语音处理与结果装饰中转成平台音频组件；WebChat 提供录音转写和直接音频两条路径。入口见 `dashboard/src/composables/useChatVoice.ts` 与 `astrbot/core/speech_output.py`。

**持续性与边界**：媒体文件和消息附件可持久化，录音协程和播放现场由浏览器管理。具体编码、流式能力和音质由 Provider 与平台决定。本次静态确认收发管道，未录音或调用语音服务。

**独特性**：主要价值是多平台复用同一语音处理链，按辅助贡献记录，协议种类数量单独受当前适配器快照约束。

## 归并能力与工程机制

多 IM 会话归一与按钮回流见[外部协作](../外部执行体与应用协作/AstrBot-外部执行体与应用协作调查笔记.md)，组件链和富 WebChat 投影见[消息渲染](../消息渲染器/AstrBot-消息渲染器调查笔记.md)。

扩展系统提供版本依赖、类型化插件服务和生命周期管理；这些机制支持工具与视图生态，独立功能计数沿现有统一维度归并。服务契约见 `astrbot/core/star/plugin_service.py:PluginServiceRegistry` 和 `service_contract.py`。

## 特色贡献统计与未验证事项

现有贡献族继续覆盖跨 IM 事件、消息投影、会话环境、主动 Agent、语音与子 Agent；同一主链的内部事件日志、资源身份和插件页面沿其所属机制记录。统计使用既有功能族口径。

未运行真实 IM、计算机环境、语音、无人值守日程、交互视图和插件服务热更新。外部服务效果、社区规模和性能属于独立观察维度。

## 关键源码索引

- `astrbot/core/astr_agent_runtime/main_agent/computer_use.py`：计算机能力装配。
- `astrbot/builtin_stars/builtin_commands/commands/sandbox.py`：环境控制。
- `astrbot/core/astr_agent_runtime/tool_executor.py`：后台工具与回流。
- `astrbot/core/provider/sources/`：语音等能力适配。
