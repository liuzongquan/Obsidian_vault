---
title: "刚刚，Anthropic内部Claude模型独立攻克代数版P/NP问题，全篇Lean机器验证通过"
source: "AI寒武纪"
category: "人工智能"
score: 85
published: "2026-11-24T08:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520429&idx=1&sn=c8ab50829ab063e0473050eb5804701f"
tags: ["Claude", "VP≠VNP", "Lean 4验证"]
---

# 刚刚，Anthropic内部Claude模型独立攻克代数版P/NP问题，全篇Lean机器验证通过

AI寒武纪报道，Anthropic内部研究版Claude独立证明代数复杂性VP≠VNP，论文以Claude唯一署名，并以Lean 4完成端到端机器验证。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520429&idx=1&sn=c8ab50829ab063e0473050eb5804701f)

## 内容

原创 心兰 2026-11-24 08:55 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8912edbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkJjlNiczXgKptUnDz6aqTNcRDjhd4heVfM8ibyHt2QXiccEnxM92PS0P1yN5U1ic7RDg0UopVlwbqFpxzPicg5V9vvNUmd89eOicZmTwlbVyqhTNU%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=46be24a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKroJn0xI2c3jibSZMFCDGQhw8TwMicicVL8rrGw5vTmLdDvyRn9uGpjnXswVc8SOfvDIglYRiacEGw23224tlHKgPnRc43rXRwqCY0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

Anthropic的内部研究版Claude模型，刚刚独立证明了代数版本的P对NP猜想。

论文的唯一作者署名就是Claude，

GitHub：

<https://github.com/anthropics/formal-math/tree/main/vp-vnp>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=90145592&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKqWJrwYcuia7w97RpNSiccINZObibEuRWmkKUt7BuKK5QPDzwQNuHded8ZrNj7fgOWicE82jBZUVFGbdvyCEXOBhTo8lvt1c8O3B00%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

paper：

<https://www.alphaxiv.org/pdf/2611.vp-vnp-arithmetic-lower-bounds>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=127523ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKpFchpTHtEEctkcSbLEzib3PuOxkov47L5cQfePIogY8Fy1wIxYaRTq9RuhJJicNgPicy5EZluaHR9YHdYib7fHL5CTQx3UOVvIrHw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不过整项成果没有经过人类数学家的人工审稿，但已经用形式化验证工具Lean 4完成了端到端的机器证明与检验。

这篇论文的核心结论只有一个：在任意域上，VP都不等于VNP。

这个结论正式回答了理论计算机科学界悬置数十年的Valiant猜想。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404ef327&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKqpmAZjutWT28LRafsicATsNWp8mnIFl8Q7KdVFNhFaqiafcetBUIuAKYeynk04rTz3HjLTq99p8Kuxpdj4VAEXGxePoMyRk0oT0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为了让大家理解它到底证明了什么，我们需要先回到线性代数里的一个经典概念。

对于一个2乘2的矩阵，行列式的计算公式是ad减去bc。

如果把中间的减号改成加号，变成ad加上bc，在数学上就叫做积和式。

当矩阵维度扩大到13乘13甚至更大时，行列式和积和式的展开式都会迅速膨胀到几十亿项。

但是计算行列式有高斯消元法这样的快捷方式，可以在多项式时间内迅速算出结果。

那么积和式有没有类似的捷径？

学术界一直猜想它绝对没有。这篇论文给出了确凿的下界证明：在实数域以及任何特征不为2的域上，任何计算m乘m矩阵永久式的算术电路，门数量必然大于m的c倍log m的三分之一次方，其中c是一个大于0的常数。

对于哈密顿回路多项式，这个超多项式下界在任意特征的域上全部成立。

这意味着，无论是积和式还是哈密顿回路多项式，都不可能被多项式规模的算术电路计算出来。

在理论计算机科学中，多项式规模算术电路能计算的家族称为VP，而积和式和哈密顿回路多项式所在的家族称为VNP。论文的结论直接给出了VP是VNP的真子集，彻底分开了这两个复杂度类。

同时，论文还将这一结论推广到了带逼近计算的边界复杂度。哪怕算术电路被允许通过形式劳伦级数进行逼近计算，VNP依然无法被包含在VP的闭包之中。

论文的论证结构非常清晰，主要分为平坦情况与收缩情况两大分支。

证明过程中没有直接硬啃积和式，而是将其转化为网络连通性相关的多项式，或者包含加权停机分支的通用自动机多项式。

在第一种平坦情况下，欧几里得距离能够代表张量的谱点距离，团队利用完全图上的布线网络，结合平衡分割点的张量秩性质，直接推导出超多项式门数量下界。

在第二种收缩情况下，几何距离表现出收缩性质，可以推导出一类庞加莱不等式，并进一步转化为树状网络的重布线规律。随后通过一步对角化论证，证明了如果积和式存在小尺寸算术电路，就能构造出自我矛盾的加速器程序，从而完成反证。

这两个分支覆盖了所有可能的数学域，最终得出统一的下界。

需要划清界限的是，这项成果虽然解决了代数领域的VP对VNP问题，但并没有解决经典的图灵机P对NP猜想。

算术电路要求所有加法和乘法步骤对域内的所有元素以及扩域元素一律通用，不能专门针对0和1这两个离散数值做针对性的位操作逻辑。布尔电路则完全不受这个代数规则的约束。因此，关于布尔电路与图灵机的核心猜想P对NP，目前依然处于未决状态。

但对AI领域而言，震撼的地方在于整个研究的推进方式。

这篇论文完全由AI发现并由AI撰写，相关命题和推理步骤全部转换成了Lean 4代码，只依赖Mathlib标准库和标准公理，代码仓库已经公开，全程通过了Lean编译器的严格形式化检查。

### 写在最后

这篇论文回答了一个人类追问了几十年的本质问题：

面对宇宙中一类极其复杂的计算任务，我们到底能不能找到偷懒的万能算法？

论文给出的铁证回答是：绝对不可能。

用大白话讲，它在理论上直接堵死了一大批人对奇迹算法的幻想，它的现实意义主要在这四件事上：

#### 1. 宣判一类计算问题不存在捷径

在计算机领域，算矩阵的行列式很简单，电脑一瞬间就能算出来。

但是只要把公式里的一个减号改成加号，变成永久式，哪怕矩阵只有几十乘以几十，让全地球所有的超级计算机算到宇宙毁灭，用常规方法也算不完。

几十年来，全世界的大批顶尖学者都在猜：是不是我们太笨了，其实存在某种极其巧妙的运算法则，能像算行列式一样瞬间算出永久式？

这篇论文彻底断了这个念想。它用严密的代数证明了：只要你只用加减乘除这套规则，任何算法所需要的计算步骤，都会随着数据规模爆炸式增长，永远不可能有省时省力的快速捷径。

后来的科学家再也不用在这个死胡同里浪费生命了。

#### 2. 给当代密码学吃下了一颗关键的定心丸

你每天都在用的银行转账、手机支付、微信聊天加密，之所以绝对安全，底层逻辑只有一个：破解这些密码的计算量大到无法想象，现有的计算机在人类寿命范围内根本算不完。

但是密码学家其实一直很恐慌：万一哪天突然蹦出一个天才算法，把这些原本看似不可能的难题瞬间解开了怎么办？那样全球的加密系统瞬间就会全部报废。

这篇论文在代数层面上，给这种安全体系铸了一道极硬的铁壁。它严格证明了某些核心问题在代数结构上确实存在不可跨越的计算壁垒，直接巩固了现代密码学的理论地基。

#### 3. 未来算力优化出路

既然论文证明了精确解题不可能有捷径，那所有搞计算机算法的人就必须彻底死心，把方向转向更务实的领域：

既然求绝对精准的答案会把计算机累死，以后的算力研究就只能专注在近似计算、概率算法或者专用启发式算法上。

这就好比物理学家证明了永动机不可能造出来，工程师们才不再去妄想永动机，转而去全力死磕如何把内燃机和电池的效率提高百分之几。

#### 4. 摸到了P对NP门槛

全世界悬赏最高的数学难题，就是价值百万美元的P对NP问题，它本质上问的是：所有能被快速检验答案的问题，能不能被快速求解？

这个问题人类硬啃了几十年，几乎连从哪里下刀都不知道，到处都是思维死角。

而这篇论文解决的VP对VNP问题，就是P对NP在代数世界的平行投射，也是人类目前公认攻克P对NP的最重要也是唯一有希望的前哨战。

搞清楚了代数世界里的计算极限，人类才算真正看清了这堵高墙的真实轮廓，为最终解决终极计算极限问题拆掉了最大的一块绊脚石。#

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：心兰

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9ec28acb&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247520429%26idx%3D1%26sn%3Dc8ab50829ab063e0473050eb5804701f)
