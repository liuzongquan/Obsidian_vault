---
title: "仓颉Skill 终于能免费猛猛蒸馏了！搭配WorkBuddy+Hy4 flash，实测丝滑～"
source: "袋鼠帝AI客栈"
category: "人工智能"
score: 75
published: "2026-11-19T20:14:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247522691&idx=1&sn=de724ce742ee17368bb25d8c3d1060d0"
tags: ["Hy4 flash", "224B参数", "仓颉Skill"]
---

# 仓颉Skill 终于能免费猛猛蒸馏了！搭配WorkBuddy+Hy4 flash，实测丝滑～

作者用WorkBuddy免费额度搭配Hy4 flash蒸馏视频，并提到Hy4 flash已开源，总参224B、激活12B、支持1M上下文与多模态。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247522691&idx=1&sn=de724ce742ee17368bb25d8c3d1060d0)

## 内容

原创 袋鼠帝 2026-11-19 20:14 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e740c1e5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PSEjXWrn9qBBXX8U51aEE6TAic0mu79ibabTR55S8iaEux3B9gyDHx73Abtsib22ia0icazho2XPuT84YqeaH3RfYZYRXAicm5rCFYBoM%2F0%3Fwx_fmt%3Djpeg)

这下又可以蹬的飞起了～

# 大家好，我是猛猛蒸馏的袋鼠帝

现在仓颉Skill搭配最新的video-downloader Skill可以蒸馏视频（包含画面）了嘛

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=b41c1ca0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTic9v2K6W5QdZs1Wh1JFIpbWGTYtvBxTjZxSdhia9MZnSRywhuxuCEuCibhlmiakAOWgjUuluhOXIpJAibaSBDcLmz8QwXoN5Pyz6o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我上上周也专门写了一篇文章来介绍：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=89f4561d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PSDJPgmfY5EEyvYRjXAho1TRHKYpTQZINcfKhtFN3YUrAZhAyLdJXIhozOrSTeaUvYv0kYVJmrtSCmb4hibCOhonOsv8gFdIKA4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

评论区，和一些群友有几个疑问，就是蒸馏视频是不是很贵？

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=c312f273&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRia5Do2VXszgd7Q8joL7rhSrMHwfX5urObB1rZTlb1K4EjlyJJFLmwSQ69sdQ5OvOLU8jhRxjRhb1ESDAtiaNnzAicGekU4zfKPM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

确实蒸馏一次视频耗时还挺久的，而且消耗的token不少。随便蒸馏一个几小时的视频动辄就是上千万的token。

然后我前几天看到腾讯不是上了个新模型叫Hy4 flash嘛，而且在WorkBuddy里面有免费额度。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9a786fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSwibtEfXV8VYf9llAX7W8UH3zMh4ZuCQX5WO5sw9IUw4oSBHiabIf6zgbDjjbQoXooklpp6cWyyRJRyrTlPbPF3UbGVUSckklPU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

仓颉Skill交流群的群友也呼吁，混元模型有免费额度，抓紧蒸馏😄

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f83313e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTgQOMJygw8LV7WKK07jJmkZ0RsloOL0zVqpjEkegasxksBzugzoNx4DjLBMXia6aVmTL24SLZ6XUnQdC8C4n4mNwBVBW5KMeyE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

然后，我就进一步了解了一下Hy4 flash，发现它昨天还开源了

<https://huggingface.co/tencent/Hy4-flash>

Hy4 flash总参数量为 224B（其中 64B Engram 参数），激活参数 12B，支持**多模态**和 1M 上下文长度，API 价格直接干到了小葱价（都不是白菜价了。。）。有网友表示这下可以蹬的飞起🤣

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0273021&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQmkrdiaXIuiaicJgakUmpQ8Y2JEDf9TrDkiac5gSFciaXIoNKn5iaic4Jgv2YEwaRYUia8ZiaZtdmKaxQnHazvVr6eL0qdjbezTjxTiacqY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**并且Hy4 flash 在综合效果上都略优于 Hy4 preview。**

**在 WorkIndex 上单任务成本是 Hy4 preview 的 1/13、Hy4 的 1/20、DeepSeek-V4.1-Flash-1017（ max 档位，忙时价格）的 1/8。**

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=82319912&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQWVxKJSjcVOgFgaQVkicriarpL3EQ3icJupco3LoWRKnNjwamjfFVjRtUPjmwicNFuecJrc91mHLOkOfuBLRavm6WQQFAHIe6AfiaQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=531b436c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQtoTeWice70bqVW0IHGXUJ5cEpFiaS9eicFmJ19HhQeEOXTGTqnaVCMTSgrGAWw0LMia48xfYrawUusvlRmia7vHKRAUCzKu92EZUw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1M上下文，支持多模态（有视觉能力），还是flash模型（快），在WorkBuddy里面有免费额度用。

我去，这不就是给仓颉Skill量身打造的最具性价比的模型吗，可以猛猛蒸馏。

正好，仓颉Skill本身就已经上架到了WorkBuddy，而且是会自动更新的（也就是仓颉Skill的GitHub仓库一更新，WorkBuddy里面的仓颉Skill也拉取最新版自动更新）

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=86f0b19f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSK52CjD15XMFAxeXcUC8Ew1x0mjRibeiaArKmJLJRzIWNgKOiaDBMnIu1GBIGuutzA2nMziahQ03pX9icM23vhPiakwOgveUvmj7eLg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里要说明一下，仓颉Skill最新版就是v2.5，至于之前文章里面说的3.0：是仓颉Skill2.5 + video-downloader Skill最新版合体叫3.0。引起大家误会了，不好意思。不过最近在优化仓颉Skill，很快会再次更新版本，可以期待一下😄

先简单说一下，怎么在WorkBuddy使用仓颉Skill+video-downloader Skill蒸馏视频：

之前总是有朋友说在WorkBuddy上找不到仓颉Skill

这次我直接录个屏，请看VCR：

不过video-downloader Skill没有入驻WorkBuddy，需要我们手动安装一下。

也可以直接选择Hy4 flash，让它帮忙安装。

<https://github.com/kangarooking/kangarooking-skills/tree/main/video-downloader>

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=18b62409&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSgAS5dLJ0GkTVaqYAhFiahxaFV0YpZANwynGquAUUFlxsYIUaY4KHUjicL3tniaqDFdIQtQ3RrV5UPjvkvdEfcIlpj4ahjEdeLPA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最近在某音上看到了 水均益采访 蓝战非的 45分钟对谈。我看了一部分，没看完，但是我感觉是一条非常有价值的视频。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c70939b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PQ2jZicw8Iic3eWoMicE60rkVUDEbbjOG80vGyLeLibAzkFiaVslyKtAkTYiblUMgDPU9euhoxmwhg7McPicDQjIGjD96yHGQp0I4pZf4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

正好用Hy4 flash帮忙蒸馏一下。首先拿到这条视频的分享链接。

然后提示词很简单，如下。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d216fa6f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRIVeiap40KpjDumhdNhGicHFicpiafpnribxMfV3JdUMcTH7NsX491TWUQd5AX5xBs8pzPhGWZUa1rfl7MQKqBAbv54bm5vMjIHukc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这次居然，只花了9分钟就蒸馏完毕了（一般模型都要蒸馏30分钟左右），不愧是flash模型，速度巨快。。以后我的干活模型，真的可以考虑改用Hy4 flash了。

蒸馏完成之后，让Hy4 flash帮忙安装就行。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cd729a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSYmzSP8F4z0VPhec9wIM97jl9Z0CS3uDDTQLjmhM8bu096msCszgkOqnMjxOyrKy3icACzd64jTevKoDOH3u6fnd9AHemgDG08%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以上下滚动的图片

值得一提的是在蒸馏过程中，它还懂得在视频下载的时候先干点别的，节约时间～

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8cf19db&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQibSBm59ec7CNCpYO0AUknV4V8aXSNs043UF7kibbHSsnlvMZYwP5xRTf25H2B2LIeBicRpCCccGGtOHVX1dJQ18BVNvhPiazH2uY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

接下来，我们试试这个蒸馏出来的Skill的效果。

然后我刚好刷到一个博主的视频，是针对人生意义的讨论。快乐阈值越来越高之后，如何获得快乐，或者如何找到人人生的意义。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f94e248&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRWYFxEyoZepQVR1fS8QIPfXN33hfNl4GGPG3EGrB6aOISOGX3dxqj8rOYTpjqUEuaRCLvMpaV55SxXYeR0GqxiaDJdbdSoRibicY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以我就提出了下面这个问题。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=527d4d2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSlFqZB9dH3Ugy6XBiamWE3zfibTfVVS96721hngOOia7Lpn1tq5ZlFC6Nfbw8ODdEoapUyT0MqLBWW2fiaKibQYcibkcseSSL9SPApc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

下面是Hy4 flash的回答

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=03a45028&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PR7Y5vZ6aMLicQUBRXXF1VYIx0YhomnehcOgpUu8EpXSia91IqzvExoNfzuBzSep3iaFwEMqIOBfMf4ibnp2r6s2rj2JmlMwcZoTbY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

看得出，蓝战非之所以周游世界之后依然没有提高快乐阈值，在于他每次的旅行都是充满大量未知的，因为他从来不做计划。然后是真诚分享。同时他自己的心态也很好，不要忽略自己已经拥有的东西，而去想要更多更多更多。

同时，从上面的内容来看，我觉得他是看透了生死的人，只有在坦然接受了“我必将死去”的前提下，才会长出不为外物所动的坚决，才能在生命这场明知不可为而为之的逆熵而行中，真正掌握自己的命运，奔向内心的光明，找到自己人生的意义。

然后我又问，蓝战非是怎么做到这么大流量的呢？

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf576dbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQfrqvpDqian2Ra7M9LgRiaScicyOpf4lNrpqlFZqLQAvAvImuAUt2trGK2uKQUEicqxWoV8uiccmVNm4Mw4YdVUqiaVgveOUUAJ1Fc0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

确实，一个人越想赚钱，就可能越赚不到钱。一个人越想要流量，可能就越得不到流量。

当我们真正享受做某一件事情的时候，可能顺带就能得到流量，赚到钱。

因为一个人只有沉浸在当下的真实里，才有可能看清自己内心的方向，才有可能领悟到一些超越自我的洞见，捕捉到一些创造的灵感，洞察到一些问题的解决方案然后，才有可能为社会创造价值，自然而然的获得源源不断的回报。

不得不说，Hy4 flash蒸馏产出的Skill确实不错。

除了蒸馏视频，Hy4 flash写代码也有两把刷子。

我模仿绣湖的风格做了一个解密游戏，下面是我的试玩录制的视频。发现七个异常之后，小黑就会来到初始木屋门口。。

不过，这个游戏是迭代了多轮的，不是一次直出。Hy4 flash有视觉能力，以至于它能够边做边截图查看，边优化。而不是以前那种等完全做完之后才开始验证修改。这点还挺好的。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d4543e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PT27TELSHsx28EiaWo91bEh5H1KHA5PXBTldeTHCptgbCicZxdhVf47JBvDVguegfA4FRbXg3jk5M61YRiayuth8fv8bUibOAu1Cno%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

然后还做了一个治愈系牧场小游戏，可以养羊、养鸡，还能种番茄。剪下来的羊毛、捡到的鸡蛋都能拿去卖，成熟的番茄还可以加工成番茄酱，赚取更多金币。

除了照顾小动物、收获作物，还能接委托任务，去小集市买东西。攒够金币，就能解锁牧场升级。游戏里也能自由切换白天和黑夜，感受不同色调的牧场。总的来说还不错。

最后，我又专门试了一下Hy4 flash的视觉能力，丢给它上面的一个蒸馏视频的长截图，让它提取原文。它做的速度比较快，而且提取的原文一字不差。视觉能力是OK的。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=47be4b87&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTuYsQOKGlQ5RLibISFXicD55wfJmGv7FiaqwUKibicPwmJGBsoeOiakkT2wES3szYhiakuMd9XEd8sIh1KmmRwGtrXvcm9ibwgrGeiaYibM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以上下滚动的图片

因为我之前经常会截长图（通常是在没法复制网页内容的时候），丢给一些模型帮我识别。

有几家的模型明明有视觉能力，就非要吭哧吭哧写代码来识别。经常都是过了好几分钟切过来还在写代码。。。

**「最后」**

昨天给大家分享的Fable5.2，评论区很多朋友觉得太贵了。

所以，今天直接给大家分享一个有免费额度的模型。

Hy4 flash的免费额度用完之后会用积分，但是积分消耗也巨少，我看了一下，基本上每个任务都不会超过10积分。

跑了老半天也才用几十积分🤣，每天领取的100积分都蹬不完，对于我来说就是完全免费。

然后体验下来，虽然Hy4 flash跟Fable5.2还有明显的差距，但是拿来蒸馏视频，干活，以及做一些相对不那么复杂的应用还是手到擒来的，而且速度非常快。可以说，是目前性价比最高的模型了。

完全可以成为我日常快速处理一些事情的主力模型。

最后，借蓝战非在访谈里的一句话：免费就是最爽的 😁

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=13725bd9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQ0qSJY2V5Lg3ct7e2n46SKZ5ucB9ZAMCkTKlviaYPOicNjbc7AsmNILm1icoZDKbIPTR3T2yyO2wVD3MwA3CnV0N1G6ARNnbNSQU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

趁着现在Hy4 flash有免费额度，猛猛蹬吧，各位😄

我是袋鼠帝，一个致力于帮你把AI变成生产力的博主。我们下期见～

**能看到这里的都是凤毛麟角的存在！**

**如果觉得不错，随手点个赞、在看、转发三连吧~**

**如果想第一时间收到推送，也可以给我个星标⭐**

**谢谢你耐心看完我的文章～**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=59a80753&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzE4NjU5NA%3D%3D%26mid%3D2247522691%26idx%3D1%26sn%3Dde724ce742ee17368bb25d8c3d1060d0)
