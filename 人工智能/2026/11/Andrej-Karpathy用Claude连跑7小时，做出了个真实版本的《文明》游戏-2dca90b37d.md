---
title: "Andrej Karpathy用Claude连跑7小时，做出了个真实版本的《文明》游戏"
source: "花叔"
category: "人工智能"
score: 82
published: "2026-11-27T08:58:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492938&idx=1&sn=ef7121651bd79390bef5ffdaf2e83556"
tags: ["Karpathy", "Claude Opus", "usaciv"]
---

# Andrej Karpathy用Claude连跑7小时，做出了个真实版本的《文明》游戏

Karpathy让Claude耗时7小时、生成4.5万行代码，用美国真实数据做出《文明》风格的六边形地图网站并上线。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492938&idx=1&sn=ef7121651bd79390bef5ffdaf2e83556)

## 内容

原创 花叔 2026-11-27 08:58 澳大利亚

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1eedf12&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWics5iaEeHiaicZeicgVngkPdYUGqiaDyLX13QOwgJg3uEKJOfRpUNEyMZ0jAq4LeoO8iciaGGaQp0dzciaAeASdeQ8G6vjLogFmTRgfX4Q%2F0%3Fwx_fmt%3Djpeg)

Andrej Karpathy最近又做了个很有趣的尝试：他让Claude用美国的真实数据，做一张《文明》风格的游戏地图。

Opus 5.5自己去下载、解析了一大堆公开数据，**7个小时、4.5万行代码之后，能跑了**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db36b060&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW8miaGQ9SAKxF8o2HAuWW8UCQGQ8Rur8RQflT9ytXKzFUyJzE14fKyENELbib4ld5uibhkicVYeYTvEia72Nvc0LiaFIeZCc5Q7iamkbo%2F640%3Ffrom%3Dappmsg)

这条帖子现在205万浏览，2.34万赞，1.3万收藏。真羡慕这么随便做点啥就能被广泛传播的流量圣体体质。不过Andrej确实值得。

顺便说一句，Karpathy今年5月已经加入了Anthropic，在预训练团队，但好像很少提在Anthropic内部工作的事，还挺遗憾的。

网页已经部署上线了，我点开看了一圈。

很多人说这是游戏其实是个不小的误解，现在它还不是一个能玩的游戏，没有回合，也没有输赢。目前的状态，更多是一张能点、能切换视图的数据地图，只是借用了《文明》这类策略游戏的界面语言。Karpathy自己也说，以后也许能做成游戏。

## 一、它长什么样

打开karpathy.ai/usaciv，就是一整张美国地图，铺满了六边形格子，是《文明》那种风格的地图：有山、有河、有森林，城市上面挂着人口数。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1797f28a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWictUTOibjIZ0FtSwS4oWXtIFAZ6HDbMmMPN3KbLrLWLu8soM6GXZUZhmicJZBewmmGmUOltJ3Br9icj989iamRRd24pq6ibbib5kiaiaMk%2F640%3Fwx_fmt%3Dpng)

顶上那一排是整个国家的资源：人口3.42亿，GDP 29.3万亿美元，失业率4.9%……都是真实数据，只不过换成了策略游戏里的图标。

底下可以切换不同的视图，比如切到Income，整张地图就按收入染色，哪里富哪里穷一眼就能看出来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5bd980d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW88DcJSdia81NNI0B7TR87wibcJqHocSKEOKSYIRaWWQde7kdUibrT2uEeIXcdGOibWcOicice6HIXjia0xcUBI8nBQibibj6VDRUN1Rwtc%2F640%3Fwx_fmt%3Dpng)

再看城市页。我搜了一下圣何塞，也就是硅谷所在的那片都市区，点进去是这样的：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b869e1ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWic4MWicxzpj1TRMv2JCwrE8XPWicWB3kbYrDiaVN9YeQiaIEB3yC7jFp7NOVY67geTKpm0c5uJW7FzFtty0gMZK82WE5uVDiaHWJiav4%2F640%3Fwx_fmt%3Dpng)

人口198万，2024年GDP 4420亿美元，人均22.3万美元，页面上人均GDP标的是第2名。地图上它的区块是Campus，旁边的面板写着这里最突出的居民是工程师、程序员和科学家：占这里劳动力的26%，全美平均是7.4%，是全国比例的3.5倍。

Karpathy在帖子里写，数据被转换成了文明的语言：金币就是GDP；城市的区就是它真实的产业专长，圣何塞分到的是Campus，底特律是Motor city；市民就是它真实的劳动力，圣何塞每4个劳动者里有1个是工程师、程序员或科学家，全国是每14个里1个。

我觉得这是一种很有意思的数据可视化呈现方式。同样是县级的收入、学历、产业数据，做成普通的图表和表格，大部分人不会想点开；换成策略游戏的界面，GDP是金币，产业专长是城市的区，劳动力是市民，你会想去点开圣何塞，看看它分到了什么区，再点开底特律对比一下。玩过这类游戏的人，几乎不用学怎么看。

Claude还顺手给它做了一支预告片：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2276ff98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FaNEfzwzDSWicg13omTZLMiacUT4LrOYKH1jcWUBzibojRY0jtK51u8gSGQN5jhBFBJ7bCf50d8HqQgIFSMSFretTxTibQbbQWhG21GHHB4CuPfQ%2F640%3Fwx_fmt%3Dgif)

## 二、Claude到底干了什么

Karpathy在帖子里列了一串清单，我整理成了一张图：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab8b907a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW8Nj6427eiaX8QbTejWPQBJ68o6mOY0p0wlia4Uwbfy7ib03ghzcqs7icDGgNUfOuC1FvL1m5cib8Sw6VS2Kw9kuxNuTJpV5yj7Cvnw%2F640%3Ffrom%3Dappmsg)

用到了31个真实数据源，人口普查局、经济分析局、劳工统计局、能源信息署、国家海洋和大气管理局、地质调查局、国防部、国家公园管理局、联邦航空局、联邦应急管理局、疾控中心……

数据的种类也挺多的：高程、土地覆盖、GDP、就业、电厂、矿山、港口、机场、军事基地、公园、大学、货运流向、灾害，然后都用类型的逻辑在六边形网格都成的地图上呈现了。

**做出来的东西有19种视图（收入、学历、信仰、灾害……），524个都市有自己的城市页，还有9个顾问和一个Explorer：Explorer能把3100多个县的任意一列数据做成表格和散点图，跟地图联动。**

Karpathy还在帖子里写了一句：「Claude decided to skip a few states and territories sry」，Claude自己决定跳过了几个州和领地。我确实看到这张图里没有阿拉斯加、夏威夷，以及一些波多黎各之类的地区（如果你想做国内版本，要注意下数据源和数据完整性～）

Karpathy用的工具和模型如下：**Claude Code桌面版，Opus 5.5，effort开medium，再打开ultracode**。看起来在prompt上也没什么特别的，所以他也没刻意提。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=38986161&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW9j0HzfNARs92xAjpxJzUrf1djf6s9NX110291tuW66YDQftbXULRSuChc24OMIDtXqIMrNVYWOtDPibaIRnUV1mWicb7lyxRusI%2F640%3Ffrom%3Dappmsg)

最后一段翻译一下大概是：网页部署在这里，问号里有源码链接。我也不太知道自己要往哪做，但真的很好玩，可能还能扩展，或者做成一个游戏。不过我这周的Claude额度只剩一半了，所以得有别人来做下去了 :D（在Anthropic还没有足够的token用吗，那去那图啥啊卡神～

## 三、4.5万行代码，相当于多少人干的活

Aakash Gupta（@aakashgupta，33.7万粉）帮大家算了一波数据。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=397c004e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibba0UKlMPVEgg1ibYkibRy5VJCib4bLFl9EZYvooy45OJbll77GIfPXsNrf7sibyqaXSPtEgRJloROQHkIuv4fwMjtFSWA5ibUucCA%2F640%3Ffrom%3Dappmsg)

他的算法是：一个很强的开发者在真实项目里，一天大概也就写50行能留下来的代码，按这个速度，4.5万行是900个工作日，差不多是一个人三年半的工作量；如果按《人月神话》作者Fred Brooks的估计，平均一天10行，那就是18年。

他自己也说了，拿代码行数衡量软件是很粗糙的，好的工程师删掉的代码跟写的差不多多。不过到现在这个阶段，其实比较AI和人类的效能差异确实也没有太多意义了。

## 四、写在最后

说起来，Karpathy一直是我很喜欢的一个人，可以称之为「赛博活佛，我的互联网导师」，他很多年前的「最好的编程语言就该是自然语言」其实一直在不停实现。

按他帖子里的说法，这次从下载、解析公开数据，到写出4.5万行代码、做预告片，都是Claude做的。

如果你也想试试，可以从小一点的开始：

* 先挑一份你关心的公开数据，比如国家统计局的分省数据，或者你所在城市的公开数据；
* 想好用什么界面语言来呈现它：可以是策略游戏，也可以是别的你和读者都熟悉的东西，关键是数据和界面元素能一一对上，比如GDP对金币、产业对城市的区；
* 让Claude Code先把数据下下来、解释清楚每一列是什么，先做一张能点的地图，再一点点往上加视图。

不过呢，不是很建议做国内全国的数据呈现（风险问题你懂的...）

我倒是开了个窗口让我的Claude去做个不同呈现的英国版本的数据可视化，晚上做完之后来分享吧！欢迎关注。

如果你也觉得这种呈现方式很好玩，点个赞、转给身边做数据、做可视化，或者喜欢玩策略游戏的朋友吧～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=78bf6c28&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247492938%26idx%3D1%26sn%3Def7121651bd79390bef5ffdaf2e83556)
