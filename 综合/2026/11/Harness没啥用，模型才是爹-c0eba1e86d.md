---
title: "Harness没啥用，模型才是爹"
source: "刘小排r"
category: "综合"
score: 66
published: "2026-11-30T17:04:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503839&idx=1&sn=881bc822f806bb45b939c0580c6a7f4e"
tags: ["Harness", "Codex", "Vercel实测"]
---

# Harness没啥用，模型才是爹

作者认为Harness价值有限、模型能力才是关键，并引用Vercel删除专用工具后成功率提升的数据佐证。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503839&idx=1&sn=881bc822f806bb45b939c0580c6a7f4e)

## 内容

原创 刘小排 2026-11-30 17:04 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd1abee5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbPW8bx9lKM0sASBpvwQWmMmtt6TiaAQhFRmffdFmP13IlhibPfKGdicMeqbD82T3yIZxwHkPHfia4OxBdHKKfZfcVj9icYd0LBictQt4%2F0%3Fwx_fmt%3Djpeg)

半年前吹“Harness比模型更重要”的创业者，基本上都没活到今天。

哈喽，大家好，我是刘小排。

最近看了一条很好玩的帖子。

OpenAI Codex 的负责人 Tibo 在 X 上问大家，Codex 还有什么可以改进的，还特意加了一句：尽量别说模型。

结果评论区点赞最高的，就回了一个词：**model**。

五千多个赞。排第二的贴了张黄仁勋举着显卡的图，配字 Hire him，三千八百赞。意思差不多，赶紧买卡训模型去吧。

![Tibo 原帖和评论区第一高赞](https://wechat2rss.bestblogs.dev/img-proxy/?k=d66c5fc0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbMfkGLRCAEDAv7gibQ0W06s7WNbP8cQY1Gb9KNNKLKShosuTNtGUC8RlW9TFcZ1bjiaEPXjUcztGhU4FxHEwo5wiawjbGNHGdXkk0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Tibo 原帖和评论区第一高赞

半年前遇到好多创业者，一问在干嘛，都说在做 Harness，好像特别神奇一样。

当时流行一种论调，说「 Harness 比模型重要 」。

我举双手双脚反对。

拿这半年大家亲眼见过的几件事感受一下。

年中 Opus 4.8 到 Opus 5.0 那段时间，好多人发了疯一样弃坑 Claude Code，往 Codex 里钻。

难道是 Codex 的 Harness 做得好吗？不是，那时候 Codex 难用得要命。大家跑过去，纯粹是因为那段时间的 Opus 太垃圾，Codex 里面的 GPT 模型更好。

自己做过 Agent 产品的就更清楚了。

底层接同一个模型，外面套 Pi Agent、Claude Code SDK 还是 DeepSeek 的 DSH，做出来的效果，根本没有肉眼可见的区别。

真在一线干活的团队，这半年早就不堆什么 Harness 了，都在往外删东西。

Vercel 发过一篇复盘，他们把自家 Agent 80% 的专用工具全删了，只留一个最原始的命令行让模型自己看文件。删完之后，**成功率从 80% 涨到 100%**，快了 3.5 倍，Token 还少烧了 37%。

![Vercel 官方博客的实测数据](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e1946f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbNSA8AicvyyI1ylFZ8k0dhuD3UrUszbEs1xiaBo6BG7ibxFYsA9yYBgEAXCShPDhxQgjAFEW79Z0ibBib286lpcdedd2uK3XQY382eU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Vercel 官方博客的实测数据

连最懂 Agent 的 Anthropic 自己也在博客里写了，Harness 里的东西，都是在给弱模型打补丁。新模型一发，旧补丁就得拆，不拆反而拖后腿。

就连开头那位 Tibo 自己，今年年初上播客，标题直接叫 Scaffolding is coping not scaling。翻译成大白话，搭脚手架是在自我安慰，算不上什么扩展能力。他在节目里聊的，就是 Codex 怎么拼命删外面的 Harness。

![Tibo 年初在 Dev Interrupted 播客的原页](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f9ff8f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbPkNP08vCQsDnkSzmJvF1Wf9FyQwKdByEr66rVtRadsJ6ibwbaibwquEI0v1TwnicjxbvcjM8hGRJQnBXHQJOwIJEJiaUY4K2Jx3ia4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Tibo 年初在 Dev Interrupted 播客的原页

再看最近这两周。

大家又发了疯一样放弃 Claude Code 和 Codex，一窝蜂涌进 Gemini 的怀抱。

是因为 Antigravity 做得好吗？别闹了。Gemini 这套 Harness，几乎在各个层面都是做得最烂的一个。

今天 Google 自己的开发者论坛上，还有人拉了 324 次会话日志写长文吐槽，开头第一句说得很直白：慢和报错跟模型一点关系没有，全是 Antigravity 这个 Harness 太烂。

![Google AI 开发者论坛上关于 Antigravity 的长文吐槽](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2a75c18&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbNjhZ3DIaOYbOgVPR6wOeInb8BJicMgwdf4FKv9gKIJhFISknichdTxKfo6AOVw0QiaPpIkfHr4A0wQibI7oo3jFBduFEosYTeSLuU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Google AI 开发者论坛上关于 Antigravity 的长文吐槽

就烂成这样，大家还是往里冲。

没别的，就因为 Gemini 4 模型太强了。看一眼今天 Artificial Analysis 的榜单就懂了，Gemini 4 Neon 拿了 62 分，Carbon 拿了 60 分，俩模型一块把 59 分的 Opus 5.5 压在下面。

![Artificial Analysis 当天榜单](https://wechat2rss.bestblogs.dev/img-proxy/?k=d360a047&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbPX6b4iaiaHEUmhsb9P9q66a0Qu0LrYZH0MGIAAMAPkJPZULx1KdXeseNg76YYHKOwhUviaqc0JFK1omUzyahUmBExXCbmwFfCGAY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Artificial Analysis 当天榜单

这几件事放一块儿，大家可以自己想想。

真相是 —— Harness没啥用，****模型才是爹。****

我再直接跟你说两个暴论：

**凡是告诉你 Harness 很重要的创业者，他们啥也没做出来；**

**凡是说写 Harness 更重要的自媒体博主，他们也啥做不出来。**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fb3ce8ec&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MTUxNzgxMA%3D%3D%26mid%3D2247503839%26idx%3D1%26sn%3D881bc822f806bb45b939c0580c6a7f4e)
