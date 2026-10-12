---
title: "注意力也是FFN？从快权重出发，重新理解高效注意力 |NeurIPS'26"
source: "新智元"
category: "综合"
score: 82
published: "2026-10-12T08:41:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652733619&idx=3&sn=ef711aeeff95c974783359065abac1ec"
tags: ["MiTA", "NeurIPS 2026", "Top-k注意力"]
---

# 注意力也是FFN？从快权重出发，重新理解高效注意力 |NeurIPS'26

北邮团队提出Mixture-of-Top-k Attention，从快权重视角构建五维分类框架，论文被NeurIPS 2026接收并开源代码。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652733619&idx=3&sn=ef711aeeff95c974783359065abac1ec)

## 内容

新智元 2026-10-12 08:41 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28e37a5a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYW8HQxJlgRhPhKKsPJ2Vub5phx7dM4icPd6nqGHIdiaiash2Z7zpSia5c7C0UXyWbCgZ9Ye1yESRVfSeYxqCdna4kD6AQ28z8fdRE4%2F0%3Fwx_fmt%3Djpeg)

### 

### **新智元报道**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9821b506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWGxcbmnyYvqrSqhntcbPdelKBG0JLug4pEX8icjBSe5eib6PekswOSvrq8ybatQJRDr9Vib5WOKaUuibKfLb5qH3J4kEIYmC4NQJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一直以来，在Transformer架构中，注意力（Attention）与前馈网络（Feed-Forward Network，FFN）被认为是两个功能不同且互补的模块：

前者让词元（Token）彼此交互，后者对每个词元进行非线性变换。

但将注意力机制的公式展开，就会看到一条容易被忽略的联系：**标准注意力也可以写成一个FFN——只是它的权重由当前输入生成，****隐藏层****宽度随序列长度增长。**

于是，长上下文的开销也有了另一种解释：我们不只是在处理更多词元，还在运行一个不断变宽的网络。那么，线性注意力、混合专家注意力、Top-k注意力这些看似不同的技术路线，能否从「如何组织这个网络」出发重新理解？

围绕这一问题，北京邮电大学团队提出的**Mixture-of-Top-k****Attention****（MiTA）**，将已有的**快权重（Fast Weights）**视角发展为一套五维分类框架，并据此设计出可变形、可复用的Top-k专家，既保留全局信息，也按需读取原始细节。该工作已被**NeurIPS 2026**接收，代码已开源。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d44903a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYV6B7nd28oOXGgGRKJDBwtQ9nnpHia3W7hiaKazjia8RJibRctcia0Gyy74jxbpa40jRvs0Ixa8kUV2icxR5Ay9lbd6f8Cu12ub3xR0w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**论文地址：**<https://arxiv.org/pdf/2602.01219>

**代码****仓库****：**<https://github.com/QishuaiWen/MiTA>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Attention也是FFN**

**关键在于权重从哪里来**

令查询![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef2e0883&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWCHasqq7SGFx38XRic6Va3PjgArFiakM591XaWUoFJFQZ0ng94RwY979ibL3W1UkxEgnziasoCllZNHNRGWO1INNibTAOcr3pxib3fE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)，键和值按列组成![](https://wechat2rss.bestblogs.dev/img-proxy/?k=af6c47c7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXvfeOBSgl5YbribpL1dJq9hf1XtAoTEyyaX86K8LXNia23Q9nHerMDT0yZf2wyNe2ybJcBUmmkePzHngKuJVicw3Oy0Wx1ia5f6GU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)。

将常见FFN使用的两层多层感知机（Multi-Layer Perceptron，MLP）与标准注意力放在一起，前者的隐藏层宽度记为*D*：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c8788a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWbyf4N0BG8tI80YJ2DBcbvd8dNHKosvIhPUl6xxY3iaJV4FsBu15tibn1XR7ico9OJVjRBGLEcsH5ibcwibIDt387gAJCkHEAMcH44%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将Softmax展开，把缩放和依赖查询的归一化吸收到权重中：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=47b01735&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYU70T9esEQeSWpIq5adGpTcX9YqjFeNXnqsibSxibv1smk6OqEvZTVsp9E4ib0HveYbKhABlxMaW0Du5ibZzH8jib67u3dibx2bAOwDo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对应关系随即出现：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1023d8c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXopMqibAibyCeoeNOlR0D6uYhj7mzsDKnOUsK7RxoaKXnq9QFRDEEuMhJmym3Y7EVsTTiauM83I7QCW4cl89XhXFsV5Z5wRyC2Oo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**查询对应输入，变换后的键和值对应两层权重，指数函数对应****激活函数****，偏置为零，****隐藏层****宽度则由D变为序列长度N。**

区别在于权重的来源：普通FFN使用训练得到的**慢权重（Slow Weights）**，注意力则把当前输入生成的K, V作为随上下文变化的快权重。

更重要的区别在于宽度：**每个键值对对应一个隐藏单元，上下文越长，这个快权重MLP就越宽。**每个查询访问N个隐藏单元，处理N个查询便产生![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d99d5a3b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXaJRfEoMWYQ8oY2friaAxXDD5jYvRBwg6eDJwjUnBd6CNY5KXOS7Gxhfia1OibicA51h7icwc5jg7hJZOjicM7uYQhfM2Ez07GjO4EE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)的总体开销。

高效注意力的设计，由此转化为一个统一的问题：**如何让不断扩大的快权重网络保持可扩展性？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**从一个越来越宽的MLP**

**看懂压缩与路由**

面对这个越来越宽的网络，高效注意力的主要思路可以归纳为两条路线。

**压缩：把宽网络变成紧凑模块（Scaling by Compression）。**线性注意力（Linear Attention）将键值信息压缩到共享线性层，Linformer将其映射为更窄的MLP，测试时训练（Test-Time Training，TTT）则学习紧凑的快权重模块。这条路线提供全局概括，但难以直接读取原始键值对的细节。

**路由：保留原始内容，只访问所需部分（Scaling by Routing）。**将键值子集组织成快权重专家（Fast-Weight Experts），再让查询按需选择。这些专家由当前上下文中的键值对构成：保留了被选中内容的细节，但缺少对完整上下文的概括。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=daf76b79&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUaF4IVnTBOp1vastAO0R4pwm9ZHIxkhFYrfq5o16DCe7GEIjMITAUJhS2NBdBoqwA7Y2WgkLL6P5qPoMMTjZLjF4NMiaCDDdM4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图1：上下文增长使快权重MLP变宽。路由选择其中一部分，压缩则构造更紧凑的表示。

这两条路线并不互斥。进一步考虑**扩展策略（Scaling Strategy）、专家数量（Expert Count）、专家类型（Expert Type）、专家构造方式（Expert Construction）与路由拓扑（Routing Topology）**，就得到一套五维分类框架。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5bbb1205&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVTs03R4tUiaYNJiabG0G8HeXbOkEjPGk2gYR17gY52CHcoMTulzgtZTm47ZmicD52KwgyeX5icsqVvYCbvjUwHGo7YpPMhom8I65s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表1：快权重视角下的高效注意力五维分类框架。

这套框架不仅梳理已有方法，也为新设计提出了具体问题：**专家由什么信息构造？需要多少个？哪些查询可以复用同一个专家？**

# MiTA的切入点：Top-k集合必须每个查询各选一套吗？

以MoBA等分块混合专家注意力（Mixture-of-Experts Attention）为例，常见流程是：先把序列切成连续、不重叠的块，再为每个块生成路由向量，让查询按需选择。

**路由可以随查询变化，专家边界却是预先固定的。**在图像中，同一个目标的相关信息未必落在同一个矩形块内；为了读取少量相关内容，查询可能需要访问整个块。

Top-k注意力走向另一个方向：每个查询单独选择最相关的k个键值对，不再受固定块形状的约束。但相应地，N个查询也对应N套「私有」集合。不同查询即使关注相似内容，仍要分别完成选择和组织。

**能否保留Top-k选择的灵活性，又让选择结果被多个查询复用？**

MiTA将思路转了过来：不先规定专家的内容，而是先提取少量代表性查询，再由它们从完整上下文中挑选内容，构成数量可调的专家。原始查询只需选择要访问哪个专家，而不必各自构造一套全局Top-k集合。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99413e29&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUPltD9ia7Y8fgA8ocSvgaY7QARp6JYiauibfj1teeibeh9ia0ibGEVA2y9ldugIzVhFOsuwicAJbCrVTflN9JehnUbxr65OOoPW3woPU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图2：完整注意力共享全部键值对，分块MoE共享固定块，逐查询Top-k构造私有集合，MiTA则构造可复用的可变形专家。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**用少量地标查询**

**同时构造全局概括与细节专家**

MiTA通过局部平均池化（Average Pooling）提取m个**地标查询（Landmark Queries）**。每个地标都探查**完整序列**，同时完成全局信息汇总与原始细节检索。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8a27889&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVNBiaFXDmxDBRCTnexnxFUVTGVRCkRerMichpZHMiczExnzslCLT4fHzqjGkHz1Y6wFPAt9rf9mD84MS3utdr7ohEH1txpVQP8gw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图3：每个查询既访问压缩后的全局键值对，也访问路由选中的原始键值对。

**先构造可复用的Top-k专家。**第i个地标查询![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d90a072&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUAYkeMqUZPqAYRHSMhmBuBoI1dEQCWmJA9eReJHK0gLiboib8vsGgEMicicR5NWHfxic98DaRFp8icODc8TM0Lb7xk2nlrtHzWPcgWA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)与所有键匹配，选取相关性最高的k个位置：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ad8ba671&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYU290jRF8SesvN6VdPb7Ppk7h0hRyR8PZUXorzCoUV5ic7k2IX6gxsjRhibT8auHxXKp4s5krcaXmDtraPthPBadw4htDNsSIL1E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这些键值对组成第i个路由专家（Routed Expert），可以跨越不同空间位置、随输入内容改变形状，不同专家也允许重叠。

随后，查询选择与自己最匹配的地标所对应的专家：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82eeffc5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWQFN1OK9bkIoNlycSTXTibdQQPeUwOkL336ZLFNTzic9ySDKpR7fAPqL3Nz0g0ZxBZiaBJze00WGpWP7PaGkJia18TZkK6wK3yT7Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**不同查询共享候选键值集合，但仍独立计算各自的注意力权重。**

**再用同一组地标构造全局共享专家。**地标查询通过交叉注意力（Cross-Attention）读取完整上下文，得到对应的地标值：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c403811&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWoCeUxL0nqufh4MhR0mZHG3icEUjrsvGIf1vGmcaLO7J62n6iaFsmPs7xcnyZpBU8FYDxQp39IMAiblSqg5yR1e6Jz0CSDNUMOB8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将地标查询作为键、地标值作为值，就得到全局共享的键值对![](https://wechat2rss.bestblogs.dev/img-proxy/?k=55e6a751&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVvpDTsqcUQzcNoIyyABo78q5QE2ia2ibn8iclflCAeibr9zIIAnq5gibAgWv5923m2OUVQz7rX5HHGOjmrRhU9ULIzofDicsuYyNdI4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)。

MiTA因而包含m**个路由专家与1个共享专家（Shared Expert）**：前者提供原始细节，后者提供全局概括。

**最后，让概括与细节在同一次注意力中交互。**在每个查询选择一个路由专家，即s=1的配置下：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89ba5d86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYV79z80GgNL0dSSHke86uVHWo4U00s2LozZZPicsiaYY7mQxXBjmocxWtDXQ82LX7ia9fKjWzzONzTNfA0KYueZ1ZEvbjhnPzId8g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

两组键值对拼接后，使用**统一的Softmax归一化**。Top-k选择与全局汇总共享地标打分，查询到地标的打分也可复用于路由。压缩与路由不仅功能互补，还能复用计算。

以ImageNet-1K的m=k=25为例，每个查询最终访问**25个压缩键值对与25个原始键值对，共50个**。扫描完整序列和构造Top-k集合的工作，则由少量地标集中完成。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cf38c39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWBfdIFnHzQMcSib008N6ApIkIt4me3XtZPrMa4t3q6YxMZ7vQa4WMSZjJcNv3ZCZfnTC0kucIKPbCX1E5A7rQx3RsZ4pTvQF3o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

算法1：先构造专家，再按路由结果对查询分组计算，通过在线Softmax（Online Softmax）合并结果。

最终的查询—专家注意力开销从![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c09ca7df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWaoN0h2uOd3YlNVULWb7WhAdef6Ik7PavLIEsibzIplygJqdRr4SlrfWWJXDWiaFB6y0lK7Sa1pcqZRQbSvTMN5GzBHU4Jn9qtw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)降为![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e77ff791&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYViayPyaFsd3VzeFkDeUBhxt3PUO79ZjckAfo3N0BHWP8Sf7MwAGVpsrzjdYSQmRuic8S3kx7iaTqXlSuv82pyOaicfIHe2dpah8yA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)，并通过FlashAttention与按专家分组计算加速。下面进一步看任务表现和实际运行时间。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**实验结果**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**图像分类：接近完整注意力的基础机制**

在ImageNet-1K上，首先采用相同的DeiT训练配置，比较不添加额外组件的注意力机制。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89ab197b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXiaruNfibDzwR7VIMjxfzfztibRKuLdPSkFCAj2LBkXQEXy1sulvNNuBKERkFGEu1qh6GTDaAbE1952Hnicbt2AC1FktLjQ3TMvtY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表2：DeiT-T与DeiT-S上的分类结果。DWC表示逐通道卷积，Gate表示门控机制。

在DeiT-S上，基础MiTA的Top-1准确率为**79.8%**，与完整注意力的79.9%相差**0.1个百分点**；参数量保持不变，浮点运算量（FLOPs）从4.6G降至4.4G。同一设置下，Agent Attention为78.5%。

加入逐通道卷积（Depth-Wise Convolution，DWC）后，MiTA达到80.6%；进一步加入门控（Gating）后达到81.2%。这些视觉高效注意力常用的额外涨点技巧，MiTA诚实地展示了出来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd903a32&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYX1DknYBvL7eveuHaiaYnnQibh9CXYcPiaKepTfwyobnm00Yib9kS6azTXqeics6CHzFvJtTiaWjlfIq7M3E4vG3JRfKJjrPKMw3uGTQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表3：结合ViT-5架构设计的结果，以及与其他高效视觉Transformer的对比。

结合ViT-5的架构设计并加入DWC后，MiTA-ViT-5-S达到**81.7%**，与ViT-5-S的82.2%相差0.5个百分点，FLOPs则从4.7G降至4.5G。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**语义分割：在更长的视觉序列上减少计算**

在ADE20K语义分割（Semantic Segmentation）中，将预训练ViT的注意力替换为MiTA，再训练分割模型。设置m=k=49时，每个查询仅访问98个键值对，而完整注意力在两种输入分辨率下分别访问1,024或1,600个键值对。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=312de829&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXxMrpzFHJIb9rCAicsqxS3rTW31FyjhZDGz5t3Ozs0smsKL00SsEWJx94t98McYqY77xf2WDCy0qIZAK2fORpsLmucsoJC29ak%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表4：不同规模ViT替换为MiTA后的ADE20K分割结果。

以ViT-S+CBT为例，FLOPs从**33G降至25G，减少约24%**，平均交并比（Mean Intersection over Union，mIoU）从45.8%变为44.5%。ViT-T配置的FLOPs减少约42%，mIoU下降2.6个百分点。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**长序列建模：训练时间从10.6小时降至2.4小时**

在长序列基准Long Range Arena（LRA）的五项任务中，MiTA的平均准确率为**58.91%**，完整注意力为**58.19%**；总训练时间从**10.6小时降至2.4小时，减少约77%**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c8e1666&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYW9RfnZaEplvgPOq8Avrk7PMs1HsricmZX0U4fK5bKhy0bmZgZlVda1UUlS3R7kS8lDSfpndNKRia3l40xiash6fNh4Opm815fo7A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表5：各任务报告准确率与训练吞吐量（steps/s），最后一列为平均准确率与总训练时间（小时）。

测试在单张24GB RTX 4090上进行，完整注意力基线采用FlashAttention。

压缩分支还减少了原始键值对的收集（Gather）开销：在每个查询访问条目数相同的消融实验（Ablation Study）中，相比仅路由版本，加入压缩分支将训练时间从**5.5小时缩短至2.4小时**，平均准确率从58.81%提升至58.91%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0f2642b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVve0j7r9ibNDWBtlibELL1ajsV3xF4TE7YK6CdUYn1zr0ZWGHVS8S7yEhXqrojLgBSZKAnzuib1XTNe1XlaYajB0Szz0CqwficOSo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图4：三层、嵌入维度为128的Transformer在RTX 4090上的推理吞吐量（Throughput）。MiTA使用m\*k≈N/4，各配置调整批大小以最大化吞吐量。

随着序列增长，推理吞吐量优势进一步扩大：在64K、256K和1024K长度下，相比完整注意力的加速比分别约为**19倍、56倍和159倍**。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**长文档分类：兼顾16K—64K文本的整体与细节**

**arXiv长文档分类（arXiv****Classification****）**要求识别长篇论文的类别，既需要整体理解，也需要捕捉分散在文中的细粒度线索，正好考验全局概括与细节检索的结合。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ba232ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXDicpsEHGicWFOk2uSLQSv6kLfmMnicFytlPCXLIaXDibY7R4c2cQ2AmYCrWBXEJbz1IkGJW6sndnBI6DC43ucJts0YFlKd8r5f30%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表6：arXiv长文档分类结果（%）。

在16K、32K和64K长度下，MiTA的准确率分别达到**88.0%、92.9%和98.7%**，均领先于表中其他方法；相比标准注意力，分别提高**18.2、3.2和1.7个百分点**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**还有两个值得关注的现象**

**第一个现象：没有额外剪枝模块，也会逐渐聚焦目标。**随着网络加深，选入路由专家的键值位置逐渐集中到类别相关区域，背景位置越来越少被选中，呈现出涌现的词元剪枝效应（Emergent Token-Pruning Effect）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d485d5f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYU3gkUwBZhibia1bBxcct0w9dv5ibyicVTu4juCxqicjhb1HCmf2etmlV4F1e6n8d9gPoueQNJ8XviaPkWnDSibR7BBafFfCz2d4ibAIKs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图5：最左侧为输入图像，其余列展示各层选入专家的键值位置，结果在注意力头之间聚合。后层逐渐聚焦类别相关区域。

未被选中的背景词元仍可通过压缩分支参与全局汇总。

**第二个现象：权重可以复用，推理预算也可以调整。**训练后冻结模型参数，仅在推理时更换注意力机制，MiTA与完整注意力之间展现出较好的相互兼容性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99bf9000&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVVLAbHTZ2Z1jJgMm8Nzkbx1iayfplOt1FJZS0JOCFn0dAYkQEcib3BqB05DUW23vIYiaQrpD0BHox8ZicHuic1uwJqo1J3hq6HzAicU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图6：固定模型参数，训练与推理使用不同注意力机制时的分类准确率（%）。左右分别为DeiT-T与DeiT-S。

进一步将完整注意力预训练的ViT替换为MiTA，并在ImageNet-1K上微调，ViT-S和ViT-L分别达到**80.9%和85.5%**，与完整注意力仅差**0.3和0.4个百分点**。

此外，保持模型参数不变，只调整推理时的专家数量m与专家宽度k，合适的配置还能进一步提高准确率。这种**算法****泛化（Algorithmic Generalization）**为**训练时控制成本、推理时按需调整预算**提供了可能。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60f4ae98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUxvq53vaa0VybcOGYzayPWOWhtewwwRZP4KBGT1KEUaKcxORFzstW4gVo0SlHusN3FlBntHwfZ6ib3NjjhAXvDTy16OZcIBgME%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图7：MiTA在不同m,k下的准确率。红框标出训练配置，橙色边界圈出准确率高于原配置的推理设置。

# 从「Attention是什么」，走向「Attention还能怎样设计」

回到开头的问题：**「****Attention****也是FFN」的价值，不只是两个公式可以对应，而是注意力的效率问题由此获得了一组新的设计维度。**

压缩决定怎样保留全局信息，专家构造决定哪些原始内容值得被组织在一起，路由则决定哪些查询可以复用这些内容。这些在FFN中研究过的问题、尝试过的设计，还有积累下来的经验，都可以反哺注意力机制的进一步发展，甚至有一天**打破****Attention****和FFN两者之间的绝对界限**。

这项工作提供的不只是一个注意力变体，也是直指架构底层设计信念的展望。

参考资料：

<https://arxiv.org/pdf/2602.01219>

编辑：LRST

**秒追ASI**

**⭐****点赞、转发、在看一键三连****⭐**

**点亮星标，锁定新智元极速推送！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f15ce8a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUicQ7HgWiaUb1y6B5OM79TFzpkceWtUkI6LEwv0uYicSoM5Q3I3kDNJhxWdL3tQvbOpU3Ty7icBqnDDNd4CCu4ibiaHw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=671197fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYXhzFuQfocLMkpF8cUsdzKicyKn52mjlDLYZzGlbJfyDztibYAEHMQHJiaXibBpbOno9OwhhNWnOXNlXO0icMRIIp6XAJs0snLiay4CE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3af7d9d7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWiarcs6Ax4KiacSUzYXiaXlEiaa3OHzD1ZrfHlvbdW1ib9f8DEMff0Heg83a2GNzfUETo6tnPRfLjze3sicrGPYU8takfY6lbQnjTo8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b0204036&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI3MTA0MTk1MA%3D%3D%26mid%3D2652733619%26idx%3D3%26sn%3Def711aeeff95c974783359065abac1ec)
