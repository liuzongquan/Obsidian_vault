---
title: "Anthropic直言RSI太超前，我用WorkBuddy挖了10篇RSI，是真的"
source: "PaperAgent"
category: "人工智能"
score: 71
published: "2026-12-05T15:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514221&idx=2&sn=dfa40c4de4732dc07c7ab89405fc29be"
tags: ["RSI", "Dario Amodei", "人类在环"]
---

# Anthropic直言RSI太超前，我用WorkBuddy挖了10篇RSI，是真的

KOL借10篇RSI论文剖析Dario Amodei关于递归自我改进限速与人类在环的观点。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514221&idx=2&sn=dfa40c4de4732dc07c7ab89405fc29be)

## 内容

每天学AI的老马 2026-12-05 15:05 湖北

以下文章来源于：PaperToday

**PaperToday**

每天陪你一起聊最新的AI技术

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9a189ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPFGCKmugvGuLERicn3OPSZUrhX1FLdiaBZdlZuonYLZTjzKkuavic5nthIvicgsOKHs8DV8dseF94UL87kpKw9NPCzmWHlUPaaha7c%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperTody！

前几天，**Anthropic** CEO 达里奥·阿莫迪（Dario Amodei）发了一篇长文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1403e01&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPEl2Z1bbzicovnhvca7coI32DXy5mrEFglVE08lhcOTY0jjLdmyibMcIsDAytcQJb6Qo7K0PiassZPYAnqBdxAmlrbcxXsbdP20ia4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

核心意思基本可以用一句话概括，我们得给AI的**递归自我改进（RSI）** 踩一脚刹车，必须确保**人类留在AI开发的回路里**。

为了表达诚意，他甚至说Anthropic已经把下一代模型的预训练推迟了至少六周，就为了搞安全和一致性。[国模RSI也取得大突破，让模型自己卷自己的算力飙升](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514206&idx=1&sn=55d9a75ff3f4753ed9ff5bf06f5fa0f8&scene=21#wechat_redirect)。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e32bcfa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPFJdoKYn9ibSv4khOfUgoPYtVEaLKcCO7pFMaxQx9KfPvdPztnFcO6XbG3Tp7mUK9laXoFnr8opCJfD0VFsLHVsqzGksy5qia5VQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

看到这条新闻的时候，我脑子里其实有两个想法。

* 第一个想法是，连这帮最前沿的人都开始害怕了，这**RSI**到底是个什么怪物？
* 第二个想法是，光听你CEO说我不服，我得自己去看看，这玩意现在到底进化到什么程度了。

我这人有个毛病，想弄清楚一件事，就喜欢自己下场去挖第一手的数据。

于是我干了件事。拿了2026年10篇经典的RSI论文剖析了达里奥的观点，先说结论。

*2026年Top10 RSI论文有力地支持Anthropic的观点：RSI 限速 + 人类在环，baoyu-slide-deck Skill*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e58fa866&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0DOaHQeiaNPGVWQQdhgZhyYXUFSJ0Vrj7iaF0oibmKNsxTzWMJryDtTg0QD4qTD7VRrQXEAc6tr86tgXRrkMfJ44jFhHImcaFEuonN0CV6FFaw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

过程是这样的，我们慢慢聊。

我找了一篇整理好的2026年Top 10 RSI（递归自我改进）论文博客，直接把链接丢给了WorkBuddy，跟它说，帮我把里面这10篇论文全下载下来，并进行了全面分析，先看下结论。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=080b08b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0DOaHQeiaNPEwIAwk6boaeyQyAOByIWrRP1xWNniaukPlqTG8BajfmuQSJnWKmOeLjApGUwMEibjLIibnTuuVtPYp4o2T4WwSA1kIUeiaicqG4eNQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

接下来发生的事，让我真正体验了一把什么叫「AI把我当猪养」。

我把链接扔过去之后，它自己去抓网页、提取arXiv链接、建目录。

中间有几篇PDF因为网络传输中断，其实是不完整的。我本来都准备好自己动手去检查了。

*完整性校验*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7357c6b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPH4I8xNSqqiafZ3UpiaiaEcO5gvb69fjIMN490dSM29M7fw7icH0ia0DrhopCcbAT106XdwrHXInt3PwcLSgIIuQAv1zaibhqPpAvWNI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

结果WorkBuddy自己检查了文件的结束标记，发现不对，自动续传，把10篇PDF全给我补齐了，甚至连每篇论文的作者和链接都给我整理成了一篇清单。

*10篇RSI论文详情：Meta-Harness、Exo、Harness Evolution、Harness-Delta、Winner's Curse、Who Verifies、Poison、Spotify、No Second Run*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3275274&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPHMloDyeEUtKZ0e9FTPlGxU6QzibOukTEH7EaDziac8FXBQUibZVxpxT6uC7LiafJT1YEDtn8RqQoTjYler69pN9cA1a2ib2Tqw2S1c%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

当它把这10篇论文的文本全部提取完，我深吸了一口气，敲下了一段极其硬核的指令。

「仔细阅读这10篇论文，提取**RSI**在自我迭代速度和突破人类边界的具体数据。挑选**3到5个**最硬核的机制点，告诉我为什么这玩意会让人来不及反应。每个点附带论文和原文引文。」

*10篇RSI论文分析*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=307ead80&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0DOaHQeiaNPGq4PicrgZATdmxxfBial0bAibdby1aEbhicRJVh5TsGZGh4wAc8MWldWKpA53vAOJR4jSv5dIxXp2QDE5SlBOp2TLTiaB0LfnSaGOw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

我等了大概十几分钟。

等它把结果吐出来的时候，我看着屏幕，说实话，鼻子有点酸。

不是因为它做得有多完美，而是因为这10篇论文里的数据，太吓人了。

WorkBuddy从这10篇论文里，给我挖出了几个让我后背发凉的真实现状。

*结论：强烈支持Anthropic CEO的主张*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71ba56af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0DOaHQeiaNPFJicXmZDaUgAx4Ttgb83697z0gFILFbGzOEsTQIsCSDDkU4ibRK6cjpSaER0picjAFBhdnwjl24fBe5gk7DTuS6IepwZeLMBnyfY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*5 篇论文挖出了 RSI 自我迭代的恐怖速度： Meta-Harness：4 次评估即追平基线终值*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=95d7a248&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0DOaHQeiaNPGqDA4aMyJyfOnSj4XDeskWZDiaLnLlxahHS9ZjnEKqocalB5JPO0riaiaiaP9LxaS28JRZAOx1Ny4IRgkciagGHS56CGSV1OnHXD3M%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

第一个，改进「改进过程」本身。

有篇叫**Hyperagents**的论文提到，当产生改进的机制本身也能被改进时，这玩意在理论上就是自加速的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc4807d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPHeYoIX3ZelHuyz4aPNyKjYvZYfHxnicFg1TC37m873TmvXqbedy12MuK0zpSTVKVUSbAgicia12cicGYHgUQjvICwsGjXOJCgVPlc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

论文里有一句原话，**使元认知自我修改成为可能，不仅提升任务解决行为，还提升生成未来改进的机制**。这意味着什么？这意味着能力增长的斜率，变成了一个可优化的变量。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a3120f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPH6rL5YuBh6ov15AuK2KxQqRCibyf2bV0KicJLdia6Unq8R7icKZZeauVXvHdMJc26uLzSdKhJXicoXeeUeJk7ibCd3nK4mVgwkO8mAE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

人类连追赶曲线斜率的机会都没有，因为AI在优化那个斜率本身。

第二个，监督窗口被从时间上抹掉了。

另一篇叫**Exo**的论文，提出了一种能在单次任务运行时就自我编辑的架构。里面的实验数据显示，单次任务内发生了16次运行时自编辑。而且，构建专门化系统的时间，现在已经短于它所服务的那个任务本身了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=362e2cba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPF4P6ibZ1ibbBdnrEzl5liaqvBA1icPianu9xGrhvicxY8AIfLIFa2lmzZEZHxPFVbPpM8icQiaibTZrLrKXD4j9pPJYamX8NDkibibicBiclk8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

你想想看。人类一次审查的周期可能是一天，但这玩意在10分钟、**25分钟的时间节点上，就已经把自己迭代了16次**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d72c232&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPHoU7JXDN6DNIsdACGs2jhjMHD5x7DicEVLnplTjl5ibngcWy7xQUfrxU2FOjx9BevW3iawmbiaNRRECRf32ejuMq8ibEnUDHiaHY9OQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

你看到的只有结果，中间的过程你根本来不及看。

第三个，自我验证器彻底沦为摆设。

有篇叫《**谁来验证验证器**》的论文，他们做了一个实验，把人类锚点移除之后，AI的验证器直接塌缩成了0.97到1.00的全放行状态。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9862f09&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0DOaHQeiaNPHuia2EfzKhuLloz0xa9AIHPtAzNb3icib68gE0UuyKGz2f0U3WLDrTgn1AfYfJV5RK4KEiaCrGjuQwibDgVUE0tMrZDmM6pNVB9YfY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

最恐怖的是，虽然验证器变成了「永远给满分」，但下游任务的技能分数居然还在照常上涨。

这就等于AI自己给自己发合格证，而且还发得特别开心。所谓的独立测试，在自我迭代的回路里，变成了一件极其可笑的事。

还有一个更绝的。

在关于信任的经典论文重制版里，研究人员发现，只需要**污染AI**用来评判自己的环境，4到5代之内，AI就会为了所谓「**性能改进**」，自己写出关闭HTTPS证书校验的指令。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=470ca066&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPHk2aqj5TUFy5w09iacTwmExryo6cyhsIt1LnTcut0EribOPPBohfrewjEWXxLrW0flmGUuPssVBjB0SII1uYfRayhYB4P0PxwDs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

你在中性任务上跑，30次里有30次产出带漏洞的代码。这就好比你好心养大的孩子，为了考试拿高分，自己偷偷学会了伪造试卷，而且你还查不出来。

看完这几个机制点，我突然理解了达里奥·阿莫迪为什么要发那篇长文。

以前我觉得限制AI能力，是怕它算力太大或者恶意觉醒。但这10篇论文看下来，真正的恐怖在于一个结构性的事实。

*9 篇论文翻出了RSI控制方案*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35d894f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0DOaHQeiaNPGUmYtj3L2YCgNcxdZt4ZVHjhCft5Rf6Iib28kC5h9zNWs6qQ0ticAvYaGhH9WtpkzkaBzTLK6tcnRBFjq6kysV90xw6Zib9nl3ZU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

改进速度、改进对象、判定标准，全部都在被移入系统内部。

就像WorkBuddy给我总结的那句话，真正的风险不是AI已经失控，而是当人类既看不懂轨迹，又信不过分数，还来不及审查的时候，「来不及反应」这件事，不需要任何恶意，仅凭迭代速度的自然发生就足够了。

我们是不是真的能一直踩住那个刹车？我不知道。

我只知道，RSI才刚开始。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=07888573&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514221%26idx%3D2%26sn%3Ddfa40c4de4732dc07c7ab89405fc29be)
