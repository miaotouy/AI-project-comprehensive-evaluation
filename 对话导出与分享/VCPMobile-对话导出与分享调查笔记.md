# VCPMobile 对话导出与分享调查笔记

> 调查对象：`https://github.com/MRiecy/VCPMobile`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`5d8f0de7ed1358149c03d3c4efb3113af35a65fa`（分支：`main`）
>
> 调查方式：静态追踪 Topic 菜单、导出面板、Rust 历史查询与三种格式渲染、原生文件交付入口
>
> 调查范围：整 Topic 的阅读导出、本地保存和系统分享；配置备份与同步另属数据交换
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

VCPMobile 从话题列表导出整条 Topic。它从本地 SQLite 取历史，支持净化 Markdown、原文 Markdown 和单文件 HTML，生成后可保存文件或调用系统分享。面板供用户选格式和内容开关，产物是供阅读的文件。

## 从话题到交付物

话题菜单打开导出面板，面板提交 owner、Topic、格式和交付目标。Rust 先校验 owner 类型和话题归属，再经消息服务读取整段历史；系统消息和标为正在思考的临时消息行会被排除。此处取数据库中的完整话题，独立于前端分页窗口。参见 `src/features/topic/TopicExportSheet.vue:81-140`、`src-tauri/src/vcp_modules/chat/topic_export/mod.rs:218-261,278-320`。

| 格式 | 内容口径 |
| --- | --- |
| 净化 Markdown | 解析原文和 VCP 专用块。思考、工具、日记与元信息选项决定哪些块进入文稿。 |
| 原文 Markdown | 按说话者和时间分段，保留消息原文及其标记；格式选择优先于内容开关。 |
| 单文件 HTML | 结构化渲染正文，把思考与工具等块表示为可折叠区域；预览类内容进入独立 iframe。 |

分派见 `src-tauri/src/vcp_modules/chat/topic_export/mod.rs:264-275`，具体渲染见同目录的 `clean_md.rs`、`raw_md.rs` 与 `html.rs`。附件在导出中主要以清单呈现；HTML 遇到需要应用侧转换的图片或非 HTTP 图片会给出占位，远程图片保留 URL，数学排版引用外部 KaTeX 资源，因此文件的离线可读性随内容而异。参见 `html.rs:113-140` 与文件头部资源定义。

生成后先校验正文非空且大小在 128 MiB 以内，再写入临时目录。保存调用原生文件保存接口并返回 URI；分享将临时文件交给操作系统的分享面板，返回交付状态，两条分支均清理各自的临时目录。当前入口没有公开链接和远端分享对象的生命周期。参见 `src-tauri/src/vcp_modules/chat/topic_export/mod.rs:328-401`。

## 已确认边界与未验证事项

- 面板提供整 Topic 级导出；本次检查菜单、面板参数与 Rust 查询入口，未找到消息选区、批量话题、分享稿编辑或阅读文件回导入口。
- 过滤只作用于导出表达：原文档仍含原始文本和协议块，分享前需要用户自行检查可见内容。
- 未运行 Android/iOS 保存与分享，也未验证接收应用对 HTML、远程图片和离线数学排版的兼容性。

## 关键源码索引

- `src/features/topic/TopicList.vue` 与 `src/features/topic/TopicExportSheet.vue`：菜单与导出选项。
- `src-tauri/src/vcp_modules/chat/topic_export/mod.rs`：取数、格式分派、文件写入与原生交付。
- `src-tauri/src/vcp_modules/chat/topic_export/html.rs`：HTML 内容及外部资源边界。
