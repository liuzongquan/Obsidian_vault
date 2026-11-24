---
title: "不用 AE、不写代码，150 块出一条 68 秒科普动画：OiiOii Motion 实测"
source: "阑夕"
category: "综合"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5NzY2OTE2MQ==&mid=2652256675&idx=1&sn=3ed5a1bf418330bab9a6b31135691b1b"
tags: ["OiiOii Motion", "MG动画", "多Agent协作"]
---

# 不用 AE、不写代码，150 块出一条 68 秒科普动画：OiiOii Motion 实测

阑夕实测OiiOii Motion，用约150元成本由多Agent分工完成68秒代码驱动科普动画。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5NzY2OTE2MQ==&mid=2652256675&idx=1&sn=3ed5a1bf418330bab9a6b31135691b1b)

## 内容

原创 → 2026-11-24 13:00 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c21d585&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FDcXCHdWgDnsgTzfxkfqCGR9oKiajqOFPD8JBOOTRtJJ6BJ0BeeiaqUXluiaXJNNJGmU7362gHibE3HREflfBc3rFIicLfgPbWuKAdQ0wErGQAlicM%2F0%3Fwx_fmt%3Djpeg)

视频创作，你是选择生成还是用代码？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7ca7e900&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F7smcUtbXojvFT9Hga8ONibpN5W1IV6ibpDZqCTZQpnmw8S0XlDRXYngyF5tQILNXW9CsPw9UQibdEyKRdcqE7KcVw%2F640%3Fwx_fmt%3Dgif)

文 ｜ 阑夕

作为几家主流视频模型产品的年费会员，我应该算是有资格锐评一下AI视频的创作痛点。尤其是在Fable 5.2出来之后，通过编码的方式生成视频成了一种类似激光雷达和纯视觉两条路线在智驾领域的区别。

字节、OpenAI 是在老老实实地生成图像和视频文件，Anthropic则干脆绕开了训练，直接让模型拿代码去操控工具，把画面硬「画」出来。

生成这条路，上限没得说，可结果是「抽」出来的，同一句提示词跑十次，能给你十个样子。代码那条路没那么性感，但胜在每一笔都有坐标，哪里不对改哪里，所以我的编导已经无可救药地倒向了这一派，最近的视频更新都是Fable 5.2直出。

但用久了，短板也很明显：代码擅长的是精确，但过拟合造成的生动性欠缺是个大问题，想要有点创意、而且能被修改，就很难了。

就像激光雷达再准，也得车机体验够好，才能真正打动用户，我买的不是零部件，是完整的体验。

· · ·

所以OiiOii新出的 Motion，让我看到了另一种可能。

先放成品，下面这条一分多钟的动画，就是我用 OiiOii Motion 做的：

老实讲，以前我对 OiiOii 的印象停留在漫剧，跟我们这种做科技评论的账号八竿子打不着。但 Motion 做的是 MG 动画，正好是科技内容最需要的那种视频。

更有意思的是它的路子。如果接着用智驾打比方，Motion 更像是「激光雷达 + 视觉」的融合方案：画面是用代码一帧一帧画出来、卡着配音做出来的，哪里不对可以指名道姓地改；音效和配乐，则交给生成模型；整条线由一支 Agent 团队来开，分镜、画面、动画、音效、合成，各管一摊。而编导要做的，只剩定方向和提意见。

首先我们打开它，界面上的第一句话是「嗨~导演！」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71ada4bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDntSA8F5HNicMGZs2O9hfL454WoM27kCibLOZO06YhDKMG3ILlIWM5exibGMlUcZX0KYyrxQSllHNKc928LxTC4nEHMpT0voJwI5MY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

开头那条片子，题材来自我前两天发的一条微博，吐槽三家大模型起名的路数，下面说说它是怎么做出来的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e08a242&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FDcXCHdWgDnvDKvVcQz7RrSiaicwgniaosJK5VCSjIz2kMjk5FmeTEXccF9kHk18MMKtPDgGMty9xibl2kG16Mth1whhJPQDDGibmlS9rajDib664E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一个理科生，一个仰望星空，一个文科生，讲的全是抽象概念，现实里没镜头可拍。大家可以想一下，这种片子要是交给视频生成模型，大概率是字糊、格子歪、画面和配音对不上，哪里不对还只能整段重来。

这次我打开 Motion，对话框下面摆着一整面风格模板，跟挑 PPT 模板差不多。一开始拿不准用哪种，就拿同一个开场换了三种风格各做一版，放在一起比，最后留下了逐帧手绘，看着就像小时候玩的手翻书。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=58e1ff1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FDcXCHdWgDnuogKfKXGfAk07A9DMHiburZ2TkBS2hzPkpUfTVsNcFnEaiblgyGchYYOjibGCib8M5tlHqBKIPC3mjwy9qm1ZGaoqMCSX928vt5rM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

选定之后，点逐帧手绘的「做同款」，

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=76798979&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDnv4fK57RX1kzECibVDRRicn3MMON63hpGEIvZicicoEhXOA7SSJ4IicicIzUwfn9e3A7NRYD2rlOMRDLRGIEeRpFMScAryEw7JiaWibcTs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

输入框里就会自动带出这套风格的要求，纸纹、微抖的墨线、错位上色，连逐帧手绘的特效都写好了，我只需要在后面补一句：做一条讲三家大模型起名路数的动画。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94b15f76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FDcXCHdWgDns4HepyS52fkGuJ3x3pVST98iaF105iaCWziayUDgvQ3P0t5JYxd3MjZGJ0jYRvdZQg1f4eRexBPXkKSE6ufgr0KicvoJJiaJoJAvLY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

输入框下面还能换模型。默认是 DeepSeek 4.1 Flash，便宜，改改字够用；这条我希望品质好些，就切到了贵一点的 Oii Opus 5.5。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ae7cec8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FDcXCHdWgDntdu7lZTUmnJD4DNwKuwJkkjSQpS6evMFuvic4oMicqg124icXWkolTh1VyahlJ4vwodEG7SJF6LzIkz8SMzkev9WHsrQjibm2Nfw4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我先把三家画成三个角色，再把这几张图丢进对话框当参考，配音、字幕和账号外框也一起给它。这回就对味了，看来交代得越具体，出得就越准。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b714471&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FDcXCHdWgDntDpMqU6iaHAyx8jEbicVyaEGrfG4cGW2gKDbbeWmNeAtK6q9haQWKTicRbmQujic9nmjISmbgMJiaJuzTmqT17mkPib6YN4m1hPpF4g%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

接下来，OiiOii没急着开工，先交了 8 张整屏静帧和一张分镜表，每张对应配音的第几秒写得清清楚楚；我提了 3 处修改，它才开始做动画。静帧我放大了看，黑板上的 Carbon、Hydrogen 和对应的汉字一笔都没糊，周期表十几列格子也是齐的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aaf7973e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FDcXCHdWgDntJRykw5P9Sa0D4z9FT5mpxj14TMdnyppxUQlFjibtMa0rrM6cS0JHcXOBicgK9wqKaQnl9eiaGxNDpHwTHKzgGfV2jwTm85y3KK4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a814ff75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDnshFZMpTgbIgw1kMwETibZu2CXmgz8DsNW3YHKiax3TcvjVmQ7ALER4Vr4pbuCRcv4I7JomIDibtzXFsOKXFH5ibu3YkWFgv7ml0TU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

动画也是卡着配音走的。我确认完静帧，它就开始干活：先翻模板的动画代码，再从配音里一个名字一个名字地测出念到它的那一秒。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08dd76bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FDcXCHdWgDntaIxdibZ9vtYVVEUVforOKliclEIxTvMuN8GWqyibjPexDgbnMbWETxWUeibFXC1XqbIEMnFGWPAtlwNqxpJfqicibaSeZvE9Ev0icKM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

粉笔划黑板这种音效，也是它当场调 seed-audio 生成的，调用前还会弹个卡片问我要不要，确认了才开始生成。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b0b73d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDnuibU6KSmSLg9SlhiawWJQLShDA2cwL1rxQdqgYyZLWmAF8dTaIjlq6iadBQwwCicJU1UbfQQ0D9fNS6G4weyA0NXcl2jSxmymVFaQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

成片里，念到 Carbon，黑板上就亮「碳」，念到 Hydrogen，亮「氢」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e2e75ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FDcXCHdWgDnt9FpRgGeBiaGlzALX3ERBb9shrwnMIlnicP7op3s8EwxRhDkTHTLCFd9d5AbCYjibUwb6q85rX3ZiaBKlzjVPl5qViaw175t9oLdl0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

第一版出来后完成度挺高，但里面还是有几处细节需要调整。我直接在左边对话框里按秒数提意见：11 秒标签被挡、41 秒转场太乱、还有开头不满意。它只动了这几处，别的一帧没碰。第二版我再看，6 秒以后都没问题了，就剩开头，于是又说了一句「只剩开头 0 到 6.3 秒要重做」：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=337c7744&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDnuiboia6nPFRibXqXOEVVYJIZ2qrn1fvHYmuibQrZ0lucWwibicqBjZhxhEdCichqh0amGkaBxetsgYXgXzX2ERlgPl0zbzKibnpLEk2Dw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这回它就只重做了这 6 秒，开头改成了科学家被粉笔灰扑一脸、一串元素方块蹦上黑板拼成周期表。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=550a39a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FDcXCHdWgDnvicSkpmvEuWIxrI6CeuB7WbYIToyMsaHe1PnzG0O5oI8J48X189ta7ulDUTAG7lCGBYegOlLc0Nvp38bkEpt2VS3bO8q9yQIDE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

要是想自己上手，它也带了时间轴编辑器，配音、音效、画面自动分好轨道铺在上面，字、颜色、片段长短都能直接拖着改，用过剪映的基本不用学。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f72ee90&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDnsadgp3icGiclkfk2VSbJZ8m3KibiaUXVteDpfpvUEVto7TwN9Mloib72JwjGicLM6eLu0lk0eUsjzTicKOGz5HHF72E6MtnG0NTa0iafc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

每轮改完，它还会自己抽帧复查，汇报里专门列一栏「还没看的」，哪几帧没看、声音只量了音量，都老实写着。说实话，这比不少人汇报工作实在多了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c235c70&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FDcXCHdWgDnsNBkgFBlhlTeY1Ab1CBRykCDqHTO672jLnRah9yCexQ3hwLC49o9U3lNSYpAxAEDU4FwMzuIabiaib6kchic4GUhlolBftQ8XIys%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

都改完了，点右上角导出，能直接选 1080P 或 4K。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b325253&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FDcXCHdWgDnveKmEN5ibk4BNCiaG2BTYzgjYffUGK8gKWiasXtfU7fgbSwMkHgruSyMW2EpNfd7U6LO9z4Ap5FX1NVSZGibOxW1mZx7ZPHeChMyk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

开头那条成片，就是这样一轮轮改出来的。

其实Motion 能做的也不只是科技解说。产品宣传片、新媒体账号的片头片尾、发布会和活动的开场动画，这类要字清楚、卡点准、还经常要改的片子，都很适合交给它，已经有公司拿它做了自家的宣传片。

下面这两条是企业用 OiiOii Motion 做的产品宣传片：

paper2galgame：把论文改成二次元互动剧情的产品介绍，1 分 38 秒。角色有表情、有台词，剧情一路往下走，能看出 OiiOii Motion 在人物和叙事上的发挥空间。

贴纸喵 MewSticker：拼贴手作风，30 秒按步骤把产品功能演示一遍，节奏很紧，像一条能直接挂在应用商店里的介绍片。

· · ·

就有种视频 Agent 产品终于把 Harness 做对了的体验，类似最初用到 Codex 时的爽感，不需要多么复杂炫技的界面，但求能够最大化调用模型能力的丝滑。

OiiOii 的更新也让我想到，互联网产品的所谓大成，都取决于质变的那一刻在什么时候来到，就像在十年前，谁能第一个拿出无限下拉的视频信息流，谁就必然踩中了一个前所未有的产品命脉。

我们都知道，很多语言模型都有 MoE 模式，相当于由多个专业化的子模型组合而成，在完成任务时并不会激活全部参数，而是由对应领域的专家网络去处理。

从 OiiOii Motion 对于 MG 动画的极致化理解和生成来看，这种 MoE 模式在 AI 视频工具层面的应用，可能还真的走对路了，既不是留白让用户对着输入框挠头，也并非把几万个 Skill 堆到用户眼前。

也许，未来最好用的视频 Agent，就是在分类和场景上做得最多样的一家，就像 OiiOii 的选择这样，把收敛用到自身，把想象留给用户。

顺带一提：OiiOii 正在和观猹联合招募，面向企业、品牌和团队，用 OiiOii Motion 做自家的宣传片，OiiOii 提供算力支持。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f405ee40&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FDcXCHdWgDnuxBFTFic3oibpLVUKVJcBcReOgEkQOHdKgq86cvdmtmrYcPMSUhUK3q3D6icLXgrlJDqLqcCf4pM9P5YVAy4yZ9u6Kws3zaGzKJs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6743e037&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5NzY2OTE2MQ%3D%3D%26mid%3D2652256675%26idx%3D1%26sn%3D3ed5a1bf418330bab9a6b31135691b1b)
