<!-- DOCTOC SKIP -->

<h1 align="center">
 <a href="https://www.skyvern.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="fern/images/skyvern_logo.png"/>
    <img height="120" src="fern/images/skyvern_logo_blackbg.png"/>
  </picture>
 </a>
 <br />
</h1>
<p align="center">
🐉 用 LLM + 视觉自动化浏览器工作流 🐉
</p>

[English](./README.md) | [中文](./README-zh.md)

```
                 SKYVERN 核心路径
                 =================

任务(prompt)
   |
   v
LLM + 浏览器 (Playwright)
   |
   v
page.act / extract / validate
   |
   v
Workflow / 复用 / UI
```

**9 个递进式教程, 从 quickstart 到 SDK、Workflow 与 UI。**
**每一节只加一个机制, 保持心智模型清晰。**

> **s01** &nbsp; *"先跑起来"* &mdash; 本地 quickstart
>
> **s02** &nbsp; *"UI 先行"* &mdash; Web 界面跑任务
>
> **s03** &nbsp; *"SDK 起步"* &mdash; Python SDK 基础
>
> **s04** &nbsp; *"四个 AI 命令"* &mdash; act / extract / validate / prompt
>
> **s05** &nbsp; *"AI 增强 Playwright"* &mdash; prompt 与 fallback
>
> **s06** &nbsp; *"高阶代理能力"* &mdash; page.agent.*
>
> **s07** &nbsp; *"一句话任务"* &mdash; run_task
>
> **s08** &nbsp; *"接管自己的浏览器"* &mdash; Chrome CDP
>
> **s09** &nbsp; *"TypeScript SDK"* &mdash; 前后端协作

---

## 快速开始

```bash
pip install skyvern
skyvern quickstart
```

打开 UI:

```bash
skyvern run all
```

访问: http://localhost:8080

## 学习路径

```
Phase 1: 运行与入口                 Phase 2: SDK 与能力
====================                ============================
s01  quickstart            [1]      s04  AI 命令          [4]
     skyvern quickstart             act / extract / validate / prompt
     |
     +-> s02  UI 运行        [1]     s05  Playwright 增强  [3]
             skyvern run all        prompt / fallback
     |
     +-> s03  Python SDK     [2]     s06  agent 能力       [3]

Phase 3: 扩展与生态
==================
s07  run_task               [1]
s08  连接本地 Chrome         [2]
s09  TypeScript SDK         [2]

[N] = 关键 API 数量
```

## 项目结构

```
skyvern/
|
|-- skyvern/            # Python 核心包
|-- skyvern-frontend/   # 前端 UI
|-- docs/               # 文档
|-- integrations/       # 集成
+-- README.md           # English 介绍
```

## 文档

| 课程 | 主题 | 格言 |
|------|------|------|
| [s01](./docs/zh/s01-quickstart.md) | 本地 quickstart | *先跑起来* |
| [s02](./docs/zh/s02-ui-run.md) | UI 运行任务 | *UI 先行* |
| [s03](./docs/zh/s03-python-sdk.md) | Python SDK 起步 | *SDK 起步* |
| [s04](./docs/zh/s04-ai-commands.md) | 四个 AI 命令 | *四个 AI 命令* |
| [s05](./docs/zh/s05-ai-playwright.md) | AI 增强 Playwright | *AI 增强 Playwright* |
| [s06](./docs/zh/s06-agent-capabilities.md) | page.agent 能力 | *高阶代理能力* |
| [s07](./docs/zh/s07-run-task.md) | run_task | *一句话任务* |
| [s08](./docs/zh/s08-own-browser.md) | 连接本地 Chrome | *接管自己的浏览器* |
| [s09](./docs/zh/s09-ts-sdk.md) | TypeScript SDK | *TypeScript SDK* |

## 许可证

AGPL-3.0
