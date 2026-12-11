# AstrBot 生成式输出与运行时调查笔记

> 调查对象：`https://github.com/AstrBotDevs/AstrBot`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`85a038657f539b358ca9174d80ce910ae88a316d`（分支：`master`）
>
> 调查方式：对照既有笔记与 Git 差异，静态复查当前入口、状态、执行与持久化路径
>
> 调查范围：模型 HTML 预览、插件消息视图、工作台视图与能力桥，覆盖身份、更新、回流、持久化和执行边界
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

AstrBot 有两条不同的交互输出路径：模型文本中的 HTML 标签进入预览 iframe，插件工具返回的命名视图进入可寻址交互卡。前者以消息文本为源，后者有稳定视图 ID、声明动作和持久化交互回执。入口见 `dashboard/src/components/chat/message_list_comps/HtmlGenUiNode.vue` 与 `astrbot/core/message/interactive_ui.py:ViewSpec、ViewResult`。

插件还可声明工作台或独立页面，前端通过受控桥接访问宿主允许的能力。消息卡、工作台页面和模型 HTML 分别拥有生命周期与授权路径。

## 对象与触发协议

| 输出形态 | 来源与身份 | 投影及事实源 |
|---|---|---|
| HTML 预览 | 模型输出 html-genui 标签，身份附着消息节点 | Markdown 自定义节点与 srcdoc iframe，正文保存源码 |
| 插件消息卡 | 工具返回命名 ViewResult，生成视图 ID | 消息 view part、视图数据库与插件静态入口 |
| 工作台视图 | 插件声明视图入口 | 工作台标签页与插件 iframe |
| 独立插件页 | 插件页面声明与路由 | Dashboard 页面，独立插件 Web API |

消息卡声明可调用动作，独立页面使用自己的 Web API 契约。声明校验见 `astrbot/core/message/interactive_ui.py:ViewSpec.validate_target_actions`。

## HTML 预览完整主链

```text
启用内联生成提示 -> 模型输出完整 html-genui 文本
  -> markstream-vue 自定义节点
  -> 提取正文与标题 -> 节流构造 srcdoc
  -> iframe 执行 HTML/CSS/JavaScript
  -> 用户在预览/源码间切换 -> 消息历史保存文本供重载
```

生成期间更新经过节流，结束时立即刷新；更新方式是替换整份 srcdoc。主题变化也会重建文档，组件卸载清理待执行渲染定时器。实现见 `dashboard/src/components/chat/message_list_comps/HtmlGenUiNode.vue:scheduleRender、renderNow`。

iframe 允许脚本、表单、弹窗、模态框和指针锁，使用独立来源沙箱。该组件本次未找到把 iframe 事件转成宿主文件、模型或存储能力的桥接；生成内容仍可按浏览器沙箱许可使用网络和页面功能。运行态由 iframe 持有，源码由消息持有。

## 插件消息卡完整主链

```text
插件注册视图与动作 -> 工具返回 ViewResult
  -> 执行器 emit_view -> 保存视图、owner、平台和会话
  -> 消息 view part -> 前端加载插件入口及数据
  -> 用户动作 -> 带 interaction ID 的鉴权 API
  -> 校验 owner/会话/声明动作 -> 预留动作记录
  -> 交互事件进入普通流水线 -> 插件处理
  -> 更新视图数据、保存结果回执 -> 前端重读
```

工具侧见 `astrbot/core/astr_agent_runtime/tool_executor.py:_execute_local`。不支持 UI 交互的平台使用文本结果交付，具体能力由平台元数据声明。

视图存储记录稳定 ID、插件、持有者、会话、数据与版本；动作预留会检查重复 ID 和输入一致性，同一卡片的并行动作受到待处理记录约束。完成时视图更新和动作结果一起提交，重放读取保存回执。实现见 `astrbot/core/message/interactive_ui.py:ViewStore.begin、finish`。

## 能力桥、授权与回流

消息卡动作 API 先按当前用户解析视图和会话权限，再检查动作是否在声明集合中，随后生成 UIInteraction 进入正常消息处理。实现见 `astrbot/dashboard/api/chat.py:run_chat_view_action`。

工作台插件 iframe 通过 postMessage 与宿主通信。宿主校验消息窗口和来源，分流到主题、插件 API、聊天等允许能力；iframe 使用脚本、表单和下载许可的独立来源沙箱。实现见 `dashboard/src/components/plugins/PluginViewFrame.vue:handleWindowMessage`。

插件数据与用户动作可以回到插件处理器，并根据处理逻辑触发聊天或视图更新；模型直接 HTML 预览的交互状态本次未找到自动写回对话的链路。两类回流应分别记录。

## 更新、持续性与维护边界

HTML 的后续修改主要依赖模型输出全文，当前预览的脚本内存状态在 srcdoc 替换后重建。视图卡则按稳定 ID 保存数据和版本，可在重新加载消息时继续取得记录；会话删除清理关联卡片和动作。

工作台标签页可常驻，前端负责开关、选择和 iframe 承载；页面运行态的实际保留范围受组件装载方式影响。普通消息、HTML 源码和插件视图数据拥有各自保存点，本次未找到统一文件树、协同编辑或跨形态版本管理主链。

## 设计取舍与未验证事项

文本 HTML 提供直接原型预览，插件视图提供稳定身份和受控动作。两者共享聊天表面，但执行与持久化契约分开。

未运行生成中的 HTML、页面网络行为、沙箱逃逸测试、跨视图消息伪造、重复动作、动作中断和多标签页状态恢复。

## 关键源码索引

- `astrbot/core/astr_agent_runtime/main_agent/persona.py:CHATUI_INLINE_GENUI_SYSTEM_PROMPT`：模型输出协议。
- `dashboard/src/components/chat/chatMarkdownComponents.ts`：标签注册。
- `astrbot/core/db/po.py:InteractiveViewRecord、InteractiveViewActionRecord`：持久对象。
- `dashboard/src/composables/useChatWorkbench.ts`：工作台标签状态。
