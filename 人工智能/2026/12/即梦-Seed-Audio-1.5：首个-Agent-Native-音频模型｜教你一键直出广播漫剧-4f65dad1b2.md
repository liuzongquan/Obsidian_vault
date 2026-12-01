---
title: "即梦 Seed Audio 1.5：首个 Agent Native 音频模型｜教你一键直出广播漫剧"
source: "歸藏的AI工具箱"
category: "人工智能"
score: 78
published: "2026-12-01T08:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247498619&idx=1&sn=17619ff47ccbb43b07a8ab0f1d6229b7"
tags: ["Seed Audio 1.5", "即梦", "Agent Native"]
---

# 即梦 Seed Audio 1.5：首个 Agent Native 音频模型｜教你一键直出广播漫剧

教程展示即梦Seed Audio 1.5一次提示词生成旁白、音效与配乐，5分钟广播剧音频仅耗324积分。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247498619&idx=1&sn=17619ff47ccbb43b07a8ab0f1d6229b7)

## 内容

原创 歸藏的 AI 工具箱 2026-12-01 08:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4337c409&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FofWbZTuv4DXQPcHK5OoKq3epPk3wGN0jo8WicvrJeYRib96Su7AJiah5KwVgib2bYoHh92llKHZxqaHvoLP8jeoPRibEVcKclXpJGvO8OAkUC7lU%2F0%3Fwx_fmt%3Djpeg)

试了一下即梦新上线的 Seed Audio 1.5 音频模型。

结果发现它和我们以前理解的语音模型 TTS 根本就不是同一个东西。

我们以前理解的语音模型就是 TTS：给一句话，选一个音色，然后它按照音色念出来，只能搞定口播。

但即梦 Seed Audio 1.5 是一个大一统的音频模型，所有的人声表演、音效、环境音、配乐，都可以在一次提示词里完整输出出来，直接把一整段音频都给你混好。

所以我觉得它应该叫一个 Agent-Native 的音频模型，输入的形式像剧本，适合持续加工。

支持非常复杂的提示词理解，天生就适合跟 Agent 一起来用。

这篇文章其实更像教程，不像测评，主要是介绍它的几类玩法。

## 一键直出广播漫剧视频

首先来看一下这个视频。

这是我从《诡秘之主》小说里找了一段话，让 AI 基于这段描写生成了即梦 Seed Audio 1.5 的提示词，做出了音频；然后再让 Agent 写代码，结合图像模型做成了视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=33f08263&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DWLgLLa774U1YsE16WaVwZXvpFkUEJtwsDFWc8cDIqvz79tPQLjvkSPoic2UKU3UslL4MckEtGNpNtao4hcJbo2JREvca0HvicOg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中这 5 分钟的声音其实是一次生成的，没有任何拼接。

你可以发现里面包含了旁白、三个角色的声音、脚步声、纸袋的声音、喘息声、心跳声，还有一些音乐，都在一个提示词里一次生成。

而且每个声音出现的时候都非常真实，不像以前用一条条音轨找音频素材贴上去的感觉。

画面部分用了图像模型，用 Seedream 5.5 生成静态图。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=965ee7d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DUgkOPGdxwB6U1KHHQDxwz3IiaK6JOZtJia1JC5E7LnaHaAhC9KMLTicnA1ibpdTHmYDFxBEHSPE9iboFYATINapfJ6X2PP5fDE61vw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因为 Seedream 可以直接输出透明 PNG，所以直接让 Opus 5.5 基于这些图片和音频自动写代码，一次生成，所有的动效、动作和特效其实都是代码完成的。

这 5 分钟的音频虽然比不上制作特别精良的专业广播剧，但比单纯只有口播的那种好太多了，而且是一次性生成的，没有抽卡。

理论上，你喜欢的小说在文本更新时，第一时间就能自动化一键出这种级别的广播剧，甚至这种级别的视频。

我算了一下成本：

我这个 5 分钟的视频，算上出图和音频，总共才花了 324 即梦积分。

同样如果做 5 分钟的视频，用 Seedance 2.5 的话，720p 要 6000 积分，1080p 要 19200 积分（这还是不抽卡的理想情况）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fce12d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DV9FehibRPSdF6S4on6pooPMADQCOFs7C62oNWgSE4Qe0EyNxQw35j10ib3dOlolyZ19xPscjJKEOzT0rIicxdaXuplmgEajXsLbs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

视频模型在表现力上确实可能更强，但付出的时间会多得多。

## 广播剧是怎么做的

简单讲一下广播剧这种视频是怎么做的。

首先，声音的提示词包括四块：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ad51cdd8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FofWbZTuv4DWFUcqB9edqCIenCMTJErcNesNibZZpFczyqg2P7bvUtzibWgD5cYhRQjYfDJzDZftV2WaIQdvT5HjibltUGGwwdILfpFibKfm6hv0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7794289&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DWb0oolnc7VvZAjauHeiaKrgjldsehGn8Vp4L7gQgOBKQ1Oc8npxmlCpPJWbiau1HVpaA6TdES53B02wveRh7vFGWfWPeNHO4QX8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**整体要求**：比如里边的羽毛笔叫 0-08，需要单独处理；人声始终要在最前面，音效要让位；旁白不带混响，角色带场景混响；涉及到独白的声音要贴耳带气音、音量更低，等等。

**角色和音色**：直接用文字写人设，比如老科勒 50 多岁，应该是一个声音沙哑、干涩、长期吸入煤烟的嗓子。

**声场和配乐**：配乐在不同部分要跟着剧情变。

**正文**：按小说原文去写，每句前面标明谁读、怎么演；每个音效写清楚是同步还是在句尾（跟声音一起出来，还是说完话之后出现）。

其实就跟写配音脚本是一样的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0fa3e951&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FofWbZTuv4DWq2q2Mx8icCcs8WPibGMl3javT7ZO4u5ZpvBPRonlawvn2NN4Z7ib1n9s6uWHs9b1W6bhTEDfXa7Ndb9b2H9MtB3WL6tB9Y1pTicg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

做视频需要把字幕和画面卡到每一个字上，我的这个 Skill 会帮你去测量。

我把它生成的音频转写对齐测了一遍，顺便验证它有没有照着提示词做，结果发现匹配率是 96.4%，相当准确。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99fd1320&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DVrYaZdGjcDqt9OicjI0x2VCW45vsuw9UaFKqPAncROS5oGE4z8obqZcibf8aJQ4TsP0AxP2pGNU1vic4G5NxJnzZ7icTq3ubIzIbA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

内心独白以及羽毛笔说话时真的很像，确实有那种内心的感觉，以及非人生物说话的感觉。

## 画面用 Skill 一键直出

画面具体是怎么做的呢？

我做了个 Skill，叫作 guizang-audio-drama-skill，已经开源了。

可以让你的 Agent 从这里安装 Skill：github.com/op7418/guizang-audio-drama-skill

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d839079d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FofWbZTuv4DXfc0FXcFzIiaYd1LMibFgKDeHYbaegC3sa4XkLkX5TcNKJ0lUhiayDJLRJ9zibWVp8OJs2BibDDhRwWl9sZYbkymXrichHBibOfOiaDiac%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

只要给它你的小说和剧情文本就可以了。

它接下来的处理流程是：

1.

帮你安装即梦 CLI。

2.

帮你生成 Seed Audio 1.5 的提示词

3.

你生成音频之后发给它，后面如果即梦 CLI 支持 Seed Audio 1.5 的话也会变成自动生成的

4.

转写对齐，把每句话和每个音效的时间都算出来。

5.

每 3 秒到 8 秒换一次景别，防止大家看的时候感觉无聊。

6.

写图像提示词，自动调用即梦 CLI 去出图。

7.

自动写代码实现动态效果：比如多层视差的街道、提线木偶一样走路，还有视频里的纸袋、雾气等，都是用代码写出来的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb821351&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FofWbZTuv4DWgWFeYdxRsU0VLx5ich4am1M46SEJNqDzBfHUS5frFXVibiaa1KzdUj6eXpDYgfuX0Viaibw8bt0IWxQPRVQmZHq9uN8p4n0BfWHNE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

内置了 7 种画风：铜版画纸偶剧场、水墨皮影、剪纸、绘本、黑白漫画、木刻、油画，各种效果都可以直接选。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3a909cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DUyCfsCbsUrFoSE5CGAlv4z5t7685NWw8KppPOla0nuG7JiadxhseicQzkbbLI3ULRCL9V2liaIBpicNWcFvUNUq7mRH8y7MhOOpPk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

提示词本身是结构化的，所以 Agent 能写；生成的音频也都能转写、能拆轨，Agent 也能接着处理。

同一份提示词，就直接变成了视频里的字幕和时间轴。

## 我们来看一下这个模型其他的能力。

### 首先是翻译。

它的翻译非常厉害，能够完整保持你的音色和情绪。

比如我的一段中文口播视频，它可以一键翻译成英文，操作也非常简单：不需要写复杂的提示词，直接点 select 选择翻译和目标语言，就搞定了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=63ab6b8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DWr7tzDEWYdnLBxXzicYR92oUeML4yeYDvmwQFlibVSSXicTFXssxZlhK8o8gSkLCm0ic0by5lIvCuPm8REwMicUxRorzEf9uZkaAOM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如果你的视频人脸离画面较远，或者不是我这种大头贴镜头，完全可以不对口型，直接拿它来生成英文或其他语言的音频。

我觉得现在中文内容出海确实到了一个非常合适的时间点。

如果一个人先听了我的英文音频再听中文，依然会觉得是同一个人。

### 第二点，它不仅能翻译单人音频，还支持多人音频翻译。

比如我们 Next Token 播客四个人同时聊天，经常会有抢话、音轨重叠的情况，但它依然能翻译得很好，声音不会混在一起，抢话时也能听得很清楚。

而且它的翻译支持多选语言，可以一键直出多种语言，不需要重新生成或重写提示词，这个交互体验非常好。

## 分音轨：拆开之后交给 Agent 剪

另外它还有一个很强大的功能：分音轨。

它可以把音频拆分成多个独立音轨，我们可以基于分音轨去做很多跟 Agent 协作的事情。

录播客经常会遇到各种问题：有人声音大、有人声音小；有人下意识附和，发出各种"嗯嗯对对"的声音；或者某句话说错了，问题很严重必须补录。

如果当时只录了一条混合音轨，其实没办法单独修。

现在你可以先用即梦 Seed Audio 1.5 把它拆成每人一条音轨，再交给 Agent 直接进行编辑。

可以看一下这几个视频，具体有这么几种用法：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e2274cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FofWbZTuv4DU2DMPSkV1OnJlmwRvnr7FRzFsuEStS6L4Uq3hQ1cUQiaIA9YKcByljZu8jfibmjO2KYXPtGvQZ9s6Bvyb4PxOEMFLSjAsLvoR7g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

逐个调整音量：两个人如果一个离麦远、一个离麦近，或者有人说话声音小，可以在分音轨后单独做响度统一。

去除杂音：像刚才提到的"嗯啊哼哈"这种附和声，可以直接让 Agent 全部静音掉，大幅改善观众的听感。

局部修改口播内容：如果有比较严重的口误确实需要改，直接让 Agent 把那段话截出来传上去，重新生成对应的内容替换进去，就不需要本人重新录制了。

替换进去之后完全听不出痕迹，根本察觉不到其中有一句话是 AI 生成修改过的。

制作立体声效果：这是最有意思的一个玩法。

分出音轨后，可以让 Agent 把几个人放在不同的声场位置上产生立体声。

戴上耳机听的时候，感觉就像三个人围在你身边聊天一样。

不过分音轨目前也有些局限：两个人的音频效果还不错；人一旦变多，而且彼此之间有附和或重叠的音轨，就容易分不出来。

大家可以尝试一下，但我测试的四个人确实有点太极限了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b12bd56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FofWbZTuv4DVhFOTpAYG8h5mEJOU8zGkhl2PHDKTnZa52cxtq1c52PpWc3pw7UvNqhO1gqhUGYicMLesTFn8fibfHiamFPs80gciciaPTT36He91w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 最后

其实这个模型已经很厉害了。

目前我觉得最需要解决的，比如单次最长 6 分钟这个问题：如果要按我们这种几十分钟的播客转成英文，可能就需要分段，然后就能自动处理了。

另外就是刚才说的多人重叠时，分轨偶尔会有一点点问题。

字节在这方面的多模态模型上是真的厉害，从图像到音频再到视频，基本上现在都是第一梯队，还是比落后的拉开了不少差距的。

而且这全套模型现在对于提示词理解、对于多次编辑的支持都非常好，跟 Agent 的配合也非常完美。

所以我觉得他们在训模型的时候，其实对对现在 AI 领域跟大语言模型的协作非常重视，还是非常有前瞻性的。

最后，即梦也上了企业版的解决方案，可以在官网点企业服务，或者点原文直接报名。

如果你的企业有类似的需求可以试一试，确实我这种自动化方案非常适合企业做产品。

可以让你的 Agent 从这里安装 Skill：github.com/op7418/guizang-audio-drama-skill

*文中《诡秘之主》原文片段与截图仅用作测评演示。*

✦

[阅读原文](https://jimeng.jianying.com/ai-tool/business?utm_source=media)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3f6477fa&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU0MDk3NTUxMA%3D%3D%26mid%3D2247498619%26idx%3D1%26sn%3D17619ff47ccbb43b07a8ab0f1d6229b7)
