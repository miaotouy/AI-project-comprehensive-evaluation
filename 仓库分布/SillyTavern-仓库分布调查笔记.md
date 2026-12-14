# SillyTavern 仓库分布调查笔记

> 调查对象：`https://github.com/SillyTavern/SillyTavern`
>
> 调查更新日期：2026-12-11
>
> 代码快照：`82b64a45c34facbc98ff4b9f33c067d3ccab6a17`（分支：`release`）
>
> 调查方式：Git 跟踪文件机械统计，并复核 Node 服务、浏览器前端、Electron 启动器与测试入口
>
> 调查范围：模块、语言、文档、测试和跨平台代码组织；未运行服务与测试
>
> 文档定位：实现学习与跨项目横向比较，不作为整改方案

Git 跟踪文件 1,012 个；可识别源码 551 个文件、227,963 行；文档 19 个文件、1,012 行；测试 45 个文件、13,040 源码行。当前 release 分支可见主线共 367 次提交，跨度 1,219 天，折合每 30 天 9.03 次；截至调查时近 90 天有 4 次。

## 结论摘要

SillyTavern 是 Node 服务与传统浏览器前端合仓的单应用项目。`public/scripts` 142,359 行，是绝对主体；后端 `src/endpoints` 23,136 行。目录结构以按功能拆分的大量浏览器脚本为主。

## 统计与模块分布

| 指标 | 数量 |
| --- | ---: |
| Git 跟踪文件 | 1,012 |
| 可识别源码 | 551 文件 / 227,963 行 |
| 文档 | 19 文件 / 1,012 行 |
| 测试 | 45 文件 / 13,040 源码行（测试文件数 / 源码文件数为 8.2%） |

JavaScript 196,963 行（86.4%）、CSS 15,741 行（6.9%）、HTML 13,340 行（5.9%）。仓内 Markdown/TXT 文档较少，主要说明依赖外部文档站或代码内约定。测试独立放在 `tests`，其中 frontend 17 文件、8,923 行；测试包同时声明 Jest 单元和 Playwright E2E（`tests/package.json:6-13`）。

## 跨平台组织与边界

主形态是跨操作系统 Node 服务加浏览器 UI，也提供 Docker 和 `src/electron` 启动器；后者只是 Electron server 包。根脚本还提供 Deno/Bun 启动入口（`package.json:120-127`）。平台共享依赖 Web 技术栈，未见移动原生代码。

## 关键源码索引

- `public/scripts/`：浏览器业务主体
- `src/endpoints/`、`server.js`：后端入口
- `tests/package.json:1-13`、`src/electron/package.json:1-14`：测试与桌面启动器
