---
title: "DeepSeek 发布 V4.1-Flash-1017：做事更快、回答更短，官网和 App 已换新；联网搜索 API 每千次 5 元，11 月 1 日起收费\n\nDeepSeek 发布 V4.1-Fla..."
source: "宝玉(@dotey)"
category: "综合"
score: 85
published: "2026-10-18T00:02:00+08:00"
link: "https://x.com/dotey/status/2111487902869832182"
tags: ["DeepSeek V4.1-Flash-1017", "联网搜索API", "MIT开源"]
---

# DeepSeek 发布 V4.1-Flash-1017：做事更快、回答更短，官网和 App 已换新；联网搜索 API 每千次 5 元，11 月 1 日起收费

DeepSeek 发布 V4.1-Fla...

KOL 转述 DeepSeek 发布 V4.1-Flash-1017，输出更短更快，并开放搜索 API 每千次 5 元、11 月起收费。

[阅读原文](https://x.com/dotey/status/2111487902869832182)

## 内容

DeepSeek 发布 V4.1-Flash-1017：做事更快、回答更短，官网和 App 已换新；联网搜索 API 每千次 5 元，11 月 1 日起收费  
  
DeepSeek 发布 V4.1-Flash 的升级版 V4.1-Flash-1017（1017 指 10 月 17 日）。官方说它测试分数更高、完成任务更快、输出更短。输出短，消耗的 token（AI 计费单位，可以理解成文字碎片）就少，同一件事做得更好，也更省钱。  
  
普通用户打开 DeepSeek 官网或 App 用的就是新版。开发者调 API 的模型名还是 deepseek-flash，代码不用改。  
  
这一版主攻从零做完整个项目，演示里它从头做出了小游戏和 3D 模型。官方在 Hugging Face 公布的测试里，进步最大的是让 AI 在命令行里自己敲命令干活，从 31.2 分涨到 42.3 分。和 Anthropic 的 Opus 5 比，几项自动办事的测试它分更高，高难度问答和写完整程序仍然落后。这些分数都是 DeepSeek 自己测的。  
  
另一件事跟开发者的钱包有关：DeepSeek 把自家搜索引擎开放成接口。Search 输入关键词返回网页结果，Fetch 给一个网址把网页内容抓成文字，合起来能让 AI 应用上网查资料。每个接口每 1000 次成功请求收 5 元（英文版标 0.75 美元），失败、没搜到、超时不收钱。  
  
如果你把 DeepSeek API 接进 Claude Code、Codex 或 DeepSeek 自家的编程工具 DeepSeek Harness 当背后的模型，这些工具里 AI 自动发起的搜索和抓网页目前免费，北京时间 11 月 1 日零点（10 月 31 日 16:00 UTC）开始按次收费。  
  
模型同时开源，MIT 协议，允许商用，可在 Hugging Face 和魔搭社区（ModelScope）下载。它有 7630 亿个参数，个人电脑跑不动，主要给企业和云服务商自己部署。  
  
模型下载：[huggingface.co/deepseek-ai/De…](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)  
搜索 API 文档：[api-docs.deepseek.com/zh-cn/guides/s…](https://api-docs.deepseek.com/zh-cn/guides/search/)

![DeepSeek](https://pbs.twimg.com/profile_images/1717417613775757312/Uk1zNOj4_normal.jpg)

DeepSeek@deepseek\_ai

🚀 DeepSeek-V4.1-Flash-1017 is here!  
  
Stronger benchmark performance, faster task completion, and shorter outputs than the previous version—a Pareto improvement in performance and cost. Now live on our website, app, and API.  
  
🛠️ Optimized for [@DeepSeekHarness](https://x.com/DeepSeekHarness), Tencent CodeBuddy, WorkBuddy, and more. Upgrade to DeepSeek Harness v0.2.1-rc.1 or later for the best experience with the new model.  
  
1/4

![Tweet Image](https://pbs.twimg.com/media/HU0b65KbsAAypqr.jpg)![Tweet Image](https://pbs.twimg.com/media/HU0b7UfbwAAGXNH.jpg)

[🔗 View Quoted Tweet](https://x.com/deepseek_ai/status/2111375640717033777)

💬2🔄0❤️2👀526📊2
