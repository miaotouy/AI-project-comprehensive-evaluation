# RikkaHub 仓库分布调查笔记

> 调查对象：`https://github.com/rikkahub/rikkahub`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`c900684ca3e5df1326f8bf2006c6d882a51f65d8`（分支：`master`）
>
> 调查方式：核对 Git 跟踪文件统计、Gradle 与前端清单、文档与测试路径、发布配置；静态源码调查
>
> 调查范围：仓库形态、模块和语言分工、文档与测试分布、Android 与随包 Web 组织、开发工具和发布；运行期行为见各专题
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

RikkaHub 以 Android 应用为中心：Kotlin 应用组装聊天、数据和设备能力，主要适配器拆成 Gradle 库；手机端还运行 Ktor，并将单独构建的 Web 界面随包交付。仓库另存有 Bun/TypeScript 开发工具。统一口径统计 **1,538 个 Git 跟踪文件、1,155 个源码文件、217,114 行源码**，应用目录占源码行数的 56.6%。Kotlin、TypeScript、Java 分列前三。测试识别到 235 个文件，主要落在应用与模型接入层；37 个文档文件的行数主要来自生成的 Android 性能基线。

## 统计口径与仓库形态

统计以当前完整 Git 快照为边界，按扩展名识别语言、按约定目录或文件名识别测试。物理行数包含注释和空行；一级目录文件数包含资源和配置。跟踪内容约 63.7 MiB。主线自 2025-03-11 至 2026-12-11 有 3,105 个提交，跨度 640 天，折算 145.55 次/30 天；最近 90 天 386 次。

Gradle 清单声明 14 个项目（含 `app:baselineprofile`），约定插件通过 `build-logic` 复用。App 编译时依赖能力库；数据层、业务编排和主要 Compose 界面集中在应用项目下。Web 前端与工具使用独立的包清单，前者由 Gradle 调用，后者在开发或数据维护时直接运行。见 `settings.gradle.kts`、`app/build.gradle.kts:337-348` 和 `web/build.gradle.kts:10-45`。

## 模块分布与量级

| 一级目录 | 跟踪文件 | 源码行 |
| --- | ---: | ---: |
| `app` | 764 | 122,806 |
| `ai` | 125 | 21,415 |
| `web-ui` | 141 | 16,527 |
| `material3` | 51 | 10,173 |
| `terminal` | 42 | 8,417 |
| `ui` | 57 | 6,896 |
| `speech` | 56 | 6,018 |
| `document` | 47 | 5,097 |
| `workspace` | 33 | 4,982 |
| `search` | 40 | 4,676 |
| `mediagen` | 39 | 4,526 |
| `tools` | 34 | 2,032 |
| `common` | 23 | 1,882 |
| `oauth` | 19 | 1,324 |
| `web` | 7 | 151 |
| `build-logic` | 5 | 97 |

- **应用与公共界面**：`app/src` 为 121,989 行，容纳 Room 数据、会话执行、页面和 Android 平台入口；`ui` 集中公共 Compose 组件，`material3` 含颜色算法与主题适配。性能基线子项目位于 `app/baselineprofile`。
- **能力库**：`ai` 管模型协议与 Agent 循环；搜索、文档解析、语音、媒体生成、OAuth 各自成库。`workspace` 提供工作区后端，`terminal` 提供终端会话和显示基础。`common` 承担通用数据及 Kotlin 扩展。
- **浏览器表面**：`web-ui/app` 有 16,429 行，页面与客户端状态集中在这里；`web` 是很薄的 Ktor 与资源装配层，具体业务路由位于应用的 `app/src/main/java/me/rerere/rikkahub/web`。
- **开发工具**：`tools/i18n` 管翻译，`tools/trace` 管流式回放文件，`tools/models-dev` 维护随包模型目录。`app/schemas` 的 Room 数据库快照另有 34 个 JSON 文件，计入跟踪文件数。

## 语言与第三方代码

| 语言 | 源码文件 | 物理行 | 占比 |
| --- | ---: | ---: | ---: |
| Kotlin | 980 | 186,243 | 85.78% |
| TypeScript | 134 | 17,526 | 8.07% |
| Java | 35 | 8,238 | 3.79% |
| JavaScript | 1 | 3,587 | 1.65% |
| CSS | 2 | 1,033 | 0.48% |
| HTML | 1 | 314 | 0.14% |
| C++ | 2 | 173 | 0.08% |

Kotlin 覆盖 Android 应用、Ktor 和主要能力库，TypeScript 用于 Web 页面和维护工具。Java 主要落在 Termux 派生的终端实现；Material 3 颜色算法位于 `material3/material-color-utilities`，统一统计中计入源码。含 3,587 行的单个 JavaScript 文件是应用随包提供的 Mermaid 压缩脚本，语言表保留其完整计数。少量 C++ 支撑 Android 原生接口，JNI 预编译库按二进制资源计入文件体积。

## 文档、测试与工程资产

文档共 **37 份、130,389 行**。按所在位置，`.agents` 有 13 份维护技能和参考资料，根目录有 4 份（含多语言 README 与 AGENTS），`web-ui` 有 3 份。`docs/references/chat-generation-pipeline.md` 是专门的聊天管线说明。应用目录 4 个文档类文件贡献 120,307 行，其中两份生成的性能基线因扩展名为 `.txt` 进入机械统计；文档模块的字体字形表也按同一规则计入。

| 测试位置 | 测试文件（含夹具） | 测试源码行 | 主要内容 |
| --- | ---: | ---: | --- |
| `app` | 78 | 10,598 | 会话运行与队列、导入器、Android 数据仓储等 |
| `ai` | 68 | 9,475 | Provider 流式解码及抓取记录回放 |
| `terminal` | 20 | 3,054 | 终端状态、缓冲和字符处理 |
| `mediagen` | 9 | 1,739 | 媒体参数、各 Provider 请求和轮询 |
| 其他目录 | 60 | 4,030 | 工作区、语音、搜索、文档、OAuth 等 |

总计 235 个测试文件、28,896 行测试源码；测试文件与源码文件数之比为 **20.3%**。统一识别器的分子包含夹具，Android `androidTest` 的测试应另外看构建与路径；例如会话仓储有专门的 Android 测试文件。此次路径统计在 `web-ui` 下未报告匹配的测试文件，`web` 模块有 1 个。

## 平台、构建与发布

Android 应用的静态配置为最低 API 26、目标 API 37，库模块通过约定插件使用 37.2 编译 SDK。发布配置设有 GitHub 与 Google Play 两个渠道；Web 前端由 pnpm 单独构建，然后由 `web` 模块在 `preBuild` 阶段执行并将产物复制进随包资源。浏览器访问依赖 Android 宿主中的服务。构建脚本存在针对 macOS、Windows 和其他主机的 pnpm 调用分支，它们描述的是构建环境。

发布工作流分两条：定时或手动的 Nightly 构建更新固定的预发布标签；版本标签触发正式流水线，核对应用版本后构建 GitHub APK 和 Play AAB，生成 GitHub 草稿 Release，并执行 Google Play 上传步骤。见 `.github/workflows/daily-build.yml`、`.github/workflows/release.yml`。

## 已确认边界与未验证事项

- 模块角色由构建及入口定位确认；行数仅用于观察物理规模。vendored 源码、生成基线、协议夹具分别保留在其对应统计口径中。
- 本次未运行 Gradle、前端构建或测试，ABI 产物、嵌入产物加载、平台体验与发布上传效果留待环境验证。

## 关键源码索引

| 线索 | 入口 |
| --- | --- |
| 模块与依赖 | `settings.gradle.kts`；`app/build.gradle.kts` |
| Android 库编译约定 | `build-logic/src/main/kotlin/AndroidLibraryConventionPlugin.kt` |
| Web 装配 | `web/build.gradle.kts`；`web-ui/package.json` |
| 模型夹具与工具 | `ai/src/test/resources/stream-traces/README.md`；`tools/trace/README.md` |
| Android 产物 | `.github/workflows/daily-build.yml`；`.github/workflows/release.yml` |
