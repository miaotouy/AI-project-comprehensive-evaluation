# VCPMobile 检索增强与认知编排调查笔记

> 调查对象：`https://github.com/MRiecy/VCPMobile`
>
> 调查更新日期：2026-12-15
>
> 代码快照：`5d8f0de7ed1358149c03d3c4efb3113af35a65fa`（分支：`main`）
>
> 调查方式：静态追踪日记中心、Tauri 搜索命令与观察器事件，交叉核对 LightMemo 的返回格式
>
> 调查范围：远端文本与语义搜索、片段归并、取消、事件缓存和显示。文件写入与冲突处理详见独特功能笔记
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

VCPMobile 有两个检索入口。日记中心让用户按文件夹查文本，或主动调用远端 LightMemo 获取语义命中，再打开日记编辑。RAG 观察器则订阅 VCPInfo 推送，在手机内存中保留事件摘要与详情。

日记中心处理文件和片段，观察器处理通知。清空事件只影响本地缓存，日记保存则会发出远端写请求。

## 日记中心的主动查询

文本查询走日记管理接口，可限定文件夹，搜索总超时为 40 秒。语义查询经 Tauri 命令调用 Rust 日记服务，再由 Human Tool 发送 LightMemo 请求。前端函数的默认 K 为 5，服务校验范围为 1 至 50。见 `src/features/diary/diaryStore.ts:452-486` 与 `src-tauri/src/vcp_modules/diary/diary_service.rs:232-350,1017-1029`。

Rust 服务发送查询、署名、数量与范围。限定文件夹时，返回后还会按文件夹再筛一次。它从工具文本提取来源和路径，同一文件多次命中时保留较长预览，合并可用分数，再按 K 截断。工具报错和缺少可解析文本分别返回错误。见 `src-tauri/src/vcp_modules/diary/diary_service.rs:307-350,1358-1429`。

解析器会跳过旧版和当前引擎的诊断行。相关性解析要求百分号，因此只有负距离数值的输出可保留片段，分数字段留空。客户端解析见同文件 `1482-1506`，服务端的两种分值格式见 VCPToolBox 的 `Plugin/LightMemo/LightMemo.js:495-516`。

文本与语义搜索分别管理在途请求。Rust 服务按请求身份处理完成与取消，前端还会核对代次和当前模式，避免过期响应覆盖新结果。返回值带索引可能仍在更新的提示。用户打开日记后可编辑或创建文件，冲突与回读处理见[远端日记中心](../独特功能/VCPMobile-独特功能调查笔记.md)。

## 远端事件与观察器

```text
VCPLog URL/Key 设置变更
  -> /vcpinfo WebSocket（URL 含 VCP_Key）
  -> 接收远端 JSON 事件
  -> 提取可展示 metadata，Zstd 压缩原载荷
  -> 内存 FIFO（最多 500 条）和 Tauri 事件
  -> RagObserver 元数据列表 -> 按 ID 请求详情 -> 展示
```

设置运行时重协调会用 `vcp_log_url/vcp_log_key` 初始化 VCPInfo 连接；没有这些值时监听器关闭。`src-tauri/src/vcp_modules/infra/settings_manager.rs:37-60、settings_manager/repository.rs:1-2438`，`src-tauri/src/vcp_modules/infra/vcp_info_service.rs:101-147`。

## 事实对象与结果契约

观察器接收远端 JSON 事件。列表保存 ID、类型、标题、摘要、时间和详情标志，完整载荷压缩后按 ID 读取。见 `src/core/stores/ragObserver.ts:1-90` 和 `src-tauri/src/vcp_modules/infra/vcp_info_service.rs:55-100,430-500`。

移动端从远端事件提取私聊预览、元思考、日记和梦境摘要。记忆回溯分支读取旧字段 `tagMemoChunkCount`，计数大于零时可在摘要前加上旧名称。另一处分支按 `useTagMemo` 追加策略与权重。见 `src-tauri/src/vcp_modules/infra/vcp_info_service.rs:550-575,784-792`。

这两个字段用于解析收到的事件。当前服务端常规检索广播写入 RiverMemo 的启用状态和诊断，见[服务端事件契约](VCPToolBox-检索增强与认知编排调查笔记.md#缓存与观察)。两端实际连接时的字段覆盖和显示效果尚未实测。

## 连接、缓存与可观测性

监听器把 URL 改写为 `/vcpinfo` 并附加 Key，连接失败或断开会从一秒开始指数退避、最高六十秒。前台状态下才向 Vue 发事件。原始消息经 Zstd 压缩后放进内存队列，容量超过 500 时按 FIFO 同时删除 metadata 和载荷；清空操作也只清除内存。`src-tauri/src/vcp_modules/infra/vcp_info_service.rs:1-100,147-430,430-500`。

观察器 store 初始读取连接状态和已有 metadata，再监听 Tauri 事件；需要详情时才按 ID 解压并 JSON 解析。界面是全局 overlay 的异步视图。`src/core/stores/ragObserver.ts:1-179`，`src/components/FeatureOverlays.vue:1-245`。

## 已确认边界与未验证事项

- 在日记 Store、Rust 日记服务和观察器事件处理中，检索执行点位于远端。客户端负责范围选择、请求取消、文本解析、归并与文件操作。
- 观察器的事件详情与日记编辑分属不同入口。在观察器 Store 和 VCPInfo 服务中，本次未找到批准梦境提案的命令。
- 未连接真实日记服务或 VCPInfo。上游索引延迟、检索质量、远端权限与设备上的通知表现尚未实测。

## 关键源码索引

- `src-tauri/src/vcp_modules/infra/vcp_info_service.rs`：VCPInfo 连接、事件筛选、Zstd 内存缓存和 metadata 提取。
- `src/core/stores/ragObserver.ts`：前端读取、按需详情和事件订阅。
- `src/components/FeatureOverlays.vue`：RAG 观察器的应用入口。
