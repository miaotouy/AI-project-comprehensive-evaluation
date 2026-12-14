# Octopus-SI-OS 检索增强与认知编排调查笔记

> 调查对象：`miuuyy/Octopus-SI-OS`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`6bcd0e4566b5130486e1be81be248f0ff5eed0be`（分支：`main`）
>
> 调查方式：静态追踪集合绑定、查询排序、Codex 工具结果回流及两类后台维护配置和执行入口；复查随仓库提供的测试夹具
>
> 调查范围：长期笔记检索、读取与写回；回注以 Codex 适配器为例，通用知识集合发布和其他提供商的上下文行为超出本篇范围
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

- **工具化检索／主链确认（源码事实）**：运行中的模型按需查询已绑定的集合。`memory.search` 在当前执行环境及其祖先环境可见的活跃条目中做词项排序，返回短预览及修订号；模型可继续读正文、检查来源，或换词重查。一次工具调用只执行一次排序。
- **主动记忆演化／主链确认（源码事实，未运行）**：观察者在源回合收束后消费经验投影，用源回合的环境作用域保存笔记，并由专用校验器核对发布回执。空闲整理则由定时制品唤醒一个普通任务；是否合并、纠正或维持原状，由模型通过同一组记忆工具决定。定时唤醒、实际文件写入与观察者的发布成功凭证分别是三层证据。

## 事实对象与摄取

默认记忆入口绑定安装级系统资料集合。事实源是集合 `entries/` 下的条目 JSON：内置条目可包含可复用的指导，运行中保存的笔记也使用同一条目结构，带标题、描述、适用范围、发布状态、正文和证据引用。证据默认指向实际保存调用；笔记中关于事实、推断与适用条件的区分由写入者组织。仓库中的 `registry/artifact/artifact-system-library/entries/large-goal.json` 是内置条目示例，运行时笔记的构造见 `registry/worker_environment_kind/system_room/packages/octopus-system-room-env/src/memory_bound.rs:380-412`。

`memory.save` 直接保存一条独立笔记，正文上限 8,192 字节。若可见活跃条目已有规范化后相同的正文，则返回已有条目。修订可走两条路：同环境且未受 worker 范围限制的旧条目可随新条目发布而撤回；较宽范围的旧条目可通过一条新笔记关联纠正，能同时看到两者的读者会收到纠正指针。撤回保留原条目记录，并从常规查询中移除。参见 `memory_bound.rs:194-283,415-450,685-710`（下文简称沿用该源码目录）。

查询时现读条目，并从可见集合构造词项和统计量。搜索路径复用集合的读取与校验逻辑，沿 `Memory::search` 到 `memory_rank::rank` 可见按条目全文做词法排序；该路径使用的派生数据只活在当次查询中，无向量化、切块摄取任务或跨调用检索索引需要重建。证据正文也不加入打分，模型可按需单独查看。

## 从查询到模型回注

1. **入口与授权。** 模型发出 `memory.search`；注册把它路由到系统记忆门，查询参数只决定查什么和返回多少，集合来源由门的私有绑定确定。处理器要求本次调用持有唯一且精确的集合制品引用，并核对读取授权；再以运行的执行环境（EE）及其祖先链筛选条目，同时保留调用者的 worker 接口约束。缺少绑定、祖先记录无法解析或授权不足时走错误返回。参见 系统房的 `collection_tools.rs` 与 `memory_bound.rs:161-191,642-659,895-924`。
2. **生成候选。** 查询按字母数字连续串切词并小写化，去掉单字符和重复词，最多保留 32 个。候选是过滤后的活跃条目；正文与标题参与打分，标题词项权重为 2，描述若只是正文开头则跳过，默认适用说明也跳过。查询至少要得到一个有效词；这套切词按字符类别分隔，对无空格连续文本的召回表现仍需实测。参见 `memory_bound.rs:501-514,938-949,998-1006`。
3. **打分与截取。** 完整词使用 BM25 式分数，文档频率和长度统计来自本次可见语料。某个查询词在条目中没有完整词命中且至少三字符时，再将词前缀或词内子串计入部分分，词内权重较低。按完整词分、部分分、条目 ID 依次降序；不同作用域可能产生不同分值。默认返回 8 条，允许 1–20 条。参见 `memory_rank.rs:4-106`、`memory_bound.rs:515-537`。
4. **返回与进一步读取。** 每行带条目 ID、修订号、标题、描述、作用域、使用记录和纠正指针，以及四舍五入至四位小数的分数、匹配类型和最多 320 字符的正文预览。有完整词命中时，展示分数取完整词分；次排序使用的部分分仍留在内部。模型可按 ID 和可选修订号读全文或另取证据；指定修订已变化时返回错误。查询本身只读使用记录，读全文会为该笔记记录当天使用。参见 `memory_bound.rs:521-603,662-682,743-770`。

处理器的结果走普通工具返回制品。以 Codex 为例，提供商在运行范围内用关联 ID 找到待完成的工具调用，再核对工具名；将结果 JSON 编成该调用的响应内容，超过传输文本上限时走有预算的结果投影。模型看到候选后可以继续读笔记、修改查询或直接回答；搜索处理器本身到返回候选即结束，追加查询属于模型下一次工具调用。证据见 `registry/interface/world_provider_codex/packages/octopus-provider-codex/src/handler/driver_resume.rs:4-51` 及同目录 `native_results.rs:189-204,246-295`。

## 后台写回：观察者与空闲整理

### 观察者：从源回合到可核验的发布结果

启用观察者的运行拥有一组配套绑定。源回合收束后，投影根据选中的输入及其后续会话记录生成经验制品，保留源运行、环境、终结制品和账本位置。普通投影有独立限额，默认输出 128 KiB、最多 64 条投影记录；超限时可以先缩减可选内容，来源引用仍须保留。准入后的经验制品交给观察者模型；角色任务要求先查重，再按条保存长期有用的经验。参见 `registry/interface/system_worker_memory_observer/maintenance.json` 与 `registry/interface/system_context/packages/octopus-context-projection/src/lib.rs:356-446,496-606`。

观察者的记忆门声明它观察的是哪个运行。搜索和保存时，记忆门从本次已准入的经验制品解析源回合 EE，并校验运行、集合及来源坐标；这个 EE 决定读取的环境链与写入的新条目范围。观察者自己的服务环境仍负责承载运行，记忆操作保留它的 worker 身份。找不到符合绑定的经验时，记忆操作在产生效果前拒绝。参见 `memory_observation.rs:9-57` 与 `memory_bound.rs:175-183,390-405`。

发布验证发生在工具落盘之后。观察者以 JSON 报告无变更或发布回执，投影另外从会话记录提取完整的保存调用及对应结果。校验器按关联 ID 和顺序核对，要求发布申报覆盖每个实际保存结果，并检查条目作用域、写入目录、回执状态和写后读回摘要；返回已有笔记的结果不计为新增发布。发布校验见 `registry/verifier/memory_capture_outcome/verify.py:36-104`。

通过才产生 `memory.capture.completed`；无法解析或验证拒绝时，投影可发出 `memory.capture.error` 并结清该观察输入。校验对象是已发生的工具效果及其回执，这条链路未见由结果拒绝触发的条目回滚。参见 `registry/interface/system_context/packages/octopus-context-projection/src/lib.rs` 的 `project_outcome`。

### 空闲整理：定时唤醒与普通工具写入

Codex 安装包提供三小时空闲整理配置。触发模板初始关闭，安装流程可创建整理任务并启用触发器。定时任务的安装入口见 `app/electron/projection/scheduled.cjs:203-276`，三小时配置见 `app/distribution/local-packages/packs/codex.json:307-322`。

唤醒后由任务模型列举可见条目和使用记录，再读取相关笔记、核对来源并决定是否保存替代或纠正条目。整理角色的授权上限允许读、新建和变更制品，写入仍经过普通记忆门及调用授权；本次读到的整理任务绑定与角色策略使用普通工具回传，观察者的 `memory_capture_outcome` 是单独的结果验收路径。参见 `registry/interface/system_worker_memory_consolidation/policy.json:48-75`。

冲突处理由模型依据提示判断：触发模板的默认提醒偏向较新笔记，整理角色和记忆契约还要求核对来源、日期与用户最新适用决定。两种提示见 `registry/interface/world_memory_cron/activation.json` 与 `registry/artifact/artifact-role-memory-consolidation/artifact.json`。工具回执用于确认文件效果，合并或纠正是否忠实保留事实仍需对照源笔记和实际写入内容。

一次观察者回合可能尝试保存多条笔记。若某一条在制订发布计划前被拒，执行端可附上 `memory_publication: not_attempted`；验证器把该条视为已知的无发布效果，继续核对同回合的成功保存。缺少这项证明时，执行失败或副作用不确定仍会挡住整份捕获结果的验证。拒绝凭据由系统房的 `memory_bound.rs:472-480` 生成；验证分支见 `registry/verifier/memory_capture_outcome/verify.py:69-76`。

## 预算、可观测与恢复

| 维度 | 已确认的行为 |
|---|---|
| 集合读取成本 | 默认集合允许最多 4,096 个条目、单条 256 KiB、扫描 16 MiB。搜索对可见记录排序后才按结果数截取；结果少也要读集合。扫描期间条目或描述文件发生变化会报错。见 `registry/artifact/artifact-system-library/artifact.json` 与 `registry/interface/system_context/packages/octopus-context-collections/src/lib.rs:411-478`。 |
| 排序解释 | 工具正文提供查询、展示分数和匹配类型。候选级分值可以复查；命中词贡献和截断前的候选清单留在处理器内部。 |
| 来源与复查 | 正文读取可指定修订，来源检查工具按笔记的证据引用读取支持的制品摘要。列表分页的游标绑定当前可见条目及修订的指纹，集合变化后从第一页重新列举。见 `memory_evidence.rs:27-95`、`memory_bound.rs:583-639`。 |
| 持久化与重放 | 条目、撤回状态、纠正关系与按日使用记录落盘。保存先按调用制品内容保存写入计划，再有序执行计划；中途失败时回传已完成的写入，同一调用可用保留计划继续。查询重启后重新读取当前条目。见 `memory_bound.rs:209-375,743-770`。 |
| 内容信任 | 作用域约束谁能读取；笔记正文仍是模型收到的数据。记忆指导要求比较来源与时效，观察者任务还把引用的源回合文本明确标为证据。实际模型对过时信息或诱导文本的处理效果需运行观察。 |

## 横向比较与未验证事项

按本类谱系，可与工具化检索比较作用域、查询预算、结果回注和来源复查，也可与主动记忆演化比较谁触发整理、谁决定写回，以及哪些回执能证明已生效。搜索源码中确认的是一次词法排序和可由模型继续发起的工具循环；固定多阶段检索、关系传播和重排模型未在该主链中找到。

源码附带作用域继承、完整词优先、保存证据指向及观察者重试的夹具，见 `registry/worker_environment_kind/system_room/packages/octopus-system-room-env/tests/support/memory_tools.rs:138-225,226-309,355-397`。本次未执行夹具或系统：真实召回质量、不同规模的延迟、跨重启整段恢复、迁移后作用域及空闲任务实际运行结果均待验证。超时、取消和其他提供商的回注策略留待各适配器专项调查。

同项目其他机制见[已调查能力汇总](../已调查能力汇总/Octopus-SI-OS-已调查能力汇总.md)。

## 关键源码索引

| 主入口 | 定位 |
|---|---|
| 门与工具注册 | `registry/interface/system_memory/application.json`、`registry/tool/memory.search/tool.json` |
| 查询、作用域与存储 | `registry/worker_environment_kind/system_room/packages/octopus-system-room-env/src/memory_bound.rs` |
| 观察者组成与准入 | `registry/interface/world_operator_chat/packages/octopus-operator-chat-client/src/maintenance_observer.rs` |
| 空闲触发运行时 | `registry/interface/world_cron/cron_life.py`（不活跃活动跟踪及触发） |
