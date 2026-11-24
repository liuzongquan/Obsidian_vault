---
title: "对智谱新模型 GLM-5.4 真实评价。"
source: "AI产品阿颖"
category: "人工智能"
score: 82
published: "2026-11-24T16:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247588802&idx=1&sn=d2ad7c296959f2181c4bfe26ab3dd0d7"
tags: ["GLM-5.4", "Loop Transformer", "泛Coding"]
---

# 对智谱新模型 GLM-5.4 真实评价。

KOL解读智谱GLM-5.4：750B基座引入Loop Transformer循环计算，后训练强化泛Coding能力。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247588802&idx=1&sn=d2ad7c296959f2181c4bfe26ab3dd0d7)

## 内容

原创 阿颖 2026-11-24 16:55 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=910bf436&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBkDGInCKGHibj6zdZCMQOyLuicFup1hUe6TYUPJWnEwiclXHvkZ6Xr55LWccwhh9ImfRRYLxQR9eJw0GP2icpTaOJVnJyFoTqDxoCw%2F0%3Fwx_fmt%3Djpeg)

11 月底，距离今年结束还有一个多月的时间，智谱发布了 GLM-5.4。这次的 Release Blog 我逐字逐句看了一遍，有非常多的话想说，所以就迅速写下了今天这篇文章。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a77240e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBmJ5eqfIKWb9SXibeIQuzqKoluuqtlzEMKicpjLGvoH3JHIaL8St7H5UZCViaaMIibNJxiceVHx7la7QqOiaicwic3kXAWtwiaZyAUXvxXI%2F640%3Fwx_fmt%3Djpeg)

GLM-5.4 应该是这个尺寸基座的最后一代，从官方发布的低调程度来看，有点像是一个探索模型。**但我判断，应该是整个 GLM 系列里非常重要的分水岭。**

第一，它是第一个使用 Loop Transformer 的旗舰模型。第二，把重点放到了泛 Coding 能力上。不出意外的话，它会是下一代大参数的 GLM-5.5 的技术先驱。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b2e43d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBmph8Sz2Xtg2DPT7XrdT6h89wFagWAxCbptV4FvTcBrZmlia67ZrElL3EUzhnYftXRwlNxib3QPL3nUpTMRk2SWsibHlflObujuOI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

记得从去年的 GLM-4.5 开始，智谱押注 Coding 能力。

而这回，GLM-5.4 又从 Coding 向泛 Coding 延伸，也就是我们最近经常看到的 3D 建模、Code to Video、游戏开发，以及各种专业软件的操作。

**泛 Coding，一个新的战场。**而在这个战场上，国模表现还不好，需要追赶。Fable 5.2 在这个方向最近非常凶猛。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=712c368b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkvHcpvIyDGwVm14UETq8TibD6YXOhIb1yPRcFIupXYOExzibaMJCtj0Dt90nILtdfRoMxzTxBrdbfTicHtZd7YhTBpPiaEuZ2cO1k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

******#01******

**模型的真实水准**

简而言之，这次 GLM-5.4 的技术基本盘是：

**1）沿用此前约 750B 参数规模的基座**，没有重新预训练一个更大的模型。

**2）引入 Loop Transformer 架构**，对其中 28 层进行两轮循环计算，增加模型内部的计算深度。

**3）******解决 Loop 带来的训练稳定性问题**，通过门控机制等设计，保证多轮循环的效果。**

**4）后训练进一步强化泛 Coding**，将代码能力拓展到 3D 建模、视频动效、游戏开发等场景。

**5）模型架构与推理 Infra 协同优化**，通过 KV Cache 共享、稀疏注意力索引复用等技术，控制额外的显存开销和推理成本。

**6）**在大模型竞争这么激烈的情况下，**智谱不是大参数，但几乎每次发布新版本，都还能重新回到国产模型 SOTA 的水平，挺不容易的。**

坦白讲，GLM-5.4 在泛 Coding 上的能力，和 Fable 之类的模型仍然有不少差距，它的出现，并没有进一步拉近和 Anthropic 的模型差距。毕竟 Anthropic 的进步也很快。

不过，它也让我看到，**在没有增加参数的情况下，靠架构优化和后训练，智谱仍然可以提升泛 Coding 能力。**这也是新的曙光，GLM-5.4 和 GLM-5.3 相比提升是显著的。

这方面能感觉到国模在自身技术进步上没有碰到什么明显天花板。

我和同事已经深度测试了两天时间，至少从我们的实测体感来看，GLM-5.4 又回到了国产模型 SOTA 的水准。

下面这个潮汐观测站的 3D 效果，是 GLM-5.4 用 Three.js 做出来的。

鼠标可以控制视角，围绕观测站自由旋转，滚轮可以拉近或拉远。拖动潮位滑杆，从低潮切换到高潮时，海水会随之涨落，水中的物体也会跟着上下浮动。另外，它还做了夜景效果。

**第一版出来之后，主站和栈道挤在了画面正中间，两边基本都是空水面。**

我继续让它调，把栈道改成从右下角斜着伸向主站，左下角留给潮池。然后再往水边补一座低矮的船棚，后面的高处再放一间工具房。下面这是过程的截图。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4ba140c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlCRGibejrUANBkqwK1Ts0dXpas4QicoC5EBcy966T7XAHCLuVOdmOTjEEoxsOgwibxvnk1xibfslXcjpm2H9jpNsga0qnNq7kub0w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

调整完成之后，它自己会通过截图对比来确认效果是不是更好。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ffc17769&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBl8NVkRicOoVibB9H9JsdfPF1NLL0TPoymtHku3suwJjk24fNhBv4LvnoD4ZGpbdSc3EkQQprGu3RddGq7hnVzTCZPVhX77ApPxs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

同样，每次提出新要求，GLM-5.4 都会先拆解成具体的任务。**这已经是 Coding Agent 的基本功了，不过能明显感觉到，它对任务的分析和拆解也越来越合理。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ee36e7e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBkftEUNHN3NfM8aXEiaGnibXX904fJ3nmZwVTCS1zvtml9koARtpuwMXlcUNBmC0J70H6c3iaPiaxG4v4mjIHIaKCt9q1KK9CySKaw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

后来我发现，工具房旁边那块大石头上有不少裂缝。我就截了张图，把那一处圈出来发给 GLM-5.4。

**它很快查出了两层问题：一是生成石头时，相邻面的角点本来是连着的，但后面各自发生了位移，所以表面就裂开了。**二是散放的石片之间还会互相穿插。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fabbbe9e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBm2EjbgNRKPMJqnbwrXFT5x6vR9AC4PkMdQ8KeuyV0u8A1vOLX8EtOmYWic9QicjiaGgk6ZiaU7mnjpPKPomGNDz2MgmJxHHG3Kkvk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

大概做到倒数第二版的时候，我总觉得画面还差点意思。后来忽然想到，会不会是岛太小了？于是就让 GLM-5.4 把岛扩大一些，再丰富一下场景里的元素。

像下面的截图，它先对现有岛屿的地形做了一遍分析，然后设计扩岛方案。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0bd79983&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBmKlEyyVhOSxN9oE2UPKfjvJqNXv8OlmuyRleicbUqlBUmC5zia29OKOPG6kpaRV5RriaDliaf50ETOZkztszc2HZuZd4VuO1uMHl4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

扩岛的第一版出来后 GLM-5.4 自查出来一些问题，然后主动调整。

**比如，发现石阶直直切进岩台，像一条黑沟，它就改成贴着岩壁往下走。**收尾时又给海侧的直立崖壁加了几层错落的岩阶，漫游功能最后停在观海台附近，顺着小径回望主站。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c72672f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBmhlj7ficJbFpHgvicbv1mcbwavGWApdeYyRzYRza8NSM7lsGBdIn3ibZiaWmGXbr3lWLiaU46OpJVATIc7p5CHN3HrAxySHsFD5kts%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个任务，跑了 6 亿多的 Token。复杂度还是挺高的。

继续，我让 GLM-5.4 给做一个纸质拼贴风格的交互卡片效果。

封面会随鼠标倾斜，画面中的元素，比如风铃、树叶、花什么的，也会有动态的交互效果，封面和内页上还有蝴蝶在飞。

我先喂了 GLM-5.4 一张插画，让它基于这张图做一个卡片封面动画。它通过脚本分离出插画中的元素，然后补齐了原本被遮挡的墙面和叶影。

**逻辑上就是通过代码的方式抠图以及画图。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5221565e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBlibxHEADMRb7cmu2kuCJer8IvpW1SUOe3yKn2DCiccPwvhaXw4y1o8wLzvl35rMKriaZ5m39pr1hdTWG3wH4TQmpZp0q0TKj3jhM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在内嵌浏览器里测试时，GLM-5.4 发现动画有时会莫名停止。

遇到这个问题，我看到它尝试增加备用计时器，但测试后意识到，主线程上的计时同样会受到限制。最后改用 Worker 独立计时，才解决了这个问题。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6bfd212&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBmdmSUyub2q6vzp8DoGkrvdufdZcqn7q1NUQ2W7Wb2MxtyPQru8ic03iaXph2PCaEPMFdFCBW7ZkO1IHLsicIceZcs2dLn4VoR8Go%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

更详细的过程就不展开了。总之，**这次 GLM-5.4 给我最明显的感受，就是它在长程任务上的稳定性提升了不少。**

刚刚举的这些例子，其实就是想说明这一点。GLM-5.4 遇到问题后，会自己去排查原因，想办法修改，然后再测试效果.....

最后，这是一个 GLM-5.4 直接操作 Blender 的例子。我的想法其实很简单，就是把前两天去西山爬山时看到的风景，让它用 Blender 渲染出来。

它先检查了本机的 Blender 环境。确认环境没问题之后，就开始写 Blender Python 脚本，用本机 Blender 生成初版场景，包括地形、小径、溪流和远山。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=04bbf411&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkCu7PbKsNXhCGDEVnK8bruKb8q43r7PpGxibo2HB1UvH23QRH237p8AfhmVJQ2k1icfETkfTicudFZb2z7T6UrN34VOThXuRa2MY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

山谷的轮廓出来之后，模型发现光照效果不太理想。最开始太阳在西南方向，对面的山坡几乎都处在阴影里。

**后来它尝试调整太阳的位置，结果阳光又被近处的山坡挡住了，整个林子还是黑乎乎的....**

这流程就是这样，先渲染，然后验证，发现问题再调整。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=86da792a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBl7ckarZF83Gu133U6gyicxOXOlHEuMUthMtxLHnh83UYWvKLEYia7ME3dOJuvkibM47tdfp4ZBDyHYa4zM7d8yicC0Sslwppa575Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不过，在这类更复杂的视觉任务上，直观感受还是不如 Opus 5.5。

这次 GLM-5.4 虽然通过后训练和增加计算深度提升了模型能力，但**这类任务还很考验模型对空间、几何结构、光影关系等信息的理解，而这些能力很大程度上与预训练有关。**

如果基座本身对这些信息的理解就不够准确，增加计算深度所能带来的收益也比较有限。

******#02******

**新的架构范式**

**除了泛 Coding 之外，更重要的是，GLM-5.4 正式使用了 Loop Transformer 架构。**

Loop Transformer，我相信大模型圈子里的朋友应该听说过。国内有不少团队都在探索，前段时间甚至还有传闻说，OpenAI 也已经在新模型中上了类似的架构。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=152e5696&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkfoXvJjDChRk2uP1AZSSghC6NsgmySqjoWEebDCJAhDmNKKlDlBBPFZKhMmsj3gDwdS0hoH8BHjiaiaQcExYgJjwibxPQmcmvibe0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

智谱年初办的一个活动上，提到过今年可能会出现新的范式创新。我特意找了下当时的原话：

未来我们也许可以定义一个衡量收益的新范式，一方面既然要提升智能的上限，最笨的办法就是 Scaling。

另一方面，应该定义 Intelligence efficiency，智能的效率，用更少的 Scaling，获得同样智能的提升。

**所以 2026 年范式的改变一定会发生，我们也在努力，希望这个变化发生在我们身上。**

当时这场分享我也在现场，对这句话印象特深。

因为之前也听到过一些小道消息，知道他们在探索 Loop Transformer。但这条路线肯定不好走，因为模型增加循环计算之后，会面临推理延迟、计算效率等一系列问题。

现在终于来了。**智谱探索出了另一条 Scaling 路线。**我觉得那些张口闭口就说国产模型只会靠蒸馏提升能力的人，真应该看看这样的技术创新。

Loop Transformer 的核心思路其实很好理解：让模型中的部分 Transformer 层重复参与计算，从而在不增加这部分参数量的情况下，增加计算深度。

打个比方。

传统 Transformer 处理信息，像是在流水线上依次经过不同的工位。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc0ccded&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBkmtzL9JwACtOQgcwBxgZMdA8G1l4cLBOv1vSdWfwfTK7MFwbl4YHl2Cqlur7GicO28p3xfb79ok85KDyc6CWiadO9yDJwhlic1ck%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Loop Transformer 则允许信息经过某些工位之后，再回来处理一遍。在前一轮结果的基础上继续计算。**这样就能用同一组参数，完成更多层的计算。**

**不过注意，Loop 增加的是模型内部的计算深度，它和模型输出更长的思维链，是两种不同的办法。**

推理模型提升能力的办法，是让模型生成更长的思维链。

比如一道复杂的数学题，原来只推理十几步，现在可以推理几十步甚至上百步，通过增加推理 Token 来提高解决问题的能力。

****思维链增加的是推理 Token 的数量，而 Loop Transformer 增加的是模型内部的计算深度。****

这样一来，模型就可以在总参数量不变的情况下，通过重复使用同一组网络层，对信息进行更深层次的处理，从而提升推理能力。

过去，大模型主要通过增加参数规模、训练数据和算力来提升智能，而 **Loop Transformer 则尝试通过增加模型内部的计算深度，在参数量不变的情况下，提升智能水平。**

当然，这也意味着成本的增加。

虽然模型的参数量没有变，但同一组网络重复运行，仍然需要消耗额外算力，也可能拖慢推理速度。

所以，**Loop Transformer 真正的难点是怎么让模型通过增加计算深度获得更高的智能，同时又能把推理延迟和计算成本控制在合理范围内。**

Loop Transformer 的思路本身并不新。此前已经有不少论文讨论过循环复用 Transformer 层，以及它对推理能力的影响。

这绝对不是说智谱发明了 Loop Transformer 之类。我看好多自媒体都瞎写。

****智谱最重要的贡献，是在数千亿参数规模上成功训练和部署了这套架构。****

打个比方，这有点像火箭回收。火箭回收的想法很早就有人提出过，但真正把轨道级火箭的回收和重复使用做到常态化，是人家 SpaceX。

Loop Transformer 也是一样。论文里验证有效，和在数千亿参数的旗舰模型上稳定运行，完全是两回事。

这里有几个技术难题。

1）重复计算不一定每次都有收益。模型可能经过第二轮计算以后，结果没有改善，甚至变差。**增加循环次数并非对所有任务都有效。**

2）模型要重复经过网络层，会产生额外的计算开销。如果推理速度明显下降，即使 Benchmark 更好，也未必适合 Coding Agent 这种需要大量调用模型的场景。

3）KV Cache 的问题。模型处理长上下文时，需要保存历史 Token 的一些中间计算结果。**如果每轮循环都保存独立的完整缓存，显存开销可能变得很大。**

官方的 Release Blog 也介绍了他们的解决思路，这里就不再展开了，感兴趣的同学可以直接去看。

至于 Loop Transformer 更深入的技术细节，很期待智谱后续能够发布一份完整的技术报告。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f8423d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBm6QA8TyROjMaqj9o41UXJ8XTiccELoh7ViaTu3TrKibx9Mqleas6iabgROyfLNSo9ul5jdsaoJydYvUmUhESMfgowFdXZibqvMEZbE%2F640%3Fwx_fmt%3Djpeg)

******#03******

**写在最后**

好消息是，智谱在这次 Release Blog 的最后写道：

****“我们不是在扩展深度与扩展模型大小之间二选一，而是两者并进。”****

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=67910d6a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBntN4icVIx1uxCqYeTl0r4YRJzNcl49Yiab9fucY03SFvKOPZuyZLzbQ3yd888IdN4VGXIBL5E8vx434D5T0JHf8wFBIECfmMXA8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因为 GLM-5.4 已经初步验证了 Loop Transformer 这条路线，所以智谱接下来的计划，就是把这一年来积累的技术成果，比如 Loop Transformer、后训练等等，全部应用到参数规模更大的基座上，我猜这应该是 GLM-6 或者 GLM-5.5。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0938ada3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBnBdHkvicWIRSibso89BEh7gf1BqcJW45AvccN6WiaszibnlhEzIjjpicogaEnt9wZ4Zqw3TaWxMYHlEx8Oiaeo1CibdbaVYmDgJrGF6Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**GLM-5.4 大概率是一个承上启下的模型。**大招在后面。

智谱从今年 GLM-5 开始，都是在 750B 左右的基座上，通过后训练、注意力机制优化、推理 Infra 改进，以及这次的 Loop Transformer，提升模型能力。

在大模型竞争这么激烈的情况下，几乎每次发布新版本，都还能重新回到国产模型 SOTA 的水平，挺不容易的。

**如果这些所有的创新都能够放到一个更大参数规模的模型上，那确实有非常大的想象空间，毕竟参数的规模还是会直接影响模型智能的上限。**

最近 Anthropic 刚刚上市，硅谷的模型竞争同样异常激烈。这两天网上不少人在讨论，Anthropic 的势头是不是已经快把 OpenAI 压过去了。

有用户说，希望 OpenAI 能加把劲，至少这家公司不会随便封号。

但我心里想，**咱还是希望智谱、Kimi、腾讯、字节、阿里、DeepSeek 这些国内团队，能够再加把油，缩小和硅谷顶尖模型之间的差距。**

**特别是看到智谱这次在 Loop Transformer 上的创新，以及这一年来在后训练上的持续探索，我确定，这绝对不是痴人说梦。**

像 Loop Transformer 这样重要的技术创新，也说明我们完全有能力和硅谷顶尖的模型公司继续较量。纯拼技术创新的那种。

智谱加油。**希望我这辈子都不需要再念想 Anthropic 的模型。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14ffac7e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBnyQgJ6HIyiaYGoDyK6xwsLhY8o2TgicsxkW7m9P7FMEGfvJcAooNKXQhpu3HIoxa97MPSicx39kYjQQXjkvJqT1uaYQSchbwpXdY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a63ebd81&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg5Mjc3MjIyMA%3D%3D%26mid%3D2247588802%26idx%3D1%26sn%3Dd2ad7c296959f2181c4bfe26ab3dd0d7)
