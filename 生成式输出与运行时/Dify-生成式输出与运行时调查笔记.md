# Dify 生成式输出与运行时调查笔记

> 调查对象：`https://github.com/langgenius/dify`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`156d880f1406b5d66e5db44e41686bab15a3d9b4`（分支：`main`）
>
> 调查方式：静态追踪 Workflow 发起、图引擎和运行记录、OpenAPI job、Agent v2 工具活动、节点详情及归档读取
>
> 调查范围：Workflow 与 Chatflow 的运行对象、输出、投影、暂停、停止、异步查询和留存；普通内容渲染及画布编辑功能分别见相邻专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Dify 的独立对象是可寻址的工作流执行记录。Workflow run 保存图的状态和对外输出，节点执行保存逐节点输入、过程与结果，聊天消息保存对话内容。OpenAPI 在现有 SSE 之上提供 Workflow/Chatflow job：调用方可拿到 job ID，随后等待结果或停止，不必让原连接贯穿整次执行。Agent v2 节点的工具活动也有独立投影：普通流式运行可推送实时活动，节点运行历史可读取终态工具记录。

## 运行主链与对象身份

```text
已发布应用 / 控制台调试 / OpenAPI 提交输入
  -> 规范化输入、文件与调用身份，选择工作流版本
  -> 生成器准备 workflow run 与 node execution repository
  -> WorkflowEntry 组装 graphon 引擎、变量空间、执行限制和观测层
  -> 节点执行 -> 图事件 -> 同步结果 / SSE / job 状态
  -> run、节点详情和消息分别回写 -> 查询、运行日志与归档
```

Service API 的 Workflow 调用仍接受 blocking 或 streaming，默认 blocking。应用生成器按调试或正常执行选择记录来源，将文件和输入放入运行实体并创建两个 repository。`WorkflowEntry` 把 Dify 节点和运行限制交给 graphon 引擎；终态工作流对外输出经结果契约投影，节点详细过程另外保存（`api/controllers/service_api/app/workflow.py:287-401`、`api/core/workflow/workflow_entry.py:127-237`）。

| 对象 | 所存事实 | 典型入口 |
| --- | --- | --- |
| Workflow run | 状态、公开 outputs、错误、时间、用量和调用来源 | 详情、暂停状态、按 run 停止、运行日志 |
| Node execution | 节点输入、输出、过程数据、耗时和扩展元数据 | 节点 trace、工具调用历史、大记录回载 |
| Conversation / Message | 对话关系、回答、附件和消息状态 | WebChat 与消息详情，通常持有 run 引用 |
| OpenAPI job | 一次机器调用的所有者、运行标识、停止请求和用于查找结果的状态 | job wait / stop |

## 输出和增量投影

图可以依次产出 run/节点事件、文本增量、reasoning、流程重试与循环事件，并在人工输入时进入暂停。应用的事件转换层根据 run ID 接收 worker 的投递；文本可能进入聊天，完整运行状态仍由 workflow run 与节点执行记录提供。暂停和后续重订阅见 [对话请求与上下文](../对话请求与上下文/Dify-对话请求与上下文调查笔记.md)。

Agent v2 投影器以原生调用身份关联同一工具调用的开始、运行和终止，按开始顺序记录各次尝试。普通文本流会实时发出 `agent_log`，供 Chatflow 和调试 trace 消费；结构化输出和某些有默认值回退的路径将文本留在节点结果中，工具历史仍随执行元数据保存。传输失败或取消时，节点会先收口尚未终结的调用再持久化日志，控制台从保存后的 `agent_log` 读取工具条目。工具活动和模型的结构化输出由不同事件处理（`api/core/workflow/nodes/agent_v2/agent_node.py:615-675`；`web/app/components/workflow/run/tool-calls/tool-calls.ts`）。

## 运行控制：SSE、后台 job 与人工暂停

Service API 的旧式 `/workflows/tasks/<task_id>/stop` 面向 streaming。OpenAPI 另外提供图的按 run 停止入口：服务会核对调用身份与所属应用，活动中的引擎经命令通道收取停止，已持久化的暂停状态由 repository 收口。客户端断开监听与服务器请求停止分别处理（`api/controllers/openapi/app_run.py:510-538`；`api/services/app_task_service.py:203-305`）。

OpenAPI 的 Workflow/Chatflow 流式操作可用 `X-Dify-Stream-Result: job` 切换成 job 响应。其他模式如 Chat、Agent Chat 和 Completion 继续使用原流式接口，要求 job 时会得到对应的不支持错误（`api/controllers/openapi/_stream_result.py` 的 `answers_stream_or_job`）。

1. **启动**：调用身份和 app 范围确定 job 所有者。调用方带幂等键时，同一所有者和键返回已创建的 job，避免再次执行 launch。新 job 先保存，再分配或关联工作流 run；启动请求在有限等待时间内读取部分流，关闭后图 worker 可继续执行（`api/services/run_job/service.py:169-250`、`:501-540`）。
2. **查询**：job 元数据放在有过期时间的 Redis 记录中。wait 每次优先从持久化 run 读取状态、outputs、错误等，并按需关联 Chatflow 消息或待填表单；终态或已出现待填表单时结束等待，否则受等待预算约束。已结束前端流的 caller 可另行查询。有些启动后的早期错误若既未被初始流读到，也未留下 run 行，只能在超出等待确认窗口后报告运行未确认（`api/services/run_job/service.py:252-398`、`:542-625`）。
3. **停止与人工输入**：job stop 将停止交给 workflow run 服务；运行尚未可见时保留停止请求，之后有机会补发。人工暂停状态可带表单交接提示，表单提交与图恢复仍由原有人机输入链负责（`api/controllers/openapi/jobs.py:77-125`、`:223-277`）。

job 是按标识查询的运行结果视图。对已结束的图，持久化 run 和消息是输出来源；job 保存期届满后，run 仍依自身留存策略查询。请求等待时长、job 留存时长和图执行时长分别计算。外部调用取消、并发幂等和多实例故障时序仍待验证。

## 回读、节点大记录与归档

控制台可按 app/run 查询图详情、暂停节点和 node executions。聊天消息日志从所引用的 run 跳到同一运行数据；节点 trace 可按需求取完整输入、输出及过程数据。超过内联范围的数据通过 offload 记录指向 UploadFile 与对象存储，详情按引用加载；这让开始与完成分开写入时仍可展示各阶段状态（`api/services/workflow_run_service.py:152-246`；`api/models/workflow.py:1247-1352`）。

归档受独立入口管理。控制台先列月度 archive bundle，再创建或复用下载任务；用户在准备完成后通过独立入口获取预签名下载地址（`api/controllers/console/workflow_run_archive.py:110-225`）。

准备任务把月度 Parquet 归档转换成 CSV ZIP，状态保存在 Redis，月度租约协调打包和删除。归档服务管理的是运行记录的留存和导出，与 job 临时索引各有生命周期（`api/services/retention/workflow_run/archive_download_preparation.py:62-76`、`:198-235`）。归档回载、存储权限及清理尚未跑实测。

## 输出谱系与未验证事项

普通消息里的 Markdown 与附件覆盖 G0/G1 的内容投影。workflow run 提供稳定身份、运行日志、人工输入与再查询；交互推进的是已部署图的本次执行。所检查的公开调用、run 详情、节点 trace 与归档入口，面向触发、查询、人工输入、停止和导出，未找到编辑已完成 outputs、应用 patch 或供模型按对象版本持续维护的路径。可执行 HTML/JS Artifact、用户编辑画布和桌面活对象没有纳入本次核验。

以上确认到静态执行链。未运行图、暂停后的实际排程、长图性能、输出文件鉴权和归档任务；浏览器刷新或多实例故障下可观察到的时序仍为待验证项。

## 关键源码索引

- `api/services/app_generate_service.py`、`api/core/app/apps/workflow/app_generator.py`：运行分派、图任务和运行对象初始化。
- `api/controllers/openapi/{app_run,jobs}.py`、`api/services/run_job/service.py`：后台运行启动、等待及停止。
- `api/core/workflow/nodes/agent_v2/tool_activity.py`：工具生命周期的实时与历史投影。
- `api/services/retention/workflow_run/`：归档、准备下载及清理执行。
- [Dify 已调查能力汇总](../已调查能力汇总/Dify-已调查能力汇总.md)：运行记录、普通消息及相邻能力索引。
