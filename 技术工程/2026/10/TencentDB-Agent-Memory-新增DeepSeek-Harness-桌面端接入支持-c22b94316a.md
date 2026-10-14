---
title: "TencentDB Agent Memory 新增DeepSeek Harness 桌面端接入支持"
source: "腾讯云开发者"
category: "技术工程"
score: 72
published: "2026-10-14T08:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697748&idx=2&sn=495dd47abef8cc6482b7612ae0bc0d23"
tags: ["TencentDB", "Agent Memory", "记忆复用"]
---

# TencentDB Agent Memory 新增DeepSeek Harness 桌面端接入支持

TencentDB Agent Memory新增DeepSeek Harness桌面端接入，实现跨框架记忆资产复用。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697748&idx=2&sn=495dd47abef8cc6482b7612ae0bc0d23)

## 内容

腾讯云开发者 2026-10-14 08:45 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=647f1818&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FZRhjO8xAWr6UHKtyDTvyy2tVf3nEPPuj0o2pr3DEPE1ibtW2dqVia4IhorO46EuyrBL65XvpiaUE5pwWHicP6AI6EHq54ftxl9NOt2heQ9IZjC0%2F0%3Fwx_fmt%3Djpeg)

![](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697748&idx=2&sn=495dd47abef8cc6482b7612ae0bc0d23)

项目地址：<https://github.com/TencentCloud/TencentDB-Agent-Memory>

TencentDB Agent Memory 新增 DeepSeek Harness（DSH）桌面端接入支持，将记忆能力扩展至 DSH，支持开发者在已接入的 IDE、命令行工具和桌面应用之间复用工作经验。

通过将记忆资产与具体 Agent 框架解耦，开发者可在 DSH 会话中按授权范围关联已有资产，复用其他 Agent 积累的项目背景、业务约束与任务方法；也可导入文档、代码仓库和历史会话，为新 Agent 提供初始知识与经验，降低冷启动成本，让任务在已有工作基础上持续推进。

# 01

面向 Agent 团队的记忆管理

TencentDB Agent Memory 是一个开源的 Agent 记忆管理项目，用于保存、组织和复用工作中的信息与经验，通过 Memory Hub 统一管理 Chat Memory、Skill、CodeGraph 和 LLM-Wiki 四类资产，分别承载对话信息、可复用方法、代码关系和文档知识。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df11b9d7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FZRhjO8xAWr64WaRJhoJS0icRzHfql8ib6WgBiaiboaSuNMnOmdkJjvpAoPdm6icdbOtONrntb1K7ymicI8S7ZxpI7TBiattCqLBCxRn8bqO2CXHxjc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

开发者可以在 Memory Hub 中创建团队和 Agent，管理团队资产归属、版本信息与可见范围，并将资产关联到指定 Agent。

记忆资产与具体 Agent 框架解耦，使不同工具中的 Agent 能够在授权范围内复用已有经验，减少重复提供项目背景和重新摸索工作方法。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=196242c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZRhjO8xAWr4icxbEqriarH3iccEhogib1kdKuas76qJFMEX8FdDjOBQ2gP6iagvjC97xhbkV9MTzAWO3xYv9VDnQpUlsgo3eAuObQfibPRDfmZj3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

# 02

如何接入

先准备已配置 DSH 模型上游、开启会话初始化的 Memory 代理服务，并获取业务 user\_key 和完整 DSH 接入地址。桌面端配置分为三步：

Step 1 ：打开「设置 → 模型」，编辑 DeepSeek（deepseek-official） 卡片，填写平台提供的 user\_key；展开卡片内部的「自定义设置」，填写接入地址并保存。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b09d654&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZRhjO8xAWr5rib61IaLo2MnogtMGgKkQ5icIFfp2WWeS7mDSwGUEm5XvqjgmYHeIWPfahXzYVVWJ7e87MxkkBKeF3AVFH3V6hHfibQ1iak5PXSc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图：在 DeepSeek（deepseek-official）卡片中填写业务密钥和 DSH 接入地址，保存配置

Step 2 ：新建对话，使用已配置的模型发送消息。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=42728600&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FDkmqcxOVbCmvYgTbIODzqyblQqkBjxKCiahW8F4hFIeen9evl5ibW2fksHXYOC6JjEterhyNVV43aykLcw1YFextAib60LAahnsmkLxhCOZvmk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D5)

按需选择本次对话是否要关联团队资产。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1962638c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDkmqcxOVbCl5qVFIR2GehtjdzfOpWCR8LaK9dJT4kroqM9vNw6icIUoLskgdCzQWTxpO8maQVbFiaju1PTEPTKFBibC4lsHf3DjlRPJEkh2Szg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D6)

# 03

让经验继续积累

除 DSH 外，TencentDB Agent Memory 目前还提供 Claude Code、CodeBuddy、Codex、WorkBuddy、Opencode、Pi、Hermes 和 OpenClaw 的接入支持，让每个任务积累的经验，成为下一个 Agent 的起点。

欢迎访问项目开源首页，查阅接入文档、提交使用反馈并参与共建。

项目首页：

<https://github.com/TencentCloud/TencentDB-Agent-Memory>

CHANGELOG：

<https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/feat/server_team/CHANGELOG.md>

-End-

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=317b2898&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI2NDU4OTExOQ%3D%3D%26mid%3D2247697748%26idx%3D2%26sn%3D495dd47abef8cc6482b7612ae0bc0d23)
