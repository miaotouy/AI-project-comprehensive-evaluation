# Risuai 仓库分布调查笔记

> 调查对象：`https://github.com/kwaroran/Risuai`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`b50f29ab63d644626fd90c065f037d786da30056`（分支：`main`）
>
> 调查方式：只读源码 + Git 跟踪文件机械统计，并复核 package.json、vite/vitest、src-tauri、server 与 .github/workflows 等构建和发布入口；未运行构建与测试
>
> 调查范围：仓库形态、模块分布、语言分工、文档、测试、跨平台组织与工程配套，覆盖调查指南全部必查问题；未跟踪文件（dist、node_modules 等）不在统计内
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Risuai 将 Svelte 5 + TypeScript 应用与 Tauri 2 桌面壳、Node 自托管服务器、Capacitor 移动配置和 Web 代理放在同一仓库。613 个跟踪文件中，统一工具识别出 440 个源码文件、136,145 物理行，另识别出 11 份文档和 39 个测试文件。前端 `src` 约占源码行的 95%；`public/token` 的第三方 tokenizer 模型约占跟踪文件字节量的四分之三。

入口 `src/main.ts` 挂载 App 后调用 `src/ts/bootstrap.ts` 的 `loadData`，按平台读入并解码存档。桌面走 AppData 文件系统，Web 与自托管通过 AutoStorage 选择后端；共同的聊天编排入口为 `src/ts/process/index.svelte.ts`。

## 统计口径与仓库形态

统一统计仅使用 Git 跟踪文件，按扩展名识别语言、按物理行计数（含空行与注释），文档与测试按工具各自的规则识别。分布表的文件列含目录内的资产和配置。可见主线为浅克隆的第一父链：2026-07-28 至 2026-12-11 共 113 个提交，近 90 天可见 80 个。

仓库形态是单根包加平台壳、服务端合仓。根 `package.json` 是 private 单包，`packageManager` 固定 pnpm@11.28.10，无 packages 声明；根目录的 pnpm-workspace.yaml 仅承载 pnpm 11 的构建许可与依赖策略配置，工作区仍是单包。`server/hono` 自带 package.json、tsconfig.json 与 wrangler.jsonc，锁文件与工作区配置也留在该目录，形成嵌套独立包；`src-tauri` 是 Cargo 包。dist 与 node_modules 未跟踪。

## 1. 模块分布与量级

| 一级目录 | 跟踪文件 | 源码行 | 职责 |
| --- | ---: | ---: | --- |
| `src` | 432 | 129,701 | 前端业务、UI、文案与应用素材 |
| `public` | 64 | 4,076 | tokenizer、代理函数、Service Worker、Lua 库及静态资源 |
| `server` | 18 | 1,669 | Node 自托管与 Hono 骨架 |
| `src-tauri` | 61 | 457 | Tauri 命令与打包资源 |
| 根目录 | 23 | 224 | 构建、发布与仓库文档 |
| `util` | 1 | 18 | 用户脚本 |
| `.github` | 8 | 0 | 工作流与 PR 模板 |
| `resources` | 5 | 0 | 打包图标与启动图 |
| `.vscode` | 1 | 0 | 编辑器配置 |

- **业务层**：`src/ts` 共 77,907 行。聊天请求、记忆与 MCP 位于 process，存档与后端选择位于 storage，模型和设置各有目录。
- **交互层**：`src/lib` 共 37,981 行，承载聊天区、侧栏、设置、Playground 与 Realm 等组件。
- **本地化**：`src/lang` 的入口和七个语言包共 11,115 行。

自托管的可执行逻辑主要在 `server/node/server.cjs`；Hono 区域共 40 源码行，为不同运行时预留入口。Tauri 的 Rust 层负责原生命令，主文件为 `src-tauri/src/main.rs`。

## 2. 语言分布与运行时分工

| 语言 | 文件 | 源码行 | 占比 | 主要用途 |
| --- | ---: | ---: | ---: | --- |
| TypeScript | 237 | 89,807 | 65.96% | 业务逻辑与界面文案 |
| Svelte | 185 | 37,757 | 27.73% | UI 组件与根组件 |
| JavaScript | 10 | 5,366 | 3.94% | 服务器、worker、代理与用户脚本 |
| CSS | 1 | 2,250 | 1.65% | 全局样式与 Aurora 主题 |
| Rust | 2 | 457 | 0.34% | Tauri 命令层 |
| Lua | 1 | 388 | 0.28% | 随仓 Lua 库 |
| Shell | 2 | 51 | 0.04% | 部署和证书脚本 |
| HTML | 1 | 40 | 0.03% | Web 页面 |
| Python | 1 | 29 | 0.02% | 翻译演示脚本 |

浏览器运行 Svelte 组件和 TypeScript 逻辑；Tauri 增加原生 HTTP、可取消的流式事件与 OAuth，自托管使用 Node。普通和流式桌面请求共用惰性初始化的 HTTP 客户端（`src-tauri/src/main.rs:30-93,272-404`）。本地推理交给 Ollama 等外部 Provider。

## 3. 文档分布与数量

仓内文档共 11 文件、2,841 行。根目录三份主要文档分工清晰：`README.md` 做产品介绍并把用户文档指向 GitHub Wiki，plugins.md 是插件开发指南，AGENTS.md 记录开发者约定。插件 API v2→v3 的迁移指南 `src/ts/plugins/migrationGuide.md` 放在插件代码目录内部。另有三份各数行的文件：PR 模板、server/node 的 readme 与 server/hono 的 README，后两份分别声明未来弃用与开发中状态。

其余文档命中来自统计口径，内容上分三类：tokenizer 数据的来源说明（public/token 下的 SOURCE.md）、`public/colors.txt` 颜色清单、`src-tauri/src/mainx.txt` 这类遗留存根。应用内帮助内容以 `.cbs` 自定义格式存放在 `src/etc/docs`，不进入 Markdown 文档统计。用户手册主体在仓库外的 GitHub Wiki。

## 4. 测试分布与数量

统一工具识别出 39 个测试文件、6,842 测试源码行，分别占源码文件与行数约 8.86% 和 5.03%。其中 `src/ts` 有 38 个测试文件，`src/lib` 有 1 个。测试由 `package.json` 的 `vitest run` 启动，浏览器环境模拟及 Svelte 转换见 `vitest.config.ts`。

解析器、请求、脚本和存储均有对应测试。新快照含会话编码和保存变更跟踪测试，也覆盖账户迁移及 Drive 请求失败。前两类集中在 `src/ts/storage`，Drive 用例见 `src/ts/drive/drive.test.ts`。

在包脚本、CI 和跟踪测试文件中未找到独立的端到端测试入口。开发者文档所指的 `src/test/runTest.ts` 未出现在跟踪树。

## 5. 跨平台与发布组织

平台策略是单一 SPA 代码库加运行时探测：`src/ts/platform.ts` 通过 `__TAURI_INTERNALS__`、`__NODE__` 全局标记、hostname 与 user agent 区分本地桌面、Node 服务器、官网 Web 与移动浏览器，同一份 `src` 不经过条件编译即服务全部平台。平台专属差异放在三类外围目录：

- Web：`vite build` 生成 dist 目录交给静态托管；`public` 下的 sw.js 与 manifest.json 让站点具备 PWA 缓存；`public/functions` 里的三个代理函数按 Cloudflare Functions 约定转发跨域请求；`util/risuUserscript.user.js` 是 Tampermonkey 用户脚本。
- 桌面：`src-tauri` 是完整的 Tauri 2 工程，`main.rs` 注册的命令层提供原生网络请求、可取消的流式事件响应与 OAuth 登录；流式请求按 fetch id 持有 abort 句柄，页面重载时可批量取消，空闲超时则中止。`tauri.conf.json` 声明六个打包目标（deb、rpm、appimage、nsis、app、dmg），并配置 GitHub Releases 更新器与 `risuailocal` 深链。
- 移动：`capacitor.config.ts` 声明 appId 与 webDir（指向 dist），android/ios 原生工程不在跟踪文件内，构建时生成；移动适配由 `src/lib/Mobile` 的组件、LiteUI 变体与 MobileGUI 状态切换承担。

桌面端与自托管服务并行：`server/node/server.cjs` 托管 dist 并提供代理与认证，配套的 Dockerfile 与 docker-compose.yml 以 6001 端口发布；`server/hono` 是面向 Node、Bun、Cloudflare 与 Vercel 多运行时的替代实现骨架。发布流水线集中在 `.github/workflows`：github-actions-builder.yml 对 production 分支做矩阵构建，产出四个平台的 Tauri 产物；docker-build.yml 推送 ghcr.io 镜像；pr-check.yml 在 main 的 PR 上跑类型检查与测试；另有 mod.yml 与 codeql.yml 两个工作流。

## 6. 工程配套与结构特征

工程配套分布在根目录脚本与工作流中。`package.json` 的 scripts 覆盖开发、构建、Tauri 打包、站点构建、本地服务器、hono 构建、类型检查与测试八类入口，键名形如 dev、build、tauribuild。`server.bat` 与 `server.sh` 是面向自托管的一键脚本，带 VITE_RISU_LITE、VITE_AD_CLIENT 等构建期环境变量开关。根目录与 `server/hono` 各有一份 pnpm-lock.yaml，对应两个包的独立依赖树。

结构信号（均可在当前快照内直接观察）：

- `package.json` 里的 sync 与 electron 两个脚本指向仓库中并不存在的 electron/ 目录，属于失效入口；`AGENTS.md` 目录图列出的 dist/ 与 src/test/ 同样不在跟踪文件内。
- 仓库跟踪了第三方产物与生成物：`public/token` 下约 80 MB 的 tokenizer 模型覆盖 claude、deepseek、gemma、llama 等厂商词表；此外还跟踪着 vendored 的 Lua 库（public/lua）、rpack 目录（src/ts/rpack）、应用内词表 o200k_base.json（src/etc）、wasm 翻译 worker（public/assets），以及 `src-tauri/gen` 下的 Tauri 生成文件。
- 根目录残留若干开发痕迹：`t.py` 是翻译演示脚本，`src-tauri/key.txt` 含一个固定十六进制值，`src-tauri/src/mainx.txt` 是 lib 风格的 main 存根，另有 `.cargo/config.toml`。
- `.gitattributes` 给 `.gitignore` 设了 merge=ours 属性，与文档描述的 fork 维护方式呼应。

## 7. 设计取舍与已确认边界

- 平台共享程度高：桌面、Web 与自托管共用同一份业务代码和存档格式，解码统一走 `decodeRisuSave`（含本地可选的会话分块）；平台差异收敛在 `platform.ts` 的判定与 Rust 命令层，仓库里没有第二套业务实现。
- 网络层多后端并存是刻意结构：Web 走 Cloudflare Functions 代理，请求也能被用户脚本接管；Tauri 走 `native_request` 与 `streamed_fetch` 两个命令；Node 自托管走服务端代理。三者实现同一个 fetch 抽象。
- 本地推理由外部 Provider 承担：仓库内没有本地推理后端，`src-tauri/src-python` 与 `src/ts/process/models/local.ts` 都不存在；桌面端不下载也不引导 Python 环境，本地模型由 Ollama 等外部 Provider 提供。仓库内与 Python 相关的只有根目录的 `t.py` 翻译演示脚本。
- `server/node` 与 `server/hono` 并存：前者功能可用，readme 声明将被弃用；后者是未来的替代骨架，源码文件目前都是入口存根。
- 移动端只做到配置加 UI 变体的层次：没有原生工程，也没有移动构建 CI；Capacitor 配置是静态声明，未运行验证。
- 测试覆盖集中在解析器、请求与存储层，这些代码最接近数据契约；UI 层只有 1 个渲染测试，也未识别到 e2e。开发者文档自述“无综合测试套件、依赖类型检查”，与观察结果一致，但同一文档提到了并不存在的 `src/test/runTest.ts`。

## 8. 未验证事项

- 未运行 `pnpm build`、`pnpm test`、Tauri 与 Docker 构建，跨平台、打包与 CI 相关结论均为静态确认。
- `public/functions` 的部署形态（是否为 Cloudflare Pages/Workers 实际配置）依据目录约定推断，未在配置文件中找到引用。
- `main.rs` 的 `oauth_login` 命令使用写死的占位授权端点，且未确认前端调用路径，功能可用性未验证。
- `src-tauri/key.txt` 的固定值用途不明，未运行无法确认是测试遗留还是运行期依赖。
- 流式请求的取消、页面重载时的批量中止与空闲超时的实际表现未运行验证。
- 未检查未跟踪文件（dist、node_modules），统计仅覆盖跟踪文件口径。

## 9. 关键源码索引

- 主链路入口：`src/main.ts`、`src/ts/bootstrap.ts`（`loadData`）
- 业务编排：`src/ts/process/index.svelte.ts`、`src/ts/stores.svelte.ts`（DBState）
- 平台探测：`src/ts/platform.ts`
- 桌面命令层：`src-tauri/src/main.rs`（`invoke_handler` 注册、`cancel_streamed_fetch`、`cancel_all_streamed_fetch`）
- 存档与存储：`src/ts/storage/risuSave.ts`（`RisuSaveEncoder`/`Decoder`、`kv:` 块）、`src/ts/storage/saveKV.ts`、`src/ts/process/pluginStorageStore.ts`
- 自托管：`server/node/server.cjs`、`server/hono/src/app/index.ts`（骨架）
- 构建与测试配置：`package.json`、`vite.config.ts`、`vitest.config.ts`、`capacitor.config.ts`、`tauri.conf.json`
- 发布工作流：`.github/workflows/github-actions-builder.yml`、`docker-build.yml`、`pr-check.yml`
- Web 外围：`public/sw.js`、`public/functions/proxy.js`、`util/risuUserscript.user.js`
- 文档：`plugins.md`、`src/ts/plugins/migrationGuide.md`
