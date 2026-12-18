# AIO Hub 检索增强与认知编排调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：Recall、Knowledge 与 VCP 上下文桥的对象、索引、检索、上下文和主动工具、权限、预算及恢复；旧混合路由仅记录接线边界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Recall 保存完整思绪条目，服务上下文即时召回与角色受权读写；Knowledge 保存文档来源、chunk、全文/向量索引，提供搜索、续读和规则化研究。后台业务作用域统一读取角色授权和模型配置，原生宿主负责索引执行。旧混合检索代码仍在仓库，当前后台注册链需要独立核对。依据：`src/backend/recall/api-runtime.ts`、`src/backend/tools/recall.ts`。

## 完整主链与系统边界

```text
用户创建思绪或摄取文档
→ 原生 SQLite 保存内容与派生索引
→ 角色绑定集合/资料库权限
→ 请求占位符、显式资料引用或 Agent 工具发起查询
→ 后台准备查询和模型向量 → 宿主原生检索
→ 候选融合/重排/相邻块扩展
→ 有预算的条目/证据及来源
→ 注入请求、工具回注或继续读取/受权写回
```

业务作用域见 `src/backend/chat/recall.ts`、`src/backend/tools/knowledge.ts:createBackendKnowledgeScope`；原生实现见 `src-tauri/src/recall/`、`src-tauri/src/knowledge/`。Electron 通过本地 addon 管理同类原生索引，见 `electron/recall.ts`。

## 1. 对象、摄取与索引

Recall 条目包含完整 Markdown、标题、带权标签、优先级、启停、内容哈希与资源引用，集合及向量在本地 SQLite 保存。索引读模型组织关键词、向量矩阵和标签共现，内容保存与向量同步是不同动作。依据：`src-tauri/src/recall/storage/repository.rs`、`src/backend/recall/workspace.ts`。

Knowledge 保存资料库、来源文件、摄取任务、文档、chunk、全文索引、向量和相邻边。chunk 保留文档来源、标题、偏移及版本，默认定长分块，目标 1000 字符并重叠 120 字符；向量按模型空间隔离。依据：`src-tauri/src/knowledge/types.rs`、`repository.rs`。

Recall 标签共现用于候选扩散，Knowledge 邻接边用于给已有命中补充同文档邻块。两者参与当前查询的检索组织，长期记忆写回还需要模型或用户的实际维护动作。

## 2. 查询、候选与研究预算

Recall 通过 algorithmic 与 comprehensive 预设组织关键词、标签和可选语义信号，后台准备查询向量并调用原生管线。缓存身份包含查询、集合、检索配置、Embedding 身份及资产代次，参数变化使旧结果失效。依据：`src/backend/recall/api-runtime.ts:RetrievalCacheKeyInput`、`pipeline-runtime.ts`。

Knowledge 使用关键词与按空间查询的向量，可合并候选并按配置扩展邻块；语义不可用时依策略降级。后台模型作用域负责 Embedding 配置与取消，索引事实源仍归原生端口。依据：`src/backend/knowledge/search.ts`、`src/backend/tools/knowledge.ts`。

research 以规则拆分问题并组织搜索/读取，依据命中和粗略冲突补查询，再把证据按规则组织成结果。默认最多 3 轮、12 次工具调用、24,000 字符证据和 120 秒；下一查询由规则产生，模型可在外层选择是否继续。依据：`src/backend/knowledge/research.ts`。

## 3. 聊天注入与主动 Recall

被动 Recall 处理器解析占位符并限制角色绑定，按模板把结果放入上下文。显式 Knowledge 引用则由生成准备阶段执行授权检索并保存可追溯材料；普通聊天不会仅因存在资料库就自动混合两个域。依据：`src/backend/chat/pipeline/processors/recall-processor.ts`、`src/backend/chat/knowledge-reference.ts`。

### 回合缓存与 VCP 上下文桥

Recall 与 VCP 各自保存结果，共用同一套回合识别规则。后台把会话、角色版本、渠道模型和截至最近一次有效用户输入的分支节点及内容版本纳入身份。工具回执、生成的摘要和同一提问下的兄弟回复可共用这段前缀。编辑前文或插入新提问会改变身份。见 `src/backend/chat/context-utils/memory-turn-cache.ts:buildIdentity` 与 `src/shared/chat/user-intent.ts:isUserIntentNode`。

工具续轮优先使用当前执行作用域内的结果，预览时还会尝试匹配完整路径和目标节点，最后才查回合缓存。两张表各保留至多 8 项，只有正式请求能填充回合表。带待发草稿的预览单独匹配，缓存位于后台进程内。见 `src/backend/chat/context-utils/memory-turn-cache.ts:72-111`。

VCP 上下文桥只取相关历史、记忆指令与独立的环境预设，按位置把返回结果填回完整请求。命中缓存时先核对环境模板，再重放记忆变化，工具记录沿用当前请求。若桥端未确认展开环境，可沿用匹配的本轮环境并记录告警。直连 VCP 渠道由上游展开，统计预览保留估算。见 `src/backend/vcp/context-processor.ts:480-627`。

### 角色主动读写

主动 Recall 工具从后台已接受角色读取启用绑定，支持列出集合、检索、读取、写入和精确修改条目。空绑定直接返回禁用错误，集合名称必须唯一对应已绑定 ID；读条目通过 ID 或完整标题定位，片段替换要求唯一匹配，写入支持 dryRun。依据：`src/backend/tools/recall.ts:createRecallTool`。

主动写入保存内容后，需要在思绪工作台同步向量；此入口没有把每次聊天自动抽取为记忆。Knowledge 的工具与研究也以显式调用为起点。依据：`src/backend/tools/recall.ts:methods`、`src/backend/tools/knowledge.ts`。

## 4. 权限、来源与混合路由边界

Knowledge 后台作用域读取资料库授权、正文读取和研究权限，再把受限结果回注。工具结果包含库/文档/chunk 身份与来源位置，研究结果另含轮数、调用、预算和终止原因。格式可用于追溯，提示注入与模型遵从程度需运行验证。依据：`src/backend/knowledge/application.ts`、`research.ts`。

仓库仍保留 retrieval 旧注册文件和 Recall/Knowledge 的 RRF mixed 路由实现。本次检查窗口自动注册及后台装配，前者加载展示声明，后者注册 Recall 与 Knowledge 工具；未找到旧 retrieval 注册文件进入当前后台目录的完整接线。该路由按保留实现记录，运行可用性尚未确认。依据：`src/services/retrievalRouter.ts`、`src/tools/retrieval/retrieval.registry.ts`。

## 5. 持久化、监控与取舍

集合、文档、索引任务和配置分别具有原生仓储或后台保存入口；索引派生数据可重建，未完成任务的恢复由对应摄取/原生模块负责。检索管线还返回 trace，UI 监控读取实际查询信息。依据：`src/backend/recall/workspace.ts`、`src-tauri/src/knowledge/repository.rs`。

分离两个域使完整思绪与可回源文档各保留合适结构，同时增加跨域路由和授权维护成本。后台绑定式 Recall 把模型读写范围收敛到角色配置；原生命令及其他入口的权限仍需逐链核对。

## 未验证事项与关键源码

未运行真实 Embedding、摄取/重建、降级、角色读写、索引恢复或检索质量实验。后台权限分支已静态追踪，宿主原生命令的完整对抗边界、向量匹配、缓存命中及排序效果尚未实测。

- `src/backend/tools/recall.ts`：角色绑定的主动读写。
- `src/backend/recall/api-runtime.ts`：缓存与查询门面。
- `src/backend/tools/knowledge.ts`：知识作用域与模型交接。
- `src/backend/knowledge/research.ts`：规则化研究与预算。
- `src-tauri/src/knowledge/repository.rs`：原生索引和来源。
- `src/backend/tools/agent-policy.ts`：权限、来源与混合路由边界的补充入口。
- `src/services/auto-register.ts`：权限、来源与混合路由边界的补充入口。
- `src/backend/services.ts`：权限、来源与混合路由边界的补充入口。
- `src/backend/recall/pipeline-runtime.ts`：持久化、监控与取舍的补充入口。
