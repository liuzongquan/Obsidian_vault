---
title: "所有人都在学 Opus 写代码做视频，其实看错了重点"
source: "AI产品黄叔"
category: "人工智能"
score: 68
published: "2026-10-23T15:28:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451430743&idx=1&sn=37e790912b67a3f317577d2f3a620fc3"
tags: ["Opus 5.5", "代码生成视频", "MG动效"]
---

# 所有人都在学 Opus 写代码做视频，其实看错了重点

KOL分享用Opus 5.5写代码批量制作知识类动效视频的实践经验与涨粉数据。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451430743&idx=1&sn=37e790912b67a3f317577d2f3a620fc3)

## 内容

原创 AI产品黄叔 2026-10-23 15:28 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=23d9cb9f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGmf3u1N8c4iae3Ricyq8H86ZcqxzUL5vL3W9icQBLDxtK0755dsQvmoWvGrTPUapATj6rEnzacTtXGe67Gn3UrW0D9xAGKNibMfR5Y%2F0%3Fwx_fmt%3Djpeg)

别问，问就是赶紧用

最近抖音上有一批视频，刷得特别猛。

名字叫 vibe 知识大赏。讲信息论、讲熵增、讲缘分，深色背景，线条和数字跟着音乐一起动。

电子智人讲信息论那条，140万赞。还有一个账号叫比特新语，全网都爆，迅速积累了上百万粉丝。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=5efa7b5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGn90u7MyicqDmRfLkSbic02OuCiab1SHm4lVQM3zQ9icQyS4pKiboYX1IomHPcNzCYfCIay8j10GDrXaxKxhVTPCzZLoIR3n4oic1t5c%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=42d1cb4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGl8QAia8Jk5ukX2PZAdx6ee8Nyr10YkPIjBaMqAJ9R4yzYaS0RiaHFYDMvwJRJquYFnO2CLJu4pKv7xQfQBJwsArRgw1Z5liah4Kk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

它们有个共同点：一帧都不是拍的，也不是视频模型生成的。

是 Opus 5.5 写代码做的。

　ㅤ

我自己这一个多月，也用 Opus 5.5 做了 30 多期视频。访谈解读、概念动画、四渡赤水那种 3D 地图，所有的视频都是它完成的。

　ㅤ

Opus5.5带来了巨大的时代机遇，堪比Sora对视频生成模型的影响。

Opus5.5 + Coding Agent + 视频生成，更对原本的视频创作带来了颠覆的改变。

　ㅤ

# 背景

　ㅤ

介绍下为何我来讲，方便大家更好的了解。

　ㅤ

从9月底Opus发布后，我开始大量的使用它来（包括用来Coding，但绝大部分是用来做视频），国庆期间也没停：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=89a28d65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGnhYsYpicGNyTq8rhS0ho0ttpO6xOOufMaooR4LYwXuicX1BcyHxCzzNyLDwk2AUGibwia9vD6zHSdXqpde7yGexGEkxzuH7JcyucU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

投入到甚至连Agent社群的教程更新也没有心思去做，社交媒体几乎没更新，全情在玩Opus视频创作，因为太好玩了，做的一些视频也获得了大家的点赞：

### 待补（视频号 四渡赤水）

<https://weixin.qq.com/sph/Aj7AtaZzKy>

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=db37f742&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGn2WhWhAqQ2zZE83ick1LPg6vMQu987d6jnSZxg0Xsib78nZM1UcAev5iapoEpDuJuicibL89piaCmrO0bRKj3tAylicX1LVgIUxiaDU8o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

到后面，干脆用Opus5.5制作的视频，发到视频平台上，这个账号从10月6日开始0粉起号的，2周多的时间，也涨到了2000多粉丝，做出了一条1万多点赞的视频：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=17d611a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGnDaSGeX3QsSn8B1jaiaF8cMnm2T4CsHEpxdDcibtksScYRfN0cbVpLReW9clxezkw34s48a1tpxkE7LrBxM36bVwZFmW6a6770A%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ffbaf9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGnHEGvRE0riaFibxHAibVWh0IaFm7TiahOXKn5nASmrv3DIJUr3TEG5EMwkrIrQOyMxjjHeGjcwZHZ3GMHeLfoDib5xKJJM7nlPCgI0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

比起那些酷炫的代码渲染的视频数据上是要低很多，不过我觉得很满意，首先这些内容长度基本是10分钟以上的，其次它更代表了一种新的可能。

　ㅤ

熟悉黄叔的朋友知道，我在AI大浪潮里，多次提前重注了数次小浪潮：

去年初发布《AI编程蓝皮书》，全网20万+的学习用户

去年10月底开始在社群教授Skill课程，国内在今年1月份才开始火热

　ㅤ

在9月底，我已经在社群里多次强调Opus5.5是奇点，可惜真的能理解并开始执行者寥寥，这也让我非常感叹：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=e210f9ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGkvFicFHyq4cciatoibEVkD5xpQd85C3WVwyenzCqViao5iaHsbDQ1rOXkFkSNewF8ECjbgX8Ou487Sx8Pia8hjoIoAx24yBARiaXCDb8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

所以，我是超级相信Opus5.5会带来颠覆式机会，且自己真的花了大量时间精力投入进去，还在内容上面拿到数据的人。

　ㅤ

我也给360、YouMind、荣耀手机等做AI产品顾问，想和黄叔交流的，可以加Product2023

　ㅤ

下面，来给大家做个当前节点我的系统性简要思考：

　ㅤ

# 原理

　ㅤ

原理的话大家直接看下面的视频，黄叔用Opus做了一条，相信大家看完就可以很清晰的理解，为何Opus可以做到了：

　ㅤ

## 待补（视频号 Opus5.5做视频）

<https://weixin.qq.com/sph/A7De7FPMzm>

　ㅤ

这里文字部分我不细说。

　ㅤ

主要讲两点：

　ㅤ

第一，Opus对于卡点是非常厉害的，Renoise&Youware的明超平说到一个细节：

在过去，厉害的剪辑师才知道视频帧要比卡点提前一帧，因为大脑处理声音比处理画面快，所以要让画面先走一步。

这一点Opus居然知道！并且做到了。

　ㅤ

这回答了为何Opus做视频那么厉害，特别是Vibe知识大赏里面的开智小曲和整个画面的配合，非常到位。

　ㅤ

第二，Opus 5.5 是第一个让我觉得能“调度”的：同一秒里，十几样东西各走各的。而以前的模型用Remotion和Hyperframes这些框架写出来像会动的 PPT。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ccda6eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGmDQevAEQVg7pjmMIqJ8OL6OQZJ5h709pibUyYs8oMrkZrMbJWBayXM31xZzOklNAsT27YRdictD5R7OJrMIl0mgNfDLNxXjjvEY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

还有其他挺多技术细节，科普大家直接看上面的视频就行，文字就不细说了。

　ㅤ

# 颠覆

　ㅤ

有了这么强的模型后，那视频创作带来了哪些变化呢？

　ㅤ

我觉得有这么几层，用几个小问题来串起来

　ㅤ

## 01 Opus做导演，人来判断和检查

　ㅤ

前几天去北大汇丰商学院分享，鹏哥接上我，在开往学校路上的30分钟，我就下了一个指令：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=935c888f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGmqgIoehPr6Nl798abicBFMRfR0Uja3HTtg5kmEAcUrOWJ1ptr8ia4ZviapiaujicCufCWV0OGCVGFR2UQ0yJZXRGrZTadM4roGPz7k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=4530d91a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGnKDST1eRgxVVH6TC2DZky8gkHkpRykxwib2DFhsAWJg5gQxAw5eA87lTrJzTVibLRHGM1PlQzHKM3ofxtNkoF3BzCjM3xOicxUJw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

总共对话了两轮，一条1分钟的高品质的宣传片就出炉了，现场大家都很震撼。

　ㅤ

可以看到，提示词非常简单，Opus会自己去搜索和下载视频素材，自己去卡点，完成剪辑，最后出片，整个过程就30分钟。

　ㅤ

下车后我给鹏哥看了眼，他也觉得非常惊艳。

　ㅤ

这就是Opus自己就能做好导演的逻辑：既然Opus这么厉害，为何不充分发挥它的创造力呢？

　ㅤ

当然，现场叶老师提了个细节错误问题，这就是人仍然需要用经验来校验AI的专业度的原因。

　ㅤ

另外，比如黄叔自己做的抖音号：黄叔讲科技，通常是2h的长访谈精剪成10分钟的视频，2小时的内容加上搜索带来的上下文，估计4-5万字，如何挑出2000字，是需要你来判断的。

　ㅤ

但，到了Opus5.5的水准，人必须要学会退回来，做Opus的贤内助，或者说引导它去创造出自己内心想要表达的视频！

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=0fb6fd11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGnbDk9KMOZ3ibq57a0c8AkXA2DColf2PDdXQWK8NtE54bJPGaliaLib6Z9k1nnyIKXex8POsUiahicDekUOrLAEKfd3S2YCya11CMG4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

## 02 不止代码做视频，更可以视频生成+各种素材集合

　ㅤ

Vibe知识大赏，全部是用代码生成的视频。但我在一开始就没有走这条路。

　ㅤ

背后是一个更加深刻的洞察：这类视频太密集了，肯定会像一阵风一样，因为新奇引起，也因密集而被人厌倦。

　ㅤ

所以我的逻辑是，在广度上做更多的尝试，比如最新一条黄仁勋的访谈：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f60cf7fc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGlYG2FblDm3j9q7GVficE1shUaoswD8nkvHtJQhmkrz3Lia2tz2OCtgqjvd7uOiciayJQjP4ps25xRUSwSzonmGicoonyWp9iaegAiay8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以看到Opus会做遵循SKill的指引做几件事：

　ㅤ

当前视频的下载

更多视频素材的下载

建立镜头索引

外部继续寻找更多上下文

　ㅤ

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9a62a68&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGlck83yDhTMfMhGUC1E8mhSJdRh60wy8oZMEUg8c3ibU2ldl7ibZ8iaJZ7MDuQoRBO8kOOWT8bPaHKaibN2xialZicZpFJZH55NicM30Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

素材搜集完后，Opus会梳理出适合的一条叙事主线，用于串联出一条10分钟的解读视频。

　ㅤ

看过奥德赛，诺兰的电影会知道，其实他一直在表达一个自己心中的故事，相当于我们上面提到的叙事主线，其他所有的一切都围绕着这条故事去展开。

　ㅤ

到了这里，相信你可以理解，代码渲染、Seedance or H3生成的视频、真实视频素材，所有这些，都是配菜，Opus作为导演，都可以把他们串起来！

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=4442b9a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGmutwzQpOM5Dia8FphmXkGR2ylWG9FlFLn8HPeSS2bleYO5xUq8F9gBNZYRYL44bbNZm3L7bYRK34ibZoZ4hfibWlibPfmfBT4zOa4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

如果只是看到代码做视频，那眼光太浅了，远远没有理解到Opus作为导演的精髓！

　ㅤ

## 03 涵盖范围几乎可以管理所有

　ㅤ

继续，基于上一条思考，Opus可以创作的视频，几乎可以涵盖一切视频范围。

　ㅤ

你可以想想，这件事情是否足够可怕？

　ㅤ

黄叔社群有个高管，用Opus做了条4A公司过去要报20万预算才能做的宣传片，半小时出来了一条有6、7成效果的视频，自己震惊了，发给4A公司朋友后，对方也震惊了。

　ㅤ

有朋友说，知识博主要遭遇极大挑战，我说，是所有视频创作都要重新思考了。

　ㅤ

## 04 视频剪辑，不存在了

　ㅤ

接着，还需要剪辑么？

　ㅤ

抱歉，黄叔首先取消了剪映的订阅，接着，直接把它卸载了。

　ㅤ

ChatCut的策略是用AI完成剪辑，过去我也用Codex+ChatCut，实现了直播到精剪的全自动剪辑，但它更多受限于TimeLine：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1652ee1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGn5HQz9c2nbG5qYSaQufiam2Qb11ia308fUlx0amcRk2P8SgtkXMGEGmHh5d1iaiauGLvpQQyw0pz6Yy8OO9XNYDet3fTHe2PJTV80%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

但Timeline是必须的么？

　ㅤ

抱歉，我必须得说，在我制作最近几十条视频的过程来说，我完全没有亲自去剪过哪怕一刀。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=99d9e24e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGmAaZJ1QZwwBa5mEDx0AjwfXA5nviaQhkR6dM4IicgJ0yFN2Mncmm53p1REeRX7LRoSvYqZpo4WVjQO0DjujJ0hyJ8zPFczZEcEs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

没有微调，微调也是Opus帮我，比如：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=e685a1c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGkfCUlbMmC8q5AfTtNC66njc3eFuHppZzic3LkOqL0uXzic3mAOZZ1A7jHqicWS30RW8CENJibXrJU9SEKh3P8S0l3xDQerMnTs9po%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这种细节Opus都可以搞定。

　ㅤ

剪辑，不存在了！

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4ab6928&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGnl6X37VLfENAgWTmSLluictAyMFEcxmibEwd2NRjiag6YMJwUcKenXxtrCYIgiaWraB4muhMEbibWrhic21Y0gdHrmcoz4OzF800Sxk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

## 05 模型这么强，Skill没有意义了？

　ㅤ

这个问题在Opus5.5之后，都在说，作为大量使用和研究Skill的我来说

　ㅤ

Skill是Agent时代的App

　ㅤ

我会在各类视频创作的起初，要么让它直接去学习别人的视频，要么让它充分发挥创造力，在第一条是不存在Skill的，甚至无需Skill。

　ㅤ

一旦我的视频创作需要流水线作业，我需要把各种约束给到Agent，这就离不开Skill了。

　ㅤ

Skill也是经验的沉淀

　ㅤ

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=34b4a191&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGkNdW9ia4EdlMLbx1JTwdZHAGJ1DlRDDia5wOvlB3Q051PoqicrUadlE2c68eqzb3PBNYN76w7s24EDpHBCEraXt9SUFykAsWe4Uk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

每条视频创作完之后，Agent都会自动沉淀经验，所以我的Skill也在变得越来越好。

　ㅤ

Skill是人的最佳实践，模型+Harness当然可以完成任务，但很多审美和判断，是人来定的，AI只会平均值，你必须构建属于自己的Skill。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1813b8b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGltSCURCMibETz4Myiawu8I8ia5L0CNT4OBZEibstwxQDWt0NlcB9ZzquZdkWZovrbUGDcibFHyNNaOcRIOHUQhpicUwbQ4W4QkMibG8w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

# 瓶颈

　ㅤ

很多人首先关注的是对于Token的额度消耗如何。

Opus5.5的Token利用率是特别高的

如果是20美金的会员，周额度大概能做5-7条视频

黄叔现在组里用的是100美金的会员，周额度做个30-50条没问题。每天用量5个亿左右Token，暂时还没烧完周额度。

　ㅤ

其实Opus做视频最大的卡点是CPU，因为视频渲染需要用到它，导致我的M4芯片性能核只有4个，每次都会被打满，也就是CPU占用率到100%，而且渲染单条视频就要半小时。

　ㅤ

这是当前最大的卡点，我的解决方案是直接下单Mac Studio，一举歼灭卡点。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=39fe1006&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGnxTPQNjQ6F2D2JfeKjicdEoRS50GOmzS04ENutxEwQ5S3Wl1klE32p0jgNkgRK4ulXfvicR5UftEmWGcXS2exicg7rl8iclpM90pY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

# 如何开始

　ㅤ

目前需要Claude账号，Opus是当前广度和深度最强大的Sota模型，任何一个模型尝试去替代，都不能既起到导演，又起到代码生成、视频剪辑的工作。

　ㅤ

解决之后，只需要把你希望复刻的视频丢给Claude，让它做一条你需要做的内容即可，让它发挥吧。

　ㅤ

是的，就这么简单。

　ㅤ

其他是细节问题，比如只是代码生成太单一，可以尝试接入各种视频生成模型，也可以直接接入小明的Renoise：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=91349dec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGld72kYiansBe1kTsX1rw0ciaibf0BIDK6P2zWYJMxnXHiau8SpsC7jNvE6bICBTsa1zoYMCIowqiaibaicBGdvIdsQNQpKPWrAUDUaW4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

如果希望用语音克隆，黄叔用的是豆包语音。

生成视频后如果想一键发布，可以用超级峰的一键发。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=0ef7f4d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGmhmIb2jfMxWcBAezkZJhxcsfPxKRoV2qekcUF7X5CLHjf4tknj0bZMKEBL3SKauwwhAj1JpjuCvUHkxzbLUKibyK2ibOPgpibX5Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

想和黄叔交流的，可以加Product2023。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ac1f9e34&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODU1MzQzOQ%3D%3D%26mid%3D2451430743%26idx%3D1%26sn%3D37e790912b67a3f317577d2f3a620fc3)
