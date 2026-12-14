# Jan 会话与消息管理调查笔记

> 调查对象：`https://github.com/janhq/jan`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`49a84bdeaebdfc0f36c00f252eb638f516a48432`（分支：`main`）
>
> 调查方式：静态追踪前端线程服务、Chat 分支操作、Cowork 启动迁移与写回，以及 Tauri 文件与 SQLite 命令
>
> 调查范围：桌面 Chat 与 Cowork 的线程、消息、分支、查询和迁移，兼顾移动端存储入口；CLI 项目线程和面向交付的导出留在相关专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

桌面 Chat 与 Cowork 都以 Thread 为持久化身份，统一进入会话历史。普通 Chat 从标准消息日志恢复活动分支；Cowork 保留自己的执行器和界面，按线程的 `metadata.mode` 分流，用同一份日志和专用侧文件还原工作记录。移动端的普通线程仍走 SQLite。普通 Chat 的编辑和重新生成保留兄弟版本；Cowork 的重试与编辑按问题回退执行记录。参见 `web-app/src/components/left-sidebar/NavHistory.tsx:158-202`、`web-app/src/routes/threads/$threadId.tsx:534-562`。

## 线程如何创建、读取与保存

普通聊天创建线程时由前端分配 ULID。桌面后端校验并保留传入的 id；省略 id 时才生成 UUID。重复创建已存在的 id 会返回原记录，迁移后的 Cowork 会话因此可以沿用旧 session id。桌面线程至少含头文件 `thread.json` 和按行保存消息的 `messages.jsonl`，后者可在第一条消息写入时产生。移动端创建命令则将带 id 的 JSON 文档插入 SQLite。参见 `web-app/src/hooks/useThreads.ts:412-450`、`src-tauri/src/core/threads/commands.rs:109-147`、`src-tauri/src/core/threads/db.rs:137-157`。

打开对话时，线程服务读回头记录，消息服务按线程 id 加载消息，再转换为 AI SDK 的 UI parts。头记录承载标题、时间戳、助手快照和模型选择；项目、收藏与活动根挂在线程元数据。React 线程对象把收藏投影成 `isFavorite`。消息有自己的 id、role 和内容，工具调用与推理等内容通过 parts 和兼容元数据往返；临时聊天由前端服务短路持久化。读写入口见 `web-app/src/services/threads/default.ts`、`web-app/src/lib/messages.ts`。

桌面消息创建按 id 去重，修改找不到旧记录时追加。线程操作按 id 加锁，文件写入先写临时文件再替换目标；修改已有消息仍要重写整份日志。删除先将目录改名移出正常路径，再清理目录，列表枚举时按线程头识别有效记录。移动端在消息插入与更新处分别使用忽略重复和 upsert 的 SQL 语义。这些机制约束同进程写入与恢复；跨进程并发、长日志重写开销和中断时的实际耐久性尚未运行验证。参见 `src-tauri/src/core/threads/commands.rs:323-545`、`src-tauri/src/core/threads/helpers.rs:25-55,85-130,193-204`；移动端见 `src-tauri/src/core/threads/db.rs:227-290`。

## 活动分支和会话管理

普通 Chat 在消息元数据写父子关系，首次需要分支时为旧线性记录补父指针。编辑和重新生成在同一父节点下保留新旧版本；活动根及每条消息选中的子节点一起决定展示路径。续写作用于末条停止的回复并保留其身份。编辑用纯文本生成新兄弟，旧回复或旧提问的附件保留在原版本。参见 `web-app/src/lib/message-branching.ts:98-245` 与 `web-app/src/routes/threads/$threadId.tsx:2090-2288`。

历史界面汇合普通线程和 Cowork 会话，按最近活动排布；写入与删除按线程模式分流。线程搜索走前端 Fzf 标题索引，返回会话级结果。常规批量清理排除收藏、项目归属和 Cowork 线程；Cowork 记录经专门删除路径处理运行句柄、内存记录和落盘。分别见 `web-app/src/hooks/useThreads.ts:120-163,187-236,265-331` 和 `web-app/src/lib/coworkDelete.ts`。

## Cowork 的兼容迁移与恢复

桌面服务初始化运行 Cowork 同步器，先启动迁移，再按持久化线程与遗留记录恢复会话。迁移会从设置项 `code-sessions` 复制旧会话，沿用 session id，先写并回读 `cowork.json` 和消息日志，再复制工作区，最后写线程头作为提交标记。重试以替换整批消息为单位；同 id 的普通线程保留原记录。旧设置和旧工作区作为回退来源保留；已迁移与已删除 id 的记录避免用户删掉的会话从旧数据再次出现。参见 `web-app/src/providers/ServiceHubProvider.tsx:20-36`、`web-app/src/lib/migrateCoworkSessions.ts:342-574`。

运行中的 Cowork 仍分别维护界面 turns 与模型消息。正常写回时通常把二者装进标准消息日志中的 transcript carrier，由 `cowork.json` 保存其余会话状态；只含无法挂载到消息上的记录时保留带完整历史的侧文件格式。恢复时优先使用可读日志里的 transcript，也兼容旧侧文件。侧文件缺失、版本未知或读取失败时保留会话入口并标记为只读，避免用过期历史覆写数据。参见 `web-app/src/lib/coworkPersistence.ts:222-361,684-755` 与 `web-app/src/lib/coworkThreadMessages.ts:219-304`。

Cowork 压缩只替换模型上下文；编辑或重试会沿用户提问边界重建后续历史。把会话记录截回到较早提问只影响对话数据，工具已经写过的工作区文件仍保留。写回按会话串行，删除标记会拦住迟到的写入。参见 `web-app/src/hooks/useCoworkSessions.ts:233-237,305-355`、`web-app/src/lib/coworkPersistence.ts:684-750`。

## 已确认边界与未验证事项

- 磁盘上有 Cowork 的线程头和日志，打开仍由 Cowork 执行面负责；统一历史可以共享身份、标题和排序，Chat 的版本切换规则只适用于普通消息树。
- 迁移代码区分可重试失败和永久失败；达到预算的失败条目可从旧数据只读出现。真实旧数据、删除与迁移竞速、以及崩溃后各阶段的恢复未运行验证。
- 跨设备同步、整库备份恢复与实际移动端升级未纳入；本次检查的线程命令、会话列表与批量管理入口中未找到归档或回收站。

## 关键源码索引

| 要复查的机制 | 入口 |
| --- | --- |
| 桌面与移动的线程、消息存储 | `src-tauri/src/core/threads/commands.rs`、`src-tauri/src/core/threads/db.rs` |
| 普通 Chat 的分支与消息操作 | `web-app/src/routes/threads/$threadId.tsx`、`web-app/src/lib/message-branching.ts` |
| Cowork 的迁移、双历史与恢复 | `web-app/src/lib/migrateCoworkSessions.ts`、`web-app/src/lib/coworkPersistence.ts` |
| 会话的统一列表与模式分流 | `web-app/src/components/left-sidebar/NavHistory.tsx`、`web-app/src/lib/threadMode.ts` |
