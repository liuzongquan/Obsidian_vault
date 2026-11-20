---
title: "谷歌 Chrome 团队出手了，GitHub 上斩获 1W 的 Star 了。"
source: "逛逛GitHub"
category: "技术工程"
score: 70
published: "2026-11-20T11:14:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538609&idx=1&sn=4f14737e2c3c5e739567c1406c764fa0"
tags: ["Modern Web Guidance", "Chrome团队", "Agent Skill"]
---

# 谷歌 Chrome 团队出手了，GitHub 上斩获 1W 的 Star 了。

Chrome团队开源Modern Web Guidance项目，以Skill形式向Codex、Claude Code等Agent提供现代Web特性与兼容性知识。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538609&idx=1&sn=4f14737e2c3c5e739567c1406c764fa0)

## 内容

原创 逛逛 2026-11-20 11:14 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e6f9f1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU1XROp8JVLT8nIQia8bTbVpF0XniaVrcib9Z9vme9LzO0ibtB2RhicXGAhKgv20VOibtzGI5AuS3jQswku5hkww3Bcx2ic2IMq67cn2hw%2F0%3Fwx_fmt%3Djpeg)

谷歌 Chrome 团队出手了，最近在 GitHub 上开源了一个项目：Modern Web Guidance。

一直在 GitHub 日榜上挂着呢。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=860d4d02&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU04UgvBshQibcaXhSyUBUjcc2FEJ7W5uCjgSibvxHKEtTiaXDcqXviaaO3A9ZczxeduiaxKicmOvG8n78P0nSMRuKiah65icZiaIlb95HzI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538609&idx=1&sn=4f14737e2c3c5e739567c1406c764fa0)

他解决的问题是这样。

现在让 AI 写网页，有时还会看到 2020 年前后很常见的写法。

模型在训练时看过不少旧代码和教程，遇到类似的需求，容易沿用当时的做法。

这个开源项目就想缓解这个问题，给 Agent 装上现代 Web 技术大脑。

我先举几个例子。

比如直接用 AI 写网页，遇到聊天框里的文字多到换行时，经常会出现输入框跟着变高的问题。

以前常用 JavaScript 在每次输入后重新算一遍高度，现在可以让文本框宽度固定、高度保持自动了。

但是这个特性 Agent 不一定知道，因为 AI 大模型预训练的数据可能不是最新的。

针对类似这种问题，Chrome 团队出手了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aeada300&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU1VXfpL4J3GC6wwickvfaiawUewRznbNKBQWq1RY0icuhLiakXhPHJP2z4uyicj5bgonu9xzo1SJNtnYLkEXDc2gNwxLmegGI07paTY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

把这个开源项目装进 Codex、Claude Code 等 Agent ，提醒它们写网页前先查查浏览器有哪些现成的功能。

这样就通过 Skill 把 Web 平台专业知识、最佳实践和浏览器兼容性的知识给到 Agent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60f9842e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU2ZTFVe3icFtCqlwabgnfZFWFvupkQW7iazoVI8S2ZpibVzQGibpD44oULAj7icUrNp9SpmbJIwjEG4FN1xSoiajqO8qbO8BsUxXRF2U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

# 01

开源项目简洁

Modern Web Guidance 把网页开发专家审核过的写法按场景整理成指南。

Agent 接到相关任务后，Skill 会提示它先用命令行工具在本地搜索。

你可以点名某个浏览器功能，也可以只描述想要的效果，搜索会同时看关键词和需求的意思。

找到相关指南后，Agent 可以读到具体怎么写、哪些细节容易漏掉，以及怎么兼容项目要支持的浏览器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=903aeb40&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0OZzWicEDxm6MrlbGrEErqmHDp0ougGEicvbXnMG4760WzCtr7J638Iu7Uz8b56f74Ng7h6ZVCKqGiaiaTXSvMdCIVyxaRKDYBGAk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538609&idx=1&sn=4f14737e2c3c5e739567c1406c764fa0)

我这里举一个例子。

很多网页聊天框用回车发送消息，拼音输入法也可能用同一个键来确认候选词。

如果代码一收到回车就发送，正在编辑的半句话就可能被发出去。

用老外的网站，经常会遇到这个问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f64d2c3c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU3bYbaJgO3emrhfqF1FzWCGt8SichaW3vvETKjVuHITKb2DqyxWcdxCFSTx0LnstEicNurEfne4Z3qGiatSzldcnRrVVWJ3TwteZE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个是 Skill 让 Agent 先看按键事件里的 isComposing，如果输入法还在组字，就跳过这次发送。

部分 Safari 版本处理组字和按键事件的顺序有差异，Skill 也有兼容写法。

再举一个懒加载的例子。

比如你让 AI 写了一个博客的网站，你期望打开博客文章时，首屏封面应该尽快出来。

如果它和后面的配图一起设成懒加载，浏览器可能晚一点才开始下载这张图。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=329a9e66&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU21LBEoOSyPjZL58lyouUvK4yicSMQB8UiaanVHWdJbLpWpicoS8bQoAJ7tUe3r91u5c7sOibR8CAE2BNcXUz7p6SLNjfOZQDhCvrw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个 skill 就会建议找出首屏上最重要的那张图，去掉它的懒加载。

再用 fetchpriority="high" 提示浏览器优先下载。

页面下方的普通配图可以用 loading="lazy"，等读者快滚到时再加载。

# 02

把链接发给 Agent，让它帮你装

在 Codex 或 Claude Code 里，把下面的链接丢给你的 Agent。

让他教你怎么用就行了。

```
开源地址：https://github.com/GoogleChrome/modern-web-guidance-src
```

帮我按这个开源项目的官方说明，把 Modern Web Guidance 中的规范，check 一下我目前这个项目有哪些问题？

想让它先参考指南，可以在需求里加一句「先用 Modern Web Guidance 查这个需求的推荐写法，再改代码」。

03

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a84bfd4f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247538609%26idx%3D1%26sn%3D4f14737e2c3c5e739567c1406c764fa0)
