# Jan 仓库分布调查笔记

> 调查对象：`https://github.com/janhq/jan`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`49a84bdeaebdfc0f36c00f252eb638f516a48432`（分支：`main`）
>
> 调查方式：Git 跟踪文件机械统计，并复核 Yarn workspace、Tauri、扩展运行时、文档站与平台脚本
>
> 调查范围：模块、语言、文档、测试和跨平台代码组织；未运行构建与测试
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

Git 跟踪 3,136 个文件；其中可识别源码 1,783 个文件、525,088 行，文档 222 个文件、28,008 行，测试 661 个文件、121,205 源码行。可见主线自 2026-07-28 至 2026-11-18，跨度 114 天，共 293 次主线提交，折合每 30 天 77.11 次；截至调查时近 90 天有 254 次。仓库为浅克隆，统计仅覆盖本地可见主线。

## 结论摘要

Jan 把 Web 前端、Tauri/Rust 原生层、独立 CLI crate、可在运行时安装的扩展、共享能力包与文档站放进同一个 workspace。前端 `web-app/src` 约 19.4 万行；原生层 `src-tauri/`（含插件、utils 与 jan-cli）约 27.5 万行，这里的体量增长主要来自并入 src-tauri/src/core 的 Agent 核心与 CLI/TUI，其中 `tui.rs` 单文件就约 5.6 万行。仓库还含两类目录：packages/ 下的 extension-api、extension-runtime 与 adk 把扩展契约和 SDK 抽成可发布包，protocol/ 与 adk/ 把对外 RPC 协议和 Python 实现一并纳入仓库。

## 统计口径与仓库形态

- **快照边界**：统计范围是当前 commit 里被 Git 跟踪的文件，`.git` 目录、未跟踪文件、本地依赖、构建缓存与运行时数据均不计入。
- **量级单位**：同时记录文件数与物理行数；行数含空行和注释，只用于仓库内部与同口径项目间的近似量级比较。
- **语言识别**：按源文件扩展名归类（ts/tsx/mts/cts → TypeScript，rs → Rust，swift → Swift）；JSON、YAML、锁文件、图片与二进制不计入编程语言行数。
- **文档识别**：`.md/.mdx/.rst/.adoc/.asciidoc/.txt`，按一级目录与用途解释分布。
- **测试识别**：使用调查指南的测试目录和文件名规则，文件数包含这些路径下的夹具与资源，行数只统计识别到的源码。个别命名为 tests.rs 的 Rust 模块需要单独识别。
- **仓库形态**：Yarn workspaces monorepo。
  - workspace 声明：根 `package.json` 把 core、web-app、extensions/*、packages/* 与 extensions-samples/* 纳入 workspace
  - 构建工具：web-app 用 Vite 构建，core 用 rolldown 打包（配置在 core/rolldown.config.mjs），扩展包各自带 rolldown 配置
  - 测试框架：统一用 vitest；src-tauri/jan-cli 是唯一独立 Rust crate，自带 Cargo.lock
  - 桌面外壳：Tauri 2，应用配置在 src-tauri/tauri.conf.json
  - 工具链：仓库根的 rust-toolchain.toml 把 Rust 版本固定在仓库内

## 1. 模块分布与量级

| 指标 | 数量 |
| --- | ---: |
| Git 跟踪文件 | 3,136 |
| 可识别源码 | 1,783 文件 / 525,088 行 |
| 文档 | 222 文件 / 28,008 行 |
| 测试 | 661 文件 / 121,205 源码行 |

主要区域（文件数含该区域全部跟踪文件，行数只统计可识别源码扩展名）：

| 区域 | 文件 / 源码行数 |
| --- | ---: |
| `web-app/src` | 1,305 / 194,033 |
| `src-tauri/src` | 236 / 191,338 |
| `src-tauri/plugins` | 239 / 72,256 |
| `extensions/` | 73 / 15,544 |
| `src-tauri/jan-cli` | 13 / 7,435 |
| `src-tauri/utils` | 14 / 2,826 |
| `packages/` | 61 / 10,166 |
| `core/src` | 86 / 4,360 |
| `e2e/` | 27 / 3,922 |
| `docs/src` | 632 / 7,975 |

按职责分：

- `web-app/`：React + Vite 前端主仓，components、routes、hooks、lib 与 locales 都在这一层；扩展宿主放在 lib/extensions/，前端能力通过 services/ 服务总线接入；
- `core/`：浏览器侧共享的 TypeScript 运行时，约 4.4 千行，提供扩展工具箱、设置、模型类型，以及创建服务注册表用的 `createServiceRegistry`，单独打包发布到 npm；
- `packages/`：三个可发布包。extension-api 是扩展可用的稳定 API，负责清单校验、贡献点、能力、语义化版本兼容与 API 报告；extension-runtime 承载 worker 侧的扩展运行协议，包括握手、句柄与端点；adk 是由 RPC schema 生成类型的 JavaScript 客户端与运行时安装器；
- `protocol/`：对外协议产物，事件 schema 与 RPC schema 各一份 JSON，和服务端实现一起做契约一致性校验；
- `extensions/*`（73 文件 / 15,544 行）：6 个扩展包，分别覆盖本地推理、MLX、助手、RAG、向量库与下载，助手能力由 assistant-extension 承担。包清单：
  - `llamacpp-extension`（本地推理）
  - `mlx-extension`
  - `assistant-extension`
  - `rag-extension`
  - `vector-db-extension`
  - `download-extension`
- `src-tauri/`（约 27.5 万行）：src 放核心命令、并入的 Agent 核心与 CLI/TUI、服务端代理；此外还有 utils、build-utils 两个目录，以及独立 crate jan-cli（入口 src/main.rs 加 9 个集成测试文件，覆盖 ACP、agent RPC、host tools、遥测与 TUI 信号）。plugins 目录下是 8 个各自带 guest-js 的 Tauri 插件：
  - agent-tools
  - extensions
  - hardware
  - llamacpp
  - mlx
  - rag
  - vector-db
  - websearch
- `adk/python/`：对外 Agent SDK 的 Python 实现，与 packages/adk 的 JavaScript 实现并列；
- `mlx-server/`（11 文件）：Swift 实现的 macOS MLX 推理服务；
- 其他：docs/ 是 Nextra 文档站，autoqa/ 是 25 文件的 Python 自动 QA 框架，e2e/ 是 27 文件的 WebdriverIO 端到端测试，examples/ 与 extensions-samples/ 存放扩展示例，flatpak/ 是 Linux 打包清单。

## 2. 语言分布与运行时分工

Rust 270,574 行（51.5%），TypeScript 234,235 行（44.6%），Python 6,020 行（1.1%）。其余包括 JavaScript、Shell 和 Swift。

- TypeScript：web-app、core、packages 与全部扩展包的前端/扩展逻辑；
- Rust：src-tauri 原生层——并入的 Agent 核心与 CLI/TUI（`src-tauri/src/core/cli/tui.rs` 约 5.6 万行）、服务端代理（`src-tauri/src/core/server/proxy.rs` 约 3.1 千行）、threads/mcp/downloads 命令、8 个 Tauri 插件；
- Swift：全部位于 `mlx-server/`（macOS 专属）；
- Python：`autoqa/` 测试框架、`adk/python/` SDK 与文档测试。

语言占比不被生成代码显著影响：`packages/adk` 的 RPC 类型是生成物但体量小；无大型第三方源码目录（仅 `src-tauri/plugins/tauri-plugin-hardware/src/vendor/` 的 GPU 厂商探测代码）。llamacpp/mlx 引擎二进制不入库，构建与发布时经 `src-tauri/build-utils/` 的预编译与 staging 脚本获取；扩展包只有在运行时安装的 npm 包才以产物形式进入数据目录。

## 3. 文档分布与数量

文档共 222 文件 / 28,008 行，主要位置：

| 位置 | 文件数 | 内容 |
| --- | ---: | --- |
| `docs/src` | 179 | Nextra 文档站主体，构建入口是 docs/package.json 里的 `next build` |
| `src-tauri/plugins` | 7 | 各插件 README |
| `extensions/` | 2 | 贡献指南与包说明 |
| 根目录 README、SECURITY、CONTRIBUTING | 5 | — |
| `.github/ISSUE_TEMPLATE` | 4 | — |
| `packages/` | 2 | adk 与 extension-api 的 README |
| `adk/`、`extensions-samples/` | 各 1 | — |

`docs/` 共 764 个跟踪文件，其中 186 个命中文档扩展名。其余多为图片、样式和站点代码。

## 4. 测试分布与数量

测试 661 文件 / 121,205 源码行，占可识别源码文件数的 37.1%（计数含夹具）。

| 位置 | 文件数 | 源码行数 | 组织方式 |
| --- | ---: | ---: | --- |
| Web 前端 | 444 | 90,029 | Vitest 用例与组件、hooks 和 lib 共置 |
| Tauri 原生层 | 107 | 12,241 | Rust CLI 集成测试、插件测试和按规则识别到的资源 |
| 扩展包 | 27 | 7,877 | 各包维护自己的 Vitest 配置与用例 |
| Core | 31 | 1,482 | 共享能力的单元测试 |
| SDK 与扩展契约包 | 11 | 3,351 | 扩展契约、RPC、打包与 SDK |
| 端到端树 | 27 | 3,922 | WebdriverIO 配置、迁移与桌面功能用例 |

Rust 侧另有模块内嵌的测试，如 `src-tauri/src/core/threads/tests.rs`，只有命中统一规则的文件才进入表中。端到端配置见 `e2e/wdio.conf.ts`。

## 5. 跨平台与发布组织

桌面发布覆盖 Windows、macOS、Linux；构建脚本还提供 Tauri iOS/Android 入口。前端共用 `web-app`，桌面/移动差异进入 Tauri feature、原生插件和资源复制步骤；README 当前主要列出桌面发行物，因此移动端仅能确认源码与构建入口存在，未确认发行成熟度。

发布流水线集中在 `.github/workflows/`，共 44 个文件，SDK 与扩展示例另有相关流水线。主要入口：

| 流水线 | 说明 |
| --- | --- |
| `jan-tauri-build.yaml` | 打 tag `v*.*.*` 时触发发布构建 |
| `jan-tauri-build-nightly.yaml` | 夜间构建，定时触发并支持手动运行 |
| `jan-tauri-build-agent-nightly.yaml` | Agent 夜间构建，定时触发并支持手动运行 |
| `template-tauri-build-*.yml` | win/mac/linux/flatpak/external 各平台构建模板 |
| `template-cli-build-*.yml` | 构建独立 CLI 二进制 |

- `mlx-server` 仅 macOS（`build:mlx-server` 脚本），模型源对非 macOS 过滤 mlx（`useModelSources.ts`，见 LLM 渠道管理笔记 §6.5）；
- iOS/Android 走 `--features mobile`（根 `package.json` 的构建脚本），移动端持久化用 SQLite（见 Chat 笔记 §2.3）。

## 6. 工程配套与结构特征

CI 由 `.github/workflows/` 下的 44 个文件承担，各流水线职责如下：

| 流水线 | 职责 |
| --- | --- |
| `jan-linter-and-test.yml` | push/PR 触发 `yarn test:coverage` |
| `rust-check.yml`、`e2e-check.yml` | Rust 检查与端到端测试 |
| `engine-build.yml` | 引擎构建，含 llamacpp/MLX 预编译与缓存 |
| `jan-tauri-build.yaml` | tag 触发发布构建 |
| `jan-docs.yml` | 文档站构建部署 |
| `publish-npm-core.yml` | core 包发布 npm，`packages/*` 另有各自的发布配置 |
| `autoqa-*` | 手动触发的自动 QA |
| 各平台构建模板 | — |

- **脚本**：
  - `scripts/download-bin.mjs`：发布时下载 llama-server 等二进制
  - `src-tauri/build-utils/`：引擎预编译与 staging（`engine-prebuilt.sh`、`stage-engine.sh`、`fetch-engine-source.sh`、`mlx-prebuilt.sh`、`sign-engine.sh`）
  - `scripts/install-jan-agent.sh`/`.ps1`、`jan-agent.sh`、`build-tui.sh`：CLI/TUI 安装与构建
  - `find-missing-i18n-key.js`、`find-missing-translations.js`：i18n 完整性校验
  - `rust-coverage.sh`：Rust 覆盖率
- **国际化**：`web-app/src/locales/` 18 个语言目录、240 个文件（每语言一组 JSON，含 `__tests__` 键完整性测试）；
- **自动 QA**：`autoqa/`（Python：main.py + reportportal 上报 + 各平台安装/运行脚本）；
- **打包与资源**：
  - `flatpak/`：Linux 打包清单（`ai.jan.Jan.yml` 等）
  - `src-tauri/resources`、`icons`：打包资源与图标
  - `src-tauri/tauri.conf.json`：Tauri 应用配置
- **结构信号**：根目录含 42 个 workflow 与 5 个 issue 模板；docs/、e2e/ 各自成为一个独立工程（各自带 package.json 与锁文件）；扩展按引擎/能力一包一目录，契约与运行时抽到 `packages/`；`src-tauri/jan-cli` 仍是脱离 Tauri 的独立 crate，但核心逻辑在 `src-tauri/src/core/cli/` 共享。

## 7. 设计取舍与已确认边界

- **内置包与可安装扩展有不同执行域**：模型引擎、RAG、向量库、下载、助手拆为六个内置包，在宿主进程内直接激活；第三方安装包和开发扩展才在 worker 中经版本化 RPC 使用受控 API。二者共用清单与贡献点注册，但内置包可取得内部文件和引擎服务，不能把第三方 worker 的隔离范围推广到全部内置包（[builtins.ts:9–27](../../jan/web-app/src/lib/extensions/builtins.ts#L9-L27)、[host.ts:564–600](../../jan/web-app/src/lib/extensions/host.ts#L564-L600)）。
- **Rust 单一内核，多表面复用**：Agent 核心、CLI/TUI 与对外 RPC/ACP 入口都在 `src-tauri/src/core/`，桌面、`jan` 二进制与外部 SDK 共用同一实现，产物差异只在编译目标与入口。
- **引擎二进制不入库**：mlx-server/ 收录 Swift 源码，llamacpp 引擎由 `src-tauri/build-utils/` 的预编译/staging 脚本在构建期获取并打包进随附 worker，仓库体积不随引擎增长。
- **生成/第三方代码影响**：无大型 vendored 源码，语言占比不受其扰动；`packages/adk` 的 RPC 类型由 schema 生成，体量小；docs/ 站点资产（578 个非文档文件）计入跟踪文件数但不计入语言与文档行数口径。
- **口径边界（静态确认）**：Rust 单元测试（tests.rs 内嵌模块）不在测试识别口径内，测试规模对 Rust 侧偏保守；浅克隆下提交节奏只覆盖可见区间；扩展运行时行为（安装、加载、崩溃恢复）未运行验证。

## 8. 未验证事项

- 未运行构建与测试：CI 全绿与否、`yarn test:coverage` 结果未验证；
- `src-tauri/build-utils/` 预编译/staging 出的引擎产物与发布清单未核对；
- 移动端（iOS/Android）构建入口与 SQLite 持久化仅静态确认，发行成熟度未确认；
- `docs/` 578 个非文档跟踪资产的具体用途未逐一核对；
- `e2e/`（WebdriverIO）用例是否在 CI 中稳定运行未验证；
- 根目录与各子包依赖版本、docs 目录多锁文件并存的原因未调查；
- 浅克隆导致更早的提交历史与目录演化不可见，本页的时间跨度与节奏只反映可见区间。

## 9. 关键源码索引

- 根 `package.json`：workspace 声明与桌面/移动构建脚本
- `src-tauri/tauri.conf.json`：Tauri 应用入口
- `web-app/`、`src-tauri/src/`、`src-tauri/plugins/`、`extensions/`、`packages/`、`protocol/`、`adk/`、`src-tauri/jan-cli/`：主要模块边界
- `.github/workflows/jan-linter-and-test.yml`、`rust-check.yml`、`e2e-check.yml`、`engine-build.yml`、`jan-tauri-build.yaml`：CI 与发布
- `src-tauri/build-utils/stage-engine.sh`、`engine-prebuilt.sh`：引擎构建期打包
- `web-app/src/lib/extensions/host.ts`：扩展宿主入口
- `web-app/src/locales/`：i18n（18 语言目录）
- `core/rolldown.config.mjs`、`docs/package.json`、`e2e/wdio.conf.ts`：core 打包、文档站与端到端测试
- `rust-toolchain.toml`：固定 Rust 工具链
