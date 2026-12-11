# AstrBot 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：IM 控制表面、身份和回流、可移植按钮、平台生命周期及远端 Agent runner 的交接；未登录外部服务
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 的主要外部协作形态是 IM 控制与交互表面：外部平台承载账号、客户端和消息线程，AstrBot 负责 bot/app 连接、UMO 映射、Agent 执行、命令与结果投递。可移植按钮把用户点击转回普通事件流水线，形成双向控制闭环。

仓库还包含 Dify、Coze、百炼和 DeerFlow 等远端 Agent runner 接入。远端服务持有自己的运行与工具能力，AstrBot 转交输入、适配流并保存本地映射；应与仅提供模型推理的 Provider 分型。交接入口见 `astrbot/core/pipeline/process_stage/method/agent_sub_stages/third_party.py`。

## 接入角色与状态归属

| 对象 | 外部职责 | AstrBot 职责 |
|---|---|---|
| IM 平台 | 账号、bot 身份、消息客户端、线程和平台权限 | 连接、消息转换、会话路由、命令与回复 |
| 协议网关 | Satori/OneBot 等消息协议与平台连接 | 出站/入站连接、事件转换与状态管理 |
| 远端 Agent 应用 | 自有会话、工具循环、任务与服务凭据 | 请求准备、远端会话映射、流式消费和本地呈现 |
| 插件交互页面 | 插件提供页面内容和业务动作 | 受控 iframe、鉴权与事件回流 |

平台目录见 `astrbot/core/platform/sources/`，远端执行器见 `astrbot/core/agent/runners/`。

## IM 完整主链

```text
配置或交互式登录 bot/app -> 平台管理器启动 adapter
  -> webhook / socket / polling 入站
  -> AstrMessageEvent 与 UMO -> EventBus
  -> 普通准入、插件和 Agent 主链
  -> 消息组件链 -> 平台原生内容
  -> 用户按钮/命令/继续输入 -> 同一事件队列
```

UMO 包含平台实例、消息类型与会话 ID。群独立会话设置可进一步按发送者隔离，Telegram topic 等平台线程信息也参与会话身份。代码见 `astrbot/core/platform/message_session.py` 与 `astrbot/core/event_bus.py`。

群详情通过异步契约返回名称、头像、管理员或成员等信息，字段可用性随平台接口与权限变化。Lark 与 QQ 官方还使用缓存和超时保护群查询；基础契约见 `astrbot/core/platform/astr_message_event.py:get_group`。

## 按钮与交互回流

统一按钮行声明动作 ID、业务载荷、显示文本、链接或回调和有效期。支持平台转成原生按钮，其余平台按能力降级为文本/链接；各适配器分别承担转换。

```text
出站按钮 -> 保存业务载荷并生成短令牌
  -> 平台按钮点击 -> adapter 校验并解析
  -> ButtonInteraction -> 唤醒阶段检查有效期
  -> 仅匹配动作过滤器的插件处理 -> 平台回复
```

回调表同时有进程缓存和 SQLite 保存，重启后仍可按有效期验证。链接动作走平台浏览器语义。实现见 `astrbot/core/platform/button_interaction.py` 与 `astrbot/core/pipeline/waking_check/stage.py`。

插件消息卡的动作另有稳定视图、owner 与交互回执，进入鉴权 API 后再转成 UIInteraction；其主链见[输出运行时笔记](../生成式输出与运行时/AstrBot-生成式输出与运行时调查笔记.md)。

## 远端 Agent 执行与回流

远端执行配置保存 endpoint、应用/助手身份、Key、变量和超时。第三方分支准备历史、附件与查询，再调用对应 runner；返回的正文、引用、错误及最终结果统一成消息链。默认配置见 `astrbot/core/config/agent_runner.py:AGENT_RUNNER_CONFIG_DEFAULTS`。

Dify 保存平台来源对应的远端 conversation ID，后续输入继续传入该 ID；远端工作流与聊天模式分别处理。实现见 `astrbot/core/agent/runners/dify/dify_agent_runner.py`。DeerFlow 对流中的消息 ID 和无 ID 内容去重，远端事件与本地输出通过专用 runner 转换。

本地停止会关闭消费流并取消相关协程；取消是否进一步终止远端真实任务，需要核实每种服务的 stop API 与调用路径。本次未确认一套覆盖所有远端 runner 的持久任务接管和统一远端取消契约。

## 连接、凭据与治理

平台各自使用 token、app secret、签名或加密配置，部分提供扫码与注册流程。准入由白名单、群唤醒、限流和安全阶段共同完成，平台消息进入模型或工具前受当前会话能力约束。

平台停用或删除会终止 adapter，阻止该平台继续入队，并取消其在途流水线；服务根据操作结果清理关联数据，失败分支处理恢复。执行链见 `astrbot/dashboard/services/config_service.py` 与 `astrbot/core/event_bus.py:stop_platform`。

Satori、OneBot、长轮询和 webhook 各自承担心跳、重连或上游重投。与平台账号绑定的权限和限额继续由外部系统执行，凭据保存在服务端配置与数据资产中。

## 相邻类目交接与未验证事项

内建子 Agent 复用运行时，列入[Agent 工具](../Agent工具/AstrBot-Agent工具调查笔记.md)；时间触发与后台回流列入[后台任务](../主动Agent与后台任务/AstrBot-主动Agent与后台任务调查笔记.md)。IM 输入直接驱动 AstrBot 自己的会话，桌面客户端遥控属于另一种会话所有权模型。

未运行真实登录、签名、按钮、过期回调、群权限、断线重连、平台删除回滚及远端 Agent 取消/续接。

## 关键源码索引

- `astrbot/core/platform/manager.py`：平台生命周期。
- `astrbot/core/platform/sources/`：具体平台协议。
- `astrbot/core/message/components.py`：跨平台按钮契约。
- `astrbot/core/agent/runners/dify/`、`astrbot/core/agent/runners/deerflow/`：远端会话与事件。
