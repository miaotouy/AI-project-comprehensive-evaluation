# OpenCode Agent 工具调查笔记

> 调查对象：`https://github.com/anomalyco/opencode`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`5e182e053d58bbaf020ec73af63bce84acbf90c0`（分支：`dev`）
>
> 调查方式：静态追踪会话请求、工具快照、步骤执行、权限与结算，复查 Code Mode job 和启动恢复
>
> 调查范围：TypeScript 服务主链、两种终端的执行边界、工具注入与回流、Code Mode 的执行和恢复；各第三方工具与远端运行配置逐项验证超出范围
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

TypeScript Core 仍持有模型—工具循环。TypeScript 和 Rust 终端都可向服务发请求和接收状态；Rust 终端的本地插件宿主与服务工具循环分属不同层。工具有直接调用和经 Code Mode 调用两种入口。实验性的完整 Code Mode 可把脚本纳入 job，并为符合条件的调用留下可恢复的脚本状态；直接工具、脚本 job 和会话级 REPL 各有自己的生命周期。[仓库分布](../仓库分布/OpenCode-仓库分布调查笔记.md)说明两种终端的服务连接关系。

## 从目录到模型，再到执行

**工具的来源。** 内置工具和插件通过服务端工具注册表进入统一目录；MCP 工具由连接适配层把目录、输入 schema 和远端调用包装成注册项（`packages/core/src/tool/mcp.ts`）。

**技能与子 Agent。** 技能主要作为指令文本发现和加载，模型需要进一步读取时走 `skill` 工具；内容本身属于上下文。子 Agent 工具发起子会话任务或向已有子会话补充工作，使用收窄的权限并通过任务完成通道回传（`packages/core/src/tool/plugin/skill.ts`、`packages/core/src/tool/plugin/subagent.ts`）。

**本步注入的目录。** 服务根据会话策略隐藏工具、过滤禁用动作，并划分直接定义与 Code Mode 目录。若策略关闭 `execute`，原先应通过它访问的工具回到直接目录；个别工具也可保留为直接调用。快照公开模型可见定义，并为执行保存本次可达集合。目录缓存绑定注册表版本和可见工具集合，实际执行上下文仍按请求重新绑定（`packages/core/src/tool.ts:619-708`）。

**请求、解析与校验。** `session.prompt` 把用户输入交给会话服务；runner 把工具定义附到所选模型的协议请求，收到本地工具事件时才交给工具执行器。Provider 执行的托管工具事件沿流记录，跳过本机工具派发（`packages/server/src/handlers/session.ts:324-347`、`packages/core/src/session/runner/step.ts:145-188`）。

**参数和结果校验。** 直接调用和 Code Mode 叶子可使用不同 schema；执行侧在调用前做名称查找、输入解码，结果结算时校验输出。插件钩子可修正名称或参数，但修正后的调用仍受本次可达目录限制（`packages/core/src/tool/runtime.ts:49-96`、`packages/core/src/tool.ts:708-750`）。

**循环与状态。** 同一步内可为多个本地调用分别启动 fiber。步骤等待实际执行并结算文本、调用、结果和用量；会话 runner 用已记录的历史准备下一步，而前端从事件和消息内容读取状态。达到 Agent 步数配置时，runner 切到总结步骤；取消或流错误走步骤结算，已产出结果的失败重试会从合适的持久边界重新构建请求（`packages/core/src/session/runner/llm.ts:237-381`、`packages/core/src/session/runner/step.ts:333-430`）。

## 授权、执行位置与输出边界

目录过滤和实际审批是两道判断。服务端权限服务按动作和资源求值，命中询问时挂起调用，等客户端提交许可或拒绝。嵌套调用获得自己的权限状态，关联到外层调用，界面可在同一上下文显示审批（`packages/core/src/permission.ts:343-452`、`packages/core/src/tool.ts:387-408`）。

Shell 由宿主或配置所选的机器侧进程执行；本次检查的本地执行链以权限规则和审批为界。MCP 实际执行位置随连接配置变化（`packages/core/src/tool/plugin/shell.ts`）。

模型收到统一工具内容，常见形态为文本或文件；本地工具结果构造为 tool 消息，托管工具结果按 Provider 格式进入回放。服务可规范化图片，并对成功与失败输出施加长度预算。通用文本默认最多 2,000 行或 50 KiB，截断时通常保留可继续读取的完整输出文件；实际限制可配置。工具完成、失败、中断和进度由服务送入步骤及消息投影，界面以调用 ID 关联（`packages/core/src/tool-output.ts:13-16,83-150`、`packages/core/src/session/runner/publish-stream-event.ts:519-555,580-629`）。

## Code Mode 脚本、后台与恢复

- **脚本调用仍走服务工具栈。** 模型得到 `execute` 及其说明，脚本经宿主调用当前请求可达的工具。当模型误把只在 Code Mode 中提供的工具当成顶层调用时，若该请求提供了 `execute`，服务可按 Code Mode 的输入和执行语义派发这个调用。可直接提供的工具也可由脚本按本次供给检查后调用。嵌套调用继续经过工具校验、权限与结果处理（`packages/core/src/tool.ts:643-676,708-774`）。
- **长耗时分为命令与脚本两层。** 普通前台 shell 达到适用等待时限时可转后台；Code Mode 的命令设有超时时，超时可停止命令并向脚本报告错误；命令超时开关控制默认值和上限。开启 `full_codemode` 时，脚本本身由 job 管理，可后台执行，并向同一会话送达结论。命令超时与脚本超时各自结算（`packages/core/src/tool/plugin/shell.ts:534-551,687-707,741-769`、`packages/core/src/codemode/job.ts:247-345`）。
- **恢复取决于保存的状态。** 服务保留回合执行声明，启动时恢复或结算中断的回合；重复中断达到上限后转为终结状态（`packages/core/src/session/execution.ts:80-99,173-218`）。完整 Code Mode 下，启动扫描核对脚本 job、原始调用及快照，满足前置条件才尝试重接脚本，其他残留调用走失败或取消结算（`packages/core/src/session/execution/restart.ts:425-483,596-636`）。

- **持久工具与 REPL。** 工具的持久阶段可保存可序列化的调用数据，便于重接等待；REPL 另受开关控制，状态与 blob 有独立表（`packages/core/src/tool.ts:478-529`、`packages/core/src/codemode/sql.ts`）。

脚本执行环境由解释器与已开放的宿主接口界定，文件、网络和进程能力按具体宿主入口及授权生效。功能开关组合、工具同名覆盖、真实 MCP 并发、异常退出恢复和跨平台 shell 超时均未运行验证。

## 关键源码索引

- `packages/core/src/tool.ts`、`packages/core/src/tool/runtime.ts`：工具快照、调用、校验与持久阶段。
- `packages/core/src/session/runner/step.ts`：每步模型流、工具并发和结算。
- `packages/core/src/codemode/job.ts`、`packages/core/src/session/execution/restart.ts`：脚本 job 与启动恢复。
- [仓库分布](../仓库分布/OpenCode-仓库分布调查笔记.md) · [LLM 渠道管理](../LLM渠道管理/OpenCode-LLM渠道管理调查笔记.md) · [已调查能力汇总](../已调查能力汇总/OpenCode-已调查能力汇总.md)
