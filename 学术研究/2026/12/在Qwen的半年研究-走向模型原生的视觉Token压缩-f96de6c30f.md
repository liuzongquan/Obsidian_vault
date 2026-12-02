---
title: "在Qwen的半年研究:走向模型原生的视觉Token压缩"
source: "大模型智能"
category: "学术研究"
score: 80
published: "2026-12-03T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557888&idx=1&sn=107a5560de487eb4db11ac4fc867181a"
tags: ["VisionWeave", "视觉Token压缩", "Qwen"]
---

# 在Qwen的半年研究:走向模型原生的视觉Token压缩

Qwen实习生提出VisionWeave，将视觉token压缩做成MLLM原生能力并已挂arXiv。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557888&idx=1&sn=107a5560de487eb4db11ac4fc867181a)

## 内容

大模型智能 2026-12-03 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a412179&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTxCicRCthbG5pP723Kp3iaGSytFOUZhP48CEV9iaemkAVG3YibvicicTOlDAN2RB7ic1pYjWZicbpvOmJZs41SVcBS0fAM6LMRYAoX4odc%2F0%3Fwx_fmt%3Djpeg)

VisionWeave可以在各个domain下都进行动态的视觉表征粒度编织，从而整体压缩视觉token，甚至同一张图片在不同的分辨率下都会有着动态的压缩比，随着分辨率增高压缩率逐渐提升。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 青稞AI

作者 | FFFY

最近半年在Qwen团队实习，投入了许多精力，尝试做了一个模型原生的视觉 token 压缩架构 VisionWeave，主要是希望把视觉 token 压缩的能力从一个训练后的 trick推进成一种模型原生的能力。目前文章已经挂在 arXiv ，这里也想写一篇博客，宣传一下我们的工作，同时记录一下论文之外的经历，包括：怎么进到Qwen团队实习，大概研究的想法，以及最终的一个产出。

欢迎大家在评论区交流！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e0f1951&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex6I43gZD4pLYjic46n9T6T9GKSWDGq3FJfVIfYrWN54pdevj7OrnicOcScgD8urHbXCSkwC3nmsODcPINO5ftqDa6U7EU2sSBCD0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D1)

```
论文：VisionWeave: Weaving Elastic Visual Representations as a Native Capability of MLLMs  
链接：https://arxiv.org/abs/2610.07987  
推理代码：https://github.com/FFY0/VisionWeave
```

***01***

**为什么到Qwen团队做原生的视觉Token压缩**

去年年末的时候，手里已经积累了一些相关的Sparse Attn和KV Cache压缩的工作，想来工业界看一看，学校的老师也比较支持，就开始接触各家基模的长文本算法和Infra团队。当时的很多团队，比如HY，Longcat和Seed都还是很关注Sparse Attn和Cache压缩相关领域的，整体聊下来都很愉快。

尤其是Deepseek V3.2 的DSA/NSA展示了可以通过learnable的方式把sparse attention 从之前训练后的 trick推进成模型pretrain的原生能力。

接下来就有很多事情可以做，比如用量化或者pool降低一下indexer的开销，或者cross-layer的indexer/cache share，但会感觉这些大多是确定性的事情，很容易在毕业前把这些topic做的差不多。

同时也和许多面试官聊过在Sparse Attn的基础上进一步做cache压缩，我的想法是部分Cache压缩的方法是可以落地的，Infra侧偏工程，算法侧也可以通过在训练后做一点微调来拔高上限。

但当时的判断还是很难把KV Cache压缩，尤其是selective的压缩推到Pretrain阶段成为一种模型原生能力，不管是预训练的结合还是Infra的co-design都是比较大的障碍。

（Note: 后面Deepseek V4 虽然是通过一种uniform压缩的方式实现了pretrain原生KV Cache压缩，但这种完成度还是很让人震撼的，现在看起来进一步继续做learnable selective Cache压缩也很promising了）

本来是打算在上述的一些机会中确定一个实习去向，但在做决定前关注到了视觉压缩领域，感觉是个很好的方向，当时判断的理由主要是:

**1: Under-explored 的领域**：现有的视觉 token 压缩方法有非常大的缺陷，后续会提到有很多需要解决的问题。

**2: Topic足够重要**：模型智能提升后，走向更广阔的应用，比如是视觉相关的Agent和与物理世界交互，比如音视频生成剪辑、3D生成、GUI Agent，实时交互，AI硬件，具身大脑....

正好我在小红书上刷到了 Qwen Omni 主管的帖子，把握机会搜索了一下主页，直接莽了一封邮件，没想到很快就有了回应。和主管打了一个很长的电话交流了一下，感觉是一个不错的机会，团队氛围很好人也很nice，莽了一把直接从长上下文转来做视觉Token压缩。

来了之后，不管是主管，Mentor还是团队各位老师都非常support，一起完成了PhD期间最满意的一个工作 *VisionWeave: Weaving Elastic Visual Representations as a Native Capability of MLLMs。*

这里想插入一个半年来的感受。在今年年初的时候，大家对于视觉Token压缩普遍还是有顾虑的，比如说一些掉点的问题，都希望保住峰值的性能，最好所有bench上都不要掉。但感觉过了大半年后，这个问题仍然很重要，但貌似没有原来那么大了。

一方面因为最新一些模型的 model card，已经比较少报告各种视觉理解Bench上的单项指标了，更多的是端到端的Agentic 能力。

另一个方面，模型本身的成本和时延在Agentic场景中变得非常重要，比如AA的那个performance v.s. cost的那个帕累托前沿会是一个非常重要的指标。

所以对视觉 token 压缩来说，这其实是一个很大的机会：大家对它的容忍度相应提高了一点，而它能带来的价值也被更加重视。

***02***

**走向的模型原生的视觉Token压缩应该是什么样子的？**

其实视觉Token压缩的论文已经多到读不过来了，但大部分和训练一个基础模型的关注点还是有很大的区别。通常论文的叙事可能是：一个方法在一组 benchmark 上压缩了x %准确率损失y%，但其实大部分方法往往由于以下的原因很难实际落地。

**1. 最核心是鲁棒性**。比如说论文需要的是在一组特定领域bench上有拿得出手的数字。但从训练一个基础模型的角度来说更在意的是鲁棒性，因为模型服务的需求是多样的，比如你测完 RealWorldQA，还有OCR，文档QA，图表QA，数学推理，Grounding，幻觉，视频OCR，长视频各个领域都要测。测完之后还要看同一个数据集在不同的分辨率，帧率下的表现，确保能够泛化到各种用户输入的setting下。

**2. Token压缩的动态性也应当被考量。** 比如不同的视觉输入包含的信息密度不同，则其对压缩的损失就有很大的区别，那么这里就需要走向sample-wise的动态压缩比，而非需要手动设置的固定压缩比。

另一个需要注意的点是，动态性的源头应当仅仅基于视觉输入信息本身，而不依赖特定的问题。现有的一些方法虽然会利用特定的问题（Question-aware）来压缩视觉token，但从基础模型能力的角度来看，我会认为这二者应当在不同的层级上实现。

具体来说，我们会把这两种动态性拆到两个层级上：与问题无关的动态性（question-independent）放在原生架构层，与问题相关的动态性（question-dependent）放在 agentic 层。我们在设计模型原生的视觉Token压缩刻意只根据视觉区域的信息密度来进行动态压缩，而不依赖对应的问题。

原因也很直接：作为一个基模，同一份视觉输入后面会接各种各样的问题，压缩完的表征是要能被这些问题复用的。如果在架构层就按当前的问题去压，一来每次换问题都要重新编码，复用就无从谈起；二来更危险的是，它可能把其他问题、或者后续推理步骤需要的细节提前丢掉了。

但问题相关的动态性并不是不重要，只是它更适合放在 agentic 层来做。在 agentic 层，模型始终保留着对原始视觉输入的访问，可以随着新的子问题出现，迭代地调整观察的粒度：这一段没看清，就调更高帧率再看一遍；这个区域有细节，就放大重新取一遍。

比如 Qwen3.8-Omni-Flash 一个核心Agentic特性就是自主地根据用户的问题选择视频的帧率或者图片的分辨率，Gemini 的 agentic video understanding[1] 也是类似的方法。所以这两者其实是互补的：视觉Token压缩技术在下面提供一个高效、鲁棒的原生动态压缩架构，agentic control 在上面叠加问题相关的自适应。

**3. 推理Infra亲和性也是需要考虑的因素。** 比如有些方法可能会在LLM 层间去用不同的比例删掉一些token，考虑到页表管理，chunked prefill，包括可能在PP下的负载均衡，这些都会限制这些方法在实际推理引擎中落地。

**4. 是否有预训练起来的潜力。** 一种可以被scale的视觉Token压缩架构应当可以加速预训练，同时其本身的性能表现也能够被预训练海量数据和算力受益。我们在之前的压缩工作的时候也会发现，两个原本相同性能的模型在经历压缩后性能会有很大的差异，核心的原因是有些模型内的表征天然就更适合压缩。

那么一种高效的压缩方案，如果能融合到预训练中，使得模型表征更容易被压缩，这样可以提高整体模型在压缩落地后的表现。这种类似的思想其实在量化的领域应该是被广泛的使用，比如DeepseekV4好像在后训练中就开了QAT。当然大量的训练数据也会增强压缩本身的鲁棒性，开句玩笑可能就是 *只要我的数据cover 了所有domain，就永远不会ood*。

我会觉得上述的条件，1-3点是必须的，因为三者缺一都会导致模型原生的视觉Token压缩方案无法落地，而第四点应当是需要努力的目标。

***03***

**VisionWeave：自适应编织弹性视觉表征走向模型原生视觉Token压缩**

现有的大多数视觉Token压缩方案，大部分是用贪心策略去做，通过方法上的改进，它们或许可以一点一点地增强鲁棒性。但如果你真正想要达到一种基模程度的鲁棒性，我们的想法是：模型应当自主组合不同粒度的视觉表征，从而学会节省视觉Token开销，这必须成为一种原生模型能力，就像 NSA 那样作为原生架构的一部分，是经过大量训练长出来的能力：只要训练的数据够多、覆盖的场景够全，模型最后就会很自然地学会"哪里该保留细节、哪里可以压缩"，鲁棒性的问题也会随之缓解。

其实之前的ViCO这个工作也比较早提出了混合不同粒度表征的想法，但它是一个tile-based混合。ViCO把图片切成几个固定大小的图片块，给每个块自适应地分配 token量。但 tile 最大的问题就是适配的粒度太粗了，甚至为了适配 tile 的切分，要把图片先放大之后再去压，压完之后，token 数可能比原来放大前还要多。

下面这个图是一个可视化对比：ViCO 只能在 tile 这个粒度上做取舍，要么整块保留、要么整块压缩；而 VisionWeave 在更细的 block 粒度上分配，有信息的文字行保留细粒度，空白压成粗粒度，两种粒度在同一张图上交错共存。

![ViCO 的 tile 级选择与 VisionWeave 的 block 级选择对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=58ca0fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex46cuicp4H6TDB5INhYbiaw9uOUaJNLMiamv7CXaXc4WYVYnkYIjc2h2b4XwW9fBnibLt1BnVWypicJGLOicaBoUAhscRV1jibakOnors%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D2)

ViCO 的 tile 级选择与 VisionWeave 的 block 级选择对比

训练整体采用自蒸馏，我们在Qwen-3.5-4B上完成了实验，并花费了30K A100 GPU小时扩展到了Qwen-3.8-27B。具体的方法可以直接去看我们的论文，这里就不过多赘述了。

下面有更多的一些有趣的可视化示例，**VisionWeave 可以在各个domain下都进行动态的视觉表征粒度编织，从而整体压缩视觉token，甚至同一张图片在不同的分辨率下都会有着动态的压缩比，随着分辨率增高压缩率逐渐提升。**

![VisionWeave 在自然场景、文字、驾驶场景和图表上自适应地混用粗细两种粒度](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b97d90f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex7wS7xFbjDsJqQ0Ricy6J7EhxjonFqb1WfZVEhwzIjiaiatRJ7DnMYiaclX7lwH4n8VdgBcOmiajJr6U3icguWPicaLdRKnBR4RY78C4w%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

VisionWeave 在自然场景、文字、驾驶场景和图表上自适应地混用粗细两种粒度

训练后的效果是比较不错的，在 Qwen3.8-27B 上，VisionWeave 平均节省 43.0% 的视觉 token，同时保留 98.9% 的原生性能，作为对比，固定 50% 压缩预算的 token pruning 基线，只能保留 88% 左右的性能。这里也要说一下，我们采用的训练数据全部是相对比较老的开源数据，数据质量不是很高，还是期望更充分的训练和更高质量的数据能够追平原来的性能。

![自适应的 token 节省与接近原生的任务质量](https://wechat2rss.bestblogs.dev/img-proxy/?k=72f1e750&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FkqA90yjYex6rtuaBqUECCPF8CG0bSaZicD27xLDOaOrZIbnrK1r1IsuosUeYib8worWFwY3pNxjpSa9D1UCEZmp1I1C5SXbw4VD4vEHlsk0tk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

自适应的 token 节省与接近原生的任务质量

这里可以回头来看 我们之前提到的三个核心性质。

第一，**它是足够鲁棒的**：我们在文章中测试了真实世界QA，文档QA，图表QA，Grounding，幻觉，视频OCR，General视频和长视频理解，都保持了很好的性能，而之前的方法在特定领域下崩的很明显。我们在文章中也测试了这些bench在不同分辨率和帧率下的性能，Visionweave都保持的非常好。

第二，**它能够动态调节压缩度**：大量用户的各种输入进来之后，完全依赖于输入本身的视觉信息密度，可以自主指定一个甜点区，在尽可能保持质量的前提下，最大可能地提升效率，对真实的 serving 场景来说，这非常有意义。

第三，**它对推理的Infra友好**：因为压缩本质上只是不同粒度表征的动态组合，所以前面提到的页表管理、chunked prefill、CUDA graph 这些机制全都原样可用。我们在 SGLang 上实测了 Qwen3.8-27B 的长视频 serving，结果如下，吞吐 2.3 倍，首 token 和逐 token 延迟都有比较大的改善：

| Qwen3.8-27B | Native | VisionWeave | 变化 |
| --- | --- | --- | --- |
| 吞吐（req/min）↑ | 0.90 | 2.07 | 2.30× |
| 平均 TTFT（s）↓ | 169.90 | 77.54 | ↓54.4% |
| 平均 TPOT（ms）↓ | 355.64 | 140.29 | ↓60.6% |

**最后一点是预训练的潜力**，在训练中我们发现在Qwen-3.8-27B随着训练数据量的增加loss在不断下降，同时下游任务也有着相应的提升，文章里放了相应的训练动态可以去参考一下。

并且其实如果单独来看第三个阶段，把自蒸馏的loss换成CE，就会变成一个类似pretrain/sft的训练过程，同时我们会期望这种视觉token压缩方案本身在训练Infra优化的配合下带来显著的训练提速。

当然把一种方案直接在预训练scale起来仍然是一件比较困难的事情，需要更加详细的验证以及极大的工程努力。我们也在积极探索尝试，我还是很相信这个事情本身的投入产出比是值得纳入到预训练中的，后续有一些可以公布的节点会再来分享hhhh

***04***

**自己的一点想法**

虽然今年多模态秋招被梁圣狠狠做空了一把，但我相信模型原生的视觉token压缩这件事是有长期潜力的，让模型原生地学会"按视觉信息内容分配计算"，应当会成为未来多模态基模的一个基础能力。

一方面这对于原生多模态预训练效率本身是很重要的一个事情，同时下游的 agentic artifacts，GUI，具身大脑，实时交互都是当下最火热的方向，全部都离不开一个高效视觉理解的基础模型。

VisionWeave 是我们在这个方向上迈出的一步。目前因为内部政策的原因，模型权重还没有开源；但据我所知已经有研究者在我们文章挂出来很短的时间内，非常快速地完成了在4B规模上的复现，正在推进27B的复现。希望未来可以把相关复现权重开源推出来，也欢迎大家来复现我们的方案，如果遇到什么问题可以联系我。

#### 引用链接

`[1]` agentic video understanding: *[<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini/)>*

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=806ff479&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557888%26idx%3D1%26sn%3D107a5560de487eb4db11ac4fc867181a)
