---
title: "我只用 yetone 开发或参于开发的插件"
source: "Geek(@geekbb)"
category: "技术工程"
score: 70
published: "2026-10-16T08:52:26+08:00"
link: "https://x.com/geekbb/status/2110896617742270811"
tags: ["Magpie", "插件化", "yetone"]
---

# 我只用 yetone 开发或参于开发的插件

yetone宣布Magpie全面插件化，开放订阅、网关中间件、路由策略、工具与Agent等扩展层。

[阅读原文](https://x.com/geekbb/status/2110896617742270811)

## 内容

我只用 yetone 开发或参于开发的插件

![yetone](https://pbs.twimg.com/profile_images/1458663772017491971/h1-KC--K_normal.jpg)

yetone@yetone

Magpie 现在全面插件化了 🧩  
  
以前社区插件只能接入新的订阅；现在 Magpie 自己的几乎每一层都向社区开放，一个 npm 包就能扩展：  
  
• 订阅 / Provider：登录、刷新、模型、请求、用量全由插件负责  
• 网关中间件：改写经过 Magpie 的请求和响应  
• 路由策略：自己决定请求怎么在多个账号、多个模型之间分配  
• onUsage：每一条用量记录插件都能收到  
• 工具：插件写的工具通过 Magpie 的 MCP 服务器，给每一个接入的 Agent 用  
• Agent：让 Magpie 支持一个新的 Agent  
• 页面：插件在 Magpie 窗口里有自己的页面，跑在沙盒里  
  
入口：Magpie › 插件 › 发现，每类插件各有分区；点「编写插件」直接打开文档。  
  
文档[usemagpie.ai/docs/plugins](https://usemagpie.ai/docs/plugins)s  
社区仓库[github.com/magpie-communi…](https://github.com/magpie-community/plugins)0  
  
三个示例已经发到 npm：tools-calc（精确计算、单位换算、日期计算工具）、page-usage（用量一览页面）、middleware-reserve（留余量的路由策略）。  
  
magpie plugin add [@magpie](https://x.com/magpie)-community/tools-calc 一行装好。来写插件吧 👇

[🔗 View Quoted Tweet](https://x.com/yetone/status/2110840519156965691)

💬3🔄0❤️5👀1333📊2
