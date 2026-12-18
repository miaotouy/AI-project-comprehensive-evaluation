# AIO Hub 外部执行体与应用协作调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：VCP 观察、日志、分布式回调、上下文桥与管理面板，以及 ComfyUI 外部任务映射。内建子 Agent 归工具类目。
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AIO Hub 与 VCP 通过三类 WebSocket 连接交换观察事件、日志和分布式工具调用。共享 Bun 后台持有物理连接、重连计时、目录注册与任务；外部 VCP 可调用暴露的本地方法，AIO 也可把远端 manifest 映射为本地工具。管理面板另提供宿主窗口与受限本机自动登录交接。依据：`src/backend/vcp/runtime.ts:VcpRuntime`、`bridge.ts:VcpBridge`。

## 接入角色与完整主链

| 方向 | 对象与所有者 |
|---|---|
| VCP 调用 AIO | AIO 作为分布式节点，本地后台拥有任务与执行 |
| AIO 调用 VCP | 远端 manifest 成为本地工具代理，远端拥有实际方法 |
| VCP 托管聊天工具循环 | 上游解析及调度，AIO 观察过程并执行授权回调 |
| 管理面板 | 用户操作外部 VCP 管理站点，宿主窗口承载 |
| ComfyUI 工作流应用 | AIO 管理连接、应用和运行回执，ComfyUI 维护执行队列与输出历史 |

```text
保存 VCP 地址、身份与分布式暴露配置
→ 后台连接观察/日志/分布式端点
→ 注册工具与节点元数据，等待确认
→ 外部调用或本地远端代理任务
→ 核对回调/暴露/角色授权，执行方法
→ 进度、最终结果、媒体及错误回流
→ 后台历史与任务持久化，UI 按快照读取
```

协议端点及状态入口见 `src/backend/vcp/runtime.ts:vcpEndpointUrl/registerTools`。

## 1. 身份、状态与目录

连接配置包含 VCP 地址与 Key；端点分别用于 observer、log 和 distributed。运行时保留连接代次、重连次数、节点身份、心跳及已确认/待确认暴露目录，旧连接的迟到回调需匹配当前 slot。依据：`src/backend/vcp/runtime.ts:Slot/VcpRuntime`。

目录先发送待确认列表，收到注册确认后更新已暴露集合；桥接 manifest 另外建立远端工具方法。节点元数据用于描述版本、运行模式及执行位置，界面显示连接和目录投影。依据：`runtime.ts:registerNow/confirmTools`、`src/backend/vcp/bridge.ts`。

## 2. 入向回调与权限

外部工具请求进入后台 VCP 工具适配，再由统一工具运行时接受。执行前读取当前分布式配置，核对工具启用、方法可调用/暴露和暴露列表；依赖角色的媒体、聊天及相关方法要求有效的会话授权回调。依据：`src/backend/vcp/tools.ts:BackendVcpTools.submit`。

已验证回调关联当前角色和生成范围，执行前复查回调是否仍活跃。普通共享 Key、目录暴露和角色授权分别承担不同层次；具体文件和进程副作用继续受领域权限检查。依据：`src/backend/vcp/runtime.ts:agentCallbacks`、`tools.ts:authorize`。

## 3. 出向桥接、取消与媒体

远端 manifest 经过结构校验后映射为后台代理方法，调用保存本地任务身份，并等待远端进度或最终结果。初始响应与后续资源租期分别管理，取消由信号进入桥接 pending 项；远端真实停止仍取决于服务端协议执行。依据：`src/backend/vcp/bridge.ts:VcpBridge`。

注册目录时，后台保留插件声明的方法可见性，上下文桥即使遇到缺少声明的旧清单也只作为内部服务。执行前按方法映射决定是否携带命令字段。对端声明支持 `functionCall` 且参数未占用 `tool_name` 时，桥发送结构化调用，否则使用兼容封装。见 `src/backend/vcp/bridge.ts:278-279,358-398,478-488`。

上下文桥按消息来源选择历史与环境槽位，结果回填原请求。上游直接处理的聊天渠道把展开留给服务端。回合缓存与降级见 [检索增强与认知编排](../检索增强与认知编排/AIO-Hub-检索增强与认知编排调查笔记.md)。

VCP 工具结果可携带媒体，后台校验并读取或下载后导入资产，再以消息资源引用呈现。同机文件允许在政策范围内原地读取，资产入库和聊天附件投影有各自状态。依据：`src/backend/vcp/tool-media.ts`、`src/backend/chat/vcp-stream-handoff.ts`。

## 4. 管理面板与本机交接

后台根据显式 URL 或本地 VCP 安装目录解析管理面板。开启自动登录时，仅接受与所选本机目录对应的 loopback HTTP 地址，并通过短期交接把 VCP 自身登录 Cookie 送到宿主浏览器。远端面板保留普通打开路径。依据：`src/backend/vcp/admin-panel.ts:open`。

## 5. ComfyUI 任务与连接身份

外部工作流的执行权在 ComfyUI。用户选定命名连接后，后台按该地址提交，保存本地运行 ID、远端任务 ID、目标快照及输出节点。远程地址与确认值不符时在上传前停止。媒体中心可按原目标重取历史并将所选结果收回资产库。外部任务取消和真实重连待验证。见 `src/backend/comfyui/tool.ts:154-241` 和 [媒体创作](../媒体创作/AIO-Hub-媒体创作调查笔记.md)。

此流程在运行时读取用户选定目录的配置以建立交接；本次调查只阅读实现，未读取实际用户凭据或启动登录。宿主窗口实现见 `electron/vcp-admin-window.ts`。

## 已确认边界与未验证事项

物理连接由后台拥有，窗口仅观察；后台重启需重建连接和目录状态。已有任务及历史的恢复由后台日志管理，上游仍运行的动作与本地重连需要按任务协议逐项确认。

本次未连接 VCP 服务端，未验证版本互通、注册确认、断线竞争、分布式取消、回调租期、媒体下载或 Cookie 自动登录。内建子 Agent 使用宿主自身生成系统，执行语义见 [Agent 工具笔记](../Agent工具/AIO-Hub-Agent工具调查笔记.md)。

## 关键源码索引

- `src/backend/vcp/runtime.ts`：连接与目录。
- `src/backend/vcp/tools.ts`：入向授权。
- `src/backend/vcp/bridge.ts`：出向代理。
- `src/backend/vcp/tool-media.ts`：媒体交接。
- `src/backend/vcp/admin-panel.ts`：管理面板。
- `src/backend/vcp/admin-panel.ts:VcpAdminPanel`：结论摘要的补充入口。
- `src/backend/tools/runtime.ts`：入向回调与权限的补充入口。
