---
title: "突发！黎曼猜想或已被Claude 1700万行代码证明"
source: "大模型智能"
category: "人工智能"
score: 87
published: "2026-11-22T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557799&idx=1&sn=8fbe2ec5c749afbad7b1c8859f4f2ae6"
tags: ["黎曼猜想", "Claude", "Lean形式化"]
---

# 突发！黎曼猜想或已被Claude 1700万行代码证明

媒体转述Anthropic数学家Levent Alpöge称与Claude用六周完成黎曼猜想的Lean形式化证明，代码共1737万行。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557799&idx=1&sn=8fbe2ec5c749afbad7b1c8859f4f2ae6)

## 内容

大模型智能 2026-11-22 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52fc925d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTzrAVTKa0YLoNNbgTe6K7kuhKH0AppqAvh8KJyGuVL9Qiaa5cccwyia36lNBia4Y30KeAkk5R5uN87vdecuOqVgRpJjqfy04XrWYM%2F0%3Fwx_fmt%3Djpeg)

### 图片

大模型智能｜分享

来源 | 新智元

编辑 |

悬了167年的纯数学头号难题**「黎曼猜想」**，迎来了一份震动全球的证明声明！

就在刚刚，Anthropic数学家Levent Alpöge宣布，他**相信自己和Claude已经找到了黎曼猜想的证明！**

甚至，同一套方法还能进一步拿下**广义黎曼猜想！**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7148efe7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVRu95HEfwTjOcQSMX2ZJywiad38sgzTstcCsNscCCufNgDe3EcQIN8YYgYvr4Rx5Jx9MwZySQVz70yzp4mbx5rIicjEoP50JIcM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

**整场攻关只用了大约六周。**

用他的话说，冲到终点线前，Claude远远甩开了他，**「在终点线前飞了起来」**。

其中Claude给出的一行关键设定，更是**足以让同行数学家「惊得从椅子上摔下来」！**

要是把推导过程全用文字写出来，**AI生成的草稿已经超过25万页。**

所以他干脆没写论文，**只在网上放出了14个分卷、共1737万行不带任何假设的Lean形式化代码。**

Alpöge坦言，**连他自己都还没吃透整套论证周边的全部数学。**

不过只要这批Lean代码编译通过、题面没写错，**几天内就能见分晓。**

纽约大学数学教授Scott Armstrong第一时间把说明转上X，整个数学圈和AI圈瞬间炸了锅。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f6aa09f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXCselEfVQicZK1iatibpnJLmQ1gibL9GdcpBjicawhicAMfDsic39TNpKGjwLtODEXnPgk7NribLEAGibyLUG9QnDIkcequtU2pQiaib1US0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

一旦核验过关，这道悬置一个半世纪的难题将在人类读懂之前先被机器判完卷。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f90eabae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUY1foo66xuDKpcR7GgN2qPlBsW7neYVguQ8wpEcmIPf0FbsIMwRv9CoSib6lxFaKicjeL9d93CbVSXUJsXqwibdxbHUls726dLZs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D5)

上下滑动查看

***01***

**草稿超25万页只交了1737万行代码**

攻克千禧年大奖级别的难题却只交代码不发论文，是因为**AI****写出来的文字草稿根本没法读。**

Alpöge在第2页脚注里透露，Claude给那部25万页的巨型草稿起了个名字，叫**「广义黎曼猜想之书」**。

他翻开书里的定理1看了一眼。

第一句话竟然从**「因为实数可以比大小，若σ不等于1/2，则要么大于1/2，要么小于1/2」**开始写起。

这种连基本常识都要从头啰嗦的草稿发出来毫无意义，**一切以Lean代码为准。**

把这14个压缩包下载解压后，合起来足有228MB，**里面装了175,187个Lean源码文件。**

全球数学家攒了好几年的官方基础库Mathlib4总共才210万行。**这一道题的代码体量，超过了整个官方库的8倍！**

打开工程顶层的`Main.lean`源码，**第4行主定理直接调用了Mathlib库里现成的黎曼猜想标准定义。**

紧接着下面几行，又写明了针对狄利克雷L函数的广义黎曼猜想。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b79ceab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYV0lOrN8mQW2EhGaP1QpMdvRWhtjcYNusCPbibEIP3x0JUvKVOJTLVRKh72zPCibLccOPf8icTnY09vibkG447Cn0Ujqfr8Y9ThoX0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D8)

说明挂出不到一小时，挪威学者Kristian Muri Knausgård与普林斯顿学者就贴出了用GPT-6.2 Astra扫描代码的结果。

评估显示，**主定理和广义黎曼猜想的题面陈述全部写对**，没有把猜想偷换进前提假设。

**十多万个模块都能从主文件顺畅连通，全库扫描也没发现任何代表跳过证明的****`sorry`****占位符或自定义公理。**

**OpenAI的模型就这样先替Claude查过了题面。**接下来只要有人把这上千万行代码从头跑通编译，结论就铁板钉钉。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=856c13d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUzeCia6NdksKzFDEYPrjU8kuONnbHScSPQ4a1t5GNKwC14KDxZcR1RrNhdoxns8opliaoqUgyFa3FV0lum5mCbD8tfHDxAQ7Fls%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D9)

***02***

**从67.2%到六周冲线一行公式惊呆同行**

这道题由德国数学家黎曼在1859年提出。他猜想控制素数分布的ζ函数所有**非平凡零点**，**实部全都等于1/2，整齐排在中间那条临界线上。**

数论里有上千条定理都得靠它成立才能站住脚，**克雷数学研究所更为它挂出了100万美元悬赏。**

过去一百多年里，没人能证出100%。数学家只能退一步去算至少有多大比例的零点落在线上，**纪录一直卡在41.6%。**

三个月前，Anthropic工程师Jarred Sumner靠不断输入「继续」「相信你自己」给模型打气。

那次测试调动60个Claude子Agent，**一口气烧掉了3100万输出Token。**

那次尝试**一口气把零点在线比例下界推高到了67.2%**。当时在内部负责验算把关的数学家，正是Alpöge。

在那份8月报告与17页配套论文里，Claude把经典的Weil显式公式限制在有限维空间上，**将零点分布转成了一道厄米矩阵问题。**

随后它用一条秩与迹的不等式，同时卡住了线上的正定方向与线外成对出现的零点。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6a301cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWT8U8C8fhYiaqcm8lKps64z0MbXAwfy36p6K1tB0KXrnWwGaV9ibywPhepOnOsGIkOfL2J6lXJXiaBsxKWLia5eRibI2xlzzs52ibuU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D12)

六周前，OpenAI一次放出722篇AI数学手稿，把无零点区域推进到实部大于7/8。

Alpöge在本次报告第2页专门夸赞了OpenAI团队的品味。

他从对方悄悄放进的Siegel零点论证里，**一眼认出了「不带重数的Stepanov方法」。**

结合自己手头掌握的Weil与Deligne符号证明，**他当即带着Claude向100%发起总攻。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bf934e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVicXWN112Ud8vQyg6FSG0RptVEhOEOfIZgrwmFNtEb3F6uictqHoE6q5qcZ2jqn7Arjftft8lz1qiaeIyPGY72icJJOuiawib77Wpvk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D13)

在把整数换成多项式的**函数域**里，Stepanov早就证出了黎曼猜想的对应版本。

那套方法靠对多项式求导，凑出高阶归零的**重数**。**可普通整数没法求导，这条路在经典黎曼猜想面前堵死了几十年。**

前半程，Alpöge先在简化的玩具模型里把两条思路捏到一起带路。

为了绕开求导，他们改用数论里的**theta提升**，在不同对称群之间转换自守形式。**每转换一次，就能替整数攒出1份重数。**

到了冲刺阶段，Claude彻底接管了比赛，给出了一行**足以让同行数学家「从椅子上摔下来」的神来之笔。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=294474f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVmkkZPAtFiacYKI4MAtJIJLl07WSrTWYmiclvbuVGQxfhmXh4q5auKyUas4BzJWGtFJxMnp7fJS0PvCh31qMmEEKbIJNoUTMfVI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D14)

面对长度为X的**von Mangoldt素数求和式**，Claude给出的建议是，**把theta提升的链条长度设为√X！**

数到X为止的素数时，黎曼猜想给出的误差恰好控制在√X量级。**Claude挑中的链长，一步就踩在了最核心的尺度上。**

报告第3页披露，他们在正交群O(2,n)上构造出**「原生自守」行列式拿到2阶重数。**

接着又在脚注3里连续迭代k次Parseval等式，**锁死主项与余项相反的符号，封死了逆根相互抵消的可能。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=733de0d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUvxY2Yf0uklImOn1KBUBdVjfEy53HFUAfNNjMV2yDHRP6ja6mr7MyrNCPzP8FdMdP9S8nx05PaJrb33lYQGNPvz8rFpfBogQw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D15)

至于后半程的高阶群自守形式与弱化版Vandiver猜想，Alpöge自认年少偏科并不熟，**那一块完全成了Claude的主场。**

按Claude从工程里整理出的20步时间线，攻关从10月6日起步。

到了11月15日那个周日进度突然狂飙，**一天之内连过8关，次日便写下了代表广义黎曼猜想的最后三个字母，GRH。**

***03***

**深夜私信Dario**

伊利诺伊大学芝加哥分校教授Lev Reyzin在X上的感叹，道出了很多学者的第一反应。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=328d5d98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXUoiba8NqjKKYO5SyM7srYNyLJ2BXhDoibdyia8oTQtibEkRgJ2LRqOLXCBzia0f7kEElEZTMHFPvv9fSpqlICEfCSbyfcEaicnbCN8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D18)

敢拿黎曼猜想开玩笑的人每年都有，**但Alpöge的履历摆在那里，全网没人敢轻视。**

他本科毕业于哈佛，在普林斯顿师从菲尔兹奖得主Manjul Bhargava拿下博士学位，随后入选哈佛学者学会青年研究员。

加入Anthropic前后，他刚与Bhargava等人联手**解决了悬置百年的「数域上的希尔伯特第十问题」。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=27295d1a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUtKSpCK5ibE7EqxdyU2gFMMf3DHX6rVLEQr2NMgqnm5SiajMjZhwRhsYPFU5N9TGWQCCKvUQ1ga7kUjDSyGw1RUDfP1MsXzsoOg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D19)

GPT-4问世后他转回计算机加入Anthropic。今年7月，他又和Claude Fable找出三维反例，**推翻了提出87年的Jacobian猜想。**

11月15日周日深夜跑通黎曼猜想证明时，**正撞上Anthropic筹备2万亿美元上市敲钟的静默期。**

坐不住的Alpöge连夜给CEO Dario发去私信：**「假设，如果我拿到了……」**

跟公司高管及Bhargava、Peter Sarnak等数学泰斗商量过后，**一刻都等不下去的他干脆在上市第二天自己贴出了这份说明。**

Alpöge直觉自己这份千万行代码的证明也会很快被大幅简化，并承诺之后会写出一份人能读懂的版本。

从欧几里得到黎曼，人类一直是先想透数学结构才能写出证明。

如今AI给出答案的速度已经跑到了人类理解的前面。机器几周交出的答案，人类或许要花上几年才能追上。

参考资料：

<https://alpo.ge/remark.pdf>![](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557799&idx=1&sn=8fbe2ec5c749afbad7b1c8859f4f2ae6)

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=706a347a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557799%26idx%3D1%26sn%3D8fbe2ec5c749afbad7b1c8859f4f2ae6)
