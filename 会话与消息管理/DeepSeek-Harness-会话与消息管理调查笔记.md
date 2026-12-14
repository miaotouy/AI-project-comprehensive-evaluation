# DeepSeek-Harness 会话与消息管理调查笔记

> 调查对象：`https://github.com/deepseek-ai/deepseek-harness`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`（分支：`master`）
>
> 调查方式：按新旧快照差异核对 SessionData、Agent Loop、默认 JSONL 装配、SQLite 后端、fork 与会话查询；未运行迁移或应用
>
> 调查范围：会话事实源、读写与恢复、消息历史、分叉、列表、导入导出及存储边界；请求与渲染分别见相邻专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

- **会话仍以追加事件日志为事实源，逻辑格式仍是 v4。** 活动会话以内存事件顺序推进，持久化后端提供同一读写句柄契约；对话界面和模型消息分别投影，投影缓存可以从日志重建。
- **SessionData 承接创建、打开、恢复和分叉。** Agent Loop 负责将准备好的数据挂载成活动会话；持久化 SessionData 服务负责恢复时的日志检查及中断收口，存储后端处理物理完整性。
- **默认 JSONL，另有可替换的 SQLite 后端。** SQLite 带旧 JSONL 按需接管、可复用父前缀的分段 fork、空闲负载冷归档与按需压实。本地安装当前使用哪个后端取决于 profile 装配。

## 数据主链与状态权威

```text
Agent Loop / Session Controller
  → SessionData 服务创建、恢复或派生数据
  → Session Store 装配、发布 Session，接收模型与工具事件
  → 活动日志按 seq 追加；存储监听提交，flush 确立耐久边界
  → 界面投影、模型表面和会话列表分别消费已记录事实
```

创建入口选择当前域的 SessionData 服务。持久化实现先检查 header 和 seed，向同域已挂载的后端取写句柄，然后由 Agent Loop 将数据挂入 Session Store。预挂载阶段补齐的 seed 或恢复标记由 SessionData 刷入句柄，挂载后由提交监听跟进实时事件。上层通过 Session Store 的 `flush` 入口发出持久化检查点，句柄负责耐久写入与关闭。见 `packages/core/agent-loop/src/index.ts:690-767`、`packages/session/session-data-persisted/src/index.ts:21-51` 和同目录 `data.ts:61-96`。

消息的原始记录、模型可见表面和前端历史用途不同。系统提示、用户、开发者、助手、工具消息由表面事件承载；请求头保存配置与工具快照。上下文压缩可用替换事件遮蔽旧表面，原始事件仍可重放。作用于内容的插件投影可以更新图像等表示，同时保留节点身份。助手完成事件保留流式证据，未形成消息的模型尝试独立记账。见 `packages/core/session/src/types.ts` 与 `surface.ts:113-159`。模型请求的组装细节见[对话请求与上下文](../对话请求与上下文/DeepSeek-Harness-对话请求与上下文调查笔记.md)。

## 两套持久化后端

| 维度 | JSONL（基座、SDK minimal 的装配） | SQLite（替代插件） |
| --- | --- | --- |
| 物理组织 | 会话目录内多代 JSONL，支持 Zstandard | 数据库内会话、分段、事件与路径表；冷负载另存 |
| 恢复历史 | 选择最高规范代，通过相邻代际迁移链解码 | 优先检查 SQLite 记录；旧 JSONL 在打开时按需导入 |
| 分叉 | 逻辑前缀与后继事件形成独立会话日志 | 已持久化的父前缀可由子段共享，后继另写 |
| 查询与耐久 | 列表只读头和 revision；单写者、句柄 flush | 库扫描合并遗留 JSONL；路由标记防止已接管身份被静默回读；句柄 flush |

默认选择见 `packages/bundle/base/cordis.patch.yml:142-150` 和 `packages/bundle/sdk-minimal/cordis.patch.yml`；对当前树搜索 SQLite 包导入时，应用侧命中集中在测试与夹具，装配清单中仍选择 JSONL。

逻辑格式与物理代际分开。JSONL 旧文件可读时映射成当前逻辑事件，独占写打开才发布新的规范代，原代保留。SQLite 数据库的 schema 代数为 3，会话逻辑格式为 v4。见 `packages/session/session-persistence-jsonl/src/generation.ts` 与 `packages/session/session-persistence-sqlite/src/schema.ts`。

SQLite provider 的列表合并两个后端，单条状态查询优先读数据库、缺失时再看 JSONL；打开尚未接管的旧会话时，读打开也可触发导入。它先取得会话租约，以 JSONL 读快照在库内提交，并发布持久路由记录，随后交还 SQLite 读句柄或把租约移交给写句柄。若有路由记录却找不到库内会话，列表会报存储缺失；遇到重复身份时优先库内记录。见 `packages/session/session-persistence-sqlite/src/persistence.ts:155-247` 与同目录 `migration.ts:22-83`。

SQLite 冷归档默认按 30 天空闲门槛，配置为 0 可禁用。候选段写到受校验的冷文件，数据库保存归档定位和事件索引；读路径校验归档元数据，需要物化前缀或继续写入时从冷归档回暖。独立的按需压实走 worker 连接，回收数据库页与 WAL 空间。工作区界面的“归档会话”则是导航和执行状态，使用会话 ID 归档集合，和冷存储按不同条件生效。见 `packages/session/session-persistence-sqlite/src/index.ts:12-26`、同目录 `sqlite.ts:545-671` 和 `vacuum.ts`。

## 恢复、分叉与消息操作

**恢复**先从后端取得物理有效的日志，再由持久化 SessionData 合成中断回合的收口事件，校验并向写句柄追加。Agent Loop 随后发布活动会话；只读打开可在内存组装恢复视图，有独立的持久化记录计数。关闭活动会话排空并释放写句柄。见 `packages/session/session-data-persisted/src/index.ts:54-102`。

**分叉**用来源会话、事件切点和继承前缀长度构造新的 Session，对开放回合补上分叉收口。Controller 的侧聊分叉额外写 `origin: side` 与来源会话 ID，普通分叉创建独立身份；侧聊既不能从子代理发起，也不能再嵌套。顶层列表滤掉侧聊和子代理，来源仍可列出自己的侧聊。若采用 SQLite 共享 fork，先刷新父写句柄，再核对父记录已包含切点，最后在事务中创建继承段和子记录；父前缀未达切点时失败。见 `packages/api/session-controller/src/commands.ts:224-317`、同包 `list.ts:182` 与 `packages/session/session-persistence-sqlite/src/sqlite.ts:896-942`。

**消息历史**以事件 append、表面替换和独立 fork 表达修改意图。本次在持久化抽象、Session Controller 的会话操作和这两个后端入口中未找到已落盘消息的就地编辑与删除。持久化列表与搜索通过会话查询投影合成元数据，活动会话可优先提供当前状态；列表和完整回放采用不同成本的读取路径。见 `packages/session/session-projection-cache/src/index.ts`、`packages/api/session-controller/src/index.ts` 与 `list.ts`。

## 迁移、外部对象与验证边界

v4 逻辑日志由格式目录串起相邻迁移；JSONL 文件代际升级和 SQLite 接管 JSONL 是两层操作，前者改变物理编码代际，后者改变会话身份的后端路由。用户交付链另见[对话导出与分享](../对话导出与分享/DeepSeek-Harness-对话导出与分享调查笔记.md)：ZIP 重编码逻辑事件并收集可读附件，Markdown 转写供阅读。在上述持久化接口和导出路由中未见用户级归档导入入口。工作目录、父会话和 preset 属于 header 或相关投影，图像与附件的实际对象存储独立于日志。

本次未运行真实历史库迁移、断电与并发 fork、冷归档恢复，亦未测平台租约行为、长会话的数据库开销及列表性能。静态确认的默认 profile 与可替换 provider 分开记录。

## 关键源码索引

- `packages/core/session-data/src/data.ts:SessionDataService`：数据服务契约与作用域。
- `packages/session/session-data-persisted/src/index.ts:PersistedSessionDataService`：起始、读写打开、恢复。
- `packages/session/session-persistence/src/handle.ts`：逻辑读取和耐久性边界。
- `packages/session/session-persistence-sqlite/src/persistence.ts:SqliteSessionPersistence`：列表合并、接管与存储路由。
- `packages/api/session-controller/src/commands.ts`：会话分叉、侧聊及会话操作。

返回[已调查能力汇总](../已调查能力汇总/DeepSeek-Harness-已调查能力汇总.md#会话与消息)。
