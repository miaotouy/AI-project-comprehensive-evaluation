# AI 客户端项目评分

> 对比对象：AIO Hub、AstrBot、Chatbox、Cherry Studio、Codex、DeepChat、DeepSeek Harness、Dify、Hermes Agent、Jan、LobeHub、Manifold Desktop、NextChat、OpenCode、OpenClaw、OpenOcta、Open WebUI、Pi、RikkaHub、Risuai、SillyTavern、VCPChat、VCPMobile、VCPToolBox
>
> 对比更新日期：2026-12-10
>
> 依据：第十一节所列 24 个项目的七类专项笔记，结合已调查能力汇总及相关横向对比；笔记更新日期以 2026-11-04 至 2026-11-10 为主，Manifold Desktop 与 SillyTavern 含较早记录。各项目代码快照与证据日期单列；产品特色分引用[特色功能贡献统计](AI客户端特色功能贡献统计.md)中 2026-11-05 标注版本的 23 个项目统计
>
> 对比方法：按统一的八维 0–5 分锚点评判已确认的实现与边界，再计算基础权重和四套场景权重；分项是有证据支持的综合判断，加权分可按表复算；成熟度、产品辨识度、证据覆盖与风险分别呈现
>
> 对比范围：本地或自托管 AI 客户端、编码 Agent、机器人框架、应用开发平台和相关中间层；成熟度覆盖 24 个项目，特色轴沿用已有 23 项统计。终端、移动端和平台项目按产品形态标注场景适用性
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

本表分数对应各项目原评分快照；AIO Hub 分数采用 2026-11-05 口径，实现事实及来源采用 2026-12-10 快照。八个分项保留会话、渲染、渠道、角色、工具、工程、安全和生态的差异，四套权重分别服务于通用客户端、Agent 工作台、自由扩展和架构学习。

OpenClaw、DeepSeek Harness、DeepChat 与 Hermes Agent 在运行时及工程维度处于高段；Cherry Studio、AIO Hub、LobeHub 的客户端与扩展能力较完整。编码、移动、运维和应用平台各有不同目标，场景适用性见第七节，具体分数与限制见第八至十节。

结果分为五层：八维分项、场景加权分、证据覆盖与置信等级、具备事实依据的风险标签、独立的产品辨识度轴。特色分用于查找差异化能力的参考项目；成熟度分用于比较共同主链的完整性与可控性。

全部评分的置信等级为 B，依据为静态源码调查笔记。100% 覆盖表示适用维度均有足够材料作出分项判断；运行表现、平台隔离效果和性能仍需目标环境数据。Dify 的特色分保留为“待统计”。

## 一、评分标记

| 标记 | 含义 | 是否进入分数 |
|---|---|---|
| `0` | 已确认不支持，或主路径完全缺失 | 是 |
| `1` | 只有最小能力，依赖人工约定或明显脆弱的单一路径 | 是 |
| `2` | 能完成基础任务，但缺少关键闭环、边界或恢复机制 | 是 |
| `3` | 常见主路径完整，设计和行为基本可解释 | 是 |
| `4` | 机制成熟，覆盖高级场景，并有较清楚的边界或验证 | 是 |
| `5` | 在本次样本中具有参考级实现，形成完整闭环且没有同维度的重大已确认缺口 | 是 |
| `U` | 本次未调查到足够证据 | 否，计入覆盖率缺口 |
| `?` | 已调查，但静态代码无法确认实际行为 | 否，计入覆盖率缺口 |
| `N/A` | 项目定位决定该项不适用，例如纯中间层没有消息列表 | 否，从适用权重中移除 |

评分以 `0.5` 为最小步长。`0` 只能用于已确认缺失，搜索中没有看到实现时按 `U` 记录并计入覆盖率缺口。`5` 指在该维度和当前样本范围内达到参考级，风险标签与已确认边界仍单独列出。

## 二、基础评分维度

基础权重用于观察一个完整 AI 客户端的综合能力。下表子项是评判清单；每个维度根据主链完整性、关键边界和证据强度综合给出一个分数，按 0.5 步长记录。分项采用锚点判断，加权计算以八维分数为输入。工程分结合模块契约、迁移与测试所保护的行为判断，测试文件数量仅作背景。

| 维度 | 基础权重 | 子项 |
|---|---:|---|
| Chat 与会话 | 18 | 事实模型；持久化与恢复；发送、流式与中断；上下文截断与压缩；编辑、重试、分支、搜索和长会话 |
| 消息渲染 | 15 | 内容块模型；增量更新链；列表窗口化与滚动；Markdown、工具、附件和富内容；Artifact 隔离、性能与测试 |
| LLM 渠道 | 12 | Provider/Endpoint 实体；模型目录与协议适配；凭据边界；多 Key、限流、重试与故障转移；连接检测与可观测性 |
| Agent 角色与上下文 | 10 | 角色模型与版本；会话绑定和快照；提示词拼装；工具、知识和记忆；导入导出与运行时可见性 |
| Agent 工具与运行时 | 20 | 工具注册和收窄；调用表示与参数校验；循环、并发、预算和取消；审批与执行鉴权；隔离、结果回注和子 Agent 边界 |
| 工程基础 | 10 | 模块边界；类型与数据契约；自动测试；文档与迁移；跨平台和发布组织 |
| 安全与可恢复性 | 10 | 失效方向；凭据保护；不可信内容边界；审批与审计；崩溃一致性、取消结算和恢复 |
| 扩展性与生态 | 5 | 插件/MCP/Skill 边界；资产兼容；自定义渲染与 Artifact；工作流和子 Agent 扩展；兼容层与内部事实模型的分离 |

### 2.1 Chat 与会话

- `1`：单数组或整文件存储，流式状态主要留在界面内，缺少可靠恢复。
- `3`：会话和消息可持久化，流式终态明确，具备编辑、重试、上下文裁剪等常见能力。
- `5`：事实模型、分支、流式结算、取消、压缩、搜索、长会话和崩溃恢复形成可重放闭环。

### 2.2 消息渲染

- `1`：累计字符串反复整段渲染，富内容和安全边界主要依赖外围约定。
- `3`：正文、推理、工具和附件有稳定分派，流式与历史态可正常交接。
- `5`：typed parts、增量渲染、长列表、重型节点生命周期、隔离运行域和回归验证同时完整。

### 2.3 LLM 渠道

- `1`：单端点、单 Key、静态模型名，凭据和请求链路边界较弱。
- `3`：多 Provider、模型能力、协议 Adapter、连接测试和错误归一化完整。
- `5`：Provider 可实例化，多 Key 有健康闭环，凭据受保护，并具备可观察的限流、重试和跨渠道故障转移。

### 2.4 Agent 角色与上下文

- `1`：角色主要是一段 system prompt 或全局设置快照。
- `3`：角色包含模型、参数、工具或知识绑定，并能稳定作用于会话。
- `5`：角色、运行环境、能力、记忆和上下文配方可版本化、可迁移、可审计，历史会话可复现。

### 2.5 Agent 工具与运行时

- `1`：工具可被模型调用，但缺少统一校验、审批、终止或结果规范化。
- `3`：注册、过滤、参数校验、执行、结果回注和基本审批链完整。
- `5`：策略与执行端双重鉴权，失效时拒绝，具备隔离、预算、取消、子 Agent 继承和完整审计闭环。

### 2.6 工程基础

- `1`：关键逻辑集中在少数大文件，测试和迁移约束较少。
- `3`：模块分工清楚，有类型约束、关键测试、文档和发布流程。
- `5`：跨进程与跨平台契约明确，测试覆盖主链和故障链，迁移、兼容和性能基准可持续维护。

### 2.7 安全与可恢复性

- `1`：模型内容或工具接近宿主权限，凭据明文暴露，关键策略异常时放行。
- `3`：常见危险操作有审批或隔离，凭据不进入普通 Renderer，失败能进入可理解终态。
- `5`：不可信内容、审批 token、执行 capability、审计事件和崩溃恢复贯穿主链，关键策略 fail-closed。

### 2.8 扩展性与生态

- `1`：扩展依赖修改核心或共享宿主权限，内部协议与外部格式混合。
- `3`：存在稳定插件、MCP、Skill、资产或 Renderer 扩展入口。
- `5`：扩展可声明能力和生命周期，外部生态经适配层进入内部 IR，兼顾兼容性、隔离和可迁移性。

## 三、场景权重

| 场景 | Chat | 渲染 | 渠道 | 角色 | 工具 | 工程 | 安全 | 生态 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 通用桌面客户端 | 22 | 18 | 18 | 10 | 10 | 10 | 8 | 4 |
| Agent 工作台 | 12 | 10 | 10 | 15 | 28 | 8 | 12 | 5 |
| 高自由度与生态 | 12 | 22 | 8 | 15 | 15 | 5 | 8 | 15 |
| 二次开发与架构参考 | 10 | 12 | 10 | 10 | 15 | 25 | 10 | 8 |

场景分只改变权重，不改变原始分项分。纯中间层、IM 框架或终端 Agent 可以参与与自身定位相符的场景，不强行进入通用桌面榜。

## 四、计算规则

单个场景的适用分按下式计算：

```text
场景分 = Σ(分项分 / 5 × 场景权重) / 已评分适用权重 × 100
证据覆盖率 = 已评分适用权重 / 全部适用权重 × 100%
基础成熟度使用第二节基础权重，同样移除 N/A 并归一化
```

发布规则：

- 证据覆盖率低于 `70%`：不发布场景分，只显示分项证据。
- 覆盖率为 `70%-84%`：可显示暂定分，不进入正式排序。
- 覆盖率达到 `85%`：可进入同场景排序。
- 场景分按精确值四舍五入到整数，恰好 `0.5` 时向上取整；两个项目相差小于 `2` 分时视为同档，不用小数位制造虚假精度。
- 场景表与第七节覆盖率、风险标签及第十一节证据日期、代码快照配套阅读。证据日期是笔记复查日期，代码版本以提交标识定位。
- 同档只作两项目之间的比较，并使用取整前的差值；“相差小于 2 分”严格按 `< 2` 判断。它没有传递性，故场景表列出分数并说明接近关系，避免链式分组。
- 子项的运行验证缺口在置信等级和限分依据中保留；若证据缺口已使整个维度无法判断，填 U 或 ?，并降低覆盖率。

## 五、风险标签

风险标签不直接做隐式扣分。相关机制会影响对应分项，但标签仍单独展示，防止高功能分掩盖高影响边界。

| 标签 | 触发条件 |
|---|---|
| `HOST_EXEC` | 模型生成内容或工具可在宿主高权限域执行 |
| `FAIL_OPEN` | 审批、权限或策略解析异常时默认放行 |
| `AUTH_OPTIONAL` | 存在显式关闭服务鉴权的配置，关闭时相应接口开放访问 |
| `NO_ISOLATION` | shell、代码或插件执行缺少与宿主权限相称的隔离 |
| `SECRET_EXPOSURE` | 凭据明文进入前端、日志、备份或宽读取范围 |
| `UNTRUSTED_MERGE` | 网页、RAG、MCP、插件或导入资产可获得高信任指令地位 |
| `DUAL_TRUTH` | 同一会话、消息或配置存在两个可能分叉的权威事实源 |
| `NO_CANCEL` | UI 停止无法贯穿 Provider、Agent loop、工具与终态结算 |
| `STATIC_ONLY` | 关键视觉、安全、性能或平台行为只有静态代码证据，尚未运行验证 |

各项目标签的触发路径和来源链接列在第十节。配置允许的宿主执行与策略异常放行分别记录；已明确修复的行为移除标签，待验证项保留在限分依据。风险是否可接受由目标场景决定，例如 `HOST_EXEC` 对可执行消息项目可能是能力上限，同时也是必须显式处理的信任边界。

## 六、置信等级

| 等级 | 要求 |
|---|---|
| `A` | 主链和关键边界有源码定位，并有运行、测试或可复现数据验证 |
| `B` | 主链和关键边界有充分静态源码依据，未完成运行验证 |
| `C` | 只覆盖主要入口，仍有影响评分的明确证据缺口 |
| `D` | 主要依赖 README、界面文案或间接推断，不用于正式排序 |

项目总置信等级取关键高权重维度中的最低等级，不能用大量低影响证据稀释一个关键未验证项。

## 七、结果表

分项单元格采用“分数/置信等级”。八个适用维度均有可判分材料，故覆盖率为 100%；VCPToolBox 按六个适用维度归一化。全部项目的 STATIC_ONLY 证据边界统一在此记录，表中标签只列具体执行、凭据或状态风险。

| 项目 | Chat | 渲染 | 渠道 | 角色 | 工具 | 工程 | 安全 | 生态 | 基线成熟度 | 通用桌面 | Agent 工作台 | 高自由度 | 二次开发 | 覆盖/置信 | 风险标签 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| AIO Hub | 4/B | 4.5/B | 4.5/B | 4.5/B | 3.5/B | 4/B | 3.5/B | 4.5/B | 81 | 83 | 80 | 84 | 82 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| AstrBot | 4/B | 3.5/B | 4/B | 3.5/B | 3.5/B | 4/B | 3/B | 4/B | 74 | N/A | 72 | 73 | 74 | 100%/B | `HOST_EXEC` `SECRET_EXPOSURE` |
| Chatbox | 4.5/B | 4/B | 4/B | 3/B | 4/B | 4/B | 3.5/B | 3.5/B | 78 | 79 | 77 | 76 | 77 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| Cherry Studio | 4.5/B | 4.5/B | 4.5/B | 4/B | 4/B | 4.5/B | 3/B | 3.5/B | 83 | 85 | 81 | 82 | 83 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| Codex | 4.5/B | 4/B | 3/B | 3.5/B | 4.5/B | 4.5/B | 4/B | 4/B | 81 | N/A | 81 | 80 | 82 | 100%/B | `HOST_EXEC` |
| DeepChat | 4.5/B | 4.5/B | 4/B | 4.5/B | 4.5/B | 4.5/B | 3.5/B | 4/B | 86 | 86 | 86 | 86 | 86 | 100%/B | `HOST_EXEC` |
| DeepSeek Harness | 4.5/B | 4/B | 3.5/B | 4.5/B | 4.5/B | 4.5/B | 4/B | 4.5/B | 85 | N/A | 86 | 85 | 86 | 100%/B | `HOST_EXEC` |
| Dify | 4/B | 4/B | 4/B | 4.5/B | 3.5/B | 4.5/B | 3.5/B | 4.5/B | 80 | N/A | 79 | 81 | 82 | 100%/B | `HOST_EXEC` |
| Hermes Agent | 4.5/B | 4/B | 4.5/B | 3.5/B | 4.5/B | 4.5/B | 3.5/B | 4.5/B | 85 | 85 | 84 | 83 | 85 | 100%/B | `HOST_EXEC` `NO_ISOLATION` |
| Jan | 3.5/B | 4/B | 3.5/B | 3.5/B | 3/B | 3.5/B | 3.5/B | 3.5/B | 70 | 71 | 68 | 71 | 70 | 100%/B | `HOST_EXEC` `NO_ISOLATION` |
| LobeHub | 4/B | 4.5/B | 4/B | 4.5/B | 4/B | 4.5/B | 2.5/B | 4.5/B | 81 | 82 | 80 | 83 | 83 | 100%/B | `HOST_EXEC` `FAIL_OPEN` `NO_ISOLATION` `NO_CANCEL` |
| Manifold Desktop | 0.5/B | 1/B | 2/B | 0.5/B | 0.5/B | 1/B | 0.5/B | 1/B | 17 | 19 | 15 | 17 | 18 | 100%/B | `HOST_EXEC` `NO_CANCEL` |
| NextChat | 3.5/B | 3.5/B | 3.5/B | 3.5/B | 2/B | 3/B | 2/B | 2.5/B | 59 | 63 | 56 | 60 | 58 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| OpenCode | 4.5/B | 4.5/B | 3.5/B | 4/B | 4/B | 4.5/B | 3/B | 4/B | 81 | N/A | 80 | 82 | 82 | 100%/B | `HOST_EXEC` `NO_ISOLATION` |
| OpenClaw | 4.5/B | 4.5/B | 4.5/B | 4/B | 4.5/B | 4.5/B | 4/B | 4.5/B | 88 | N/A | 87 | 88 | 88 | 100%/B | `HOST_EXEC` |
| OpenOcta | 2.5/B | 2.5/B | 2/B | 3/B | 2.5/B | 2.5/B | 1.5/B | 3.5/B | 49 | N/A | 49 | 52 | 50 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| Open WebUI | 4/B | 4/B | 3.5/B | 4/B | 3.5/B | 3/B | 3/B | 4/B | 73 | 74 | 72 | 75 | 71 | 100%/B | `HOST_EXEC` `DUAL_TRUTH` `UNTRUSTED_MERGE` |
| Pi | 4/B | 3.5/B | 3.5/B | 3/B | 3.5/B | 4.5/B | 2/B | 4.5/B | 71 | N/A | 69 | 71 | 74 | 100%/B | `HOST_EXEC` `NO_ISOLATION` |
| RikkaHub | 4/B | 4/B | 3.5/B | 3.5/B | 4/B | 4/B | 2.5/B | 3.5/B | 74 | N/A | 73 | 74 | 74 | 100%/B | `HOST_EXEC` `AUTH_OPTIONAL` `NO_ISOLATION` `SECRET_EXPOSURE` |
| Risuai | 3.5/B | 3.5/B | 3/B | 4.5/B | 2/B | 3/B | 2/B | 4.5/B | 62 | 65 | 60 | 68 | 63 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| SillyTavern | 4/B | 3.5/B | 3/B | 4.5/B | 1.5/B | 2.5/B | 1/B | 4.5/B | 59 | 63 | 55 | 65 | 58 | 100%/B | `HOST_EXEC` `UNTRUSTED_MERGE` |
| VCPChat | 4/B | 4/B | 1.5/B | 3/B | 1.5/B | 2.5/B | 1.5/B | 4.5/B | 55 | 57 | 50 | 62 | 54 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| VCPMobile | 4/B | 4.5/B | 1.5/B | 3/B | 3/B | 4/B | 3/B | 3.5/B | 67 | N/A | 65 | 69 | 68 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |
| VCPToolBox | N/A | N/A | 2.5/B | 3/B | 3/B | 2.5/B | 3/B | 4/B | 58 | N/A | 59 | 63 | 58 | 100%/B | `HOST_EXEC` `NO_ISOLATION` `SECRET_EXPOSURE` |

“通用桌面”沿用第三节权重，覆盖以普通聊天为主要工作面的桌面与 Web 客户端。AstrBot、OpenClaw 以渠道/Gateway 为主，Codex、DeepSeek Harness、OpenCode、Pi 以编码运行时为主，OpenOcta 以运维为主，Dify 以应用构建和发布为主，均在其余场景比较。RikkaHub、VCPMobile 以移动端为主，该列填 N/A；VCPToolBox 为中间层，Chat 与渲染也填 N/A，其可选 OneRing 历史能力计入编排边界。

移动端与中间层的 N/A 反映场景适用性。其余场景仍可按共同维度比较，但终端渲染、原生移动渲染与 Web 渲染各自的实现代价应结合专项笔记阅读。

## 八、场景结果

下表列出各场景前六个项目（第六位如遇同分则一并列出），分数按第四节取整；完整结果见第七节。同档判断用取整前差值，显示同分时按项目名排序。

| 场景 | 前列项目与得分 | 主要解释 |
|---|---|---|
| 通用桌面客户端 | DeepChat 86；Cherry Studio 85；Hermes Agent 85；AIO Hub 83；LobeHub 82；Chatbox 79 | DeepChat 的会话、渲染与工具较强；Cherry Studio、AIO Hub、Hermes Agent 的差距很小，渠道、角色与执行边界各有取舍。 |
| Agent 工作台 | OpenClaw 87；DeepChat 86；DeepSeek Harness 86；Hermes Agent 84；Cherry Studio 81；Codex 81 | OpenClaw 与 DeepSeek Harness 接近；DeepChat 的完整工具主链和 Codex 的执行约束同样有参考价值。权限配置与外部工具边界仍需单看。 |
| 高自由度与生态 | OpenClaw 88；DeepChat 86；DeepSeek Harness 85；AIO Hub 84；Hermes Agent 83；LobeHub 83 | 此场景同时衡量扩展能力及其治理。角色内容生态可再对照 Risuai、SillyTavern；消息与桌面运行时可对照 VCPChat 的特色轴。 |
| 二次开发与架构参考 | OpenClaw 88；DeepChat 86；DeepSeek Harness 86；Hermes Agent 85；Cherry Studio 83；LobeHub 83 | 权威事实源、模块契约、恢复与迁移占较高权重。静态测试资产只支持工程判断，运行质量需要另有证据。 |

## 九、基线成熟度与产品辨识度双轴

基线成熟度按共同八维加权；产品特色点沿用特色统计对产品功能族的计分；机制族数从该统计的主参考、辅助参考列逐族计数，同项目同族只计一次。三列各自表达实现成熟度、产品差异和机制参考价值。

特色统计的证据版本标注为 2026-11-05，其项目范围与本表不同。Dify 尚待统计；OpenClaw 的零特色点沿用该文档的归口口径，已确认能力可从它的专项笔记检索。

| 项目 | 基线成熟度 | 产品特色点 | 机制族数 | 双轴解读 |
|---|---:|---:|---:|---|
| AIO Hub | 81 | 39 | 8 | 桌面工具与上下文召回覆盖较宽，渠道健康与角色配置也较完整。 |
| AstrBot | 74 | 10 | 4 | 跨 IM 消息与事件框架；平台适配是主要比较边界。 |
| Chatbox | 78 | 7 | 1 | 消息树、共享领域层与常用工具形成均衡客户端。 |
| Cherry Studio | 83 | 14 | 3 | 桌面消息树、工作区与多种 Agent 执行链。 |
| Codex | 81 | 10 | 2 | 终端编码、可回放线程与受约束的本机执行。 |
| DeepChat | 86 | 21 | 1 | 可操控会话、执行契约、轨迹与外部控制。 |
| DeepSeek Harness | 85 | 6 | 4 | 插件组合和日志重放较完整，特色集中于自引用运行时与会话目标。 |
| Dify | 80 | 待统计 | 待统计 | 应用发布、工作流和版本化 Agent；特色族尚待纳入统一统计。 |
| Hermes Agent | 85 | 24 | 4 | 持续 Agent 后端、会话谱系、学习与后台任务。 |
| Jan | 70 | 9 | 3 | 本地推理、隔离 Artifact 与受控扩展贡献。 |
| LobeHub | 81 | 22 | 2 | 异构 Agent 托管与多用户平台，权限和执行模式影响安全分。 |
| Manifold Desktop | 17 | 0 | 0 | 聊天持久化与工具回注主链仍有明确缺口。 |
| NextChat | 59 | 3 | 0 | 轻量聊天、会话 fork、隔离 Artifact 与模板分享。 |
| OpenCode | 81 | 15 | 4 | 编码会话、持久事件投影、工具插件和 Code Mode。 |
| OpenClaw | 88 | 0 | 2 | Gateway 运行时成熟度较高；原特色统计把准入和分发信任归入机制。 |
| OpenOcta | 49 | 8 | 1 | 运维触发与蜂群有辨识度，会话、审批和渠道闭环限制成熟度。 |
| Open WebUI | 73 | 25 | 1 | 多用户协作与应用表面较宽，双写和工具信任影响基线。 |
| Pi | 71 | 11 | 1 | 终端编码与可组合扩展，宿主执行和审批策略仍是主要边界。 |
| RikkaHub | 74 | 6 | 0 | 原生 Android、端侧 Linux 工作区与手机服务端。 |
| Risuai | 62 | 6 | 1 | 角色资产与提示词生态较强，通用工具治理较弱。 |
| SillyTavern | 59 | 18 | 0 | 角色、世界书与内容脚本突出，工程和权限治理分较低。 |
| VCPChat | 55 | 30 | 5 | 可执行消息、桌面与文档创作有辨识度，宿主权限和单网关限制基线。 |
| VCPMobile | 67 | 4 | 1 | 移动恢复与预渲染较完整，模型与工具编排依赖远端 VCP。 |
| VCPToolBox | 58 | 27 | 4 | 记忆与插件编排生态丰富，基线按中间层适用维度计算。 |

## 十、评分依据与风险路径

### 10.1 分项判断

下表保留决定分数的主要实现和限分因素。C/X/R/P/A/T/E 的完整专项来源在第十一节逐项目列出，安全判断综合 T、P 与 C/X 的执行、凭据和恢复证据；生态结合 A/T/R 的扩展契约。

| 项目 | 主要支撑 | 限分与适用边界 |
|---|---|---|
| AIO Hub | 历史评分依据消息树持久化、稳定前缀渲染、多 Key 健康、角色及世界书配置。当前事实：共享 Bun 后台拥有任务，SQLite 保存会话及操作回执，支持文本/原生工具和持久搜索投影。 | 宿主进程与 Skill 继承系统账户权限；画布候选持久保存并核对源版本；渠道结构与可解码的混淆凭据分存。数值采用原评分快照。 |
| AstrBot | 会话、Provider 与多来源工具构成完整消息框架；工程 4 来自核心/平台分层和主链测试，工具 3.5 体现统一执行与有限权限粒度。 | 平台消息转换有分叉，普通错误的 fallback 范围有限；Dashboard 可向有权限前端返回完整 Key，安全 3。 |
| Chatbox | 权威消息树、staging 与 revision guard 支撑 Chat 4.5；结构化 parts、Provider 注册、进程树取消与暂停恢复支撑渲染/渠道/工具各 4。 | MCP 名称碰撞会显式失败。角色仍偏预设，Windows 执行缺少 OS 沙箱，自动配置备份保留敏感字段；角色 3、安全 3.5。 |
| Cherry Studio | SQLite 消息树、流式覆盖层与 Provider 分层支撑 Chat/渲染/渠道各 4.5；工具审批、取消与轮次上限支撑工具 4。 | 普通聊天与 SDK Agent 各有执行链；acceptEdits 命令首词白名单及带凭据数据库备份限制安全至 3。可配置重试默认关闭，跨 Provider 故障转移未确认。 |
| Codex | 追加 rollout 与可重建索引、分支/回退和压缩支撑 Chat 4.5；每步工具目录、分层审批与原生沙箱支撑工具 4.5、安全 4。工程 4.5 来自协议、迁移和跨平台测试组织。 | 终端增量渲染为 4；渠道主要沿 Responses，凭据默认文件存储，多 Key 与跨渠道 failover 未找到，渠道 3。角色是配置预设，版本化实体有限，角色 3.5。 |
| DeepChat | SQLite/Tape、事务摘要锚点、结构化块和冻结执行契约支撑 Chat/渲染/工具各 4.5；角色绑定与外部控制形成较完整工作台。 | 普通 API Key 按原值写数据库字段，数据库级密钥配置尚未确认；OAuth 使用 safeStorage 并有文件回退。宿主工具与外部 ACP 各有执行边界，安全取 3.5；公共 DTO 和日志已有脱敏。 |
| DeepSeek Harness | 事件日志派生模型历史、迁移和恢复支撑 Chat 4.5；preset 修订、scope 继承、执行端一次性审批与单调守卫支撑角色/工具各 4.5。插件生命周期、契约和回放资产支撑工程/生态各 4.5。 | Web 增量块解析与帧合并较完整，聊天列表为分页而非虚拟列表，渲染 4。凭据引用明确，但多 Key 与跨渠道 failover 缺失，渠道 3.5；沙箱效果依 provider 和平台，安全 4。 |
| Dify | 服务端会话事实、结构化渲染、租户渠道与多凭据冷却分别为 4；Agent v2 不可变 revision 与工作流版本绑定支撑角色/生态各 4.5，工程契约与迁移组织支撑工程 4.5。 | 传统 Agent 与 Agent v2 的执行链分别评判；通用逐调用审批未找到，外部工具取消和厂商插件内部行为尚待确认，工具/安全各 3.5。 |
| Hermes Agent | SQLite 权威会话、回执与重启结算支撑 Chat 4.5；凭据池和分层 fallback 支撑渠道 4.5；预算、子 Agent 和工具输出留存支撑工具/生态各 4.5。 | 人格主要为命名模板，角色 3.5。local 后端按宿主权限执行，代码沙箱 RPC 子工具可绕过编排层审批；安全 3.5，容器后端按其配置另行判断。 |
| Jan | AI SDK parts、Artifact 隔离、线程助手快照与 OS keyring 形成稳定底座；受控 worker 扩展支撑生态 3.5。 | 桌面消息整文件重写且未完成回合不恢复，Chat 3.5；MCP 的循环预算与模型侧结果预算证据有限，工具 3。Key 链可应对认证/限流失败，跨 Provider failover 缺失，渠道 3.5。 |
| LobeHub | 会话流、注册式渲染、Agent 配置和多执行面支撑渲染/角色/工程/生态各 4.5；服务端 Provider 加密与多协议运行时支撑渠道 4。 | 部分内建工具默认自动执行，connector 权限查询异常可放行，stdio 和用户设备执行有宿主边界，服务端取消主要在步骤边界检查；安全 2.5。 |
| Manifold Desktop | Provider 注册和 WebView2 流式桥已存在，渠道 2、渲染 1；存储和工具模块只有部分入口进入正常聊天。 | 新对话未接持久化，助手回复未回写上下文，MCP 只展示调用而未执行回注；Chat/工具各 0.5。Markdown 缺少清洗，停止不能主动中止阻塞读取，安全 0.5。 |
| NextChat | 会话 store、Mask 副本、协议适配与隔离 Artifact 支撑 Chat/渲染/渠道/角色各 3.5；MCP 端点受功能开关和访问码保护，工具/安全各 2。 | 单次工具缺少统一审批、沙箱和步数上限，Key 可进入客户端及配置备份。MCP 子进程环境由 SDK 默认环境叠加服务器配置生成；其权限边界仍由部署承担。 |
| OpenCode | 2.x 由 durable 事件驱动 SQLite 投影，自有协议层与每步工具快照分工清楚；消息渲染结合 Worker、增量块和虚拟列表，Chat/渲染/工程各 4.5。 | 权限由工具叶子执行，shell 未找到额外沙箱；凭据已迁到 SQLite，静态保护仍有限。工具 4、渠道 3.5、安全 3；Code Mode 的受控解释器与宿主 shell 分开评判。 |
| OpenClaw | SQLite/PostgreSQL store 契约、transcript 世代与生命周期比较、共享显示投影支撑 Chat/渲染各 4.5；凭据冷却/fallback 和执行前策略复核支撑渠道/工具各 4.5。 | 角色由配置和 workspace 文件共同决定，完整角色快照与通用版本号有限，角色 4。宿主、sandbox、MCP 与设备执行域依配置选择；审批失败关闭和外部结果信任标记支撑安全 4。 |
| OpenOcta | 会话转录、运行编号、工具结果回注与 50 次循环上限已闭合，Chat/工具各 2.5；员工模板和蜂群扩展支撑角色 3、生态 3.5。 | 同键运行时超时驱逐可能并发追加，消息级编辑/分支缺失；审批恢复 UI 未接通，shell 按宿主权限运行，Provider 原始配置带 Key 返回。渠道 2、安全 1.5，渲染和工程各 2.5。 |
| Open WebUI | 服务端协作会话、多模型分支、token 级渲染和 Workspace Model 支撑 Chat/渲染/角色/生态各 4。工具按来源和权限装配，工具 3.5。 | history JSON 与消息行双写、外部内容注入与宿主 Python 工具执行需单列；LLM 普通请求缺少通用重试，工程测试覆盖较有限，工程/安全各 3。 |
| Pi | 追加会话树与恢复支撑 Chat 4，终端渲染 3.5；统一校验、取消、MCP 与 Code Mode 扩展支撑工具 3.5、生态 4.5。 | 项目资源信任与单次 shell 授权分属不同边界；通用常驻审批策略和循环上限未找到，文件/命令默认按宿主权限执行，安全 2。harness 的 FTS 和 durable 重放按独立装配理解。 |
| RikkaHub | Room 节点候选、FTS5、结构化原生渲染和工具状态机支撑 Chat/渲染/工具/工程各 4；五类配置、能力目录刷新与网络重试支撑渠道 3.5。 | 密钥型渠道仍以 LRU 轮换而无健康闭环；PRoot 主要重映射路径和身份，内嵌 Web 在 JWT 关闭时开放访问，二维码与备份可带 Key，安全 2.5。 |
| Risuai | 角色卡、世界书、记忆及多种导入资产支撑角色/生态各 4.5；块编码存档、备份回退与窗口化消息使 Chat/渲染各 3.5。 | reroll 候选只在内存，工具分散于 Provider 循环且仅部分内部写操作审批；凭据随主存档、备份和同步流转，工具/安全各 2。插件 iframe 沙箱只覆盖该插件执行面。 |
| SillyTavern | 角色卡、世界书、swipe 和内容扩展支撑角色/生态各 4.5；完整聊天编辑路径支撑 Chat 4，渲染 3.5。 | 整文件会话和较少核心回归资产限制工程 2.5；工具立即执行、导入内容可注册脚本工具，工具 1.5、安全 1。Secret 默认从全量 ZIP 排除，显式开启密钥暴露配置时才进入归档。 |
| VCPChat | Topic/群聊、按文件写入队列和临时文件提交支撑 Chat 4；稳定区/尾区与可执行消息支撑渲染 4、生态 4.5。单聊中断请求失败后有本地流取消兜底。 | 整份 replace 仍可覆盖并发变化；默认分布式工具、宿主脚本与 Desktop Push 权限较宽，凭据备份及单网关限制仍在。工具/渠道各 1.5、安全 1.5；主请求挂起超时和远端副作用收束另需运行观察。 |
| VCPMobile | SQLite 消息与生成恢复、事务终态、Rust AST 预渲染和帧级 DOM 更新支撑 Chat 4、渲染 4.5；模块与迁移/测试组织支撑工程 4。 | 单网关渠道为 1.5，角色实时读取而无版本快照，角色 3。设备工具默认禁用、启用白名单异常关闭且可取消，工具/安全各 3；PRoot CLI 和凭据配置仍有本机边界。 |
| VCPToolBox | 统一协议、审批等待、分布式结果与语义模型路由支撑工具/角色/安全各 3；插件和记忆编排支撑生态 4。OneRing 提供可选 Agent 历史和回合状态。 | 上游单出口单 Key 使渠道 2.5；审批身份共用全局 Key，管理员验证码的强制校验由各插件承担，宿主与插件隔离强度有差异，工程 2.5。 |

### 10.2 标签触发路径

NO_ISOLATION 记录已读执行路径的隔离边界；外部 MCP 自有沙箱、用户选配容器和操作系统保护按部署另行确认。SECRET_EXPOSURE 的具体落点逐项写明。显式关闭认证用 AUTH_OPTIONAL，策略异常放行用 FAIL_OPEN。

| 项目 | 触发路径 | 直接来源 |
|---|---|---|
| AIO Hub | 本地进程和 Skill 使用宿主账户权限；可执行消息的权限按具体 iframe 与宿主配置判断。Profile 凭据使用独立可解码混淆文件，文件权限与导出路径各有边界。 | [T](Agent工具/AIO-Hub-Agent工具调查笔记.md) [P](LLM渠道管理/AIO-Hub-LLM渠道管理调查笔记.md) |
| AstrBot | 本地/插件工具使用服务进程权限；Dashboard 列表可向获权前端返回完整 Key。 | [T](Agent工具/AstrBot-Agent工具调查笔记.md) [P](LLM渠道管理/AstrBot-LLM渠道管理调查笔记.md) |
| Chatbox | 桌面代码执行、MCP 可启动宿主进程；Windows 无 OS 沙箱，自动配置备份携带凭据。 | [T](Agent工具/Chatbox-Agent工具调查笔记.md) [P](LLM渠道管理/Chatbox-LLM渠道管理调查笔记.md) |
| Cherry Studio | 主进程、MCP 与 SDK 二进制承接工具；命令授权有首词匹配边界，SQLite 备份包含明文 Provider 凭据。 | [T](Agent工具/Cherry-Studio-Agent工具调查笔记.md) [P](LLM渠道管理/Cherry-Studio-LLM渠道管理调查笔记.md) |
| Codex | 授权后的执行工具可操作宿主环境；实际范围由沙箱、网络和提权配置决定，原生沙箱限制单独计入安全分。 | [T](Agent工具/Codex-Agent工具调查笔记.md) |
| DeepChat | ToolService 与 MCP 在主进程或外部进程执行，full_access 可放行模型来源调用；执行契约和审批约束具体请求。 | [T](Agent工具/DeepChat-Agent工具调查笔记.md) |
| DeepSeek Harness | 工具/provider 与宿主同进程；文件和 shell 通过所选本地、沙箱或远端 provider 执行，权限预设决定范围。 | [T](Agent工具/DeepSeek-Harness-Agent工具调查笔记.md) |
| Dify | 传统 ToolEngine 可在 API 服务进程调用工具实现；Agent v2、插件 daemon 与远端 MCP 各有执行位置。 | [T](Agent工具/Dify-Agent工具调查笔记.md) |
| Hermes Agent | local 后端没有强制沙箱，工具使用宿主权限；execute_code 的 RPC 子调用可绕过编排层审批。 | [T](Agent工具/Hermes-Agent-Agent工具调查笔记.md) |
| Jan | MCP 经 Rust/Tauri 桥启动本地进程；已有审批，但该路径未确认额外 OS 级沙箱。 | [T](Agent工具/Jan-Agent工具调查笔记.md) |
| LobeHub | 宿主/stdio 执行缺少统一隔离；connector 权限数据库异常可放行，服务端中断主要在步骤边界检查。 | [T](Agent工具/LobeHub-Agent工具调查笔记.md) |
| Manifold Desktop | 未清洗 Markdown 进入 WebView2 宿主页面；停止标记无法主动打断阻塞流读取。HOST_EXEC 指该消息执行面。 | [R](消息渲染器/Manifold-Desktop-消息渲染调查笔记.md) [X](对话请求与上下文/Manifold-Desktop-对话请求与上下文调查笔记.md) |
| NextChat | MCP 在服务端启动子进程，单次工具缺少统一隔离；Access store 和配置备份包含 API Key。 | [T](Agent工具/NextChat-Agent工具调查笔记.md) [P](LLM渠道管理/NextChat-LLM渠道管理调查笔记.md) |
| OpenCode | shell 以启动用户权限执行，未找到额外沙箱；凭据以普通数据库记录持久化，其保护取决于本机访问范围。 | [T](Agent工具/OpenCode-Agent工具调查笔记.md) [P](LLM渠道管理/OpenCode-LLM渠道管理调查笔记.md) |
| OpenClaw | 文件、shell 和插件可按配置在 Gateway 主机执行；sandbox 与设备执行按各自运行配置收窄。 | [T](Agent工具/OpenClaw-Agent工具调查笔记.md) |
| OpenOcta | shell 在 Gateway 宿主执行且无 OS 沙箱；config.get 可返回带 Provider Key 的原始配置。 | [T](Agent工具/OpenOcta-Agent工具调查笔记.md) [P](LLM渠道管理/OpenOcta-LLM渠道管理调查笔记.md) |
| Open WebUI | 数据库本地 Python 工具在服务进程执行；history JSON 与消息行双写，检索内容可经模板进入高信任提示。 | [T](Agent工具/Open-WebUI-Agent工具调查笔记.md) [C](会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md) [X](对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md) |
| Pi | shell/文件工具按宿主权限运行；审批依赖扩展钩子，默认本地路径缺少 OS 隔离。 | [T](Agent工具/Pi-Agent工具调查笔记.md) |
| RikkaHub | 端侧 PRoot shell 与应用共用宿主权限边界；关闭 JWT 后内嵌 Web API 开放访问，二维码配置和备份可带凭据。 | [T](Agent工具/RikkaHub-Agent工具调查笔记.md) [P](LLM渠道管理/RikkaHub-LLM渠道管理调查笔记.md) |
| Risuai | 桌面 MCP 启动本地进程，通用工具审批覆盖有限；API Key 随数据库、请求日志、备份及云同步流转。 | [T](Agent工具/Risuai-Agent工具调查笔记.md) [P](LLM渠道管理/Risuai-LLM渠道管理调查笔记.md) |
| SillyTavern | 导入内容和扩展可注册 STscript 工具，调用在当前聊天权限下立即执行；内容与工具注册的信任边界相连。 | [T](Agent工具/SillyTavern-Agent工具调查笔记.md) |
| VCPChat | 默认分布式节点暴露本机工具，Desktop Push 直接进入桌面画布；宿主脚本、宽本机权限和明文凭据备份仍可达。 | [T](Agent工具/VCPChat-Agent工具调查笔记.md) [P](LLM渠道管理/VCPChat-LLM渠道管理调查笔记.md) |
| VCPMobile | 用户启用后设备节点可启动本机 PRoot CLI；Key 随全局设置读写并进入配置管理路径，平台级保护待验证。 | [T](Agent工具/VCPMobile-Agent工具调查笔记.md) [P](LLM渠道管理/VCPMobile-LLM渠道管理调查笔记.md) |
| VCPToolBox | 插件以宿主权限执行且隔离强度不一；全局 Key 承担节点与审批身份，配置及插件环境可持有明文凭据。 | [T](Agent工具/VCPToolBox-Agent工具调查笔记.md) [P](LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md) |

## 十一、依据索引

- [AI 客户端特色功能贡献统计](AI客户端特色功能贡献统计.md)
- [Agent 工具横向对比](Agent工具/Agent工具横向对比.md)
- [Agent 角色横向对比](Agent角色/Agent角色横向对比.md)
- [会话与消息管理横向对比](会话与消息管理/会话与消息管理横向对比.md)
- [对话请求与上下文横向对比](对话请求与上下文/对话请求与上下文横向对比.md)
- [消息渲染器横向对比](消息渲染器/消息渲染器横向对比.md)
- [LLM 渠道管理横向对比](LLM渠道管理/LLM渠道管理横向对比.md)
- [仓库分布横向对比](仓库分布/仓库分布横向对比.md)

C=会话与消息管理，X=对话请求与上下文，R=消息渲染器，P=LLM 渠道管理，A=Agent 角色，T=Agent 工具，E=仓库分布。以下日期取七类专项元数据的最早与最晚记录；提交标识取同一组笔记声明的代码快照，完整 SHA 保留在链接目标。汇总用于导航，具体分项和标签以专项主链为依据。

| 项目 | 证据更新日期 | 代码快照 | 专项来源 | 能力汇总 |
|---|---|---|---|---|
| AIO Hub | 评分：2026-11-05；事实：2026-12-10 | 评分：`03cf4b6e02`；事实：`b2b73fc555337cfbc44fc6ff5c165da653f93de1` | [C](会话与消息管理/AIO-Hub-会话与消息管理调查笔记.md) [X](对话请求与上下文/AIO-Hub-对话请求与上下文调查笔记.md) [R](消息渲染器/AIO-Hub-消息渲染器调查笔记.md) [P](LLM渠道管理/AIO-Hub-LLM渠道管理调查笔记.md) [A](Agent角色/AIO-Hub-Agent角色配置调查笔记.md) [T](Agent工具/AIO-Hub-Agent工具调查笔记.md) [E](仓库分布/AIO-Hub-仓库分布调查笔记.md) | [汇总](已调查能力汇总/AIO-Hub-已调查能力汇总.md) |
| AstrBot | 2026-11-04 至 2026-11-05 | `f926af99ec` | [C](会话与消息管理/AstrBot-会话与消息管理调查笔记.md) [X](对话请求与上下文/AstrBot-对话请求与上下文调查笔记.md) [R](消息渲染器/AstrBot-消息渲染器调查笔记.md) [P](LLM渠道管理/AstrBot-LLM渠道管理调查笔记.md) [A](Agent角色/AstrBot-Agent角色配置调查笔记.md) [T](Agent工具/AstrBot-Agent工具调查笔记.md) [E](仓库分布/AstrBot-仓库分布调查笔记.md) | [汇总](已调查能力汇总/AstrBot-已调查能力汇总.md) |
| Chatbox | 2026-11-04 至 2026-11-05 | `d17455c5ca` | [C](会话与消息管理/Chatbox-会话与消息管理调查笔记.md) [X](对话请求与上下文/Chatbox-对话请求与上下文调查笔记.md) [R](消息渲染器/Chatbox-消息渲染调查笔记.md) [P](LLM渠道管理/Chatbox-LLM渠道管理调查笔记.md) [A](Agent角色/Chatbox-Agent角色配置调查笔记.md) [T](Agent工具/Chatbox-Agent工具调查笔记.md) [E](仓库分布/Chatbox-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Chatbox-已调查能力汇总.md) |
| Cherry Studio | 2026-11-04 至 2026-11-05 | `e2fd716e56` | [C](会话与消息管理/Cherry-Studio-会话与消息管理调查笔记.md) [X](对话请求与上下文/Cherry-Studio-对话请求与上下文调查笔记.md) [R](消息渲染器/Cherry-Studio-消息渲染调查笔记.md) [P](LLM渠道管理/Cherry-Studio-LLM渠道管理调查笔记.md) [A](Agent角色/Cherry-Studio-Agent角色配置调查笔记.md) [T](Agent工具/Cherry-Studio-Agent工具调查笔记.md) [E](仓库分布/Cherry-Studio-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Cherry-Studio-已调查能力汇总.md) |
| Codex | 2026-11-04 至 2026-11-10 | `021fccb046` | [C](会话与消息管理/Codex-会话与消息管理调查笔记.md) [X](对话请求与上下文/Codex-对话请求与上下文调查笔记.md) [R](消息渲染器/Codex-消息渲染器调查笔记.md) [P](LLM渠道管理/Codex-LLM渠道管理调查笔记.md) [A](Agent角色/Codex-Agent角色配置调查笔记.md) [T](Agent工具/Codex-Agent工具调查笔记.md) [E](仓库分布/Codex-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Codex-已调查能力汇总.md) |
| DeepChat | 2026-11-04 至 2026-11-05 | `3db91f876a` | [C](会话与消息管理/DeepChat-会话与消息管理调查笔记.md) [X](对话请求与上下文/DeepChat-对话请求与上下文调查笔记.md) [R](消息渲染器/DeepChat-消息渲染器调查笔记.md) [P](LLM渠道管理/DeepChat-LLM渠道管理调查笔记.md) [A](Agent角色/DeepChat-Agent角色配置调查笔记.md) [T](Agent工具/DeepChat-Agent工具调查笔记.md) [E](仓库分布/DeepChat-仓库分布调查笔记.md) | [汇总](已调查能力汇总/DeepChat-已调查能力汇总.md) |
| DeepSeek Harness | 2026-11-04 至 2026-11-05 | `8bd073392e` | [C](会话与消息管理/DeepSeek-Harness-会话与消息管理调查笔记.md) [X](对话请求与上下文/DeepSeek-Harness-对话请求与上下文调查笔记.md) [R](消息渲染器/DeepSeek-Harness-消息渲染器调查笔记.md) [P](LLM渠道管理/DeepSeek-Harness-LLM渠道管理调查笔记.md) [A](Agent角色/DeepSeek-Harness-Agent角色调查笔记.md) [T](Agent工具/DeepSeek-Harness-Agent工具调查笔记.md) [E](仓库分布/DeepSeek-Harness-仓库分布调查笔记.md) | [汇总](已调查能力汇总/DeepSeek-Harness-已调查能力汇总.md) |
| Dify | 2026-11-04 至 2026-11-05 | `e568478f8f` | [C](会话与消息管理/Dify-会话与消息管理调查笔记.md) [X](对话请求与上下文/Dify-对话请求与上下文调查笔记.md) [R](消息渲染器/Dify-消息渲染器调查笔记.md) [P](LLM渠道管理/Dify-LLM渠道管理调查笔记.md) [A](Agent角色/Dify-Agent角色配置调查笔记.md) [T](Agent工具/Dify-Agent工具调查笔记.md) [E](仓库分布/Dify-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Dify-已调查能力汇总.md) |
| Hermes Agent | 2026-11-04 至 2026-11-05 | `71736c9f32` | [C](会话与消息管理/Hermes-Agent-会话与消息管理调查笔记.md) [X](对话请求与上下文/Hermes-Agent-对话请求与上下文调查笔记.md) [R](消息渲染器/Hermes-Agent-消息渲染器调查笔记.md) [P](LLM渠道管理/Hermes-Agent-LLM渠道管理调查笔记.md) [A](Agent角色/Hermes-Agent-Agent角色配置调查笔记.md) [T](Agent工具/Hermes-Agent-Agent工具调查笔记.md) [E](仓库分布/Hermes-Agent-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Hermes-Agent-已调查能力汇总.md) |
| Jan | 2026-11-04 至 2026-11-05 | `12c59c8b8b` | [C](会话与消息管理/Jan-会话与消息管理调查笔记.md) [X](对话请求与上下文/Jan-对话请求与上下文调查笔记.md) [R](消息渲染器/Jan-消息渲染器调查笔记.md) [P](LLM渠道管理/Jan-LLM渠道管理调查笔记.md) [A](Agent角色/Jan-Agent角色配置调查笔记.md) [T](Agent工具/Jan-Agent工具调查笔记.md) [E](仓库分布/Jan-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Jan-已调查能力汇总.md) |
| LobeHub | 2026-11-04 至 2026-11-10 | `67aaf17da1` | [C](会话与消息管理/LobeHub-会话与消息管理调查笔记.md) [X](对话请求与上下文/LobeHub-对话请求与上下文调查笔记.md) [R](消息渲染器/LobeHub-消息渲染调查笔记.md) [P](LLM渠道管理/LobeHub-LLM渠道管理调查笔记.md) [A](Agent角色/LobeHub-Agent角色配置调查笔记.md) [T](Agent工具/LobeHub-Agent工具调查笔记.md) [E](仓库分布/LobeHub-仓库分布调查笔记.md) | [汇总](已调查能力汇总/LobeHub-已调查能力汇总.md) |
| Manifold Desktop | 2026-08-06 至 2026-11-05 | `3d7448fb2e` | [C](会话与消息管理/Manifold-Desktop-会话与消息管理调查笔记.md) [X](对话请求与上下文/Manifold-Desktop-对话请求与上下文调查笔记.md) [R](消息渲染器/Manifold-Desktop-消息渲染调查笔记.md) [P](LLM渠道管理/Manifold-Desktop-LLM渠道管理调查笔记.md) [A](Agent角色/Manifold-Desktop-Agent角色配置调查笔记.md) [T](Agent工具/Manifold-Desktop-Agent工具调查笔记.md) [E](仓库分布/Manifold-Desktop-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Manifold-Desktop-已调查能力汇总.md) |
| NextChat | 2026-11-04 至 2026-11-05 | `1d3dc33151` | [C](会话与消息管理/NextChat-会话与消息管理调查笔记.md) [X](对话请求与上下文/NextChat-对话请求与上下文调查笔记.md) [R](消息渲染器/NextChat-消息渲染器调查笔记.md) [P](LLM渠道管理/NextChat-LLM渠道管理调查笔记.md) [A](Agent角色/NextChat-Agent角色配置调查笔记.md) [T](Agent工具/NextChat-Agent工具调查笔记.md) [E](仓库分布/NextChat-仓库分布调查笔记.md) | [汇总](已调查能力汇总/NextChat-已调查能力汇总.md) |
| OpenCode | 2026-11-04 至 2026-11-05 | `7864a94152` | [C](会话与消息管理/OpenCode-会话与消息管理调查笔记.md) [X](对话请求与上下文/OpenCode-对话请求与上下文调查笔记.md) [R](消息渲染器/OpenCode-消息渲染调查笔记.md) [P](LLM渠道管理/OpenCode-LLM渠道管理调查笔记.md) [A](Agent角色/OpenCode-Agent角色配置调查笔记.md) [T](Agent工具/OpenCode-Agent工具调查笔记.md) [E](仓库分布/OpenCode-仓库分布调查笔记.md) | [汇总](已调查能力汇总/OpenCode-已调查能力汇总.md) |
| OpenClaw | 2026-11-04 至 2026-11-05 | `55a554e78a` | [C](会话与消息管理/OpenClaw-会话与消息管理调查笔记.md) [X](对话请求与上下文/OpenClaw-对话请求与上下文调查笔记.md) [R](消息渲染器/OpenClaw-消息渲染器调查笔记.md) [P](LLM渠道管理/OpenClaw-LLM渠道管理调查笔记.md) [A](Agent角色/OpenClaw-Agent角色配置调查笔记.md) [T](Agent工具/OpenClaw-Agent工具调查笔记.md) [E](仓库分布/OpenClaw-仓库分布调查笔记.md) | [汇总](已调查能力汇总/OpenClaw-已调查能力汇总.md) |
| OpenOcta | 2026-11-04 至 2026-11-05 | `0c7dac2284` | [C](会话与消息管理/OpenOcta-会话与消息管理调查笔记.md) [X](对话请求与上下文/OpenOcta-对话请求与上下文调查笔记.md) [R](消息渲染器/OpenOcta-消息渲染器调查笔记.md) [P](LLM渠道管理/OpenOcta-LLM渠道管理调查笔记.md) [A](Agent角色/OpenOcta-Agent角色配置调查笔记.md) [T](Agent工具/OpenOcta-Agent工具调查笔记.md) [E](仓库分布/OpenOcta-仓库分布调查笔记.md) | [汇总](已调查能力汇总/OpenOcta-已调查能力汇总.md) |
| Open WebUI | 2026-11-04 至 2026-11-05 | `c38885a1a7` | [C](会话与消息管理/Open-WebUI-会话与消息管理调查笔记.md) [X](对话请求与上下文/Open-WebUI-对话请求与上下文调查笔记.md) [R](消息渲染器/Open-WebUI-消息渲染器调查笔记.md) [P](LLM渠道管理/Open-WebUI-LLM渠道管理调查笔记.md) [A](Agent角色/Open-WebUI-Agent角色配置调查笔记.md) [T](Agent工具/Open-WebUI-Agent工具调查笔记.md) [E](仓库分布/Open-WebUI-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Open-WebUI-已调查能力汇总.md) |
| Pi | 2026-11-04 至 2026-11-05 | `ff33ef42c4` | [C](会话与消息管理/Pi-会话与消息管理调查笔记.md) [X](对话请求与上下文/Pi-对话请求与上下文调查笔记.md) [R](消息渲染器/Pi-消息渲染器调查笔记.md) [P](LLM渠道管理/Pi-LLM渠道管理调查笔记.md) [A](Agent角色/Pi-Agent角色配置调查笔记.md) [T](Agent工具/Pi-Agent工具调查笔记.md) [E](仓库分布/Pi-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Pi-已调查能力汇总.md) |
| RikkaHub | 2026-11-04 至 2026-11-05 | `903e058b93` | [C](会话与消息管理/RikkaHub-会话与消息管理调查笔记.md) [X](对话请求与上下文/RikkaHub-对话请求与上下文调查笔记.md) [R](消息渲染器/RikkaHub-消息渲染器调查笔记.md) [P](LLM渠道管理/RikkaHub-LLM渠道管理调查笔记.md) [A](Agent角色/RikkaHub-Agent角色配置调查笔记.md) [T](Agent工具/RikkaHub-Agent工具调查笔记.md) [E](仓库分布/RikkaHub-仓库分布调查笔记.md) | [汇总](已调查能力汇总/RikkaHub-已调查能力汇总.md) |
| Risuai | 2026-11-04 至 2026-11-05 | `39f1ac1472` | [C](会话与消息管理/Risuai-会话与消息管理调查笔记.md) [X](对话请求与上下文/Risuai-对话请求与上下文调查笔记.md) [R](消息渲染器/Risuai-消息渲染调查笔记.md) [P](LLM渠道管理/Risuai-LLM渠道管理调查笔记.md) [A](Agent角色/Risuai-Agent角色配置调查笔记.md) [T](Agent工具/Risuai-Agent工具调查笔记.md) [E](仓库分布/Risuai-仓库分布调查笔记.md) | [汇总](已调查能力汇总/Risuai-已调查能力汇总.md) |
| SillyTavern | 2026-09-16 至 2026-11-05 | `06bde939fb` | [C](会话与消息管理/SillyTavern-会话与消息管理调查笔记.md) [X](对话请求与上下文/SillyTavern-对话请求与上下文调查笔记.md) [R](消息渲染器/SillyTavern-消息渲染调查笔记.md) [P](LLM渠道管理/SillyTavern-LLM渠道管理调查笔记.md) [A](Agent角色/SillyTavern-Agent角色配置调查笔记.md) [T](Agent工具/SillyTavern-Agent工具调查笔记.md) [E](仓库分布/SillyTavern-仓库分布调查笔记.md) | [汇总](已调查能力汇总/SillyTavern-已调查能力汇总.md) |
| VCPChat | 2026-11-04 至 2026-11-05 | `ce98822667` | [C](会话与消息管理/VCPChat-会话与消息管理调查笔记.md) [X](对话请求与上下文/VCPChat-对话请求与上下文调查笔记.md) [R](消息渲染器/VCPChat-消息渲染器调查笔记.md) [P](LLM渠道管理/VCPChat-LLM渠道管理调查笔记.md) [A](Agent角色/VCPChat-Agent角色配置调查笔记.md) [T](Agent工具/VCPChat-Agent工具调查笔记.md) [E](仓库分布/VCPChat-仓库分布调查笔记.md) | [汇总](已调查能力汇总/VCPChat-已调查能力汇总.md) |
| VCPMobile | 2026-11-04 至 2026-11-05 | `5fa2eb09e4` | [C](会话与消息管理/VCPMobile-会话与消息管理调查笔记.md) [X](对话请求与上下文/VCPMobile-对话请求与上下文调查笔记.md) [R](消息渲染器/VCPMobile-消息渲染器调查笔记.md) [P](LLM渠道管理/VCPMobile-LLM渠道管理调查笔记.md) [A](Agent角色/VCPMobile-Agent角色配置调查笔记.md) [T](Agent工具/VCPMobile-Agent工具调查笔记.md) [E](仓库分布/VCPMobile-仓库分布调查笔记.md) | [汇总](已调查能力汇总/VCPMobile-已调查能力汇总.md) |
| VCPToolBox | 2026-11-04 至 2026-11-05 | `018cd7fae1` | [C](会话与消息管理/VCPToolBox-会话与消息管理调查笔记.md) [X](对话请求与上下文/VCPToolBox-对话请求与上下文调查笔记.md) N/A [P](LLM渠道管理/VCPToolBox-LLM渠道管理调查笔记.md) [A](Agent角色/VCPToolBox-Agent角色配置调查笔记.md) [T](Agent工具/VCPToolBox-Agent工具调查笔记.md) [E](仓库分布/VCPToolBox-仓库分布调查笔记.md) | [汇总](已调查能力汇总/VCPToolBox-已调查能力汇总.md) |
