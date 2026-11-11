---
title: "特想聊下美团的模型水平和逻辑。"
source: "AI产品阿颖"
category: "人工智能"
score: 76
published: "2026-11-11T15:19:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247588455&idx=1&sn=f8c6c0a7624e702e5205be6c7e9ab1cd"
tags: ["LongCat-2.5", "美团", "国产芯片"]
---

# 特想聊下美团的模型水平和逻辑。

KOL分析美团LongCat-2.5模型进展，称其开放权重、逼近上代头部模型且用国产芯片训练。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247588455&idx=1&sn=f8c6c0a7624e702e5205be6c7e9ab1cd)

## 内容

原创 阿颖 2026-11-11 15:19 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aff83ef8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiagroyM7YaBmoMJw99h5OetfceicM6mKrglicI0NaldYIRfsNeibcCE7VnlhIUWSDdQGqcmZfTbLuzN7KdmgMBS0ibDcRJ4qq91T2ichmib9UCiaKCE%2F0%3Fwx_fmt%3Djpeg)

可能很多人都没注意到，月初，美团发布了新的 LLM 模型 LongCat-2.5，然后这周又正式开放权重。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07114dee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBkH9sCCP33WgjYrZGGLkOIrBSk30Zyfw3I3c9iatnkIP4gVEDXfP2uasZXI8a3tnRFKTMvNYpSt69gibgliaA7GzLb9bmpNOkPica0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

昨天晚上，和同学聚会。有个哥们在美团外卖的业务当程序员。**他说，美团的这个模型，真的是在没人注意的角落里，慢慢追了上来。**

虽然整体能力距离全球最头部的几个模型还有差距，但已经相当不错了。

我看了一下官方的 Benchmark，他们拿 OpenAI 和 Anthropic 的上一代模型，比如 GPT-5.6 Sol、Claude Opus 5 做对比，LongCat-2.5 已经能够接近这些模型的水平，部分指标甚至还要高一些。

当然肯定不是说这个模型已经能够到达 5.6 Sol 这样的水准，国产模型的爬坡还是需要一段时间。尤其是 LongCat 训练全部用的是国产芯片.......

其实最打动我的不是和其他模型对比。大家看看下面这个截图，深绿色是 LongCat-2.0，浅绿色是 LongCat-2.5。**可以明显看到，短短一代模型，进步非常明显。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=358fe826&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBnN2BicSMHB2KClGCmKmhgVNIFBicqcdLLcCkFloZRJ6Xuia2RZHhiaHic9FibB4jQgauFs0sJnSWIs2RJ6TL0iaMSzkj9uVn08z0NjJc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

确实，美团慢慢追上来。加速度还可以。

姚顺雨之前说过，今天做大模型从某种程度来说比较 Trivial 的事情，没什么秘密。**本质就是把基础设施、数据和评测做好。**至于算法，反倒相对简单。

美团模型的进步，我觉得也很好说明了这一点。

另外，最近经常刷到一些自媒体吐槽，说国外就两三家公司做大模型，为什么国内这么多公司都在做？

**这个问题本身就问错了。**

******#01******

**为什么美团要自研模型？**

因为我们生活在国内，所以国内哪家公司发布了新模型，很容易就会注意到。但国外很多模型公司的进展，大家可能根本不知道。

除了 OpenAI、Anthropic、Grok 和谷歌，亚马逊、微软、IBM、英伟达、Meta 等等公司，也都在研发自己的模型。

我查了一下斯坦福大学今年发布的 AI Index 报告。**2025 年，美国发布了 59 个 AI 模型，中国是 35 个。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7296383a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBlibNtn4qSgwazG51FUrjUbSYgcHRj0e9iauf3q9XcFLMmV7QaCpiasfiabdoL4iakbPNJ3Y024GicfAFWBlBDHpCLDV1nibgodicV9nn4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**这个统计范围比我们平时讲的通用大语言模型更广，但至少能说明，美国做模型的公司和团队远比很多人想象的多。**

回到美团，为什么要自己做模型？为什么不直接用别人的 API，或者基于 DeepSeek、Qwen 这些开源模型做微调？这样不是可以省下大量的研发投入吗？

这个问题，我上半年也想过。

**王兴在今年 3 月的财报电话会上，解释过美团为什么坚持自研 LongCat。**

美团从 2023 年初就开始大规模投入算力和人才，做自己的基础模型。

美团为什么要花这么多钱做模型？

其实很简单，美团手里有大量真实业务数据，要想充分利用这些数据，让 AI 更好地理解现实世界，就得掌握自研模型的能力。

**如果我们认为未来每一家大型互联网公司，都可能逐步变成一家 Agent 公司，那么模型很可能就是 Agent 最重要的核心壁垒之一。**

对于美团这个量级的公司来说，当然有动力在模型层面投入。

**否则，未来 AI Agent 真正成为用户使用本地生活服务的重要入口，底层模型的能力、成本和升级节奏，都会直接影响美团的产品竞争力。**

我觉得这个逻辑没毛病。

从美团的路径来看，美团做基础模型，核心还是为了跟上整个 AI 的发展趋势，更好地服务自己的业务。如果模型能力足够强，未来也可以进一步服务外部客户。

而且，美团的业务本身就有大量适合 Agent 的场景。**特别是这一轮 Personal Agent 的发展，我觉得美团其实很有机会。**毕竟，它连接着大量真实的商家、商品和服务。

******#02******

**LongCat-2.5 的情况**

照例，我还是想说一下 LongCat-2.5 这个模型的基本面。

**1）总参数 1.6T，MoE 架构**

2）原生多模态

3）1M 上下文

4）主要方向是 Coding、长程 Agent、Visual Coding

5）训练+推理全国产

LongCat-2.5 和此前发布的 LongCat-2.0，参数规模完全一样，都是 1.6T 总参数、48B 激活参数。

**这次的新版本，美团主要在中训练、后训练，以及原生多模态上花了不少功夫。**

先说原生多模态。

**之前的 LongCat-2.0 是纯文本模型，这次 2.5 加入了原生视觉理解能力。**

不过，美团其实早就在研究多模态了。今年 4 月，他们发布过 LongCat-Next，尝试用统一的方式处理文字、图像和音频。

这里稍微解释一下。

现在很多模型，比如 Kimi、Qwen，都具备原生多模态能力。但具体的实现方法不太一样。

**像 Kimi K3，采用的是视觉编码器，先从图片中提取特征，再交给语言模型进行处理，同时在训练过程中学习视觉和语言之间的关系。**

美团则选择了另外一条路线，把图片转换成多层级的离散 Token，让语言模型能够像处理文字一样处理视觉信息。

你可以简单理解为，给图片也做了一套分词系统，而且通过多层级的编码，尽量保留图片的语义和细节。

**它有个挺实用的好处，就是可以提前把图片处理成 Token，缓存起来。**这样在训练的时候，就不用反复运行视觉编码器，能够节省计算开销，也方便处理大规模的图文混合数据。

另外一个重点，就是 Agent 的强化学习。这部分其实和头部模型公司的思路差不多。

美团会从 GitHub 上收集真实的 PR、Issue，以及内部的代码开发任务，再利用 Agent 自动构建训练环境和测试用例，让模型在这些环境里反复练习。

**包括 Agent 执行任务时的失败记录，也会被整理成可以重新执行、验证结果的训练任务，用来提升模型比较薄弱的能力。**

说实话，这套方法也已经是共识了。现在大家基本都知道，想提升模型的 Coding 和 Agent 能力，就得有大量真实的任务，以及能够准确判断任务有没有完成的测试环境。

**尤其是长程 Agent 的训练，模型可能需要反复阅读代码、修改文件、调用工具，有些任务执行很长时间也未必能成功。**

这对训练数据、环境和算力的要求都非常高。

所以，美团还优化了异步强化学习。**简单理解，就是不用等所有任务都执行完，已经完成的可以先用于训练，没完成的先保存下来，下次接着执行，减少训练过程中的等待时间。**

当然，还有国产算力。

就这一点，我觉得美团还是挺有魄力的。

当然从美团的角度来看，这肯定不是什么情怀。**美团选择国产算力，主要还是考虑长期的成本，以及对底层基础设施的掌控。**

不过，这条路确实没那么容易。

因为现在很多大模型的训练和推理技术，都是围绕英伟达 GPU 发展起来的。换成国产芯片，很多东西都得重新优化。

比如显存怎么分配，多张卡之间怎么传输数据，怎么让芯片尽可能高效地运行。模型规模越大，这些问题就越麻烦。

所以，美团这次的技术博客，花了相当大的篇幅讲这些工程优化。

举个例子，他们做了 W4A4 量化，把模型的专家权重和激活值都压缩到 4 bit。

简单理解，就是让模型在计算和传输过程中，尽量少占用资源，同时还得保证精度不出现明显下降。

按照官方公布的测试结果，相比 W8A8，Prefill 和 Decode 的吞吐量都提升了 43% 左右。也就是说，在相同的测试条件下，单位时间内可以处理更多 Token。

这些工作还是挺有价值的。

******#03******

**实测 Case**

**前面把模型的整体情况给大家过了一遍，接下来再 Share 一些我们团队做的 Case。**

网上关于 LongCat-2.5 的评价还挺多。从我们自己的测试来看，它和全球最头部的几个模型相比，肯定还有差距，有些任务上的差距甚至挺明显。

**但如果从可用性的角度来看，我觉得 2.5 应该是个挺重要的分水岭。**

因为 LongCat-2.0 刚发布的时候，我也测过。当时的体验，怎么说呢，确实普通。但到了 2.5，我明显感觉到，它已经逐步跨过了可用的门槛。

这也是为什么，我愿意花这么多时间写这篇文章。

**我们团队拿它跑了一些真实的后端开发任务。**不过，考虑到要给大家直观地展示模型的长程任务能力、视觉理解和审美水平，还是前端的 Case 更合适一些。

所以，我照例找了几个之前测试其他模型时用过的中高难度 Case，让 LongCat-2.5 也跑一遍，大家看下它的水准。

第一个，我用 LongCat 做了一个汾酒瓶各种包装的 3D 展示页。我喂给了它一张网上找的出口日本版汾酒的照片，让它做成一个可以交互改变汾酒瓶的效果。

除了切换镜头角度，还能调整瓶身的样式，还有一些细节等等。大家先看最后的效果。

一开始做的时候，LongCat 先从原图片里裁出瓶标和瓶颈的蓝白纹样。对瓶标做了透视校正和去底，再贴到用 Three.js 做出来的瓶身上。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8973972&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBnGkuptia5vSc1s30XkiaQlrqJKiaqG5I6RKTGhkAkDfo0XUKLkeh7Xr6LCgicMhwnmdDibH1VbiaQ9Ek3E8FUCq2vZNNs7rELN6jWqw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

等到第一版跑出来的时候，我看了下效果，瓶身偏瘦，瓶标又有点宽。然后，还有个更明显的问题。印花的图案位置搞反了。我就让 LongCat 接着调。

**它检查了图案在瓶身上的位置，发现左右的映射写反了。**改完以后，它又分别检查了左侧、右侧、两侧和环绕四种摆法。

还有一个细节，印花和瓶标有时会叠在一起，它就调整了绘制顺序，让汾酒的标识留在上面。瓶身比例和瓶标大小也在这几轮里一起调了。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=af96b926&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBmvkFlpiaic5r0W01glMialRYictUf2BlgNr1GtssZAvnwCvUjQz2LRsjXUfzBKIibUeUEdibFhong2IsENZ0uFicF2fCsiaJ7KNxBXhwA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个 Case 交互效果最难的一点是，酒瓶的造型要跟着滑条随时变化。我在这块费了不少时间。

比如，瓶身宽窄、肩部高低单独拖动滑条调整时，画面里的酒瓶要跟着变化。还有直筒型换成葫芦瓶，瓶身的曲线变了，原来的瓶标也要贴合新的轮廓。

LongCat 在这里做了一个处理。**连续拖动滑杆时，它每帧最多重建一次瓶身，避免滑条一动就反复重新计算。**印花也可以调大小。这样就能一边改瓶型，一边看图案的效果。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=76e9db54&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkfCI65M2VhGHNoibdYd5Pd10icheCCEibZzfQuZu3PH0EeiaDSIDLDtnibs9W4EiatJAfgmzRgaHiamiap9xckJiaru24kehtYBIorXKMA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

接着，我让 LongCat 做了一场 3D 像素风的羽毛球比赛。开场时裁判走到球网旁就位，两名选手从场边走进各自的半场，然后开始比赛。

右侧能切换场馆风格、镜头，还能查看比赛数据。

刚开始做成了一个像大型的室内球馆。我想让它更像一座摆在桌上的微缩球场，就让 LongCat 保留底座、看台、裁判椅和灯柱，拆掉四周的墙，改成露天场馆。

镜头从球场一角斜着能看到四条边线、球网和两名选手。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=962ccbfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBlqUjYIqMt7fQoNe0owmLwrdS6jqYzV6pibUVN8lxznRvqSQJibRz0MCECu9MfuYZwTM9iaHrrGTzV5kHDjJAzcPsyaQvZ0fc372k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个 Case 费工夫的是双人对打。**球飞过来了，选手开始挥拍，但人还没移动到能接住球的位置，或者是打上两下，然后一回合就结束了，没有观赏性。**

我就让 LongCat 继续优化。

它是这么处理的，通过让选手在挥拍途中朝预计的落点探一步，让球拍在触球的那一刻能接上球。比赛中也加入了选手会后撤打高远球，也会上网挑球，碰到机会还会起跳扣杀。

它同时调整了镜头。场边机位抬高一点，裁判椅就不会挡住选手。**切到近景，镜头从持拍手那一侧拍，脚步、手和球拍能同时入画。**

上一分打完还可以回看，回放中能切近景、用半速看等等。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=01e1dcf8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBmOjbUvubYsAetgGAtGF1qRzrq6Ip2ibecHMZ1oVnb1pKdwRhM3VBwwPKMwMRqJFWfqJQC2ONibnbt9ibkNDtAIV0gO4WPic63X6ib8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最后就是对所有模型都会出现的一个老问题的修改了，就是人物之间的相对比例不正常，大的大，小的小。

**LongCat 用网的高度当做参考，让选手、裁判和观众用同一套成人比例，还对转肩引拍、起跳、落地和跨步救球的姿态进行了重做。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c68587a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlF8bFEeTcYBfXLXyFYzicYUa4pNkyx9K3iaoAtNoZic49ryRkUN0y5vekeDAVEVv1KcibOXNYeg6iaoGX8m8Aj7n90bDiav9JZzHZc8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

继续，我用 LongCat 改了一下我们 AI Maker Summit 大会的后台概览页的效果。主要优化了一下经营趋势的柱状图、折线图。

图表的交互我给了参考视频。LongCat 从里面拆出了几个细节。比如鼠标移到某一天，当天的柱子会亮起来，其他柱子变淡，同时浮层显示日期和数值。

还有折线下方的渐变填充，以及柱状图的峰值高亮。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=798bff76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkWnLGibOxnXBspo6bIZFvEOlknRJWNyvu5q4gsEzibNxRp2MJGC6ib4ibh1hIqicnhLSKg8pYicGb3Iels6BNmp7shcrOndx8cLekHs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

******#04******

**写在最后**

**我想了一下，目前做大模型的公司，大概可以分成三类：**

1）像 Kimi、智谱、MiniMax 这样的 AI 创业公司。

2）阿里云、火山、腾讯这样，本身就有云计算和算力基础的大厂。

3）美团、小米这一类，本身有大量应用场景的互联网和硬件公司。

**从今年的情况来看，互联网应用公司也跟上来了。**

所以未来整个模型市场到底会怎么分化，我现在也不敢下结论。

也许通用大模型最后真的只剩两三家头部公司，那其他公司的模型怎么办？会不会更多转向自己的业务场景，做更贴近内部需求的模型？现在还不好说。

**但第三类公司自己做模型，确实可以原汤化原食。**

因为它本身就有大量真实业务，有用户、有数据。模型训练出来以后，不需要再满世界去找落地场景，直接就可以塞回自己的业务里不断迭代。

对美团这个模型，我总体的看法是，大家可以再多有一点点耐心。**毕竟从训练到推理，整个链路都建立在国产算力上，这件事本身难度就相当大。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8dca937f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBmicnS7CDGD3OU0V9046Gl4Y237LekjNhg3CibHhfSnAC8ib5Dzce4zictvztTTXMahBCq0vTVy8EKlmTqVb49JmmoolKEkia4giamjw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=582f0638&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg5Mjc3MjIyMA%3D%3D%26mid%3D2247588455%26idx%3D1%26sn%3Df8c6c0a7624e702e5205be6c7e9ab1cd)
