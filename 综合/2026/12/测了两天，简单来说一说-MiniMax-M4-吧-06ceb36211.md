---
title: "测了两天，简单来说一说 MiniMax M4 吧"
source: "有机大橘子"
category: "综合"
score: 78
published: "2026-12-05T21:11:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzY5NzU2Nw==&mid=2247491134&idx=1&sn=777cc403cce5c0d18c735b8433f87703"
tags: ["MiniMax M4", "开源模型", "KV缓存"]
---

# 测了两天，简单来说一说 MiniMax M4 吧

KOL两天实测MiniMax M4：开源榜前列、性价比高，KV缓存降至上代四分之一，但思考耗时偏长。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzY5NzU2Nw==&mid=2247491134&idx=1&sn=777cc403cce5c0d18c735b8433f87703)

## 内容

原创 橘AI 2026-12-05 21:11 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4315b08b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiaRO6UqGzhbYy3kJoYxl2yeWEiaZGksfWJxibiaXdOvHEYXDbic1n5golLibyySnb4n9eiceDicYh3sFL6EZibK6cUhTEuPUibYdicB73ADGZ5q6ES6JG0%2F0%3Fwx_fmt%3Djpeg)

MiniMax 经历了 M3 的至暗时刻之后，掏出了 M4

首先，M4 是 MiniMax 经历了 M3 的至暗时刻之后，重回一线国模的重要作品，确实还是让人非常惊喜的。用一句话总结的话就是：

M4 的模型通用智能和视觉 Coding 能力显著提升，将 3T 级别模型打到了超低价格。

先说智能方面，AA 的评分是 47 分，位列第 12 位，不过前面 11 个都是闭源模型，所以在开源模型里位列第一，和 Kimi K3.1 Pro 并列。

Arena 的评分 Agent 和 Code 方面， M4 都是开源第一。

虽然还有三周今年才结束，但听说其他几家都推迟到1月了，所以 M4 也很可能成为今年最好的开源模型。

从模型特点方面看，这次 M4 通过自身 Coding 能力的提升，泛化地大幅提升了平面设计、HTML 视频、3D 游戏等能力，小红书上已经被这些刷屏。

小游戏方面，我用滑雪游戏实测，M4 的表现是比 Sol 要强的，但确实不如 Opus 5.5。

网页设计方面，上周末在线下 Demo 的时候，我顺手帮科技早知道做了一个官网，Neon 自行设计了一个类似网易云音乐的黑胶唱片动画（对应logo里的黑胶以及播客主题），非常完美，直接被官方采纳了。在我拿到 M4 之后也做了一个，M4 设计的显得更为花哨，增加了早晨太阳升起的网页动画元素，但两者设计风格切实非常相近。

后来我观察到 M4 虽然具备类似 Opus 5.5 的 code 出网页和视频的能力，但审美方面，M4 的审美取向还是挺独特的，审美方面远超 DS Flash，比 Sol 也好很多，但和 Neon 、Fable 明显差一截。这方面我做了一个盲测，可以在评论区看到，虽然是个非常简单的任务，M4 还是 coding 出了一个很花哨的动画效果，并且用代码绘制了一个自带光照效果的橘子，我认为这个任务还蛮能体现 M4 的审美和行为走向的。

M4 的性价比还是很高的，3T 模型，开源第一，有一定审美，但百万 Token 价格却比 许多没这么大的国产模型和 GPT Terra 还要便宜一些。比较遗憾的是 M4 和最近发布的诸多模型一样，都有雷霆大思考的问题，做个网页，十分钟起步，在使用体验上是有点慢的。

每次大家提到国产模型的高价格都说摇着头说是客观条件，可为什么 DeepSeek 和 MiniMax 能把价格打下来呢？这真是一个很有值得深挖的话题。

最近观察到一些朋友都觉得国内模型挺悲观的，因为显卡非常短缺，并且蒸馏的羊肠小道也被关闭了。不过我倒是觉得还好，因为我一直相信随着模型的智能越来越强，对自身模型训练和推理的算法的提升一定是指数级的。

不过我观察到一个很有意思的现象，这周看到 Anthropic 首席科学家发了一篇文章，他说外界一直高估了前沿模型的算力需求。

像 Anthropic 今年发布的大多数 Claude 模型，包括那些推动了能力前沿的模型，其训练所用计算量都低于1e26 FLOPs（大概是 GPT 4.5 的计算量）。

欸，scaling law 不是说算力越大越好吗？为什么训一个前沿模型的算力要求反而在下降呢？

这是因为 AI 研发生产率被 AI 大幅提升了，现在不需要那么多的计算量也能训练前沿模型。（这何尝不是一种 RSI😂）

另外，Anthropic 特别强调，现在模型能力的大幅提升，除了预训练之外，其实作用更大的是大规模的RL。

刚好 MiniMax M4 发模型的时候带了个很重要的报告《在算力约束下追求智能前沿》（感觉国内每家模型公司看到这个标题都忍不住读一读），M4 的报告里提到说大规模 RL 非常重要，M4 的 RL 部分的算力是预训练的五分之一，并且还未见饱和，官方还说未来打算把 RL 的算力比例提到 50%。

官方说，M4 的设计原则之一，就是让模型在不同芯片家族上都能高效跑。为此他们把单个 token 的显存占用压到极限，KV 缓存只有上一代的四分之一，还把长上下文直接放到固态硬盘。这些事情都是为了能缓解异构计算池的算力瓶颈，让多样的加速卡都能拿来加速模型研发。

这样，一切就都连起来了。

结论很清晰，今天国模的算力毫无疑问是非常紧缺的。

但算力紧缺并非追求前沿智能的的绝对瓶颈，同时 RSI 也会大幅提高模型训练效率，毕竟只要是能用代码解决的问题其实都不是问题。

不管外界发生什么，我们依然要在前沿智能方向上继续持续追赶，我们也只能全力追赶。

参考资料：

Anthropic《Measuring model capabilities for pacing the frontier》（Jared Kaplan）：

<https://www.anthropic.com/research/measuring-capabilities-pacing-frontier>

MiniMax M4 技术报告：

<https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf>

MiniMax M4 官方博客：

<https://www.minimax.io/blog/m4>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=dfd82297&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzY5NzU2Nw%3D%3D%26mid%3D2247491134%26idx%3D1%26sn%3D777cc403cce5c0d18c735b8433f87703)
