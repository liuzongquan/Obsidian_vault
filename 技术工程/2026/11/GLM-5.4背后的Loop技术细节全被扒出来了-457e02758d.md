---
title: "GLM-5.4背后的Loop技术细节全被扒出来了"
source: "PaperAgent"
category: "技术工程"
score: 78
published: "2026-11-30T11:23:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514106&idx=1&sn=c36ed1c4c165fba2815eae647d32d533"
tags: ["GLM-5.4", "Looped Transformer", "权重共享"]
---

# GLM-5.4背后的Loop技术细节全被扒出来了

拆解GLM-5.4的Loop Transformer结构：Prelude-Core-Coda三段，28层各跑2次，约750B规模。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514106&idx=1&sn=c36ed1c4c165fba2815eae647d32d533)

## 内容

PaperAgent 2026-11-30 11:23 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8419127b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCPWD9bRgh8vBOjMv2fY4HQlWxBUcUwhJHiblMTPcM0GpqaWdtCKWXkUMyQ3RG7avyOzYzHiaKoib8pmJPjsDj4J4MYx6eEz82lA4%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

今天分享抱抱脸上关于**Loop Transformer**最新技术细节拆解博客。[936个AI科学家跑出了Auto-Research的最佳实践](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514062&idx=1&sn=fcb6cab761166561411a4df2d6a0ddfa&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6d44652&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB4v29EpicLMTobN5uFFg8wUA1g22dDSMs1sA86K5LViciavAy8N34UywlHtrynp5ia9P5f103yeroVKyvYLgVTejmxErXF4zMficz0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

GLM-5.4 和 Inkling 2 Mini 都把Loop Transformer放进了真实模型。那么同一批 Transformer 层，多跑几遍，模型就会更强吗？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bce25513&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDMRtQiaj2cm6BuI6NnASfLWIZLrWUp5IopET6VhzD1FU4t0TBm2Ew5T1ZBRehj89iaK4s7FianSGESdFZplUbyYCONj4bQO8JU00%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## GLM-5.4 到底循环了什么

普通 Transformer 中，层数同时决定两件事：模型存多少参数，以及每个 token 经过多少步串行计算。

Looped Transformer 将二者解耦。结构可以分成三段：

* **Prelude**：只运行一次，把 token 表示送入内部计算空间。
* **Core**：共享同一组权重，重复运行多次。
* **Coda**：只运行一次，把内部表示转成下一个 token 的预测。

例如，12 层 Core 跑 3 次，就得到 36 步计算，但只需保存 12 层权重。**参数没有增加，有效深度却增加了。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60c22ceb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDSJrkianaCzLdictFdhFfNec5gw9Yq9rVlbzJHD5aQPvJrh4KXMmGDy2BUichKTmdytCkiakuRZfiavKJesmooDACchMU6BQuWia1W8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 1｜普通模型每层各跑一次，Loop 模型则让中间 Core 共享权重并重复执行。**

GLM-5.4 的做法尤其激进。它不是从零训练一个 Loop 模型，而是以预训练好的 GLM-5 为起点，通过继续训练，让其中 **28 层各执行 2 次**。原文转述的模型总规模约为 **750B**。

Inkling 2 Mini 则把 24 层中的中间 12 层循环 3 次，最终形成 48 次层调用。两者共享同一思路，但训练路径和状态传递方式并不相同。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a95410a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBiaM2yqiaYsibMqTZLiciaxS6ic6EhGMQqfibuX1Zu4omB4qFD1HH7QJxWf4MX8Wr7zyqAlx0ILortpPPmvncJxdctnF5SflGGx5ccGI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**表 1｜两种 Loop 方案对比，尤其要关注门控连接和 Attention Cache 的差异。**

这也解释了 GLM-5.4 的工程重点：第二层计算不能直接覆盖第一遍状态，否则激活范数可能在迭代中膨胀。它使用**按 token、按 pass 设置的门控**，控制每次更新写回多少。

第二轮还复用第一轮选出的 Attention Cache 与稀疏注意力索引，只保留一个短滑动窗口。**Loop 省的是权重存储，不代表注意力和计算成本也消失。**

## 用小模型做一场可控拆解

大模型实验很难把变量逐个隔离，于是设计了一个链式寻宝任务。

输入包含 64 个节点及随机排列的箭头。给定起点，模型要沿链条找到终点。箭头顺序不携带位置信息，所有答案都藏在输入里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620abde7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAIYAxhNbqXTPGlsLL236S8EHIzqkgSEXFqvPkmsO6OaO3ibyeTU3DoclRFvcOJMtvfiacdSBSA93gJSu6icBDAKtbIWxZGYaKcibo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这个任务的巧妙之处是，**所需跳数就是推理深度的刻度尺**。3 跳和 30 跳对应不同难度，却不需要模型记忆任何外部知识。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=180a63da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDzUkYica9MamBba7SHm1hqzElamNHiaXYUmJfmTn56J8DfrYBlC5hJSxn2heceYFe0kghFriaAPI5NpPvBFTXFLttHmichSU6DlKs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 2｜左侧是链式推理任务，右侧是可切换 Loop 与 Deep 的小模型。**

实验模型只有约 60 万至 200 万参数，统一使用 128 维表示、4 个注意力头，以及 Prelude、Core、Coda 三段结构。

有了这套装置，接下来就能分别追问：推理看层数还是参数量，记忆又看什么。

## 推理能力取决于执行了多少层

第一组实验对比两类模型：

* **Loop 模型**：同一层 Core 重复 1 至 4 次，参数量固定为 0.63M。
* **Deep 模型**：使用不同的 Core 层，参数量随深度从 0.63M 增至 1.22M。

二者都执行 3 至 6 层。若存储层数才是关键，Deep 应该占优；若执行层数才是关键，两者应当接近。

结果支持后者。3 层模型在 7 跳后明显崩溃，6 层模型则能解决训练范围内全部 48 跳任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ffea94a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBleQcerWBJCFnBxr5jGLSGiaJ6S4tvk31aotfsFNHtemdXjqasXXOvFgE2HHdAz2cHfnbLEh7SOeE3vArbC4TcI0L8ZiblZykgs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 3｜横轴是解题所需跳数，纵轴是准确率，虚线对应指针倍增的理论可达范围。**

这里出现了类似并行计算中的**指针倍增**：第一轮找到两步后的节点，第二轮找到四步后的节点，随后是八步、十六步。理论上，L 层可覆盖约 2^L−1 跳。

实际模型并不总能达到理论上限，但整体趋势非常清楚。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d86caf1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBQGvNjcLSbyTCfF7ib6nluqYziaRvO6dkHuvZ1nlpX52tQAwT0g9KbyZDibibtApnKspoQIib8VhP4Gyvxfkk9IlZxBuNLYp11rZFg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 4｜左图中两类模型随执行深度同步提升；右图中 Loop 不增加参数，也能把可达范围从 7 跳扩展到 48 跳。**

**所以，Loop 买到的是更多串行推理步骤。**但输入里没有的知识，还能靠多跑几遍得到吗？

## 记忆容量仍然由参数决定

第二组实验让模型死记 100 万条随机事实。答案没有规律，无法推理，只能存进权重。

三个模型的结果非常干净：

* Shallow：执行 4 层，记住 **29.9 万条**。
* Looped：执行 10 层，记住 **29.4 万条**。
* Deep：同样执行 10 层，但参数更多，记住 **66.2 万条**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4fdd5702&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDEKksSr5Ic5JB0lPrUB2Vj5orpDxez4gqX1wt12eGzGYMyhW5MibGb7YBSiaWGWNeJeUIsB7ynrib86Dicaz2luvVic3RPJFfExicko%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 5｜Loop 将计算量提高到 2.5 倍，记忆量却没有增长；增加参数则显著提升记忆量。**

换算后，三者每参数保存的信息分别约为 **2.17、2.13、1.97 bit**。

**多跑几遍不能替代参数记忆。**这也解释了大模型评测中的常见现象：数学、科学推理和多步任务更容易从 Loop 获益，事实问答的改善则有限。

## 循环次数可以放到推理时再调

固定循环只是第一步。作者又让同一个模型在训练时随机执行 1 至 6 次，训练样本最长只有 16 跳，测试时则尝试 1 至 16 次循环。

结果显示，1、2、3、6 次循环分别可稳定解决约 **7、16、24、36 跳**；第 7 次达到 38 跳。也就是说，从第 3 次开始，模型已经在解决比训练样本更长的问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df9e0072&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCflbCThibT0JdOUZEja0nLqj3ib259pbG5icnPNFTQMgw4TSqbAicykNcKAsDq9M8IYkvwj0zYGjtjur4ibfhQaHSicib8hoBVmibxQBQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 6｜阴影区域已经超过训练时的链长，虚线对应超出训练循环次数的测试。**

更关键的是，始终按 4 次循环训练的模型，在同样 4 次测试计算量下只达到 18 跳；随机循环训练的模型却达到 29 跳。

**收益不只是多算，而是训练出让同一过程可以反复执行的算法。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a784b188&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBb2euokfa6dF0fk4dsF4pKXicaXfGT1PkL0NqoElRFicFYHxYRaA4iclicic0fzacHtlddCqNtfRxPbv6bx7ytGwMq9cgHdicGwTpks%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 7｜第一轮实验中，模型的中间答案先落到约 8 跳处，再推进到 16 跳，随后继续向终点移动。**

这张图像是把 Loop 内部打开来看：模型确实在逐轮推进中间状态，而非简单重复输出。不过第二次训练的推进没有这么整齐，说明指针倍增是可学会的一种解法，并非唯一解法。

循环也不是越多越好。超过训练范围较多后，收益会进入平台期，部分运行还会退化。

## 门控决定 Loop 能走多远

最后一组实验比较三种状态传递：直接重复、每轮重新加入 Prelude 输出、通过门控写入更新。

无门控版本在 16 次循环后，状态范数增长到初始值的约 **17 至 27 倍**。这正是 GLM-5.4 需要防范的失稳现象。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca0f7f6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB8osXLojdZ87f8OCzDsEdYjBByt9S8uYIJUL9ToicoNGbJa6pFAV0opgusqXu6DsBVSIhjnjzgRRZG7QR9ORlqNaFSO9pPfLqw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**图 8｜左图看可解链长，中图看状态膨胀，右图看不同难度任务上门控何时关闭。**

门控版本的状态范数基本稳定，最佳可达范围却从无门控版本的 38 跳降至约 28 跳。**稳定性与极限能力之间仍存在交换。**

更有趣的是，门控学会了按难度调整关闭时间：4 跳任务约第 3 轮关闭，8 跳约第 4 轮，16 跳及以上约第 6 轮。这展现了一点自适应计算的雏形。

把全部实验合起来，GLM-5.4 的 Loop 可以概括为三句话：

* **用共享权重换更深计算，优势主要在多步推理。**
* **用门控和缓存复用控制稳定性与额外开销。**
* **它节省权重存储，却不创造知识，也不保证同等训练算力下占优。**

**Loop 真正改变的不是模型有多大，而是同一份权重愿意为一个 token 思考多久。**

[大突破，MIT&斯坦福：AI科研竟也能自闭环了。](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514062&idx=1&sn=fcb6cab761166561411a4df2d6a0ddfa&scene=21#wechat_redirect)

```
Looped Transformers: Thinking twice with the same weights  
https://huggingface.co/spaces/dlouapre/looped-transformers
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1a937e05&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514106%26idx%3D1%26sn%3Dc36ed1c4c165fba2815eae647d32d533)
