# AstrBot 会话与消息管理调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：会话身份、事件日志、WebChat 展示投影、编辑分支、列表搜索、配置绑定与数据迁移；未启动服务
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 将平台会话、模型对话和 WebChat 展示消息分开管理。平台来源标识用于定位聊天目标，一项平台会话可保存和切换多个模型对话；模型上下文由有序事件投影，WebChat 展示消息另存并关联上下文位置。核心实现见 `astrbot/core/conversation_mgr.py:ConversationManager` 与 `astrbot/core/db/conversation.py:ConversationStore`。

事件存储同时承接消息追加、上下文替换、回合生命周期和分支选择。旧插件接口读取到的 history JSON 是兼容投影；当前原生执行路径通过事件写入器在继续模型或工具处理前确认上下文提交。

## 身份、模型与事实源

平台会话由平台实例、消息类型和 session ID 组成；解析只在前两处分隔，保留 session ID 中的冒号。WebChat 将用户名与界面会话 ID 纳入平台来源。定义见 `astrbot/core/platform/message_session.py:MessageSession`。

| 对象 | 存储与语义 |
|---|---|
| 对话元数据 | `ConversationV3` 保存对话 ID、UMO、平台、标题、角色引用与时间 |
| 对话事件 | `ConversationEvent` 以对话内递增序号排序，事件 ID 唯一，保存类型、版本、载荷与时间 |
| 当前对话选择 | 会话偏好保存选中的对话 ID，管理器维护缓存并负责创建、切换与删除 |
| WebChat 显示记录 | 平台会话与消息历史保存用户、助手、附件和结构化 parts |
| 侧线程与分组 | 线程记录父消息及上下文位置；项目表和关联表组织 WebChat 会话 |

实体位于 `astrbot/core/db/po.py`。模型消息中的工具调用、工具结果、多模态 part 与内部保存标记由上下文投影处理；显示记录保留过程和界面所需信息。

## 完整写入与读取主链

```text
选择或创建对话 -> read_for_execution 读取元数据、版本与消息投影
  -> ConversationEventWriter 绑定当前上下文位置
  -> 回合开始、用户/助手/工具消息、压缩或插件历史变更
  -> ConversationStore.append 在事务内校验并追加事件
  -> 同事务更新 WebChat 上下文关联
  -> 读取时重新投影当前上下文 -> 兼容 history / 原生运行输入
```

上下文事件主要分为消息追加和整体重基。重基表达压缩、重置、旧接口替换或快照；消息追加携带它所接续的上下文位置。读取按所选上下文链构建消息序列，运行事件仍保留在日志中。机制见 `astrbot/core/db/conversation.py:project、append`。

## 一致性、流式与恢复

写入器持有已确认版本和待提交变更。提交带期望上下文叶位置，存储层检查并发冲突和事件身份；存储失败抛出持久化错误，原生执行主链将其作为执行失败处理。稳定事件 ID 用于识别重复提交，工具副作用与存储冲突分别处理。见 `astrbot/core/agent/conversation_events.py:ConversationEventWriter.flush`。

WebChat 上下文关联在事件事务内维护，用户消息关联本回合首个用户上下文位置，助手展示关联后续助手位置；显示关联失败会连同事件提交一起回滚。实现见 `astrbot/core/db/webchat_projection.py:project_webchat_event_links`。

流式视图通过 WebChat 服务累计 parts 并保存展示记录；服务端生成任务在内存拥有生产者与订阅者。浏览器刷新后先加载历史，再以任务 ID 订阅累计快照。对话日志支持上下文恢复；活动协程、排队输入与订阅连接属于进程运行状态。

## 编辑、重生成与侧线程

| 用户动作 | 数据变化 | 前提与边界 |
|---|---|---|
| 编辑用户消息 | 更新展示内容并回退到对应上下文边界，再提交后续输入 | 需要展示记录与上下文事件关联 |
| 重生成助手回复 | 依据历史事件位置恢复请求上下文，重新执行 | 服务返回历史操作可用性及失败原因 |
| 从选中文字创建侧线程 | 保存父消息与选区，派生独立对话并绑定线程 UMO | 父消息必须为当前用户拥有会话中的助手消息 |
| 管理端修改历史 | 规范化输入后通过写入器保存替换历史 | 使用已读版本进行提交 |

线程复用按父消息和选区查询已有记录；源上下文已回收时，服务删除新建的线程记录并报告历史上下文不可用。具体路径见 `astrbot/dashboard/services/chat_service.py:create_thread、update_message、prepare_regenerate_message_payload`。

底层还提供分支选择和上下文可用性查询。历史上下文能否恢复取决于日志中可用的上下文正文及回收策略；界面根据服务返回能力启用编辑、重试或线程动作。见 `astrbot/core/db/conversation.py:get_context_availability、select_branch、rewind_webchat`。

## 列表、搜索与生命周期

管理器提供新建、切换、重命名、删除和按平台/用户筛选对话。WebChat 自己管理展示会话、项目分组、分页消息和附件，删除会话时同步清理线程及交互卡。会话查询路径见 `astrbot/dashboard/services/chat_service.py:get_sessions、get_session、delete_session_internal`。

SQLite 查询中存在标题和内容匹配条件，搜索结果基于持久化数据；全文索引与浏览器定位需分别看查询和界面消费。UMO 自动名称、用户别名与发送者记录服务于识别聊天来源，命名变更保留原身份键。

配置档案和会话显式覆盖由会话绑定统一解析。模型、角色、知识库和插件通常保存引用，执行时解析当前配置；持久消息保留实际内容，运行事件与用量记录补充执行信息。实现见 `astrbot/core/session_overrides.py:apply_overrides`。

## 迁移、交换与设计取舍

数据库保留旧数据模型供迁移，迁移逻辑位于 `astrbot/core/db/migration/`；现有对话管理接口输出兼容结构，原生会话与子 Agent 则共用事件存储。事件日志保留上下文变更来源，代价是读取需要投影并处理历史正文可用性。

JSONL 导出取得当前对话投影，整库备份覆盖数据库与文件资产；两者的内容和恢复粒度见[导出笔记](../对话导出与分享/AstrBot-对话导出与分享调查笔记.md)。

## 未验证事项

未运行旧库迁移、并发冲突、事件重复提交、崩溃恢复和历史正文回收场景。索引查询的实际性能、刷新重连时序和附件缺失处理尚待运行观察。

## 关键源码索引

- `astrbot/core/db/conversation.py:ConversationStore`：投影、追加、分支与回收边界。
- `astrbot/core/conversation_mgr.py:create_event_writer、fork_conversation`：兼容接口与派生。
- `astrbot/core/astr_agent_runtime/session.py:NativeAgentSession`：执行与历史结算。
- `astrbot/dashboard/services/conversation_service.py:update_history`：管理端历史替换。
