# DeepSeek-Harness 对话导出与分享调查笔记

> 调查对象：`https://github.com/deepseek-ai/deepseek-harness`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`（分支：`master`）
>
> 调查方式：按新旧快照差异复核 Web 菜单、宿主导出路由、会话读句柄、Markdown 转写和 Liveshare 的发布、查看与撤权；未启动应用或 Relay
>
> 调查范围：ZIP、Markdown 剪贴板、实验性 Liveshare 实时链接；会话持久化和模型上下文另见对应专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

DeepSeek-Harness 有两种本地交付方式，外加一条显式启用的实时链接分享链。ZIP 为完整逻辑日志及可读取附件，Markdown 为面向阅读的单会话转写；Liveshare 由所有者 Host 与 Relay 持续提供源会话，权限档位控制查看者驱动回合时对工作区的访问，分叉另设开关。Liveshare 在上一快照已经存在；当前快照可通过 Remote 将同一工作区的多个源会话并入同一链接。

| 路径 | 导出源或分享源 | 交付与状态 |
| --- | --- | --- |
| 下载会话日志 | 当前会话、浏览器默认纳入子代理后代；可读取的日志内附件 | 流式 ZIP，内含 v4 JSONL，已下载文件可离线查看 |
| 复制会话为 Markdown | 当前会话及继承前缀 | 剪贴板纯文本；保留用户正文、助手正文与工具活动 |
| Liveshare | 一个源会话；Remote 可加入同工作区的更多会话 | Relay 链接，随 Host 更新；支持修改权限、到期、停止和按权限分叉 |

## 文件与剪贴板主链

Web 会话头菜单通过 `contextMenus` 注册两项导出动作。菜单选定的会话 ID 即导出目标；斜杠命令 `/export` 只触发 ZIP，Web 命令带路径时返回错误。ZIP 控制器先用 HEAD 验证下载路由再把 GET URL 交给浏览器下载管理器，页面无需读入完整 ZIP。复制控制器先请求 Host 转写，再写剪贴板；支持延迟数据的浏览器可在点击时发起剪贴板操作，其余走文本写入。复制期间共享同一次进行中的操作，卸载时取消未完成的读取。见 `packages/session-query/session-log-export/src/client/index.ts`、同目录的 `controller.ts` 与 `copy-controller.ts`。

ZIP 路由先刷新活动会话，再打开 persistence read handle，从逻辑事件重新编码 `session.v4.jsonl`。这套读法可跨持久化后端，保留历史替换前的消息以及推理、工具、错误、用量等日志事件，归档使用当前格式和新的 ZIP 压缩。开启子代导出时，血缘遍历只纳入子代理来源的后代，侧聊和普通分叉独立。见 `packages/session-query/session-log-export/src/archive.ts:80-171,347-435`。

归档器从所含会话日志收集图片和文件引用并去重，分别写入 `media/` 和 `files/`。通用文件分块读取；已删除或无效的附件引用记入 `attachments-missing.txt`，其他读取错误使下载失败。归档只带日志里实际记录的 spill 定位信息；长输出原件依然由 spill 存储负责。日志可能含本地路径和工具输入输出，适合按原始记录处理。ZIP 以每条会话日志自己的 header 标识格式，未在导出路由和对应 Web 菜单中找到档案导入入口。

Markdown 路由读取一个会话快照，标题与正文来自同一份观察结果。格式化器按回合输出人类用户的消息引用和助手可见正文；工具参数、结果和前序助手活动折叠在详情块，最后的直接答复单独显示。系统上下文、reasoning 和请求参数留在原始日志中，图片和文件只生成文本标签。持久化观察返回源文件路径时，Markdown 会附加该路径。见 `packages/session-query/session-log-export/src/index.ts:115-155` 与同目录 `markdown.ts:65-226`。

文件与剪贴板入口直接交付；在导出插件及其 Web 菜单中，本次未找到选消息成稿、跨会话拼版、预览编辑、PDF 或截图生成、交付版本管理。headless 的最终文本 stdout 属于执行输出，和 Web 导出插件分别装配。

## Liveshare：发布、访问与撤销

Liveshare 由实验组合包声明，随 CLI 安装的依赖可提供实现，发行 profile 的默认装配仍由其 bundle 选择决定。项目包文档记录随发行交付的 profile 均未选中这一 bundle；客户端只有在 Host 提供所需的分享管理接口时才挂载所有者入口。见 `packages/experimental/liveshare/cordis.patch.yml`、同包 `src/client/index.ts:66-115` 和 `README.zh.md` 的“默认可见性与启用”。

所有者在会话上的分享按钮中设置 Relay、登录并发布。浏览器向 Host 轮询登录进度，由 Host 兑换并保存与 Relay 绑定的凭据。发布由 Host 处理并保存 share 记录；会话 ID、档位、分叉开关、到期和可用插件方法都属于这份记录。弹窗从单个会话发布组织链接；同一工作区内的更多会话可由 `liveshareShares.addSessions` 加入，共用同一套授权与到期设置，第一个会话仍是链接默认打开的对象。见 `packages/experimental/liveshare/src/host/owner-http-routes.ts` 与 `owner-share-operations.ts:124-150,373-534`。

访问链接时，Relay 将经认证的查看者交给所有者 Host；Host 以每份分享、每位读者独立的 Peer 执行 Remote 调用，并按可见会话与工作区裁决。读者使用的是由 Host 持续提供的界面与会话状态。查看与可写档位都能向授权源会话发送提示词和停止回合；区别在于查看者触发的回合是否可写入工作区。独立分叉开关控制读者能否从已完成的前缀创建自己的会话。所有者自己启动的回合保留原有工具权限。外部插件方法还受分享设置与当前插件目录共同约束。见 `packages/experimental/liveshare/src/host/viewer-access-policy.ts:311-443,472-556` 和同目录 `source-access.ts`。

从管理界面停止分享后，Host 先结束相关 viewer 连接并撤销本地访问，清理关联分叉权限，再请求 Relay 删除记录；Relay 删除失败时保留待重试记录。到期会拒绝查看。管理界面可改权限和分叉设置，也可重连尚未过期的离线分享。已下载的 ZIP 与剪贴板内容各自由接收者持有，与链接生命周期独立。见 `packages/experimental/liveshare/src/host/owner-share-operations.ts:580-743`。

## 未验证事项

- 未运行下载、剪贴板及取消流程；HEAD 与正式 GET 之间的活动会话可能追加事件，两次读取独立。
- 未联调实际 Relay、浏览器登录、停用或到期后的读者状态，未测附件体积、ZIP 跨平台兼容与实时延迟。
- Liveshare 插件与 Host 的访问裁决已查；部署中采用的 Relay 身份提供方和策略配置需在目标环境确认。

## 关键源码索引

- `packages/bundle/web-app/cordis.patch.yml`：Web 导出插件装配。
- `packages/session-query/session-log-export/src/index.ts:apply`：ZIP / Markdown 路由与斜杠命令。
- `packages/session-query/session-log-export/src/archive.ts:sessionLogZipEntries`：逻辑日志、后代、附件与流式归档。
- `packages/experimental/liveshare/src/host/owner-share-operations.ts:createOwnerShareOperations`：分享状态和管理操作。
- `packages/experimental/liveshare/src/host/viewer-dispatch.ts`：读者请求到 Host 的分发。

返回[已调查能力汇总](../已调查能力汇总/DeepSeek-Harness-已调查能力汇总.md#会话与消息)。
