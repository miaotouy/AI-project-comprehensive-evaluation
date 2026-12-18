# AIO Hub Agent 角色配置调查笔记

> 调查对象：`https://github.com/miaotouy/aio-hub`
>
> 调查更新日期：2026-12-18
>
> 代码快照：`76334e8a4251ab846343816cf509e3e244439266`（分支：`dev`）
>
> 调查方式：静态追踪当前源码的入口、条件、状态流转与结果处理；未启动应用、调用真实模型或运行测试
>
> 调查范围：桌面角色对象、仓储、配置生效、模型、工具与知识授权、私有资产、创建维护和导入导出；移动端仅确认共享契约
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

角色是独立持久化的配置对象，保存人格预设、模型参数、工具与知识授权及私有素材。共享后台拥有版本与写入回执，角色大厅和聊天侧栏使用窗口编辑投影；生成时从保存态角色建立执行作用域。模型还能通过受权管理工具创建、维护角色和素材。依据：`src/shared/agents/types.ts:ChatAgent`、`src/backend/agents/repository.ts:AgentRepository`。

## 总体生效链路

```text
角色大厅/侧栏编辑或导入
→ 后台校验角色、预期版本和操作身份
→ 保存版本化角色文档及兼容投影
→ 会话选择角色、建立开场分支
→ 生成后台解析保存态角色和显式模型覆盖
→ 预设编译、知识/工具筛选、模型参数进入请求
→ 回复记录角色、模型与实际用量等历史元数据
```

入口见 `src/backend/agents/repository.ts:save`、`src/backend/chat/generation-runtime.ts:accept`。

## 1. 实体、版本与存储

角色配置区分格式版本、用户识别的角色版本和仓储修订号。仓储以角色 ID 寻址，版本化记录保留规范文档、投影状态与操作回执，并写出角色目录内的兼容 `agent.json`。过期预期版本会阻止覆盖，文档被接受后发生的投影失败另行记录。依据：`src/backend/agents/repository.ts:RecordFile/save`。

大厅和侧栏复用角色操作、编辑及导入导出组件。创建、复制、删除、内置角色升级和私有资源整理由后台服务执行，选择状态与尚未保存的编辑属于窗口投影。依据：`src/tools/agent-manager/ARCHITECTURE.md`、`src/backend/agents/copies.ts`。

内置模板更新允许另建角色，也能对照现有角色按组更新指令和开局，或逐条采纳选中的指令。对话框保存最近一次操作前的内容和写入版本，关闭前可以尝试撤销，版本已改变时需重新核对。见 `src/tools/agent-manager/components/management/AgentPresetUpdatesDialog.vue:110-126,201-260`。

## 2. 人格、预设与开场白

人格通过预设消息序列、组合预设、用户档案占位符、世界书和宏共同表达。组合预设由共享核心编译，消息组、片段选择、动态历史锚点和工具条件共同决定哪些内容进入请求。规则顺序见 [上下文编译笔记](../上下文编译与提示词工程/AIO-Hub-上下文编译与提示词工程调查笔记.md)，实际消费在 `src/backend/chat/pipeline/processors/injection-assembler.ts`。

开场白作为新会话根节点的真实子消息保存，多条开场自然形成兄弟分支；默认开场决定初始选择。展示用预设数量控制界面投影，开场消息与请求预设分别有自己的生命周期。依据：`src/shared/agents/types.ts:AgentBaseConfig`、`src/tools/llm-chat/services/greetingService.ts`。

角色还可配置请求/显示正则、思考识别、富文本样式、流式特效、工具过程折叠及虚拟时间。请求规则由后台管道消费，显示规则由消息组件消费，虚拟时间进入宏上下文。依据：`src/shared/agents/types.ts`、`src/backend/chat/macros.ts`。

## 3. 模型与参数优先级

角色保存渠道与模型引用，具体凭据和协议由渠道系统解析。提交生成时的显式覆盖可改变本次绑定；后台接受后以解析结果建立请求作用域，历史节点记录实际模型和执行元数据。角色尚未保存的编辑需要先进入仓储才能供后台引用。依据：`src/backend/chat/generation-runtime.ts:accept`、`src/backend/chat/generation-command.ts`。

采样、输出预算、思考强度、多模态处理和上下文压缩由角色参数配置。有效参数在请求边界构建，再由当前模型能力和 Provider 规则钳制或转换；角色保存值与最终线协议字段分别追溯。依据：`src/shared/chat/parameter-config.ts`、`src/backend/chat/single-node-runtime.ts`。

## 4. 工具、知识、Skill 与子 Agent

| 配置域 | 角色保存的授权与生效位置 |
|---|---|
| 工具 | 总开关、工具/方法开关、自动批准、全部通过、模型仲裁、格式与迭代参数；后台发现和执行共同使用 |
| Knowledge | 可访问资料库、全库搜索、正文读取和研究权限；后台知识应用层判断 |
| Recall | 集合绑定、激活与检索配置；上下文占位符和主动读写方法均受绑定约束 |
| Skill | 技能绑定、脚本及维护授权；目录构建和调用时检查 |
| 子 Agent | 可委派角色及会话策略；后台创建子任务并使用被调用角色执行 |

依据：`src/backend/tools/agent-policy.ts:admitAgentSnapshot`、`src/backend/tools/discovery.ts`。默认工具关闭、新工具默认关闭和默认自动批准关闭，默认迭代上限为 20，见 `src/shared/agents/types.ts:DEFAULT_TOOL_CALL_CONFIG`。

## 5. 私有资产、变量与角色自维护

私有资产由角色目录与后台资源服务管理，头像、表情及其他文件可作为角色资源被导出或引用；描述生成使用用户配置的模型。宏和消息渲染按角色上下文解析资源，文件内容及类型仍需通过各自读取/展示边界。依据：`src/backend/agents/private-assets.ts`、`asset-descriptions.ts`。

角色管理工具与大厅使用同一仓储，可创建、更新配置并保存私有素材。工具返回新的仓储版本；由 Agent 修改工具权限配置时，管理服务请求独立权限确认，再提交保存。依据：`src/backend/agents/agent-tool.ts:createAgentManagementTool/confirmToolConfig`。

角色可以收藏自己在当前聊天中生成的图片。后台从调用上下文确定角色，并按本轮可收藏资产、目标分组和容量检查请求。用户手动收藏走单独入口。保存消息时，素材引用可绑定作者和稳定条目 ID，之后按该身份找回图片。见 `src/backend/agents/asset-library.ts:236-329` 与 `src/shared/agents/asset-bindings.ts:17-46`。

图片读取与发送分两个时点。看图和生成使用各自工具开关与模型绑定，发出请求前再核对条目 ID 和路径。若图片已被替换，后台要求重新选择。见 `src/backend/agents/image-access.ts:47-105`。

变量和用户档案在编译作用域中读取；历史消息可保存推演后的变量等元数据。它们与角色本体的编辑版本分开，见 `src/backend/chat/pipeline/processors/variable-processor.ts`、`src/backend/user-profiles/repository.ts`。

## 6. 导入、导出与兼容

后台导出支持 JSON/YAML 配置，以及 ZIP、文件夹、单文件或带预览图的 PNG 包装；资源、世界书和组合预设特征在打包时处理。导入先验证包、条目、身份及资源路径，再按选择创建或升级角色，并清理/限制外来敏感配置。依据：`src/backend/agents/exports.ts:AgentExports`、`imports.ts:AgentImports`。

桌面与移动导入共用角色结构版本。当前版本为 5，旧版预设正文会转成有序内容块，旧图片渠道列表在迁移时清理。新旧版本字段并存或版本超出支持范围会触发导入错误。共享结构决定数据能否读入，各端仍需单独解析本机模型和资源。见 `src/shared/agents/agent-schema.ts:10-58` 和 `mobile/src/tools/agent-manager/composables/useAgentImporter.ts:161`。

SillyTavern 角色卡先转换为本地字段。导出 AIO 角色包时，后台依据组合预设计算所需特性，并声明有序消息能力。显式选择旧格式时才走兼容写入。见 `src/shared/agents/exchange-policy.ts:130-145` 和 `packages/agent-preset-core/src/index.ts:requiredPresetFeatures`。

## 设计取舍与未验证事项

角色配置既服务大厅编辑，也服务后台执行和模型自维护；保存版本与显式授权使这些入口共享同一事实源。历史消息记录生成时的角色/模型信息，重新生成则使用当前接受的配置。

未运行跨窗口保存竞争、角色包往返、PNG 资源恢复、工具权限确认、模型自维护和移动端编辑流程。导入包中的脚本与远程资源只有追到具体消费路径后才能评价其运行效果，本篇仅确认角色对象和后台交接。

## 关键源码索引

- `src/shared/agents/types.ts`：角色字段与默认值。
- `src/backend/agents/repository.ts`：版本化持久化。
- `src/backend/agents/agent-tool.ts`：创建、维护和权限确认。
- `src/backend/agents/imports.ts`、`src/backend/agents/exports.ts`：交换与兼容。
- `src/backend/chat/pipeline-runtime.ts`：保存态配置进入请求。
- `src/backend/chat/pipeline-runtime.ts:createScope`：总体生效链路的补充入口。
- `src/backend/agents/imports.ts`：实体、版本与存储的补充入口。
- `src/tools/llm-chat/components/message/MessageContent.vue`：人格、预设与开场白的补充入口。
- `packages/llm-core/src/output-tokens.ts`：模型与参数优先级的补充入口。
- `src/backend/tools/recall.ts`：工具、知识、Skill 与子 Agent的补充入口。
- `src/backend/sub-agents/runtime.ts`：工具、知识、Skill 与子 Agent的补充入口。
- `src/backend/chat/macros.ts`：私有资产、变量与角色自维护的补充入口。
- `src/backend/agents/import-config.ts`：导入、导出与兼容的补充入口。
