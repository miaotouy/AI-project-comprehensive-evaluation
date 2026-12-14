# Dify 对话请求与上下文调查笔记

> 调查对象：`https://github.com/langgenius/dify`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`156d880f1406b5d66e5db44e41686bab15a3d9b4`（分支：`main`）
>
> 调查方式：静态追踪公开 WebChat 提交、应用模式分派、Chatflow 执行与暂停续订、Agent 节点会话绑定，以及运行终态回写
>
> 调查范围：已发布聊天应用与工作流的单次请求、上下文来源、流式状态、终止与恢复；模型供应商的协议矩阵及后台 job 结果存储细节分属其他专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Dify 由 API 根据应用模式决定如何生成，浏览器提交用户输入并投影事件。传统 Chat 按消息链读取并裁剪历史；Chatflow 由已发布图选择节点、输入及上下文。Chatflow 的流式调用先订阅再投递工作流任务，worker 使用 run ID 发布事件；人工输入暂停后，客户端可按受授权的 run 重新订阅，应用服务仍用持久化消息和运行记录作为最终事实。Chatflow 中的 Agent v2 节点允许独立配置其会话是跨轮延续，还是每次 run 单独建立。

```text
公开聊天：query / inputs / files / conversation_id / parent_message_id
  -> Web API 解析当前应用和终端用户
  -> AppGenerateService 接入额度、并发保护并分派生成器
  -> Chatflow：订阅 run 事件 -> 派发 worker -> 图和节点执行
  -> 流事件更新回答、文件、工具活动与流程状态
  -> 消息、工作流 run 和节点执行记录由服务端回写
```

## 应用分派与任务初始化

浏览器先在本地为提交加入问题和待填回答，再发送流式请求；body 包含输入变量、转换过的文件条目和会话 ID，历史包装页还会传入父消息并在结束后刷新会话数据（`web/app/components/base/chat/chat/hooks.ts:1145-1275`；`web/app/components/base/chat/chat-with-history/chat-wrapper.tsx`）。配置、Provider 凭据、历史、检索和工具目录在 API、图节点或 Agent 服务侧取得。

统一入口先取得并发许可和调用额度，再按有效应用模式分派。传统有会话的 Agent 配置可被归入 Agent Chat，独立 Agent 模式仍有自己的生成器（`api/services/app_generate_service.py:133-317`）。

| 模式 | 请求与记录的主要归属 |
| --- | --- |
| Completion | Completion 生成器，经统一入口返回结果或事件。 |
| Chat | Chat 生成器初始化会话与消息，执行线程重新读取服务端对象。 |
| Agent Chat | 传统 Agent 生成器先绑定会话和本轮消息，统一入口要求流式。 |
| Agent | 独立 Agent 应用路径，与传统 Agent Chat 生成器分开。 |
| Chatflow / Advanced Chat | 解析应用发布图，有聊天消息和 workflow run 两层记录。 |
| Workflow | 解析应用发布图；流式分支以 run 为事件通道，blocking 分支直接收集结果。 |

Chatflow 的应用来源会影响无效会话 ID 的处理，Service API 允许在会话查找失败后从新会话开始，其他来源保留会话错误。生成器随后把已确认的会话、端用户、文件、应用输入和父消息放入同一次运行实体（`api/core/app/apps/advanced_chat/app_generator.py:183-253`）。

## 上下文来源、预算与 Provider 交接

传统 Chat 读取会话消息时优先保留当前链，查询上限为 500 条；未产出回答的本轮记录跳过，历史附件按消息批量读取（`api/core/memory/token_buffer_memory.py:237-316`）。读取结果转成提示后，模型计算 token 数，超额便从最早的提示消息开始裁剪，最少保留一条。调用入口的默认预算是 2,000 token，原历史仍保存在数据库（`api/core/memory/token_buffer_memory.py` 的 `get_history_prompt_messages`）。

Chatflow 的会话变量、输入文件和 query 进入图变量空间；历史、模板、检索、工具等由各节点配置拉取。传统模型路径由应用配置解析 provider、model、模型参数和凭据，再交给模型实例；节点路径可以为同一张图的不同节点选择各自模型。独立 Agent v2 使用后端运行请求携带配置和执行上下文，再在 Agent 服务发起模型请求；工具和媒体交接见 [Agent 工具](../Agent工具/Dify-Agent工具调查笔记.md)。各节点的 token 算法以及 Provider SDK 字段映射未逐项复核。

### Chatflow 中 Agent v2 的会话连续性

Agent 节点有 `continue_agent_session`，默认开启。同一会话中，节点按自身绑定及会话世代或分支定位 Agent workspace，后续回合可以复用历史和工作文件。关闭时改以 workflow run 为拥有者：同一 run 中允许复用该节点的绑定，下一次聊天提交产生的新 run 使用另一份工作区。Workflow Tool 调用有独立调用域，单节点调试在缺少 run 时用节点执行作为边界（`api/core/workflow/nodes/agent_v2/session_store.py:39-87`、`:386-428`）。

生成器与节点执行记录分别持有外层会话、内层绑定和快照。节点会记录本次运行选中的策略与绑定；恢复时优先读取已存在的执行范围。这样，即使同一 chat 继续有消息，Agent 内部历史的共享范围也可以改变；各分支的文件迁移和清理效果未运行验证（`api/core/workflow/nodes/agent_v2/agent_node.py:283-368`）。

## 流事件、最终化与恢复

流式 Chatflow 和 Workflow 在分派时预先选定 run ID，先建立事件订阅，再由首次订阅回调给 Celery 投递执行；这给工作器发送首事件前建立了订阅机会。Blocking 分支则直接请求生成器收集结果（`api/services/app_generate_service.py:317-501`）。浏览器对文本增量、文件、workflow 节点事件和暂停表单采用各自的合并逻辑；Agent 节点工具活动通过 `agent_log` 处理，再投影到对应节点和回答（`web/app/components/base/chat/chat/hooks.ts:1557-1581`）。全局顺序和丢包恢复仍取决于具体传输路径。

Chatflow 流水线可在暂停前刷新当前文本并保存为暂停消息。终态将回答、用量与元数据写回消息，处理新出现的答复文件引用，再以消息结束事件交付 ID 和完成信息；前端可据此回读服务端记录（`api/core/app/apps/advanced_chat/generate_task_pipeline.py:727-877`、`:1086-1178`）。网络断开时，窗口里最后一段文字与服务端记录可能处于不同阶段；恢复以持久化 run 和消息为准。

公开端的 workflow events 入口先核对租户、应用和会话访问。运行已结束时返回从数据库组装的一帧终态；运行未结束时可请求状态快照再订阅实时流，暂停期间可以选择保持或结束连接。它可承接人工输入后的状态恢复，接口参数中未见任意事件游标重放契约（`api/controllers/web/workflow_events.py:49-131`）。

## 停止、再次提交与并发边界

浏览器可中断订阅，也会按应用与运行状态调用服务器停止入口。传统消息任务按 task ID 停止；图的停止还区分在跑的引擎和已保存暂停点。机器调用可通过 OpenAPI 按 workflow run 停止，也可以选择另建后台 job 再等待结果；具体状态和记录关系见 [生成式输出与运行时](../生成式输出与运行时/Dify-生成式输出与运行时调查笔记.md)。本次确认的是请求、命令和记录的交接，外部模型或工具已开始的工作何时退出需运行验证。

应用并发保护作用于 app 的活动请求，并非会话级的发送队列。本次所读 WebChat 入口在响应期间管理发送状态，统一生成服务也有拒绝超限的入口；同一 conversation 上多个独立 API 请求的竞态、重试计费和跨实例顺序未验证。父消息绑定能选择历史分支；未沿新版所有应用模式追查重试、编辑后发送和续写入口。

## 关键源码索引

- `api/services/app_generate_service.py`：生成入口、运行限额、模式分派与图任务投递。
- `api/core/app/apps/message_based_app_generator.py`：消息初始化及事件订阅。
- `api/core/workflow/nodes/agent_v2/session_store.py`：Flow Agent 所有权、会话世代与快照绑定。
- `web/app/components/base/chat/chat/hooks.ts`：提交、流事件拼合、暂停续订和停止。
- [Dify 已调查能力汇总](../已调查能力汇总/Dify-已调查能力汇总.md)：请求链与独立工具、外部依赖的分界。
