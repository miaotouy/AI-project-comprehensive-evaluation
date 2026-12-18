# AIO Hub 会话与消息管理调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面会话、消息树、SQLite 仓储、任务日志、搜索、缓存、迁移与交换；移动端独立存储链未逐项调查
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

会话由共享后台的 SQLite 仓储拥有，前端维护可编辑投影和当前阅读位置。索引、正文、请求快照、有序生成日志与操作回执分开组织；树形关系继续表达分支，文本与思考以有序内容块保存。新建会话先作为内存草稿，首次发送时由后台事务物化。依据：`src/backend/chat/repository.ts:SessionRepository`、`src/backend/chat/generation-journal.ts:ChatGenerationJournal`。

## 系统边界与数据主链

```text
窗口创建草稿或读取会话目录
→ 按需获取会话详情和版本
→ 提交树操作、元数据命令或生成命令
→ 后台校验版本与操作身份
→ 同一事务写正文、派生索引、回执及相关日志
→ 返回新版本，通知窗口刷新投影
→ 后续打开从仓储读取，生成观察器补齐有序流
```

窗口与仓储的交接由 `src/tools/llm-chat/services/sessionPersistenceCoordinator.ts` 和 `src/shared/runtime/sessions.ts` 定义。后台事务入口见 `repository.ts:atomic`。

## 1. 会话、消息与绑定

会话包含轻量索引和按需读取的详情；详情保存节点字典、根节点、活动叶节点及分支关系。节点保存父指针、子节点和最近选择的子分支，因此线性列表与树图可读取同一棵树。字段定义见 `src/shared/chat/session.ts`、`src/shared/chat/types/message.ts`。

消息正文 `content` 是具有稳定 ID 的内容块数组，文本和思考按收到的顺序保留。导入旧字符串时，兼容转换器把正文与旧思考元数据转成对应内容块；正文检索、摘要和纯文本导出通过统一投影函数取数。依据：`src/shared/chat/message-parts.ts:50-80,108-119`。

会话保留角色绑定，历史节点还保存角色名、模型绑定、实际执行、用量和工具调用等元数据。媒体附件引用中央资产；生成时解析保存态角色和渠道，窗口当前选择与历史快照分别承担配置和追溯职责。依据：`src/backend/chat/generation-runtime.ts:accept`、`src/backend/chat/pipeline-runtime.ts:createScope`。

## 2. 仓储、版本与一致性

数据库位于应用数据目录下 `llm-chat/session-repository.sqlite`。正文表保存完整会话文档，独立表保存轻量头部与正文指纹；收藏夹等全局对象进入仓储 metadata。生成事件、流式内容、请求快照及压缩日志按各自查询粒度保存。建表及升级见 `src/backend/chat/repository.ts:initialize`。

| 机制 | 条件与行为 |
|---|---|
| 版本检查 | 修改以预期版本为条件，过期提交返回可定位错误 |
| 操作回执 | 操作身份与输入指纹共同识别重投，同一已接受动作返回既有结果 |
| 原子提交 | 会话正文、派生索引及相关接受记录在事务内一起提交 |
| 元数据更新 | 标题、收藏等通过专门命令修改，后台保留当前消息树 |
| 生成合并 | 每个会话有提交队列；模型与工具工作在提交队列之外执行，保存时合并已接受的并发分支 |

依据：`src/backend/chat/repository.ts:accepted`、`src/backend/chat/generation-session-runtime.ts:ChatGenerationSessionRuntime`。

前端收到新版本后更新投影；传输失败可以保留待确认操作，重试依赖回执去重。已接受任务的结果归后台所有，观察连接暂时失效只延迟显示。依据：`src/tools/llm-chat/services/backendGenerationObserver.ts:observe`。

## 3. 生命周期、分支与阅读现场

新建会话先在内存准备角色开场白、草稿和阅读状态。首条发送被后台接受时，草稿与生成任务一起物化；用户只浏览空草稿时，数据库无需先创建空会话。依据：`src/tools/llm-chat/stores/session/sessionLifecycleManager.ts`、`src/backend/chat/generation-session-runtime.ts:accept`。

目录默认按最近一次用户发言时间倒序排列，缺少该时间时回退到创建时间，同值按会话 ID 排序。仓储升级时从旧正文回填 `lastUserMessageAt`。后台在需要命名且回复成功完成后另行安排标题任务，标题更新和助手持续写入都不会把旧对话顶到列表前面。见 `src/backend/chat/repository.ts:284-297,740` 和 `src/backend/chat/single-node-runtime.ts:987-996`。

编辑、删除、启停和分支选择均以树操作表达；重新生成从指定节点建立助手分支，续写则以已有助手为目标。分支记忆控制回到树上某处时优先展示哪个后代；当前阅读位置也参与生成后的分支跟随，避免迟到结果强行改变阅读现场。依据：`src/shared/chat/treeMutations.ts`、`src/backend/chat/generation-queue.ts:followGenerationQueue`。

收藏及文件夹是索引级整理。删除、导入和归档恢复还要处理关联任务、快照及资源引用；后台恢复流程会先协调活动运行与仓储所有权。依据：`src/backend/chat/repository.ts`、`src/backend/repository-archive/restore.ts`。

会话文件另存于应用数据目录。后台用会话 ID 的摘要前 24 位定位 `chat-workspaces` 下的子目录，并检查规范化后的目录位置。聊天打开文件时按当前会话重建工作区范围，交给文件策略判断。目录定位依赖会话身份，与共享工具目录分开。见 `src/background-runtime/host/tool-work-directory.ts:11-28` 和 `src/backend/chat/workspace-file.ts:resolveWorkspaceFile`。

## 4. 搜索与缓存

跨会话搜索由后台读取仓储的可重建搜索投影，正文及思考通过统一文本函数取出，再返回消息命中和定位信息。FTS 查询与降级匹配由后台搜索层组织；结果可回到原会话节点。依据：`src/backend/chat/search-index.ts:SessionSearchIndex`、`search-runtime.ts`。

前端详情缓存按访问顺序回收，目标为最多 8 个或估算 64 MiB；当前会话、草稿、生成、压缩和待确认发送持有的详情优先保留。只有与成功保存基线一致的空闲详情才可释放，保存失败和脏编辑继续保留，同时清理相应撤销管理器。依据：`src/tools/llm-chat/stores/session/sessionLifecycleManager.ts:pruneSessionDetails`、`sessionDetailCache.ts`。

## 5. 流式日志、恢复与迁移

流日志同时保留稳定内容块、增量偏移和事件序号，窗口可携带游标读取后续变化。正文与流日志有不同更新粒度，最终化负责把完成内容与终态提交。存储结构见 `src/backend/chat/generation-journal.ts:GENERATION_SCHEMA`。

增量保存开启后，第一次达到保存条件时会提交会话，记录开始生成和首个 Token 的元数据。之后按配置间隔触发的同一路径只整理已写入的流日志。任务阶段变化与最终化仍有独立的会话写入。见 `src/backend/chat/execution/response-handler.ts:147-158` 和 `src/backend/chat/single-node-runtime.ts:133-141`。

后台启动检查尚处于排队、运行或等待审批的任务，将其标记为中断并保存说明。已经记录的内容可以重新展示；继续工作需要新的用户动作或任务。工具任务也有独立恢复结算，详见 [Agent 工具笔记](../Agent工具/AIO-Hub-Agent工具调查笔记.md)。依据：`generation-journal.ts:recover`。

仓储识别旧索引/单会话 JSON 并迁入数据库；升级旧数据库前创建备份，较新 schema 则提示更新应用。便携会话导入、原始消息和全仓储备份采用不同契约，恢复还处理子 Agent 和请求日志等伴随数据。依据：`src/backend/chat/repository.ts:initialize`、`src/backend/chat/transfers.ts`。

## 设计取舍与未验证事项

- SQLite 事务统一接受与持久化，窗口投影便于多开；代价是需要版本化命令、合并和游标观察。
- 摘要通过遮罩改变有效历史，原节点继续保留；撤销历史属于运行时编辑状态，仓储保存以共享文档规范化结果为准，见 `src/backend/chat/document.ts`。
- 未运行旧数据迁移、异常断电、双窗口竞争、全文搜索或归档恢复；容量与响应时间尚未测量。

## 关键源码索引

- `src/backend/chat/repository.ts`：会话仓储、事务与迁移。
- `src/backend/chat/generation-journal.ts`：任务、流日志及中断恢复。
- `src/backend/chat/generation-session-runtime.ts`：并发提交与运行归属。
- `src/tools/llm-chat/services/sessionPersistenceCoordinator.ts`：窗口持久化协调。
- `src/backend/chat/generation-merge.ts`：仓储、版本与一致性的补充入口。
- `src/backend/repository-archive/`：流式日志、恢复与迁移的补充入口。
