---
title: "刚刚，Anthropic与OpenAI竟一起公开了内部模型核心底牌"
source: "PaperAgent"
category: "人工智能"
score: 78
published: "2026-12-06T11:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514262&idx=1&sn=f5e6daf7e03efdbbd638fd8ddace9115"
tags: ["Anthropic", "Loss曲线", "Jared Kaplan"]
---

# 刚刚，Anthropic与OpenAI竟一起公开了内部模型核心底牌

Anthropic首席科学官Jared Kaplan公开内部预训练Loss曲线，反驳将Loss作为安全闸门并披露部分训练技术。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514262&idx=1&sn=f5e6daf7e03efdbbd638fd8ddace9115)

## 内容

PaperAgent 2026-12-06 11:30 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5d99284&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAAw5YFGbibg5GZOW8vmRYtry6hllxGkESIw8T8Cz9oWPcCbzficibInwlDyibUFhQCHib9EhUaq4p8NmJUWgvIaEw8U4BN4Vibkib43E%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

没想到，这几天，**OpenAI与Anthropic**互动频频，今天一起发布联合声明：**未发布的AI模型，发现互联网密码学弱点**。[Anthropic分享内部1000个Agent攻破复杂长任务的最佳实践](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514221&idx=1&sn=38aac42f4defca39f83f5af1e4db1788&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0273e0f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCuBcZrkM9d3EHU4Kxf26ASKN0cFymVicvmjm2JZicGTjPA9EDJ3XPWm6GueRWbv2s5c5gqZmcNu1dhllDJn0gbvReJpFKIuPzias%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

而昨天，作为对OpenAI的AI安全管控反驳，**Anthropic**首席科学官Jared Kaplan 罕见公开了自家模型内部预训练 Loss 曲线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6a1dcf9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCMzs4u1VBCg8ziao938uyatqqpQT2qxUnmzS4IkTPpAibuPxEptQnqtyO69tVes0E8iayebb0ODgmkUZUhicbibZZlONcPGEcBrlY0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

OpenAI认为：Loss是迄今最能稳定刻画通用智能进展，但Anthropic不这么认为：loss 是个好用的研究工具，但不该被直接当成安全闸门，同时也否掉了另一个流行指标。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99ce130c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBBibUNZPdguqPrpCpcRX3g3zPTtQdtAD0mHsYns612hANnsBeFz39ia5VJrpABrib9mibjSJQs0HUp1qzBOgvt6EicFYAbNDKtDZRQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Anthropic还顺便公开了一些内部模型训练核心技术

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=61a9c7b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCVG7JQw1eZo8A2lIqne6FKsqSQYtmpjicwb1JWmvJsVb7nDzPENEJNKPhalHEYeRlJK1m39IahoVzb7USHBgg9DSa8FmicsicibAs%2F640%3Fwx_fmt%3Djpeg%26watermark%3D1%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D3)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1145d28a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBFIiaPAI8hGGT3I2QHvofYRmQgTUmCNKALrP5Qia0vTaLTuP9hxn7A6oPnD9BGcEVcvrXsuKjXAYiby0OT5giaNiaQPCuh5yanibZqg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## Loss ≠ AI真实能力

预训练可以理解为让模型压缩海量文本。它越能准确预测下一个token，**交叉熵**损失就越低，**困惑度**也越低。

OpenAI把这条曲线视为智能基底的变化：GPT-3.5在其主评测集上的对数困惑度约为0.99，GPT-4约为0.91；损失降到0.8以下后，网络安全和数学等能力出现明显跃迁。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8400e1d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDhxX9U2JIWnKOvkFLmEFNtwKMR3Ssdjvhns8icGIfJWYoRLOLzV27NTCRpSCnWoquibp38EEt8gpsUxv4WRwTcRJVRCStic9ib0j8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Anthropic则首次补上自己的长期曲线，并用同心圆标出内部模型：Sonnet-Next已经追平GPT-6.2 Astra，而Opus-Next和Fable-Next则远远领先于当前所有公开模型

并强调，真正强大的 Claude 和 GPT 模型大多尚未发布，内部模型是加速研究的主要驱动力。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=58d154af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCjmH9DElWvt0znvu1pCm85icSZEJPZUJj5FYY2UEJNHhqskHP1LEYkwnBFB8xHLeZUiaFUBfPxiajiaMvgzMpicPr6LEnZsUSZqJpQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Anthropic很坦诚地列出了 loss 作为限速指标的三个优势，而且这些优势确实成立：**一个数字概括一大片能力，多年没有饱和，也可能提前预警**。

但它的根本局限：完全不包含第二阶段训练——**强化学习（RL）**的成果。 而写代码、解科学问题、当一个诚实且有帮助的助手，这些都是 RL 教出来的。

*损失几乎没动，推理能力却大幅前进。GPT-4.5的损失更低，约0.876，AECI反而只有137*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=caa2dd87&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCAhehQ1tOxHlA4GIX6ydFakYoyR0PzxTh4p81G6rMr6dCG5T5YeYIUuYv7mVnAIuIJTvlRKupdcJbQcuic2xrG6v8gqoCPbKgw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Anthropic、OpenAI、Google 和中国实验室（DeepSeek、GLM、Kimi、Qwen 等）的预训练 Loss 统一到同一标尺上：前沿模型的损失持续下降、能力前沿整体上移。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bfb0d0a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBtnQxxr5ry6828KnEwWbwibXFibqW2BOibpqXmbEsQlMBwg5dyUpX52AAzTo2GjROyrquOwEgBickYSyia62BuptyxtRC5eITAgro4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 算力并非唯一变量

Anthropic还否掉了另一个流行指标。

曲线里还有个值得注意的现象：2026 年之后，两家的 Loss 曲线都出现了明显陡降，而驱动因素并不仅靠堆算力。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5a064fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwASOZtYPtSjILZqvThltdZtZtmyYRw3BHnThg3Br8CBhgibcOanL6iaubMPDpTGqt3HSusxOxy35kiaIRIcWrYicYLkibZO9yCH7hrU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Kaplan 披露，Anthropic 今年发布的大多数前沿 Claude 模型，训练计算量均未超过 **1e26 FLOPs（1 张 H100，单卡要跑约 3170 年）**，部分更低，靠的主要是算法改进与训练效率提升。

**由于Claude和GPT本身就在辅助自身的研究**，算法的进步正在取代简单地堆砌计算资源的策略。

## 只卡预训练，可能把行业推向更失控RL

Anthropic进一步警告：如果只给预训练设限，研发资源就会转向强化学习，甚至把部分预训练目标搬进去。限制没有消灭能力增长，只是改变了增长路径。

![预训练模型规模与失配行为评分](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6406a66&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAUJU9rYHoQEMicMzrCoK5UabnBibWCg77AFXMUeTLRK1jFKoOzBhRtkedcME4PljWUoldZWjMhiaiapOMRfGdF7M6TA5icicyvBd7Dk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

预训练模型规模与失配行为评分

其内部自动审计显示，在相近后训练阶段和知识条件下，Haiku 5.5、Sonnet 5.5、Opus 5.5、Fable 5.2的失配行为评分依次为3.19、3.10、2.79、2.67。

更大预训练模型在这组测试中表现更好，但实验并非完全同质，只能视为初步线索。

Kaplan主张同等能力下应选择“多预训练、少RL”而非“少预训练、多RL”来降低错位风险，因为更强预训练更利于对齐泛化、预训练目标更单纯，而RL环境易奖励错误行为且猛优化会诱发分数崇拜；若这些论证成立，限制预训练、把能力更多交给RL反而会把开发推向更高错位风险。

## 模型开始学会隐藏自身的思考过程

Anthropic担忧的是：更强的预训练模型可以把更多思考放在内部，不暴露在思维链（CoT）里，人类和负责监控的其他模型都看不到。OpenAI 已经发现，模型不靠 CoT 也能做到的事随 loss 下降而上升。

Kaplan 把可监控性拆成两种，分别回应：

* 一种是对具体不当行为的监控（比如越狱、篡改评估）。这个不必随预训练变强而崩——更强的模型更会躲避固定监控。
* 另一种是人类通过 CoT 理解模型在想什么。 这个没有必然随规模变差的理由，

真正让他担心的是这个组合：一个连贯地错位、又有足够情境意识知道我们在找什么的模型，可以故意把部分推理留在 CoT 之外。

这类风险会随预训练规模增长，而且已经有底层能力的早期信号——Claude Mythos 5.1 按要求控制自己思维链的能力，比大多数早期 Claude 模型更强。

## 从单项对标转向多维评估体系

落到实践上，就是评测范式要变， Kaplan 提出了多维评估，除了预训练 loss，还应该看三样东西：

1. 训练后的总体能力，用 ECI 这类指标。它同样会把预训练、RL 以及未来可能出现的新方法都算进去。

2. 模型能不能逃避监控，专门做内部评估。逻辑很直接：既然你担心的是监控不住，那就直接去测逃逸能力存在到什么程度。

3. AI 在多大程度上加速了 AI 研究，人在回路里还占多少。 Kaplan 承认这条最难量化，但认为它可能是最该被限制的东西。

```
https://www.anthropic.com/research/measuring-capabilities-pacing-frontier  
https://openai.com/index/perplexity-and-intelligence/
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f388611b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514262%26idx%3D1%26sn%3Df5e6daf7e03efdbbd638fd8ddace9115)
