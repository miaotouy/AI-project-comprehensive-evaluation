# AstrBot 检索增强与认知编排调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：知识库对象、文档摄取、分块、向量与稀疏检索、融合重排、自动注入和工具查询；静态调查
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 的知识库采用“文档摄取与分块 → Embedding/稀疏索引 → 双路召回 → RRF 融合 → 可选 Rerank → 上下文或工具结果”的主链。自动模式以当前输入检索并临时加入请求；Agentic 模式注入查询工具，由模型决定查询时机。入口见 `astrbot/core/astr_agent_runtime/main_agent/knowledge_base.py:apply_knowledge_base`。

这一实现属于知识资产与混合召回。模型多次调用检索工具可以推进当前 Agent 回合；本次在知识库管理、检索器与注入路径中未找到具有独立阶段状态的思维模块循环或自动对话记忆演化。

## 事实对象、摄取与持久化

知识库记录保存模型引用、分块和检索参数；文档、块与媒体有独立记录，文本解析支持普通文本、PDF、EPUB、URL 与转换器。SQLite 保存元数据，向量后端管理向量索引，稀疏检索使用自己的分词与文档表示。模型与存储初始化见 `astrbot/core/knowledge_base/kb_mgr.py:KnowledgeBaseManager`。

```text
Dashboard 上传 / URL
  -> 解析文档与媒体 -> 可选 LLM 清洗与翻译
  -> Markdown 或递归分块 -> 分批 Embedding
  -> 保存文档、块、媒体与向量索引
  -> 查询按配置选库 -> 召回、融合、重排 -> 格式化并交请求或工具
```

清洗器有独立限速和重试，调用模型时缩减内层请求重试，减少预算叠加；清洗关闭、模型缺失或异常时，回退分块仍传递用户选择的块大小和重叠。实现见 `astrbot/core/knowledge_base/kb_helper.py:_clean_and_rechunk_content`。

## 分块规则与预算

Markdown 分块识别标题层级、正文和 fenced code，保留祖先标题上下文。标题正文合并会计入前缀长度；标题占用预算时相应缩小正文及重叠预算，避免只含标题的片段重复祖先前缀。实现见 `astrbot/core/knowledge_base/chunking/markdown.py:MarkdownChunker`。

递归分块先验证块大小为正、重叠非负且小于块大小，再按分隔符逐级拆分；拼接下一片段时，以剩余块预算限制重叠。参数检查覆盖空输入。实现见 `astrbot/core/knowledge_base/chunking/recursive.py:RecursiveCharacterChunker.chunk`。

块大小和重叠以所选长度函数及实现处理为准；真实多语言、表格、公式与代码片段的检索质量需要样本观察。

## 查询、候选与重排主链

| 阶段 | 行为与默认边界 |
|---|---|
| 选库 | 根据有效会话配置解析可用知识库及最终返回数量 |
| 稠密召回 | 用各库 Embedding 与向量实例返回候选，库配置缺省候选数 50 |
| 稀疏召回 | 使用分词及稀疏索引召回，缺省候选数 50 |
| 融合 | RRF 结合两路排名和配置权重，再批量补充文档元数据 |
| 重排 | 使用解析到的首个可用重排实例处理融合结果，最后按上限返回 |

结果携带知识库、文档、块、正文和分数，以及块索引、字符数等元数据。实现见 `astrbot/core/knowledge_base/retrieval/manager.py:RetrievalResult、RetrievalManager.retrieve`。

重排每次按 ID 重新解析实例，避免配置热重载后继续使用旧客户端。认证或计费错误触发按实例身份区分的进程内冷却，初始 300 秒、最长 1800 秒；冷却期间使用融合结果，成功后清除状态。日志摘要会清理常见凭据和 URL 查询参数。机制见该检索器的冷却和错误处理函数。

## 结果注入、作用域与相邻类目

自动模式把格式化结果作为临时用户内容追加，历史持久化由临时内容规则处理；Agentic 模式把知识库查询工具加入目录，结果经普通工具循环回注。实现见 `astrbot/core/astr_agent_runtime/main_agent/knowledge_base.py:apply_knowledge_base`。

知识库选择与最终条数可按会话覆盖，配置入口限制条数范围。查询工具继续使用当前 UMO 解析库集合；返回文档文本进入模型内容，需要按来源材料理解。具体查询入口见 `astrbot/core/astr_agent_runtime/tools/knowledge_base_tools.py:retrieve_knowledge_base`。

记忆摘要属于上下文预算机制，日程唤醒属于后台任务；这两条路径与文档知识库分别持有对象和状态。自动提取用户事实、审批记忆和后台知识演化在本次知识库范围内未找到完整主链。

## 恢复、可观测性与设计取舍

元数据和索引持久化，重启时装载库实例；文档删除和重建分别更新文档资产及索引。Embedding 变更影响已建索引的兼容性，具体重建状态需沿管理入口观察。重排冷却和上传中的协程是进程状态。

检索日志记录各阶段耗时和候选数量，提供来源和分数便于复查；运行质量、召回率、延迟和大库吞吐尚未测量。现有分块测试覆盖标题、重叠和参数边界，本次未运行套件。

## 未验证事项

未运行真实 Embedding/Rerank、文档解析、上传中断、模型热重载、跨库权限、索引重建和结果质量评测。

## 关键源码索引

- `astrbot/core/knowledge_base/kb_helper.py:KBHelper`：摄取、清洗与分块。
- `astrbot/core/knowledge_base/retrieval/rank_fusion.py`：融合。
- `astrbot/core/knowledge_base/kb_mgr.py:retrieve、_format_context`：多库查询与文本结果。
- `tests/unit/test_kb_chunking.py`：分块边界样例。
