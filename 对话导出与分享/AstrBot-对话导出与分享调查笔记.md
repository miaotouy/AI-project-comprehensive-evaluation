# AstrBot 对话导出与分享调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：Dashboard 批量会话 JSONL 导出、事件投影内容、字段与附件、交付和鉴权；整库备份作为相邻边界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 提供批量会话 JSONL 导出，属于结构化数据交换。服务按传入的 UMO 与对话 ID 重新读取当前持久化上下文，生成一行一会话的 UTF-8 文本，再以下载响应交付。实现见 `astrbot/dashboard/services/conversation_service.py:ConversationService.export_conversations`。

底层对话以事件日志保存，导出仍消费管理器的兼容 history 投影。文件内容反映导出时选中的上下文；日志中的回合事件、隐藏历史分支和 WebChat 展示记录另有数据口径。

## 完整主链

```text
Dashboard 选择对话引用
  -> POST /api/v1/conversations/export（data scope）
  -> 服务逐项验证 user_id 与 cid 并读取对话
  -> 解析 history 投影、补充标题与元数据
  -> 每会话一行 JSON -> 内存 UTF-8 字节
  -> 下载响应 -> 前端 Blob
```

API 与兼容 Dashboard 入口复用服务函数，鉴权在各自路由处理。主入口见 `astrbot/dashboard/api/conversations.py`。

## 粒度、字段与事件投影

请求接受一组对话引用，服务按请求顺序读取。输出包含对话 ID、用户来源、平台、标题、角色引用、时间和消息内容；WebChat 缺少对话标题时可回查展示会话名。内容来自 `astrbot/core/conversation_mgr.py:ConversationManager.get_conversation` 的当前上下文投影。

导出器保留投影中已有的消息结构，未提供逐字段选择或敏感字段过滤。持久化中保留的工具、system、reasoning 和附件引用按原结构进入文件，实际范围取决于历史写入规则。事件类型、全部分支和展示卡片并未由该函数逐项封装。

## 格式、资源与往返

文件使用 JSONL MIME 类型，时间戳文件名，一行一对话，Unicode 直接编码。服务先累计各行，再构造内存字节响应。导出格式由服务定义，未附独立 schema 版本或逐行失败标记。

附件保留历史中的引用；本次在导出函数及路由中未找到复制附件、下载远端资源或生成自包含压缩包的处理。数据库、配置、附件、插件和知识库资产通过全量备份 ZIP 另行交付，入口见 `astrbot/core/backup/exporter.py`。

JSONL 导入、分享稿编辑、图片/PDF/HTML 对话排版与公开链接在对话服务、路由及前端导出调用的搜索范围内，本次未找到完整路径。生成式输出自身的预览和源码操作见[输出运行时笔记](../生成式输出与运行时/AstrBot-生成式输出与运行时调查笔记.md)。

## 失败、权限与保留语义

单项引用缺失、会话读取或内容解析失败时记录失败项并继续；至少一项成功即返回文件，调用方只取得成功部分。全部失败时返回服务错误。部分失败明细没有作为文件内容或独立响应返回。

下载需要已鉴权的数据访问权限，前端拿到的文件可被用户自行复制保存。该链路未创建远端分享对象，访问撤销和保留期由文件接收者管理。完整配置备份可能包含凭据，需按含密资产理解。

## 设计取舍与未验证事项

复用兼容上下文投影便于维持 JSONL 接口，但当前上下文、完整事件日志和 WebChat 阅读画面具有不同边界。内存一次性构造文件的资源消耗随导出内容增长。

未运行实际下载、部分失败、敏感字段样例、大会话内存、附件离线读取和备份恢复往返。

## 关键源码索引

- `astrbot/dashboard/services/conversation_service.py:export_conversations`：内容与失败处理。
- `astrbot/dashboard/api/conversations.py`：鉴权及下载响应。
- `astrbot/core/db/conversation.py:ConversationStore`：投影来源。
- `astrbot/core/backup/exporter.py`：整库资产交付。
