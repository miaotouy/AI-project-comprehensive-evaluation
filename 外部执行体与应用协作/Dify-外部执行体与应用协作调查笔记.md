# Dify 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/langgenius/dify`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`156d880f1406b5d66e5db44e41686bab15a3d9b4`（分支：`main`）
>
> 调查方式：静态追踪 External Agent 连接、工作流绑定、A2A 协议适配、持久调度与结果回流；其他接入形态标注各自证据快照
>
> 调查范围：工作区连接独立 A2A Agent、由图节点委派、查询和取消；保留相邻接入形态的历史证据，未连接真实远端
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

**External Agent（A2A）：主链确认。** Dify 工作区可验证远端 Agent Card，将连接登记为可持续管理的 Agent 资产，再把该资产绑定到工作流节点。Dify 持有图状态、调用记录、等待预算和恢复权；远端 Agent 持有实际执行与原生 Task。Dify 可提交消息、接收远端文本及结构化产物，拿到 Task ID 后继续查询或请求取消。该功能有独立的运行开关，基础设置默认关闭（`api/configs/feature/external_agents.py`）。

```text
工作区管理者验证 Agent Card 与凭据 -> 保存 External Agent 及连接修订
  -> 图节点选择已保存 Agent，发布后按绑定调用
  -> 创建 Invocation 和待执行命令 -> External Agent worker 经 A2A 发出任务
  -> 即时结果或 Task/Context ID -> 查询并收口 -> 唤醒暂停的图
  -> 映射为节点 outputs 与执行日志，独立保存本地、远端与取消状态
```

## 连接、身份和作用域

控制台提供 verify、create、更新连接、启停、设置 tracing、删除和引用查询。验证会读取并检查 Agent Card 与可用的协议/认证形态，产生有有效期的验证记录；创建或替换连接时提交验证记录和幂等键，更新还核对期望的连接修订。认证可选无凭据或 Bearer，后者按工作区加密后关联连接修订，由网关调用时解密使用（`api/controllers/console/agent/external.py:242-401`；`api/services/external_agents/asset_service.py:264-442`）。

图里保存的是外部 Agent 绑定，由发布校验和执行路径解析为工作区内资产。每次调用将图 run、节点执行、绑定世代与连接修订写入 Invocation。生产 Chatflow 可按会话、节点、绑定世代、连接修订与容器 frame 关联远端 Context；调试和测试走独立作用域。上下文槽已有进行中调用时，后续调用得到忙状态；远端返回的 Context ID 须与已携带的 ID 相符（`api/models/external_agent.py:97-177`；`api/services/external_agents/context_service.py:13-73`）。

## 发起、等待与回流

External Agent 路径作为图中的 Agent 节点分支进入。节点展开配置的任务文本和文件输入，确定已保存的远端绑定，再向运行服务提交调用。远端结果未就绪时，节点发出带调用 ID 的暂停事件，图释放本次等待；在结果就绪后，worker 通过 wake 路径恢复图。节点重新进入时读取已有调用结果，并把符合声明的字段写入变量池（`api/adapters/external_agents/workflow_node.py:382-495`、`:532-624`）。

A2A 网关发出普通或流式消息请求，归并即时 Message 或 Task 状态与产物；已知 Task ID 时走查询与取消操作。返回文件按声明和文件上限物化，文本、结构化对象和文件进入节点输出映射；原生工具循环、远端工作目录与内部模型推理由对端持有，本次确认的是 Dify 接收的协议结果与运行 trace（`api/adapters/external_agents/gateway.py:509-620`；`api/services/external_agents/output_mapping.py:181-295`）。

发送、轮询、取消和唤醒由数据库中的命令驱动。定时 worker 会扫描可恢复范围，发布符合租约和时间窗口的命令；执行器按所属范围复核调用，再请求远端。对首次发送结果不明的请求，网关设计为保留不确定性，避免盲目重复提交；已掌握远端任务 ID 的路径可重新观察 Task。停止图会对相应待处理调用登记停止请求，符合条件时发送远端取消，也可能遇到对端不支持、已结束或取消窗口耗尽。Dify 的本地等待结束与远端取消确认分别记录（`api/services/external_agents/invocation_service.py:184-243`、`:400-512`；`api/tasks/external_agent_task.py:17-38`）。

## 管理和审计边界

工作区连接、图编辑、节点部署、远端任务执行分别在资产、工作流和远端服务层治理。Bearer 凭据属于保存的连接，终端提交通过图绑定间接触发；本次所追生产入口中，主要运行约束是租户和节点绑定、连接状态、上下文槽、等待预算与远端协议，未见对每次远端发起的交互式审批。管理界面的连接、引用和 tracing 有独立入口；本地可按 Invocation 追踪修订、状态与结果，远端内部动作的审计取决于该执行体。真实远端鉴权、输出文件、任务取消、重启恢复和浏览器界面未联调。

## 相邻接入形态的证据

下表除 OpenAPI job 外，证据快照为 `e568478f8f2b95efc189b698c2f4386a7dbe1c3e`。这些路径回答的是应用调用、事件触发或外部资源交接，与 A2A 节点委派的主链分开。

| 形态 | 已调查边界 |
| --- | --- |
| 已发布应用 API / OpenAPI job | 外部系统调用 Dify 持有的应用与图状态。新快照可按 job ID 等待 Workflow/Chatflow 输出和提交 stop；见 [生成式输出与运行时](../生成式输出与运行时/Dify-生成式输出与运行时调查笔记.md)。 |
| App Deployment v2 | 环境有独立 Web/API 访问点。Dify 侧通过短期文件 grant 分配上传、解析和产物写入权限，读取使用单文件 token；控制面、环境生命周期和实部署另由 Enterprise 承担。见 `api/controllers/inner_api/app/file_grants.py`。 |
| 外部工具、插件与 KnowledgeFS | 工具 Provider 负责发现、凭据和调用。KnowledgeFS 另有仓内 OpenAPI 与 Capability v2 认证契约，由外置服务实施知识操作。见 [Agent 工具](../Agent工具/Dify-Agent工具调查笔记.md)与 [检索增强与认知编排](../检索增强与认知编排/Dify-检索增强与认知编排调查笔记.md)。 |
| Webhook、schedule、Plugin Trigger | 外部事件可映射为发布 workflow、触发型 End User、异步运行和 trigger log；普通 webhook 的同步响应可由节点静态配置，实际 outputs 留在运行记录中。插件可以承担专用验签。见 `api/tasks/trigger_processing_tasks.py`。 |
| IM 表单 | Dify 保存表单与联系人关系，经 IM 发给人，入站 webhook 回填，再由 Dify 图恢复。见 `api/services/human_input_v2/`。 |

普通工具、Webhook 和 IM 表单具有各自的双向程度，外部执行体的持续任务状态以 A2A 主链为样本。业务应用的持久账号 installation、动作级治理和外部客户端的完整接管仍待专项调查。

## 关键源码索引

- `api/services/external_agents/asset_service.py`：连接验证、资产、连接修订与凭据。
- `api/adapters/external_agents/workflow_node.py`：绑定准入、暂停、恢复与节点输出。
- `api/services/external_agents/invocation_service.py`、`api/tasks/external_agent_task.py`：持久调用、调度、轮询与取消。
- `api/adapters/external_agents/gateway.py`：A2A Card、消息发送及远端 Task 操作。
- [Dify 已调查能力汇总](../已调查能力汇总/Dify-已调查能力汇总.md)：外部接入与本地运行的能力概览。
