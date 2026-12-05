---
title: "英伟达护城河塌了？杭州大神8年手搓平替，CUDA在GitHub被「开源」了"
source: "创业邦"
category: "技术工程"
score: 71
published: "2026-12-05T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c"
tags: ["EwokOS", "KUDA", "CUDA兼容"]
---

# 英伟达护城河塌了？杭州大神8年手搓平替，CUDA在GitHub被「开源」了

媒体转述开源项目EwokOS发布KUDA CUDA兼容框架，宣称可支持英伟达、高通、博通GPU。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

## 内容

ASI启示录 2026-12-05 18:00 北京

以下文章来源于：新智元

**新智元**

新天终启 万象智生 All in ASI

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=123ee2f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcYfMwRADOvqJYibYrNOZoe7pAbeOf7wuDXsqg5HRh3Em8mMicQFUtLmVJVFeLlLDgCiau9l6UFnicKVH5GSSVSxLujVF5mmcTsr298gexqhyj7A%2F0%3Fwx_fmt%3Djpeg)

开源圈最纯粹、最浪漫的终极理想

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd06fdfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcYfMwRADOvojOXcVLVXiaS5jk9KzxvtnML40iaaS8NUad5BZljTGOhpiaGJA8uhIRM1D1gkuIIpRC9WvBxSM3KLMo7zSE1Npu7BowoIqD2kglo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D0)](https://www.huodongxing.com/event/5884849023300?qd=GZHDB)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bbf256bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FcYfMwRADOvq3wU99HOR8ehz9IJ8hnZU8b2D5weVVdpcM0NsH7rGdYDdicPHnPpwbVAKtQXibVN4ia8KFiaPuIDpApZFIh1l5XYoNqkGsPbY3mLk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**来源丨新智元（ID：AI\_era）**

编辑丨Aeneas、大卫

**图源丨头图由AI生成**

**就在这风雨飘摇的当口，老黄的CUDA，刚刚被「开源」了？**

这个最值钱的护城河，直接被一个GitHub开源项目直接「爆破」。

而且，还不仅是英伟达，连带着高通、博通两家的GPU，都被一次性开源，甚至还原生兼容？？

这两天，一个开源项目EwokOS在各大社区疯狂刷屏。

它还带着一套CUDA兼容框架，名字狂到没边，直接叫KUDA。

有网友在X上发出灵魂拷问：如果CUDA不再和英伟达深度绑定，会怎样？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82a620be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcYfMwRADOvpVhg3yhiaBVHEOhHjFPVWFPYUF0IZnm5UMeb2WvJjmEzicicj6j1eBn8I8gCCsuXqYnavwbpMSSQtDMpl2ceIbswugX2icib5cW11A%2F640%3Fwx_fmt%3Djpeg)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

顺手，他还艾特了两位开源顶流大佬：**George Hotz**和llama.cpp**的作者Georgi Gerganov。**

讲真，现在到处都是「三天速成」的套壳项目。

我们一开始也有点犯嘀咕：这不会又是某个蹭热度的「PPT开源」吧？

结果，点进GitHub仓库，把代码目录、提交记录还有文档翻个底朝天，我们彻底瘫坐了。

这是名为MisaZhu的大神8年手搓60万代码，写的让人膜拜的神作！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5447d589&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FcYfMwRADOvqibzSnLCYI5ajfNqNicMJiciaeRPqmR9SRJFbyBVwnxkvcIF3JjIZ5ib0uuIatROvbQT3CnOIMT1PsHultN2RoKTWJtXl69GA6toQY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**打开GitHub第一眼**

**我就给作者跪了**

点开MisaZhu/ewokos的主页，这几个数字看得我们肃然起敬。

首先，这个项目大神干了整整8年！

核心开发者Misa.Z，用了整整8年时间，提交了近8000次commit，独立写下了约60万行代码。

这个项目里，用的是84%的C语言+11.8%的汇编，剩下的只有不到1%的C++（0.9%）和Rust（0.9%）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aab39952&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FcYfMwRADOvqsRSxWOS0r526Q4NGSkrMTbjiaf8MFwelLuW4MBLkuNMFib2qeN29L1CjHtAic4BWg2xXgQBDm6ManRSWFOYia8le0akKPKcE6YUg%2F640%3Fwx_fmt%3Djpeg)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

这个比例，懂的都懂，整个项目压根没注水，写的都是纯血底层代码。

而且，这项目现在活跃得离谱，硬核的离谱，但Star也低的离谱！

这几天作者还在疯狂更新呢，刚提交了个高通8gen3的蓝牙后台服务，还给系统搓了个能看pdf的阅读器。

最最离谱的是：这项目没有魔改现成系统。

它的微内核、原生C库、网络协议栈，还有各种外设和GPU驱动，全都是作者从零一行一行手搓的。

在这个大家都在卷融资的2026年，竟然还有人花上8年，凭一己之力把从开机引导、操作系统、浏览器引擎到AI算力框架的全栈技术全部打通。

直接从0造出一个能跑大模型的平行世界！

这是一张惊人的清单。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=66dfccbe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcYfMwRADOvpk0nYTckROpdrlY3e1d8WRmWICicT4rRKXn63kfrBBJzAn63RScPcFzQ9X8pzPj2pMPQj48MA83ic1KicSwZXOYmrDybYC9pyXbQ%2F640%3Fwx_fmt%3Djpeg)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

甚至，项目还自建了应用生态，自带了web浏览器引擎、JavaScript运行时、SSH、Telnet、Mac模拟器、甚至红白机游戏模拟器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f3ed89e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FcYfMwRADOvrrONibQb5NH4jsYwUEF4tmRxaochjzrkAwyaPJXIJ2NFu8mHkIPOF1TTujP30plfz4KtRX2Es97fWeWvocePmjtyxec9TrLS2U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

贴脸开大的KUDA：

写一次代码，跑遍所有显卡

为啥英伟达能用CUDA和TensorRT筑起高墙？原因就是，代码，模型部署，全都死死和英伟达焊一块了。

想换高通芯片或者国产芯片？代价就是，要把所有CUDA代码推倒重写。

所以，大家选芯片时，不得不看谁能跑通所有软件。这，就是老黄最赚钱的秘密。

但EwokOS直接换了个思路：我不跟你玩应用层套壳翻译那套，我直接从操作系统底层掀桌子！

它在底层直接做了一个兼容CUDA的计算层，名字就叫KUDA，这是直接贴脸开大了。

这套框架分两层，上面一层是通用的：管你什么硬件，写代码的套路一模一样；下面一层是按显卡配的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf973b9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FcYfMwRADOvriaibVdvdnlucvvAmGhJeEgynFBThnr7pcVbol8tC82BKadUAgCgk2N8ZdYEExFNlmvxicu0NHBXBLbOibcLyhaOGAZltwRxfp8tE%2F640%3Fwx_fmt%3Djpeg)

结果就特神奇。

如果你没显卡，没关系，它自动切到CPU帮你算.

你用的是高通芯片，它就直接在板子上跑量化大模型。

你要是用英伟达自家的Jetson Orin Nano？它更狠，直接吃透英伟达的原生机器码。

说白了，代码写一次，啥显卡都能跑！

这不是破解英伟达，而是凭空造了个开源的CUDA平替！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fead9979&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcYfMwRADOvoA9ablAUicXNcIaMpNoZicQ9NRSDSib81FYDfk5fInjdzdakLmaCiaXB3clEtQFricwvYUaRD5icNPicJH9K4asMPO02JLMgAYRbTrsg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

反杀英伟达

干翻TensorRT和Linux！

而且，这个开源平替，快得令人大跌眼镜。

测试用的是同一台8GB英伟达Jetson Orin Nano开发板。

一边是传统的Linux系统，跑着圈内公认最快的llama.cpp和英伟达亲儿子TensorRT Edge-LLM；另一边，是EwokOS跑着自家的KUDA。

同样跑4-bit量化大模型，KUDA的解码吞吐量，达到了llama.cpp的1.46到1.53倍，甚至达到了英伟达自家TensorRT的1.10到1.48倍！

换到高通Adreno 690的板子上，跑Llama-3.2-1B模型直接飙到了每秒50个token！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8698b5ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FcYfMwRADOvp9YMoYY3DvsRv5bWWYMvjAq8QFDznhtQODfZr2dEAQLel6F052vlBPVu5HgYaJeYvzlEu9aGfnfFug1ia94nk3RYIZJOibFlW1A%2F640%3Fwx_fmt%3Djpeg)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

但这还不是最震撼的！

最离谱的一幕，发生在测试Gemma4-E4B的时候。

在传统Linux上，用llama.cpp跑这个模型，直接崩了，因为内存爆了！模型本身加上各种缓存，直接把8GB板子撑死了。

但在EwokOS上，一模一样的模型文件，不仅加载成功，还一路狂飙出每秒21.95个token速度！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=64d8bd69&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcYfMwRADOvpK3twB3PHknC0fF54ECF43Qf38KKYxadEiaedE7RpSGXxU2QiacgwicdJZVZjEZojcMIPFEFtEMjXSkpC7glbbBCcjWdJ89icocXE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

**同样的硬件，凭啥Linux跑崩了，EwokOS却能起飞？**

秘密就两个字：**省内存！**

EwokOS开机只占区区330MB内存，做到了系统的极致瘦身。

而且，而EwokOS让CPU和GPU共享同一份模型权重，直接把内存统一了。

在寸土寸金的边缘AI设备上，这1个多G内存就是命，能塞下更大更聪明的大模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=038f9bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FcYfMwRADOvoVnf78bjMV6JiaeOQuYpjIvTDYKic14TYTCnJYzgpetKxAVG58KDPZly8wD3yXbQnBfMwN1Iic5kmGE2pMw0vT2p5atL26bufABw%2F640%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e18f03d7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FcYfMwRADOvqic2UPm4flyvo6YTAKIgDxgibchl4X5sTEppm49AQ2UKCm6p90DWQKicXicCicerelzpedGptK7icUBLGsox6znEyrZJicAlPyicIpZR4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)重造系统：

Linux真的不适合边缘AI了？

问题来了：作者直接在Linux上写个驱动不香吗？干嘛从零写一个操作系统？

答案是：**Linux太重了，越来越不适合遍地开花的边缘AI设备了。**

在Linux的「宏内核」中，文件系统、网络、各种显卡驱动，全塞在核心里面。一个bug出现，大家全崩了。

**而EwokOS用的是微内核设计，就像拼乐高积木。**

至于显卡驱动、文件系统、网络、桌面界面，全都做成外面的独立小软件。

这样，即使跑AI把驱动崩了，系统也不会死，而且想怎么拼就怎么拼。

更绝的是，这系统天生就是给AI时代准备的！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ba9352e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcYfMwRADOvqeLJPFVuYben6ribJfy1B1OPr6tJ36Hg1Kav0UlbWMNhyLy7lNXc7uacKgVZfCthicrTpY9aP2tIaskAVib5GiaQiaLAKawBdia0RSo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

现在AI编程助手虽火，但面对几千万行代码的Linux内核，AI看了也发懵。

而EwokOS的内核极小、极干净，放虚拟机里几分钟就能走完全流程。

**也就是说，AI自己都能看懂这个操作系统！**

以后出了Bug，AI甚至能自己改源码、自己重启驱动，自己验证搞定！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf98ce52&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcYfMwRADOvoB1xnQCib71h5XRGrczb2GaZ60xO8Xt6M86iaHTib6o08GWrZTEoxVhgjrR1k7SUiaVibF2icpXYjWicHcyBjJaGG6CZuR9OsFg1LM8k%2F640%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2e12458&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcYfMwRADOvopt5WOppkg8CHGJwnYkedcFicJ9khibABrMl3zRkb05JZ1pyEoxRfXcbYFKdFsVMwMCeXRdibiaomc9j4oabnEYqW0cibbIXgiaVWLw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)英伟达还消灭不了

当然，让CUDA自由，并不意味着要消灭英伟达，也抹杀不了英伟达对生态的巨大贡献。

它的意义在于，让整个行业多一个选择；让CUDA这种范式，能够成为一种真正的行业标准，而不是某一家厂商的护城河。

明天英伟达的H100/B200会卖不动吗？那肯定不会。

但在AI时代，以后满大街跑的机器人、无人机、AI掌机、智能眼镜、边缘盒子，都跨不过这个难题：Linux太臃肿，端侧芯片太割裂。

大神这个项目告诉我们：完全可以用一个轻量的纯血微内核，配上一套全开源的图形和计算栈，把英伟达们的硬件底层直接拉平。

从此，不看任何巨头脸色。

这也是为啥网友看完会第一时间艾特GeorgeHotz和llama.cpp作者——

这玩意儿，就是开源圈最纯粹、最浪漫的终极理想啊。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=776b167c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w4kibIzaicuHFcehC0xAQJkwXQlMIl3OGSCIN5wqB7mOUyuXMGIDU3r8RzxP7pcqppn01aGicehFicq8g%2F640%3Fwx_fmt%3Dpng)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b2ec790&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w4vwgRlwq2uFGLSGoGz6vrxSDBwlvePGicDdY5wNIbIJpHx2MDNRHyibiaCsmSCbUusybibPytLRrTtDQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%23imgIndex%3D16)

![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650899221&idx=1&sn=471564da536d3d06670b3930c708e34c)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68952d71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FcYfMwRADOvpBMPHZ8jdTIDnEP8FDdAWSRjs4zzTjFW961KfXPLQndrLfonCp5GRYcrfJx0zlanLN6Dp7OdozPyic4V1s8CE8ayickDugSniaQc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D19)](https://www.huodongxing.com/event/5884849023300?qd=GZHDB)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dded3d1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcYfMwRADOvoje4MU5INzctlHcmdZM8mxIgd9ibLtEhUCh7mHQqMZjyFEe02ajrTzJhCmlUApiakkicqukgMmcUBHBqt05fIzXygH6SVE2icRBLU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D18)](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650895892&idx=2&sn=67e3f62bb23567c0faac9824e851ffe1&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c612a1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F03KNO9Fib2w6XowUDme4ZRQLYcNZwLlPZkxEYObRHrKKvYXjLDOgHDhiaoRKeibYvqg1GjCrCicOELwqBovD7jm2Sw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%23imgIndex%3D17)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6113bdb0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTAzMjc4MA%3D%3D%26mid%3D2650899221%26idx%3D1%26sn%3D471564da536d3d06670b3930c708e34c)
