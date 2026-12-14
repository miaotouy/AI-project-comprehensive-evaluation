# Open WebUI 仓库分布调查笔记

> 调查对象：`https://github.com/open-webui/open-webui`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`f8e9e6cef585b4bb83029d717ac4bef47ddb2a28`（分支：`main`）
>
> 调查方式：采用统一仓库统计结果，复核跟踪资产、构建清单及部署入口
>
> 调查范围：模块、语言、文档、测试与跨平台代码组织；构建和部署未运行
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

## 结论摘要

Open WebUI 是 SvelteKit 前端和 Python 后端合仓的 Web 应用。前后端源码均约 24 万行；静态资源占跟踪文件的七成，因而源码量和跟踪文件数需分开看。根目录的 Rust 加密组件维护独立构建链，应用打包时由 Web 前端消费其产物。

## 统计与模块分布

统一口径按 Git 跟踪文件与物理行数计，源码按扩展名归类。相较 2026-11-04 快照，跟踪文件增加 238 个、源码文件增加 236 个、源码增加 66,385 行。

| 指标 | 数量 |
| --- | ---: |
| Git 跟踪文件 | 5,512 |
| 可识别源码 | 1,466 文件 / 490,978 行 |
| 文档 | 39 文件 / 17,908 行 |
| 测试 | 2 文件 / 59 源码行（文件数与源码文件数之比约 0.14%） |
| 浅克隆可见主线 | 2026-06-29 至 2026-12-08，跨度 162 天 / 25 次提交，折算 4.63 次/30 天，最近 90 天 15 次 |

| 区域 | 跟踪文件 | 源码行 | 职责 |
| --- | ---: | ---: | --- |
| `src/lib` | 1,077 | 242,444 | Web 界面、API 客户端及公共模块 |
| `src/routes` | 64 | 3,677 | SvelteKit 页面路由 |
| `backend/open_webui` | 384 | 241,117 | FastAPI、数据库模型和迁移、生成与扩展服务 |
| `static` | 3,872 | 0 | 图标、字体、PWA 与其他静态资产，包括随仓运行时资源 |
| `crypto/encryption` | 5 | 267 | 独立 Rust crate，与 `scripts/encryption` 配合生成前端加密产物 |

语言按可识别源码总行数计：Svelte 201,784 行（41.1%）、Python 154,570 行（31.5%）、JavaScript 78,923 行（16.1%）、TypeScript 42,798 行（8.7%）、CSS 11,727 行（2.4%）。按扩展名归类时，Svelte 文件内的脚本仍计入 Svelte；JavaScript 总数沿用统一口径。

## 文档、测试与跨平台组织

- **文档**：根目录 25 份，包括 README、变更记录和多语言 README；后端 6 份，静态目录 5 份，`docs/`、`src/`、`.github/` 各 1 份。`docs/` 仅有入口说明，完整用户文档另行发布。
- **测试识别**：统一规则命中工作区版本差异的前端测试 `versionDiff.test.ts` 和 `test/test_files/` 的图像夹具。`package.json` 有 Vitest 命令，`pyproject.toml` 有 Pytest 开发依赖；统计范围为当前仓库的跟踪内容。
- **平台与发布**：前端以 npm/SvelteKit 构建；Python 包采用 Hatchling，wheel 纳入前端构建结果。PWA 与浏览器共用 Web 界面，后端有 Python 包和容器等部署入口；README 的原生桌面版链接指向独立仓库。`.github/workflows` 与根目录容器编排文件承担发布和部署配套。

## 关键源码索引

- `package.json`、`svelte.config.js`：前端构建入口
- `pyproject.toml`、`hatch_build.py`、`Dockerfile`：Python 打包和容器组织
- `crypto/encryption/`、`scripts/encryption/`：前端加密组件及构建配套
