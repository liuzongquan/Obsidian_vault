---
title: "刚刚，OpenAI宣称证伪四维光滑庞加莱猜想！"
source: "大模型智能"
category: "人工智能"
score: 84
published: "2026-12-06T00:11:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557914&idx=1&sn=5e9d053b3c1e84fba6c0ea4de577589a"
tags: ["OpenAI", "庞加莱猜想", "Lean形式化"]
---

# 刚刚，OpenAI宣称证伪四维光滑庞加莱猜想！

媒体转述OpenAI在GitHub发布6篇论文，称用内部模型找到奇异四维球面反例以证伪四维光滑庞加莱猜想。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557914&idx=1&sn=5e9d053b3c1e84fba6c0ea4de577589a)

## 内容

大模型智能 2026-12-06 00:11 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd203921&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTxZtIbCyJr0he8GJdPJg21TIemsW1aCrpvM7S6oKkkZJWfCjMCW6ibC1nslnZXcicjY4XG2xbISn3dCoXgUjxeLh8s1vhXoXqnmg%2F0%3Fwx_fmt%3Djpeg)

打头阵的论文足足177页

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 量子位

作者 | 梦瑶

又一个困扰人类数学家数十年的顶级难题，被AI宣称攻破了！

刚刚，OpenAI在GitHub上一口气甩出6篇数学论文，剑指低维拓扑学中最著名的未解难题之一——

四维光滑庞加莱猜想。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f50176e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGGVAudGHf1SsaW7ibRS4l1kJtaDvz1jHbZb8nXwbB18trmOVBnD2hwKbec7wXypGdar5pEvwF2bU6TrUqDiaGXccp1wSXb3hwTMQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D0)

打头阵的论文足足177页，摘要第一句话就直接把结论拍在了桌面上：我们证伪了四维光滑庞加莱猜想。

要知道当年佩雷尔曼凭借攻克三维庞加莱猜想一战封神，菲尔兹奖、百万美元千禧年大奖纷纷送上门啊！！！

*（虽然人家一个都没领）*。

而四维版本的情况更加特殊，拓扑版本早在1982年就已被攻克，光滑版本却至今无人解决。

如今OpenAI宣称，AI不仅找到了反例，还通过两条不同的数学路线完成了证伪，甚至进一步推导出了无穷多个反例的存在性。

连供计算机检验的Lean形式化证明都一并放了出来。

而操刀这一系列研究的，还是OpenAI一个尚未公开名称的内部模型，wtf？？？

***01***

**两条技术路线，寻找四维空间的反例**

先简单交代一下，这次OpenAI又干了点啥大事儿。

1904年，法国数学家庞加莱提出了后来困扰数学界整整一个世纪的著名猜想。

此后，数学家们将这个问题推广到了不同维度，并进一步区分了拓扑版本和光滑版本。

其中，四维拓扑版本早在1982年就被数学家Michael Freedman解决，他也因此获得了菲尔兹奖。

2003年，佩雷尔曼又攻克了三维庞加莱猜想。

偏偏到了四维空间，涉及光滑结构的问题，数学家们迟迟没能彻底搞定。

简单理解，拓扑关注的是空间能否通过连续变形变成另一个空间，光滑结构则进一步要求，这种变换在微积分意义上也是光滑的。

四维光滑庞加莱猜想的核心问题就在于：

一个在拓扑意义上等价于标准四维球面的空间，是否一定拥有与之等价的光滑结构？

只要找到一个反例，整个猜想就会被推翻！！！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a450db5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FA6fTew8FFGENcnbiam5UiclDmIkMz1ZzGt0OSeGJQkGH68vzR3e4zP9EUWP6McxeOpDFOeXs9EpEmdW4wOgUl8YddqTric4GeVcju2Kdrxwysg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D1)

而OpenAI这次宣称找到的，正是数学家们寻找多年的奇异四维球面（Exotic Four-Spheres）。

具体来看，此次公开的6篇论文分别涉及——

* 利用Khovanov同调检测奇异四维球面
* 四维空间中的粘合、扫描算子与Skein宽度
* 具有无限循环纽结群的光滑打结二维球面
* 多项式单极子次数与无穷多个奇异四维球面
* 奇异四维球面的精确Yamabe不变量
* 光滑同伦四维球面的连通和幺半群

而这6篇论文的研究范围，已经从构造反例延伸到了反例的数量、几何性质乃至代数结构。。。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e9852644&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FA6fTew8FFGFf2M8MP5uicx2xGvZIcw39P3kh0IxxCKxqzabIQhRgKWRrteDBibsE4tQvESZON5uicA4Yaz0sdQldazcXcQ6kj9IzUvymdfickB4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D2)

其中，最值得关注的是两条相互区别的证伪路线。

第一条，利用Khovanov同调，从代数层面识别四维球面的光滑结构差异。

AI构造了一系列特殊的四维流形，并在其中放入环面，借助一种名为Skein Lasagna Module的数学工具，检测这些曲面所携带的信息。

结果发现，在标准四维球面中，相关代数空间只有一个维度。

而在AI构造的四维球面中，却可以找到任意多组线性无关的元素，形成一个无限维空间，这就为区分两者的光滑结构提供了依据。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=462f673f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FA6fTew8FFGFtudbzSHkoCoNwnX0YnibWdtIiaDtyKGmWStibqjvzmUpC1v9tjIk4dqab5iamDfvvPJYZH8ww1UHhU0CCWCqQDfibd6axeMp5ThAQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

第二条路线，则借助规范场论中的非阿贝尔单极子计数。

这套方法与数学物理密切相关，核心思路是通过研究特定微分方程的解及其计数，提取能够区分四维流形光滑结构的不变量。

借助这套工具，AI宣称构造出了无穷多个两两不微分同胚的四维球面。

除此之外，AI还尝试从曲率角度入手，精确计算其中一个奇异四维球面的Yamabe不变量。

这个不变量可以用来刻画一个流形在改变度量之后，所能达到的标量曲率性质。

标准四维球面的Yamabe不变量为正，而AI构造出的这个四维球面，计算结果为——

这个数值为：[ -8\sqrt{2}\pi ]

由于标准四维球面的Yamabe不变量为正，两者在光滑结构上的差异也就有了另一项判别依据。

换句话说，按照这批论文给出的结果，四维空间中可能隐藏着无穷多种此前未被发现的球面光滑结构。

不仅如此，顺着这两条研究路线往下走，AI还宣称顺手证伪了另一个数学猜想——二维纽结的光滑解结猜想。

它构造出了一个嵌入标准四维球面的二维球面，其纽结群为无限循环群，却依然存在非平凡的光滑打结结构。

此外，在最后一篇论文中，AI还研究了这些四维球面通过连通和操作形成的代数结构，并宣称这一幺半群无法由有限个元素生成。

也就是说，围绕四维光滑庞加莱猜想这一个核心问题，AI已经将研究触角伸向了纽结理论、规范场论、微分几何等多个数学领域。

甚至连最后提交的Lean形式化证明，都采用了与上述论文有所区别的论证过程。

***02***

**AI数学研究，开始进入批量验证阶段**

不过，比起这次AI究竟解出了多少数学难题，我更好奇的一点是：这些结果究竟验证到哪一步了啊？

顺着OpenAI此次更新的GitHub仓库往下扒，有几个细节值得关注。

首先，OpenAI确实为四维光滑庞加莱猜想的证伪提供了Lean形式化证明。

但有意思的是，这份形式化证明采用的论证过程，与此次公开的论文还有所不同。

根据官方文档，它通过环面填充构造四维流形，再借助非阿贝尔单极子计数，直接排除该流形与标准四维球面微分同胚的可能性。

整个过程甚至绕开了论文中对Yamabe不变量的精确计算。

其次，这份Lean证明的覆盖范围也相当明确：仅针对四维光滑庞加莱猜想的证伪这一核心结论。

至于无穷多个奇异四维球面的存在性，以及其他几篇论文中的衍生结论，目前均不在此次形式化验证的覆盖范围内。

而且在此次GitHub更新的PR中，OpenAI还专门备注了一句：准备此次PR时，并未运行Lean和Comparator验证工具。

所以，形式化证明文件已经公开，但仍需等待实际运行验证及数学家的独立审查。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b25429a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGFbkkvJ4l7iaZZxpGs4Pia55gpt557qFG3DKYeicunYayb7IicRsPvwasFrX4cn2chC0zQTL0Q6Ug9M7Z53DcvLDsrjeUVk5icVPB4A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

事实上，随着AI产出数学研究成果的速度越来越快，类似的验证问题也在变得愈发突出。

截至此次更新，OpenAI的数学仓库中已经积累了736篇论文，涉及376组研究成果。

这些成果均来自一个尚未公开名称的内部模型。

按照OpenAI此前披露的研究流程，他们累计向模型提出了约4000道数学研究问题，绝大多数成果采用统一的实验流程，每项成果平均消耗约3小时的ChatGPT Pro级别推理算力。

目前，整个仓库约42%的核心研究结论拥有对应的形式化证明。

OpenAI也在仓库首页特意强调，应将这些论文视作原始研究数据，部分未经形式化验证的结果可能存在问题。

过去评价AI数学能力，大家关心的是它能解出多少道人类已经知道答案的题目。

现在，摆在数学家面前的，已经是AI源源不断交上来的、连人类都尚不知道答案的研究成果。

出题、解题、验题，三者之间的时间成本正在发生变化。

这次，就等数学家们批改这份465页的答卷了。

参考链接：

[1]<https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf>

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=30e0cf79&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557914%26idx%3D1%26sn%3D5e9d053b3c1e84fba6c0ea4de577589a)
