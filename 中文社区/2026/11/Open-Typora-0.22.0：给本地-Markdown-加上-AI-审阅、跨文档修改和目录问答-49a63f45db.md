---
title: "Open Typora 0.22.0：给本地 Markdown 加上 AI 审阅、跨文档修改和目录问答"
source: "V2EX · OpenAI"
category: "中文社区"
score: 72
published: "2026-11-03T22:31:54+08:00"
link: "https://www.v2ex.com/t/1254264#reply0"
tags: ["Open Typora", "跨文档修改", "本地Markdown"]
---

# Open Typora 0.22.0：给本地 Markdown 加上 AI 审阅、跨文档修改和目录问答

开源 Markdown 编辑器 Open Typora 发布 0.22.0，新增选区改写审阅、跨文档修改、目录问答与本地版本历史。

[阅读原文](https://www.v2ex.com/t/1254264#reply0)

## 内容

我是 Open Typora 的开发者。10 月在这里分享过这个开源 Markdown 编辑器，最近把 AI 相关的工作流补到了 0.22.0 ，来更新一下进展。

GitHub （源码、使用说明和安装包）： <https://github.com/AniChikage/open-typora>

## 这次主要增加了什么

* **选区改写，逐处审阅。** 选中一段文字，说清要求，先看原文和建议的差异；决定保留哪些改动，再应用到文档，也可以一次撤销。
* **跨文档修改。** 明确选择最多 4 份文档，先生成修改计划，再逐文件、逐处审阅。数字、常见日期、链接和代码默认受保护，也可以锁定术语；检测到受保护内容变化时会阻止应用，结果仍需自己核对。
* **参考文件和目录问答。** 改写时用 `@文件` 补充上下文。目录问答先在本机检索，勾选要发送的片段，再交给模型回答，并核对引用的原文；答案可以带 Markdown 脚注插入文档。
* **本地版本历史与整批恢复。** AI 修改前保留恢复点，跨文档批次记录可以跨重启保留；如果后续内容已经变了，会阻止整批恢复，避免覆盖新的修改。历史保留有上限，重要文件仍应另外备份。

平时照常写普通 `.md` 文件，不用把笔记搬进某个云端知识库。即时渲染、源码切换、分屏、表格、HTML/PDF 导出也都在。

## 两张桌面实拍

写作界面，使用专门准备的公开示例文档：

![Open Typora 0.22.0 桌面写作界面](https://raw.githubusercontent.com/AniChikage/open-typora/62677c5e82a1810511ad2c26985f80666b89862c/docs/images/01-desktop-writing.png)

跨文档修改入口：选中两份公开草稿，并设置数字、链接、代码和术语的保留约束，准备生成修改计划：

![Open Typora 跨文档 AI 修改与保留约束](https://raw.githubusercontent.com/AniChikage/open-typora/62677c5e82a1810511ad2c26985f80666b89862c/docs/images/02-multi-document-ai.png)

## 模型和平台

AI 是可选功能，需要自己配置 OpenAI 兼容 API 、OpenRouter 、LM Studio 或 Ollama 。选中的文字、要求和相关资料会发给所选模型服务；是否离线、费用和数据保留取决于你的配置和服务商。网页试玩只展示基础编辑，AI 功能请用桌面版。

目前提供 macOS 14+ Apple Silicon 、Windows 10/11 x64 和 Linux x64 安装包，支持中文和英文界面。项目采用 MIT 许可证，独立实现，与 Typora 官方无关联，功能和兼容性还在完善。

如果这个方向对你有用，欢迎试用、在 GitHub 提问题或给个 Star ，也欢迎分享给写 Markdown 的朋友。尤其想听听：你会用跨文档修改统一哪些材料，哪些内容是绝对不能被 AI 改掉的？

上次的帖子： <https://www.v2ex.com/t/1249106>

文案由 AI 协助整理；功能信息已按当前 README 、AI 文档和 0.22.0 Release 核对。两张图均为本机 0.22.0 桌面界面，使用公开示例。
