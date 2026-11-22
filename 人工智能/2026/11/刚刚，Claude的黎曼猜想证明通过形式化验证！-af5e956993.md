---
title: "刚刚，Claude的黎曼猜想证明通过形式化验证！"
source: "大模型智能"
category: "人工智能"
score: 86
published: "2026-11-23T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557806&idx=1&sn=63f8bb640048b5191fbcdb878a9ebf9d"
tags: ["黎曼猜想", "形式化验证", "Lean"]
---

# 刚刚，Claude的黎曼猜想证明通过形式化验证！

Lean与Mathlib社区确认，Alpöge与Claude合作的1700万行黎曼猜想证明代码通过形式化编译验证，5个核心定理全部过关。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557806&idx=1&sn=63f8bb640048b5191fbcdb878a9ebf9d)

## 内容

大模型智能 2026-11-23 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dca8fb67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTw6k8MYcQBfCM6H5RTFHsv4kX9J882lEI6tyq2XSHibTBs9MlCNfmozPseHZCGkL5rWJH9XsXeLyrCeGunk6bYI8icXcricS8T2gg%2F0%3Fwx_fmt%3Djpeg)

Claude也参与了验证

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 量子位

作者 | 克雷西

Claude参与给出的黎曼猜想证明，不到24小时就通过了形式化验证。

深夜，Lean和Mathlib两大社区联合发声，**正式确认Anthropic数学家Levent Alpöge与Claude联手完成的这份证明在形式化验证层面全部过关**。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=25b38c22&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FA6fTew8FFGEIZEp6icSOLicfdVeOlysML8iaS1mBqFrBGj0RT23oY8Wsbf5sCpX1er9EJ3cHaYp1F6WXNy6DZhlIZSqHOr1p7xZMe9a5auhJhY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D0)

刚放出代码时，全网还在对着那堆庞大的Lean文件将信将疑，没人敢信AI参与写出的证明真能经受住独立核查。

一夜之间，全球数十名数学家和开发者架起上百GB内存的服务器，把175187个代码模块从头到尾硬生生编译了一遍。

麻省理工学院数学家Andrew Sutherland放出的验证日志彻底砸实了结果，所有模块零报错通过，且仅依赖Lean的三条标准公理。

在这份代码库里，一起通过形式化验证的共有5个核心定理，连针对广义黎曼猜想的证明也一并过关。

而且，**跑通整套核验流程的工具，背后同样有Claude的身影**。

***01***

**Claude的证明，Claude参与验证**

Lean与Mathlib社区发布的这份联合声明，获得了Lean FRO和Mathlib Initiative两大机构的直接背书。

声明确认，Alpöge与Claude合作完成的1700万行黎曼猜想Lean代码库，在形式化验证层面满足全部必要标准。

具体来说，这份声明直接给出了四项核心结论：

黎曼猜想的**数学陈述本身没有问题，Alpöge的代码库能够完整编译，代码证明的正是这个正确命题，且这份Lean形式化证明在逻辑上有效**。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=81708bdc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FA6fTew8FFGHtePX8B6jsnoh50DNKwQAwbS6sa86lZB2SkXf4G5iaUHM7PatBvBRn057m2sD46hXCu3NbUYiaib6fhialyBEF02IpAcNRRgRSTZI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D1)

关于命题描述，这次验证的对象采用的是Mathlib中现成的黎曼猜想定义，此前已经过Lean专家和数论专家反复核验。

代码编译则是最具考验性的环节，1700万行这个体量太庞大了。

啥概念？整个Mathlib社区多年积累的数学库总计不过250万行。

这份代码库的体量接近整个Mathlib的7倍，单人完整复现需要消耗约100GB内存和70GB硬盘。

就更不用说人工阅读验证了，据说1700万行Lean代码相当于25万页纸，哪怕人能一目十行过目不忘，花费的时间依然难以估量……

即便门槛如此之高，全球仍有数十位独立验证者连夜完成编译，逐字节核验了8322个Mathlib文件与378个依赖缓存，**所有人各自导出的原始证明文件哈希值完全一致**。

哈希值一致，就意味着大家在不同机器上复现出的是一份一字不差的产物，没有被中途篡改或掉包。

编译完了，就要确认Claude写下的代码，是不是真的在回答要解决的问题，没有在1700万行里暗中偷换定义或夹带私货。

社区专门编写了仅导入人类审核版Mathlib的独立「挑战文件」，动用comparator和con-leche两套工具与Alpöge的证明逐项比对，**确认代码证明的正是Mathlib中公认的黎曼猜想及面向所有Dirichlet L函数的广义黎曼猜想**。

公理审计也同步完成，5个核心定理仅依赖propext、Classical.choice、Quot.sound三条Lean标准公理，**未引入任何额外假设**。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8791f71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGEB57yQeZjIn9RRPZxKCZcF91CgqiaDgDpL4CxHIY5lQLmXkhnpzuAa8E1lQ0uZZwoTnvyPOo2icXeuDmHkUtVKWicUA7LtoC5m8M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D2)

最后一关，是把编译结果导出为61.6GB的纯数据文件solution.ndjson，彻底剥离原始源码，送入四套不同编程语言编写的独立内核交叉核验，确认证明在逻辑上有效。

* Rust编写的独立内核**nanoda**动用80线程运行27分42秒，完整接受了导出文件；
* **lean4lean**逐一复核了全部175187个模块，其中5个模块触及默认步数上限，调高上限重跑后全部放行；
* 官方内核回放工具**leanchecker**对全部175187个模块的逐一检查同样实现零拒绝；
* 独立内核**con-leche**在64线程下用3分15秒审完了全部146.8万条声明，同样零拒绝。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a742b86a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FA6fTew8FFGEEFUV1y635gia9ZeHz3dppuVpGzEzyPYhibynhJvIWVVN1qqFZ2PnUzTRHgzFqGBDZJbu3EIyd13ibXciaBdsn44LTJibTa4ibITM6c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

为了排除Mathlib中黎曼ζ函数定义本身存在疏漏的可能，MIT数学家Andrew Sutherland还将Alpöge的证明与独立的Robin1984形式化库拼接。

在全程不涉及ζ函数的前提下，Sutherland让机器直接**跑通了关于整数因数之和的Robin不等式与Lagarias不等式的形式化证明**，从初等数论的另一条等价路径完成了交叉印证。

数学界此前已经证明，这两条只涉及整数因数加减的不等式与黎曼猜想完全等价。

以Robin不等式为例，它断言任何大于5040的整数，所有因数加起来的总和都不会超过一条由欧拉常数和对数决定的上限。

哪怕Mathlib里对黎曼ζ函数的定义真藏着什么疏漏，一套跑偏了的证明也绝不可能顺带推出只算整数因数的结论，机器直接证出这两条不等式，等于绕开ζ函数本身，给黎曼猜想的形式化证明又加了一道保险。

跑完这四道关卡再回头看整套验证链路，**里面处处都有Claude的身影**。

审完146.8万条声明的独立内核con-leche，编写它的正是Claude。

在Lean FRO工程师Joachim Breitner的监督下，Claude不仅写出了con-leche的代码，还完成了它的形式化一致性证明。

而在Sutherland公开的验证日志顶部，署名那一行也直接注明，跑完这整套核验流程的工具，用的还是Claude Code。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6347c98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGFTQnLy2ib7nOy9tEahRb9OF4MH3K1f4O1UTT6ia2N4Bmu8SAtt2BhRtDSbaMPCqlpjs99nYnCubNTTAa4lMQvlUia8SuxjSGOpa0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

参与写证明的是Claude，造验证内核的是Claude，跑审计脚本用的还是Claude。

从答题到监考再到批卷，Claude几乎把整个考场全包圆了……

***02***

**验个代码，为什么要连过四关？**

短短一天之内，社区为何要拉出这么多套独立工具、动用如此庞大的算力走完这四道关卡？

因为“代码能通过Lean编译”，早就不足以让数学界买账。

前阵子OpenAI集中放出722篇AI数学论文，附带Lean代码的约290篇中，近38篇根本没有陈述主定理，另有3篇未做形式化的论文因符号错误撤稿。

不止代码本身容易掺水，**Lean官方证明内核此前也接连被挖出过两次漏洞**。

Lean创始人Leonardo de Moura曾在博客中披露，AI极其擅长发掘软件漏洞，OpenAI审计Lean代码库时就挖出过多个可靠性缺陷。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=825da7f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGEp09WviajsIQicSWLyKR1lZ2x3dmONuvIjwohANMYa1iaH5fYzyibibia6sHvZusyyBol04Aq6ueqssqmOObEmjzNoMGSONsbWkKhIM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D5)

正因如此，伦敦帝国理工学院数学家Kevin Buzzard几天前专门立下了四项标准。

* 一是**形式化陈述与原始数学命题的等价性核验**（Statement faithfulness），专门检查主定理陈述（headline theorem statement）是否与数学界公认的定义严格对应，避免出现“题目写错却照样通过编译”的乌龙；
* 二是**独立环境下的可复现全量编译**（Reproducible compilation），必须在隔离沙箱与干净依赖环境中跑通全部模块，排除本地环境污染或构建失败。
* 三是**命题隔离比对与公理审计**（Theorem statement comparison与axiom audit），审计全部依赖公理，彻底堵死AI的后门；
* 四是**多独立内核的可靠性交叉核验**（Multi-kernel soundness verification），专门防范代码利用Lean官方内核尚未暴露的可靠性漏洞。

Lean官方联合声明里的那四项结论，正是逐条对照这套标准做出的验证。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=270c0ff4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FA6fTew8FFGHTC2TauuQtqK0icS1xoBliaq5FNqCOZ1xicib6DIrcyx80NCRgD09SPhLqibHlpXXCuz0rBb3afaJKQOSkP9hUxWKz2wXuaPH268qg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D6)

也正是在这套体系下，con-leche是不是Claude写的，根本构不成软肋。

它自带基于集合论模型的形式化一致性证明，为防范Lean编译器自身存在缺陷，Lean团队还将其翻译为Rust版本con-ron，并用Aeneas工具证明二者逻辑等价。

拍板放行的也远不止con-leche一家，Rust编写的nanoda、lean4lean与官方leanchecker在同一份剥离了源码的离线文件上全部给出通过结论，这才支撑起了Lean与Mathlib社区的正式联合声明。

***03***

**数学界，开始用AI“翻译”AI**

这场不到24小时的验证，把数学界延续数百年的顺序彻底倒了过来。

传统数学研究必须先由人类理解、写成论文、经历漫长的同行评审，才能进入公认视野。

这一次，机器抢在全人类之前完成了形式化验证，留给数学家的却是1700万行没人翻得完的Lean代码。

Alpöge在4页说明文档中提到，他曾尝试让Claude将证明转为自然语言文本，篇幅直接超过25万页，连他本人都尚未消化其中的全部推导。

25万页，够一个数学家从博士读到退休。

陶哲轩在博客中感叹，从初步分析来看，这份证明似乎调动了朗兰兹纲领和算术几何现代发展的全部力量，消化它需要相当长的时间，好在这一次至少还有一位人类作者可以沟通。

怎么消化这份证明？学术社区已经开始用AI反过来拆解AI的代码。

答卷和批卷全干完之后，AI现在还得顺手给人类当一回讲题老师。

在陶哲轩的博客评论区里，研究者Manvir Jaswal动用Claude Fable 5.2和GPT Astra 6.2反向解析Lean源码，梳理出了Bost斜率不等式、弱化版Vandiver猜想以及局部朗兰兹对应等主干路径。

另一边，也有研究者借助AI将代码库压缩成43页的读者指南，试图先为人类绘制一张可读的路线图。

写证明、验证明、讲证明，不到24小时，数学研究最硬核的三道工序全被AI串成了一条线。

*参考链接：*  
*[1]<https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>*  
*[2]<https://math.mit.edu/~drew/grh/>*  
*[3]<https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/>*  
*[4]<https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/>*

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=879ba97f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557806%26idx%3D1%26sn%3D63f8bb640048b5191fbcdb878a9ebf9d)
