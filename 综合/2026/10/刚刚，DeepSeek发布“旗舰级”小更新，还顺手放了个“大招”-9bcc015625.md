---
title: "刚刚，DeepSeek发布“旗舰级”小更新，还顺手放了个“大招”"
source: "腾讯科技"
category: "综合"
score: 85
published: "2026-10-17T18:04:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691573491&idx=1&sn=31cfb2715e8862afb447ee970dbafb23"
tags: ["DeepSeek V4.1-Flash", "自研搜索API", "帕累托改进"]
---

# 刚刚，DeepSeek发布“旗舰级”小更新，还顺手放了个“大招”

腾讯科技报道DeepSeek将模型升级至V4.1-Flash-1017，智能体与软件工程跑分提升，同时开放自研搜索引擎API。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691573491&idx=1&sn=31cfb2715e8862afb447ee970dbafb23)

## 内容

原创 值得关注的 2026-10-17 18:04 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7354d4bf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQmK3dYQtkw0hYJHgQSicGKTibOxcO7rwmxbibfnNqA5mVcjWcnHATJOxWVqjWF6Rh7FaON9tT2dYsR6rTEHsdyqrQAXcSqb9GIdoqIhsGIpNRc%2F0%3Fwx_fmt%3Djpeg)

将成本打到最低。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=836d48f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw3g9TfraU1ANepibtnyfTPib47KlfwFUe0p6icZItKFGk0UEu7ia8O6icwT3PuNXdicaAvF0xFlpPDWuFNJxczhJQW3MiaywH3piakLClY%2F640%3Ffrom%3Dappmsg)

文｜苏扬

编辑｜徐青阳

在经历了10月15日的“超长宕机”之后，DeepSeek本周末进行了一次重要更新。

10月17日，DeepSeek团队“悄悄”把**模型版本刷到了DeepSeek-V4.1-Flash-1017**，同时还宣布正式**开放自研搜索引擎的API**。

一句话总结这次更新：它不仅学会了少说废话、干精细活，还把自家每天稳定处理数亿次请求的“自研搜索”端上了牌桌。

01

更强更省

过去，模型想要变得更聪明，意味着要消耗更多的Token、花更长的时间去“思考”，用户的调用账单自然也会跟着水涨船高。

这次V4.1 Flash的小版本升级，却走出了一条有点“反直觉”的曲线。

在官方公布的Terminal-Bench 4.0（终端操作）、DeepSWE（软件工程）等一系列考察复杂智能体能力的硬核评测里，新模型的解题能力都有了明显的提升。但更关键的是，它在**把题做对的同时，任务运行时间和生成的输出长度反而缩短了**。

用DeepSeek自己的话说，叫做“性能–费用的帕累托改进”

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=671f783d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQmK3dYQtkw15MJFvelvDOCr2tviaSrzSlnVGic0fXVzwW0llM0PPXpwh1ne0DOniaF9uicEkKHicP51gFeHactSZnMtIguSAoMtyqYCdHqicN5HpI%2F640%3Ffrom%3Dappmsg)

根据官方晒得跑分数据，可以明显的看到1017这个版本，在前一个版本的基础上有了大幅度的提升，**作为一款定位为flash的模型，它的能力几乎完全追平甚至大幅领先“友商”的旗舰模型**。同时，在大量智能体、软件工程、自动化任务上接近甚至部分对标 GPT-5.6-Sol。

这种能力提升，以1017版本号放到V4.1 Flash这个系列里面，不得不让人问一句：DeepSeek你管这个叫小更新？后面的Pro更新打算冲到什么水平？

回到本次的V4.1-Flash-1017这个版本上来，**DeepSeek并没有调整API单价**。换句话说，如果**模型能以更短的输出和更少的时间完成同样的任务，就有机会减少Token消耗**，从而降低单次任务的实际使用成本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f844636e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQmK3dYQtkw37IiaE7Ba3aiclF91RERHrnd2tL5M8GKGHeRawEzBicqEnhX781vlBkKtkU9eicjjRceCFOWOr52q4sAqA9ic0jn8FKIeljQic1NJL0%2F640%3Ffrom%3Dappmsg)

DeepSeek V4.1 Flash 1017 使用 mini-swe-v2 框架测试 DeepSWE 的性能/成本图

02

许愿式编程

除了跑分和效率的变化，这次升级在实际编程场景里的体验提升更加直观。

过去我们用AI写代码，过程往往像在监工：你提个需求，它写一段；报错了，你抓图发给它，它再改一段，中间需要人工不断介入打断。

而现在，**在适配了新版DeepSeek Harness，以及腾讯CodeBuddy、WorkBuddy等平台框架后**，整个交互开始向不少开发者调侃的“许愿式编程”靠拢。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=55de4483&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FQmK3dYQtkw30A1zzlN4YCrzdvsicrPCHyOax6Dl6iapey9bjJicm3Ll9NeFQgb4qMysBeg00iaauflBrBAttuTshVv0kias06uoISbqZqrgiapibmA%2F640%3Ffrom%3Dappmsg)

示例1：故宫 3D 建模展示效果 来源DeepSeek

比如你要求它把一个包含数十个文件的模块进行重构，并确保现有的单元测试全过。模型不再只是给段伪代码，而是开始像个初级工程师一样，自主分析代码结构、调用终端、修改程序、跑测试，根据报错信息继续排查和修改，尽可能减少人工介入，直至完成任务或找到需要人工处理的问题。

你提出目标，它负责搞定过程。这种**从“对话框打字”到“自主交付结果”**的掌控感提升，才是这次V4.1 Flash在智能体场景下最吸引人的地方。

DeepSeek在官方博客中提到了自反馈RL训练，提升了模型在游戏开发、3D 建模等方面从零开始构建完整项目的能力，能够支持实现更多“许愿式”编程任务及项目开发请求。不过，官方博客暂未详细披露具体的底层优化机制。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13e64faf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FQmK3dYQtkw2QWquKb7yPicRAvI63ZRKj2iaIPdaCqibWo7V07HmMzKAmgSGyayKtZU5VdwvvDMd3iapwsmzIZOTgPq6cOS9wZ0Y1NcNt0j9dVN8%2F640%3Ffrom%3Dappmsg)

示例2：网页版赛车游戏开发效果 来源DeepSeek

03

自研搜索API

如果说模型的性能微调还在意料之中，那么**开放自研搜索引擎API，就属于一个超预期的“one more thing”。**

根据官方介绍，DeepSeek网页端与API端的搜索能力均由自研搜索引擎提供底层支持,每天稳定处理来自全球各地的数亿次搜索请求。

DeepSeek透露，**这套引擎索引了全球千亿级网页，支持多语言搜索，并针对SEO作弊、GEO操纵和低质量AI生成内容建立了识别与过滤机制**，确保呈现权威可信的信息。现在，这套经过大流量验证的底层能力，正式通过API开放给了开发者。

这意味着，开发者可以通过API将DeepSeek的搜索能力直接接入自己的AI应用。

回顾DeepSeek的这次更新，他们的思路其实非常明确。

没有在版本号上做文章，不再单纯去卷模型的尺寸大小，而是全面强调“实用效率”和“工程落地”。

用更精准的推理把任务用时和Token消耗压下来，用更强的智能体搞定“许愿式编程”的落地体验，再用开放的自研搜索API补齐实时信息的拼图。

对开发者和用户来说，这显然是个比单纯看跑分更实在的好消息。

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=105b9068&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQmK3dYQtkw1Hs2y158Np25tDHic1rwk9PQtHV5MeNiciagonyqmriaxRqsZDGumTMibn8nFaBPoWmCKdmuk8Lt2CFNVW6SFrfDQdShNEoD3xiavm0%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691573130&idx=1&sn=324110cd30071b35150c6aa6ef4c709f&scene=21#wechat_redirect)

[DeepSeek加速向华为靠拢](https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691573130&idx=1&sn=324110cd30071b35150c6aa6ef4c709f&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=471a8f09&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw0Pz7IL4O7aWcfxWQUd31WzmXia1WHDHU0anviaF6sqgbrj9aAlIAeTkN9ZjYIL4zRnYb7SBhWlEhTDRmsmfcwSST07cXJLjaic5I%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691572575&idx=1&sn=ff3ffc1c163779034ef76767b78ba764&scene=21#wechat_redirect)

[DeepSeek V4.1 Flash发布，用pro的能力收flash的钱](https://mp.weixin.qq.com/s?__biz=Mjc1NjM3MjY2MA==&mid=2691572575&idx=1&sn=ff3ffc1c163779034ef76767b78ba764&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2cf07098&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FQmK3dYQtkw2BSsttbbCCAtibsLzFU0leOZ4MgSpIk8ApcVq9UcZic7IgUSFBNZ5PMuW7acBJliaBxwzj07zZL1zecF7YXKOqRASbMianVHJ37ug%2F640%3Ffrom%3Dappmsg)

|  |  |
| --- | --- |
| 一键关注,明天见 | 看完点个爱心点个赞 |

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8618ba0b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjc1NjM3MjY2MA%3D%3D%26mid%3D2691573491%26idx%3D1%26sn%3D31cfb2715e8862afb447ee970dbafb23)
