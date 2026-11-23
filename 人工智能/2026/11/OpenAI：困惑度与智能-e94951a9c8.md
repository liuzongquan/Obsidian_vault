---
title: "OpenAI：困惑度与智能"
source: "大模型智能"
category: "人工智能"
score: 84
published: "2026-11-24T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557816&idx=1&sn=7175623ba5958a5548eaacc07a816660"
tags: ["困惑度", "OpenAI", "预训练进展"]
---

# OpenAI：困惑度与智能

公众号翻译 OpenAI 首席科学家文章，主张以困惑度衡量预训练进展并公开内部数据。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557816&idx=1&sn=7175623ba5958a5548eaacc07a816660)

## 内容

大模型智能 2026-11-24 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=890f0474&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTwwia6y3dlUkMhTe9eicR302ZVVNcz3Gq02pvuPNrpPqz84cI2yIKHOLX3tUqFSbNONbBzD3534oeYiasOh4L5BnXgMWgEUL3TltM%2F0%3Fwx_fmt%3Djpeg)

给智能进展找一把共同的尺子

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | AINLP

OpenAI 首席科学家 Jakub Pachocki 今天凌晨发表了《困惑度与智能》，披露从 GPT-3.5 至今的预训练进展，并提出用共同指标协调前沿 AI 的发展步调。模型预测下一个 token 的能力，与那些难以预料的新能力有什么关系？以下是全文翻译。

![OpenAI 模型在固定内部代码快照上的对数困惑度变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=1dedc015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkvyHn2atEcumSHpPGKbGcPfzNxicJzvJn1bbCD4TpQESTC2ocRV0C25QpJGCtibdUor5lz0Z23QsSRprqknia9SQsM92EepASbzU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D0)

OpenAI 模型在固定内部代码快照上的对数困惑度变化

远远看去，现代 AI 的构建方式似乎与过去几十年的软件开发差不多：用一系列不同的技术，针对特定能力进行设计。方法确实多种多样，但它们大多并非从零设计智能，而是在利用一种更简单、也更难解释的过程所产生的智能：用极大规模的数据语料，训练一个压缩器，或者说与之等价的预测器。[1]

我认为，要理解 AI 进步的轨迹，关键在于追踪我们训练更好的压缩器的速度。在这篇文章中，我主张把困惑度（或与之等价的交叉熵损失）确立为一项指标，用来比较不同模型开发者的进展，并为共同的安全标准提供依据。作为第一步，我会更透明地介绍 OpenAI 的预训练进展。

公布内部困惑度测量结果，是我们经过考虑后作出的决定。这会让竞争对手更清楚地看到我们的位置，但相比之下，在整个行业建立共同安全措施更为紧迫。我们希望，这能成为迈向共同科学基础的一步，为未来协调发展步调提供支撑。

可以用一个简化、却能揭示根本的视角来看 AI 开发：先建造一台大型计算机，再用大规模非结构化数据集预训练一个模型，也就是压缩器；随后，在不同场景下，通过提示、微调或强化学习等方法，引出模型潜藏的能力。

算法进步可能模糊不同训练阶段之间的界限，但我们仍然可以区分两件事：创造出一个具有难以预测的涌现能力的 AI——我此前称之为“异类心智”——以及随后有针对性地引出这些能力。

多年来，我们衡量这一关键“智能基底”进展的主要方式，几乎没有变化：持续追踪模型在留出数据集上的困惑度。[2][3] 困惑度衡量的是模型平均而言能多好地预测下一个 token；困惑度越低，预测越准确。文章开头的图，展示了从 GPT-3.5 起，我们的模型在这项指标上的变化。

仅凭这一项指标，就能在很大程度上描述如此广泛的模型能力，令人惊叹。GPT-2 在较早的数据集上刷新了困惑度纪录，[4] 也可以说是第一个能稳定写出连贯段落的模型。下一次重大跨越来自 GPT-3：只需给出几个任务示例，它就能进行上下文学习。

在我们当前主要的评估数据集上，GPT-3.5 的对数困惑度约为 0.99。它已经能够流畅对话，并成为最初版 ChatGPT 的基础。GPT-4 的数值约为 0.91，它擅长有效利用思维链推理，这促使我们随后有针对性地引出这项能力，并由此发展出现代推理模型。如今，损失已经降到 0.8 以下，我们也看到了网络安全、数学等领域出现变革性的能力。

我想再次强调：我们事先根本不清楚，达到这些具体的困惑度阈值之后，就会出现这些能力。从根本上说，它们可以被视作这一项指标取得进展后涌现出的潜在能力。

AI 飞速进步，我们评估下游能力的范围和方式也可能迅速变化。拿今天大多数基准来评估 GPT-2、GPT-3，意义并不大；而当年使用的基准，到 GPT-4 左右就已基本饱和。相比之下，我认为观察预训练的进展，很可能会持续提供有用的信息。

AI 越来越多地参与自身开发，正在改变进步的速度。人们最常讨论的衡量方式，围绕着 AI 如何在开发周期的各个环节辅助和替代人类研究者展开，并把“完全递归自我改进”视作最终的转折点：整个过程完全自动化，不再有人类监督。

为了维持人类控制，我们显然应该避免进入这种状态。除此之外，我认为这种总体框架还漏掉了一个关键问题：AI 参与开发过程中的某一个重要环节——预训练算法研究——就可能带来一次跃迁。

最近，我们在另一个领域见到了前所未有的加速。一年多来，我们一直把数学中的开放问题交给模型，作为评估它们的一种方式。当我们升级到一个对数困惑度约为 0.76 的模型时，它开始产出突破性结果。

我们中许多人曾在数学及相邻领域工作。看到那些思考了很久的问题，一个接一个地被模型解出来，出现在同一条 Slack 讨论串里，那种感觉非常不真实。亲身经历过这些之后，我们有理由进一步推想：深度学习研究中，也可能发生这样突如其来的变化。

这个领域虽然更加依赖实验，但简单洞见被忽略多年的情况，历史上并不少见。因此，最早在 2027 年，我们就可能看到基础性预训练进展如雪崩般涌现。[5] 我也预计，AI 会显著推动对齐和监控的进步，但我认为这些进步的速度，很可能不足以让我们放心释放预训练所能达到的全部加速度。

新的、出人意料的能力，主要通过压缩能力的进步而涌现。因此，无论开发过程自动化到什么程度，一项以困惑度为基础的度量，都可能成为通用智能的共同标尺。根据近期进展外推，当对数困惑度进入约 0.68—0.7 的区间时，我们应该预期还会出现变革性能力。我不知道那会是什么能力，我们今天也可能还没有在测试它们。

与此同时，我们也应该预期，当前占主导地位的对齐审计方式的效力会进一步下降，模型对自身正在接受评估和训练的意识也会进一步增强。我认为，前沿模型开发者应该共同努力，在这类模型首次投入使用之前，建立评估模型、对其安全论证进行红队检验的共同规范，其中也包括共同的透明度标准。

我还提议，根据困惑度及其他测量结果，设定共同的界限：在我们理解和监控 AI 行为的能力达到某个具体里程碑之前——例如开发出思维链监控器的后继方案——开发者承诺不越过这些界限。也就是说，我希望有一项行业标准：依据某项能够在不同实验室间追踪的关键指标，规定开发进程的第一道界限，并明确在越过它之前，我们究竟需要取得什么进展。

我希望，这能为一个共同框架铺路，用来逐步设定后续界限，并协调进一步发展的节奏。

把困惑度作为共同指标，也面临一些挑战：

* **不同实验室之间难以比较。**

   不同开发者采用不同的评估数据集，训练数据的混合比例也不一样。这里公布的是我们一直在追踪的主要数据集上的数值。我相信，只要确立透明度这一共同目标，我们就能找到可跨实验室使用的方法，比较不同基础模型的质量。
* **与具体可用的评估脱节。**

   困惑度并不直接对应某项我们关心的任务。之所以在意它，是因为我们有理由预期，这项指标的进步会带来全新能力的涌现。
* **无法涵盖预训练之外的进展。**

   最明显的例子是思维链推理：它不会降低模型本身达到的困惑度，却能大幅提升能力。
* **下限未知。**

   我们并不认为损失能达到 0，因为那意味着可以完全确定地预测整个数据集。但我们不知道数据的内在熵是多少。越接近它，困惑度指标上呈现的进步就越慢；不过，困惑度上更小的改善，将对应模型智能更大的跃升。

与此同时，困惑度经受住了时间的考验。许多研究团队为优化这一指标投入了大量精力，它也持续带来通用智能的稳定进步。我相信，它可以在规范我们如何讨论 AI 进展方面发挥重要作用，也希望看到整个行业对此提供更多透明度。

## 注释

1. 需要注意，这里的“压缩器”，指的是能够通过预测未见过的数据来实现压缩的系统，而不是 GZIP 文件那样的压缩产物。也就是说，在某个语料上训练出的最佳压缩器，并不一定“记得”该语料的内容。
2. 实际工作中，我们通常追踪的是困惑度的对数，也叫交叉熵损失。
3. 从 GPT-3.5 起，我们使用的主要留出数据集就来自内部代码库。这里报告的数值，针对的是该数据集的一个固定快照。
4. 考虑到 GPT-2 和 GPT-3 所用的训练数据，它们预测代码的能力并不能很好地代表其通用能力。这体现了把困惑度作为共同指标时，数据集选择可能带来的挑战。不过，把它们与现代模型一起放到通用文本上评估，仍应该能提供有用信息。我选择公布内部代码库上的困惑度，是因为我想分享我们今天最依赖的那些数值：我们就是用它们来衡量 OpenAI 的预训练进展。
5. 从 OpenAI 模型的损失曲线中，可以看到 2026 年出现了明显加速。我们主要把它归因于长期研究和算力投入取得的成果，自动化只占较小一部分。不过，对于最新的模型，我们已经看到了 AI 对模型设计作出的实质性贡献。

## 参考链接

原文：<https://openai.com/index/perplexity-and-intelligence/>

香农信源编码定理：<https://en.wikipedia.org/wiki/Shannon%27s_source_coding_theorem>

Dario Amodei《We Must Pace the Frontier》：<https://darioamodei.com/post/we-must-pace-the-frontier>

An Alien Mind：<https://openai.com/index/an-alien-mind/>

思维链可监控性研究：<https://alignment.openai.com/cot-monitorability-model-lifecycle>

Research Acceleration: The Jagged Frontier：<https://openai.com/index/research-acceleration-jagged-frontier/>

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1fc3b534&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FMy1Gumia3SKLeW5YKmZRUj1DicOJWicDUhqMc122V9S8icg9o3WlJxW962Q63Qp26ickjDaDMCCvFZgCc5Gvt1DibBLA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

技术交流群邀请函

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=69ed5d76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FN5gGFPMEm3B6B4eKDcfNt5VFLvBOq8S7oicKicuouHJxltjKNXAiaZs9SYym7mgmx7gkBnKyD2eibkaRJYwoBHwKDw%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b97113d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhMjlYNLvPyRpUl2m3A1sdiawdLBktzcYbRjdeeXvJtOWbehuJxMOEUK9zxqK8c0PkoxZAVxv4B7PicGMo6sC3OcQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e59b7456&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FxicQVVic8TfFvDuZ1oRzgNicaicaRIsA1tE7Csu27FgSnBGgnbZNKdMLVbIwayvdMTA1Is6V3kp0SK7EDGjznOibzeQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=01b283fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FjXQJ6b7CBHrElKOJQFLgmPueLyQHuj0fhBniceibRlmRJm4q6XXHKNiatgoScO8o8bZqQ3cdibLgZQ7mxskx53yYow%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

△长按添加小助手

扫描二维码添加小助手微信

请备注：姓名-学校/公司-研究方向-城市

（如：小夏-浙大-大模型-杭州）

即可申请加入深度学习/机器学习等技术交流群

```
—完—

```
```
为您推荐

《跨语言大模型》最新综述

深度学习领域，你心目中 idea 最惊艳的论文是哪篇？

思考丨到底什么叫算法工程师的落地能力？

Transformer模型有多少种变体？看看这篇全面综述

从SGD到NadaMax，十种优化算法原理及实现

各种注意力机制的PyTorch实现
```

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf71411f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHpgibYGWufsgY4qN3ia41wc4y66JM27UM3DG7ynWr2dr8QNNRv5GuCiaZdQpsvNDu1xtSpJ5oODSDcHg%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp)
```
```

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3795a42c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557816%26idx%3D1%26sn%3D7175623ba5958a5548eaacc07a816660)
