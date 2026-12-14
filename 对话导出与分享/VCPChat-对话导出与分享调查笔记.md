# VCPChat 对话导出与分享调查笔记

> 调查对象：`https://github.com/lioensky/VCPChat`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`5ad67a41b30b2ce136d86c3a21e194d359db5300`（分支：`main`）
>
> 调查方式：静态核对 Topic 菜单、快捷键、历史读取、消息图片功能、预览、离屏捕获与主进程交付
>
> 调查范围：Topic 两种 Markdown 导出、主聊天单条与多选消息图片；会话备份、附件原文件下载与独立文档导出另计
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

VCPChat 可以把一个话题输出成阅读版或完整版 Markdown，也可以针对选中的聊天消息制作 PNG。两种 Markdown 都读指定话题的历史；图片从聊天界面取已渲染的气泡和样式，在独立预览中调整排版，再用同一张 PNG 复制或保存。历史数据交换与视觉分享各有自己的内容口径。

## Topic Markdown：同一历史，两种视图

| 入口 | 抽取规则 | 交付 |
| --- | --- | --- |
| Topic 菜单「导出此话题」；当前话题也可用 `Ctrl/Cmd+E` | 按文件顺序读取历史，跳过 system 与思考中消息；从正文清除匹配的独立思考块，合适的 HTML 块转成纯文本，媒体标签按规则剥除 | 发送者与正文组成的阅读版 Markdown |
| Topic 菜单「导出此话题(完整)」 | 同样读取历史并过滤 system 与思考中消息；输出角色、Agent、模型、时间戳与消息文本 | 带元信息的 Markdown 报告 |

普通导出无需先把目标话题加载为聊天 DOM。它保留普通 Markdown、围栏和行内代码；块级 HTML 由 Markdown lexer 定位，在惰性模板中抽取文本。完整模式的“原始内容”仍按内容形状转成文本：常见多模态数组保留 `text` 部分，附件对象和消息 ID 不在报告字段中。模型名优先使用消息记录，再按单聊配置、群组统一模型或成员配置取值。见 `modules/topicListManager.js:2357-2376,2429-2610`、`modules/event-listeners.js:99-125`。

两种格式共用主进程保存入口：弹出路径选择，写入 UTF-8 Markdown，成功后在文件管理器中显示。取消发生于写入前；渲染器按返回结果提示。见 `main.js:2528-2575`。

## 消息图片：先选内容，再生成预览

主聊天可从消息菜单对单条消息发起图片操作，也可进入多选后制作长图。多选以 DOM 中的消息次序生成结果。预览可调整排版宽度、清晰度以及工具调用、思考过程和时间的显示；预览缩放只影响查看。成功交付时，面板把设置保存在本地，供再次打开时使用。重新生成后可复制到系统剪贴板或通过保存对话框写出 PNG。见 `modules/messageImage/renderer/index.js:129-163,220-326`、`modules/messageImage/renderer/preview.js:57-150`。

```text
主聊天气泡 → 单条或多选 → 预览设置
  → 按需恢复暂时回收的正文 → 采集静态 DOM 与样式
  → 主进程离屏重新布局 → 一次捕获或分片拼接 PNG
  → 预览同一份图片 → 复制或保存
```

导出所需正文在生成时临时恢复，采集后释放。离屏捕获使用独立会话，对静态资源和受管理的本地头像路径设有范围限制。见 `modules/messageImage/renderer/index.js:73-116`、`modules/messageImage/captureSession.js:24-84`。

捕获引擎对条数、尺寸和总像素设上限；长图按片段捕获并拼接。预览以请求标识传递取消，主进程可中止捕获；输出前也会检查 PNG 类型与尺寸。见 `modules/messageImage/captureEngine.js:320-480`、`modules/messageImage/index.js:16-75`。

消息阅读模式属于另一条查看链：它按消息 ID 取原始内容并在文本查看器内重新渲染，有独立的截图交付入口（`modules/text-viewer.js:1088-1166`）。主聊天图片工作台取的是聊天呈现，适合保留选中气泡的场景样式和相对顺序；动画、交互状态与附件本体超出 PNG 的交付语义。

## 交付边界与未验证事项

针对 Topic 菜单、快捷键、Markdown 写盘 IPC 与消息图片功能，本次找到的交付物为本地 `.md`、`.png` 和剪贴板图像。项目的会话同步、分支数据和独立工作台文件另有各自的数据语义；这里的 Markdown 与 PNG 均为派生稿。上述入口未找到会话导入往返、远端访问链接或分享稿版本历史。工具调用、思考过程和时间的显示开关用于调整图片内容；阅读版 Markdown 的过滤以规则所识别的思考块为范围。

`tests/topic-export-html.test.mjs` 覆盖阅读版 HTML 处理，`tests/message-image-math.test.mjs` 覆盖图片导出公式路径。未运行 Electron；不同主题的字体与图表保真、长图分片接缝、取消和剪贴板行为待在目标环境观察。

## 关键源码索引

- `modules/topicListManager.js:2429-2610`：Markdown 阅读版与完整版。
- `main.js:2528-2575`：话题 Markdown 写盘。
- `modules/messageImage/renderer/index.js`、`modules/messageImage/renderer/preview.js`：消息选择、生成预览和交付。
- `modules/messageImage/captureEngine.js`、`modules/messageImage/index.js`：离屏捕获与 PNG 交付。
