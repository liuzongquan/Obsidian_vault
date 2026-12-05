---
title: "MiniMax M4 这波，确实把国产芯片用明白了"
source: "PaperAgent"
category: "综合"
score: 84
published: "2026-12-04T22:34:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514206&idx=1&sn=55d9a75ff3f4753ed9ff5bf06f5fa0f8"
tags: ["MiniMax M4", "华为昇腾950DT", "2.74T MoE"]
---

# MiniMax M4 这波，确实把国产芯片用明白了

KOL解读MiniMax M4技术报告：2.74T参数MoE部署于华为昇腾950DT与真武超节点，吞吐超GB300方案。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514206&idx=1&sn=55d9a75ff3f4753ed9ff5bf06f5fa0f8)

## 内容

PaperAgent 2026-12-04 22:34 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c02f3b08&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBjnpKp5mknbSKtjcwAXEA7f4ibDnSrNecYBLX2qw7v3z5yFS2KU8KLk69wZyubT129UbYRehKmneicppribn1zm02mp6zaDrD5EA%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

昨天 **MiniMax M4** 技术报告放出来了，第一眼看到标题，我心里其实是有些好奇的：在算力受限下，还能怎样扩展模型智能。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=786e6ebe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBqxVK7ZXyd07vEFJ4jaElt0Ficp8QKibGlAnYPfjzTlEvB81FeHx3CB3gicJs4NcmEJibn5wfRHVXW4kc6W4ELed9qwzMdWU8VtWQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

花时间读完报告，心里的疑虑不仅被打消，反倒被 M4 背后的技术打法说服了，它不是靠某一项技术单点突破，而是多步紧扣，并做到了多件事同时成立：**3T量级、海外前沿水平、国产芯片、RSI**。

![达到海外Frontier模型（GPT 6.2/Opus 5.5等）水平](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d2bb2ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBqm2bRK2HINBNF5SWSv74VVwad1Qa5rrmXZ2RiabCvSWrFibOGornHia5sOKaN6tvyhoUiaYbo5cPbVJQzNWxJw59FwQaCdxSgXbo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

达到海外Frontier模型（GPT 6.2/Opus 5.5等）水平

这到底是怎么做的？我们今天好好盘一盘。

## 01 国产算力破局

熟悉大模型的朋友都知道，现在的大模型训练和推理，拼的就是显卡。

尤其是做3T量级参数（MoE架构，2.74T总参数），按过去的行业经验，基本上必须得绑在英伟达最顶级的GPU上才能跑得好。

但MiniMax是怎么干的？

报告里给出了一个不一样的做法：他们把拥有2.7T参数的M4，部署在了**华为昇腾950DT**和平头哥的真武 M890 超节点上。

![在输出速度是 100TPS 的情况下，在华为 950DT 上部署的 M4 的吞吐比英伟达最先进的 GB300 上部署的 Kimi-K3.1 大 3 倍（相关测试数据援引于 SemiAnalysis）](https://wechat2rss.bestblogs.dev/img-proxy/?k=041412be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA1DXEaExMhoEeAVKdy9t5e4pvS2sR7C8EiaCtNCCyDaDIKPPShYx60MwicylJnicumfkmIX3uxDd7iab7GJsKuS3GxW5ibQj4slOA4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在输出速度是 100TPS 的情况下，在华为 950DT 上部署的 M4 的吞吐比英伟达最先进的 GB300 上部署的 Kimi-K3.1 大 3 倍（相关测试数据援引于 SemiAnalysis）

单纯看结果其实挺反直觉的。

在硬件条件明显受限的情况下——昇腾芯片的HBM容量和带宽大约是英伟达GB300的 0.5倍，FP4峰值算力大概只有它的 0.13倍，M4不仅成功跑了起来，还跑出了每芯片1589 tps的吞吐量，以及每用户100 tps的生成速度。

这个数据，基本持平了在英伟达旗舰GPU上运行的更小模型，也超过了不少跑在GB300上的基线模型

为了把现有多种芯片硬件的性能榨干，MiniMax在底层做了一套很细致的软硬协同设计。

## 02 软硬协同设计

这套协同设计在实际落地中，主要靠两个核心技术来支撑：**MSA2**（MiniMax Sparse Attention 2）和 **MFlashKV**。

![M4 整体架构，包括 MSA2 主分支、前瞻索引分支，以及共享专家与路由专家组成的 MoE 层](https://wechat2rss.bestblogs.dev/img-proxy/?k=111b9bc9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB0dJSJcibt8jIEMSicm4zZdzZHaiavCHkltdreSgyB3iaSTbfPsd0QSwibb7ibesn8xw0UOgmHtGQ8icPA48yHZrbibEaX73WCVcaojpY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

M4 整体架构，包括 MSA2 主分支、前瞻索引分支，以及共享专家与路由专家组成的 MoE 层

在长文本和 Agent 任务中，上下文越长，KV Cache 就会把显存撑爆。

M4 的 MSA2 架构对传统的注意力机制动了刀。首先，它做了个共享 KV 的多查询注意力，让 128 个 Query 头共享 1 个 KV 头，使每 Token 的 KV 占用相对 MSA 降低 4倍。

其次，是细粒度块稀疏注意力。简单说，就是把长上下文切成一个个 16 Token 的小块，每次精挑细选最相关的 128 个块来算。为了减少模型在找数据的时候卡顿，他们在架构里做了个预读机制，提前两层算好索引，把寻址和传输移出解码关键路径。

![不同稀疏注意力实现相对 MSA 的内核吞吐对比；MSA2 覆盖 BF16 训练及 FP8 预填充、解码场景](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d5da2bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBVSibrI3gMm3kBRZ9Vliauib0CbTibUF7fX914I3S8aUpzA2XYa4TvXOONWoG4j0G6vujyKEmJ2RebjP75o0Z97BWUibz1lgejRxFY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

不同稀疏注意力实现相对 MSA 的内核吞吐对比；MSA2 覆盖 BF16 训练及 FP8 预填充、解码场景

另一个关键就是还设计了 MFlashKV 来搭配 MSA2 使用。面对长文本对话时爆炸的显存需求，M4 让运行时的 KV Cache 卸载到 SSD（固态硬盘）上，不牺牲延迟。

![MFlashKV 执行时间线](https://wechat2rss.bestblogs.dev/img-proxy/?k=d998ff98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCbJHc3up1VAwj3r6X5niaYhZwk8L9kwoR3w9MCbrfibs1rUc77ZJyJV5SE0iazPGn2juOCfcAmCiaWLFVibQDP76ibqmN7icPIicCUjao%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

MFlashKV 执行时间线

打个通俗的比方，这就好比，给冰箱接了个外挂储物间。哪怕底层硬件条件有限，只要系统调度和算法设计得足够精细，依然能跑出很高的效率。

要追赶智能前沿，还需要持续把模型做大。

## 03 另一环：往大做

足够大的参数基数（3T 级别），能撑起更高的智能上限，去解决那些真正复杂的科技和工业问题。

M4 在训练后期采用了一种先扩后收的强化学习（RL）策略：先在多个集群上并行训练 28 个垂直领域的专家模型，然后再用一个叫 MOPD 的多教师在线策略蒸馏技术，把这些专家的能力合并到一个统一的大模型中。

![MiniMax-M4 后训练与 RL 规模化概览](https://wechat2rss.bestblogs.dev/img-proxy/?k=e404d86f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCbEr4ia4fYIIDxmwBkLoeRI1VMssnuCjz7szV4ENGube5kd9IN6TtGygdox3bO3FG9NG3z6lz5plo8CTPQv7WRFMcuCdicpXyFo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

MiniMax-M4 后训练与 RL 规模化概览

这种规模化、高效的 RL 支持，意味着在生物、金融、芯片设计、具身智能这些急需先进生产力重构的行业里，大家**有了能真正定制化的大基数模型**。

![28 个领域专用专家的组合，覆盖编码、终端与 Agent、计算机操作、设计、科学、网络安全、金融等 7+ 领域](https://wechat2rss.bestblogs.dev/img-proxy/?k=de5a28fb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCMF7Owuzowe3XAZ6eYAmaG9HUjQV3BY84WtoA5Dwux3csgCfxg22BQY6KMqyXjHP5Vlpe6yexia0NTfIGAyCibRRYxqH6Acicwicg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

28 个领域专用专家的组合，覆盖编码、终端与 Agent、计算机操作、设计、科学、网络安全、金融等 7+ 领域

不仅智能高，而且成本可控、速度快，能让更多人真正用起来，解决实际面临的海量复杂问题。

RL 规模拉到这个量级，靠人堆就跟不上了——数据要造、Infra 要调、训练要盯

## 04 国模的RSI时刻

MiniMax 的解法是，让模型自己下场。

M4 的预训练和中训练在 50 天前就搞定了。那这 50 天他们在干嘛？他们让 M4 的早期版本直接下场，去造强化学习数据、去优化底层基建（Infra）、去辅助下一代模型训练。

用来让模型自己卷自己、推动自身迭代的算力，已经占了他们研发总算力的 15%！

这个比例不低。

就在前几天，Anthropic 的 CEO Dario Amodei 发了条推文，直言RSI技术过于强大，说为了安全，他们必须放慢前沿的步伐。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=78d28cc2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDUicWmibCePB4kEPQ1gYantjGl3aTKUry14ZpZPfTe5qAMBQXjrO1HKictgFgxSictY5n43IvrRfYD8tXV9SFI5Xda7BJOA9Z78Kg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在 MiniMax 这里，RSI 已经成了实打实的生产力。

效果也看得见。在衡量后训练能力的 Posttrain Bench v1.2 上，M4 直接拿了 38.2 分，逼近了海外前沿模型。模型能力的提升，直接转化成了下一代模型的研发生产力，有了正循环。

![M4在六项基准上的对比结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7942bf8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAExrCa3J659bYItCumSzAEZibR244CVGic5TpUjHBwPv7MPhIDtXfUJmHdslX4bLzILAMCgUfXCzpnNMVEoNBn4MdMtze36BxNI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

M4在六项基准上的对比结果

有了这些技术持续的深耕打磨，咱们再看它达到世界前沿模型的水平，就能理解了。

![MiniMax-M4 后训练与 RL 规模化概览](https://wechat2rss.bestblogs.dev/img-proxy/?k=aecfe88e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDkxzrYGWKrYhTmRO9IjdZiafzdDLGEAvia8wibYcN5s98a4A6ibYff6YeOb95o9r3nPWrsibxiaiauoLnV0VNhgk1r305JwyKWnqMBjg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

MiniMax-M4 后训练与 RL 规模化概览

随着 RL 算力的不断投入，M4 的综合能力指数持续提升，尚未出现明显饱和。

这意味着它的潜能还没被完全释放，下一代模型咱们可以一起期待下。

## 最后

回头看，这套打法，想的着是很细致，先让算力变多，再让算力变便宜，然后用这份便宜的算力去换能力——三件事做完，让模型参与自己的研发。

往长远看，MiniMax-M4 的这套打法，给行业提供了一个在算力受限下持续做大模型的解题思路。

基于国产芯片的深度适配与自主创新，我们正在降低对高端进口芯片的依赖。现有的算力储备，不仅能更好地支持现有的模型应用，也为下一代更庞大模型的研发留足了弹药。

这不仅是一家公司的胜利，更是一个明确的信号：**海外对中国 AI 前沿发展的遏制，不会阻碍中国 AI 的继续发展。**

算力限制也好，技术封锁也罢，当底层的逻辑被逼着走向极致的自主创新时，中国模型和世界前沿模型的能力差距，会越来越小。

MiniMax-M4 是一个开始。

```
https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf
```

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ea4c5539&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514206%26idx%3D1%26sn%3D55d9a75ff3f4753ed9ff5bf06f5fa0f8)
