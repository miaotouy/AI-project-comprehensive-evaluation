# Open WebUI 对话导出与分享调查笔记

> 调查对象：`https://github.com/open-webui/open-webui`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`f8e9e6cef585b4bb83029d717ac4bef47ddb2a28`（分支：`main`）
>
> 调查方式：对照旧新快照，复核菜单下载、PDF 工具、全量导入导出、站内分享与授权链
>
> 调查范围：单会话文件下载、全量 JSON 往返、分享快照与允许回复模式、撤销与克隆、社区和统计导出入口；独立文件与数据库备份另行调查
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

聊天页和侧边栏可交付 JSON、TXT 与 PDF；设置页另有全量 JSON 导出导入。TXT 和纯文本 PDF 只取活动分支，旧正文中的 details 包装在文本抽取时清理。样式 PDF 在浏览器逐页绘制。站内分享默认交付快照；选择允许回复后，符合源会话写权限的登录者会进入实际会话，其余仍按分享权限读取快照。

## 两条主链

```text
会话菜单 → 选择 JSON、TXT 或 PDF → 取完整历史或当前分支 → 浏览器下载
分享弹窗 → 保存快照及访问授权 → /s/{share_id} → 后端判定可见性与写权限
  → 只读快照，或跳转到可继续回复的源会话
```

## 1. 文件下载与导入往返

| 入口或格式 | 交付内容 |
| --- | --- |
| 单会话 JSON | 导出会话对象和完整消息树，文件为 JSON 数组。持久聊天以服务端重取的会话内容为准。 |
| TXT 与纯文本 PDF | 沿活动节点回溯到根，按角色拼文本；正文优先取结构化输出中的可读文本，旧正文回退时去除 details 包装。文本 PDF 用 jsPDF 换行和分页。 |
| 样式 PDF | 隐藏容器先渲染对话，等异步内容稳定后离屏克隆。共用 PDF 工具按页挑选可见内容并逐页调用 html2canvas-pro，再写入 A4 PDF；克隆在 `finally` 中清理。 |
| 全量 JSON | 后端每批取会话列表、逐条重建完整历史并输出 NDJSON；浏览器逐行解析并收集，再打包成 JSON 数组下载。服务端流式传输与浏览器侧最终聚合是两个阶段。 |

菜单访问受聊天导出权限或管理员身份控制。样式开关选择 PDF 的呈现方式，分支范围仍来自聊天视图。菜单逻辑见 `src/lib/components/layout/Navbar/Menu.svelte:67-124,218-304`，绘制见 `src/lib/utils/pdf.ts`。

Data Controls 可导回这类 JSON，也处理旧的会话对象和 OpenAI 导出格式。后端校验导入权限、设置消息作者并落入会话与消息表。设置页对无效 JSON 及请求失败显示错误。全量用户导出与管理员数据库导出是独立端点，后者受 `ENABLE_ADMIN_EXPORT` 控制。文件内容是会话数据，附件实体仍由文件服务管理。见 `src/lib/components/chat/Settings/DataControls.svelte:37-105`、`backend/open_webui/routers/chats.py:975-1005,1160-1238`。

## 2. 分享、继续回复与撤销

发布动作读取当时的完整会话视图，作为 `shared_chat` 独立记录保存；再次发布覆盖同一分享 ID 的快照。普通快照后续不会随源会话编辑同步；文件仍经现有文件服务读取。分享访问权限由 `access_grants` 管理；开放访问可匿名，登录用户按授权、所有者身份或管理员设置进入。见 `models/shared_chats.py:63-138`、`routers/chats.py:158-181,2344-2393`。

| 分享读者 | 链接解析结果 |
| --- | --- |
| 通过分享读取授权 | 服务端返回快照，分享页以只读对话呈现。 |
| 已登录、链接设为允许回复，且对源会话有写权限 | 服务端返回源会话及可写状态，前端跳转到 `/c/{id}`。 |
| 未取得分享读取授权 | 返回访问错误，页面按是否登录回到登录或应用入口。 |

权限更新会校验当前用户可授予的权限，并刷新连接上的会话访问状态。撤销可单条或全部处理；已有独立克隆走副本生命周期。证据：`routers/chats.py:1318-1343,1381-1425,2228-2260,2395-2465`，`src/routes/s/[id]/+page.svelte:85-154`。

## 3. 社区交接、统计与验证边界

社区分享通过浏览器向官方社区上传页传递会话数据；社区交付与站内分享链接各走独立入口。统计另有分页 JSON 和流式 NDJSON 接口，普通用户访问受社区分享配置约束。样式 PDF 的实际分页、跨域图片、长会话内存消耗、匿名附件权限、允许回复和撤销的端到端行为均未运行验证。见 `ShareChatModal.svelte:31-81`、`routers/chats.py:759-830`。

## 关键源码索引

- `src/lib/components/layout/Navbar/Menu.svelte`、`Sidebar/ChatMenu.svelte` 与 `src/lib/utils/pdf.ts`：下载和 PDF
- `src/lib/components/chat/Settings/DataControls.svelte`：用户全量导入导出
- `src/lib/components/chat/ShareChatModal.svelte`、`src/routes/s/[id]/+page.svelte`：共享入口与跳转
- `backend/open_webui/routers/chats.py`、`models/shared_chats.py`：数据流、快照、权限与撤销
