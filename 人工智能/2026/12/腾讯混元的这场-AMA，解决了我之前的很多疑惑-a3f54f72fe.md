---
title: "腾讯混元的这场 AMA，解决了我之前的很多疑惑"
source: "大模型智能"
category: "人工智能"
score: 78
published: "2026-12-01T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557871&idx=1&sn=1a05cb154047c4d3d68292ef1037d06f"
tags: ["腾讯混元", "Hy4 flash", "Reddit AMA"]
---

# 腾讯混元的这场 AMA，解决了我之前的很多疑惑

KOL转述姚顺雨携腾讯混元团队在Reddit开展AMA，详解Hy4与Hy4 flash的技术路线、训练方式与架构取舍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557871&idx=1&sn=1a05cb154047c4d3d68292ef1037d06f)

## 内容

刘聪NLP 2026-12-01 00:00 吉林

以下文章来源于：刘聪NLP

**刘聪NLP**

不会rap的刘聪，在这里分享着AI的flow。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=30dd6713&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTyPHPCb6AfxswC1Ria1upYBzFH3L9bXhQKa6CpGlJ7ciaWxSiadhnjlpBBUiaqUdprPdLmO70t60w4gujQouBrp7XnfGml5Gvv4iadw%2F0%3Fwx_fmt%3Djpeg)

姚顺雨带着研究员们亲自下场回答。。。全是干货

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 刘聪NLP

大家好，刘聪NLP。

昨晚上可能大家都在围观 Claude 验证黎曼猜想，但还有关注了一个更有意思的事情，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f490e54&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRPOJ5pZgarPLPxMviaib8AfC7CwibkibeMqdib01PhNsiaVxxcXXFIsb6KlLIsYkUpevYL2P8qEsKY5K5gAt00WibF8OhWP8rMrpibia45c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D0)

就是姚顺雨，带着腾讯混元团队，在 Reddit 做了一场 AMA（Ask Me Anything），

对 Hy4 以及 Hy4 flash 的技术路线、训练方式、架构取舍、未来规划做了详细的回答。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5af0fc7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRN7hwJYo1eib0ZPsPuIwGhDO3LhKZ0O4oNNuv0S3DHsOENyxIZ3sxm0YMEpLUEsT0OXJJ8Fe7mF7Lr4fAgo13mkoiaicrBErG5uhM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

说实话，我前几天在 [Hy4](https://mp.weixin.qq.com/s?__biz=Mzg5MTU1NTE1OQ==&mid=2247504495&idx=1&sn=8ad4d6456a493d35673500e16f3ed0f9&scene=21#wechat_redirect) 和 [Hy4 flash](https://mp.weixin.qq.com/s?__biz=Mzg5MTU1NTE1OQ==&mid=2247504719&idx=1&sn=f5cf0c19660c35778ca68f7488ade1b5&scene=21#wechat_redirect) 发布的时候，我都有进行一手实测，详细可以看当时的评测文章。

让我比较吃惊的是，Hy4 系列模型的整体进步，Hy4 正式版进入国模 Top 行列，Hy4 flash 的高效推理与价格。

当然，我对其中的一些细节也十分好奇，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=be610b05&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeROmLYfvC68KiaXTKk8ia2ia0Q32xGcUCP0dsn7q9jVNL2a6VDd7FnwVQuhBTVGibe5llIu63DDA7yqFiaBoLsHv7jVz61UuZnJgaRWI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

可恶的 reddit，我 km 不够，评论别人看不到，气死了，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0ed4751d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRMGicia41ndPgQ5VSiaSUuWY2hQSqWlpAJquHEn0bpXcPZM4uUaDic0gibt2DyjqlcIIHfXcI2OXpNibTdRGrRzYiaDTvKvTnXHPwnDiaQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

为了能跟姚顺雨同把框，我还去海鲜市场搞了个号，结果一样。。。我真是气死了

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=33bccfea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeROQGnIwsedQ2UVjGv40KxMicbedIP8XzicmZrJmGMngoy9HC6WiaWGg2dsZLKxfloWPkkB5aawEJXwI4drPKwib2cDx2ACicS6iamzuo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D4)

不过，其实也不影响，我刷完整个 AMA 内容之后，发现其实大家关心的问题都差不多，

基本上我的问题也都覆盖到了。

大家最关心的一个问题就是**会不会开源更小的模型，**

flash 模型虽然激活参数之后 12B，但总参数有 220B，对于很多企业来说，本地部署成本还是高，

ama 里都是问会不会出一个对标 qwen3.8-27b 或者是 3.6-35b-a3b 的这种尺寸的模型，其实对于开源社区来说真的很刚需了

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f9208c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeROl8RAdqtKL0lpYDoHvzpXAUP8tJaWQFibqvP2sPMTh2ZFd68RXtGib1ic9D5q9D5WeuI9DXeSPhWvia3aibPCRWMJJhM1LbjASupUg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D5)

混元团队说敬请期待，

但从 Hy4 正式版到 Hy4 flash 发布只间隔 2 周不到的时间来看，我感觉内部是已经有了这种小尺寸的模型，或者起码已经在训练了，只是看最终效果，或是啥时候开源吧。

我之前写 Hy4 flash 的时候，说它补齐了腾讯模型生态的一块，不过那时主要考虑的是 WorkBuddy 这类办公 Agent，以及企业级 API 场景。

**但如果小模型又开源、效果又很好，**连本地部署这块也补上，那就真的有点无敌了。

当然还有一个意外的消息，Image 模型和Video 模型应该也快了。。。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e35722aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRO1azfjAMfrjQF9JstpB13Y33FJnh46vwQseWriaHJt3YzmibmH6n1YBOvGEibfpGw6A0FtabKv5eeA2ttUaABRSy1uqMMDf1SyzQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D6)

如果你有测试过 Hy4 模型的话，最苦恼的一定是它的雷霆大思考，这个问题从 preview 到正式版一直都存在，

官方也坦诚的承认了这点，并且在整个 Hy4 后训练中最难改进的是也是过度思考的这个问题。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c86bd45e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeROctZiab5kaIQR5Pa7qCJrCwMr53vezmj1qUPIiaXrbmj9K2d5iaSLPm4GPiaaUlhvOhV8hPurTbjXfcAYz7YlvMtZPdocDicNT5Xyo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D7)

其实我们都知道inference-time scaling，当模型参数不够大的时候，延长推理是提高模型智能的最好方法，

Hy4 本身是旗舰版，从体现智能的方向无可厚非，

推出 flash 的目的也是为了提高推理效率，并且 flash 的思考是真的高效。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c164208c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRNr3rTSWVFZryrUHyyqXTVy3Hp2zNOY41ORpsibEJyk90qNwpEECRiaebnyEItHkc3HgjouRian2jR880AGbo001GtRbNWhUytLPA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D8)

我之前测试 flash，觉得做日常任务很利索，但到了复杂页面、3D 和一些知识、空间细节上，会有一些欠缺。

所以，我很关心，flash的下一步更新，会不会为了更智能，又把思维链拉长了，哈哈哈～

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=513bee3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRM0h36AuTEbocmjMqYZpQKW3mXlxuh7tIWpfBnUicCoZfMywAUmOd9drniaeWNBjK9I8sONibVKOc5KBsFv4SHiao6FgqpibJ53ibpRc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D9)

混元团队也有说，现在的训练还是不充分，有很大的提升空间。

关于 Hy4 和 Hy4 flash，我有对比过，两者的结构上是有所区别的。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cf6fd49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRNnDJTOqta88lUeZ3FsqvnpO5olWNm1zEtjtN2CeZvY9f0aTrneYDqHlbow8to1vpJgRYBp8aeFSDYwXUibaJBoxewdB86Munbk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D10)

Hy4 的 78 层主干都采用稀疏注意力，flash 则是12 层稀疏注意力 + 30 层滑动窗口注意力，还引入了 LatentMoE 和 Engram，结构上的调整相当多。

我当时猜，会不会跟训练稳定性有关。

混元团队给出的解释落在不同规模下的实验验证，以及模型和推理系统的协同设计上，SWA 可以降低 KV cache 的占用，减少服务成本。

至于 Hy4 为什么选择 MLA，他们也讲了当时的取舍。其实在 GQA 和 MLA 之间，反复权衡过很久，在他们的实验里，同样的 KV cache 预算下，MLA 的模型质量更好，但计算强度也更高，推测解码时容易碰到 GPU 的计算瓶颈，

引入 DSA、降低 MLA 解码阶段的计算强度之后，这个取舍才发生变化，最终选择了 MLA。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ec53321a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeROwu4yZ1dXPlia6SEkwUkRibegaLlOiadJnWXrHVkIVpPdicT690FgB6zUQ4IBtgxkIhMdqPXz9rulGtJQUccLyEVsxHBdvAwQr3Ag%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D11)

同时，采用iHC，核心还是相较于与 mHC/GR 相比，iHC 结构更简单，在提供相近性能的同时，成本更低。

下一代训练方向上，科学和具身应该会是未来的方向，毕竟 OpenAI 和 Anthropic 就是这么做的，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=82747773&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRNbd5MSj04YibeTdhxCKQgiaJNicQNvsibXyDtYYwwHicnoZXCC7PvSUdHF6K1A60btKpuaUW8hd9yEhG8twrA0iaoL6eX1mVh5cr9Dk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D12)

但 AMA 里提到的创作的这个问题，蛮有意思的，

我们都知道，现在很多 AI 写出来的东西，套话太多，新版本的模型，可能比之前版本的模型更差，

模型能力越强，写作效果越差，

核心还是模型在训练阶段里，目标奖励的问题，在这个 work agent 爆发、代码能力极度重要的时代，

创作确实容易被忽略。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=400c9622&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRNLtl3T7ziaF0XSbZMRFxdWsjBPtNNA7K4BykD8rA8hhgd8zGzhmLC9qhSERbdpicKa0QFB1QuFUeLuiaUNFicgqfO7dtbHb38SnYM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D13)

在 AMA 里，其实反复提到还有，打牢基础、提升智能，跟产品紧密协作，把用户体验做好。

我觉得这点挺重要，也符合我对 Hy 系列的期待。

腾讯一直以产品能力见长，模型进步了，用户也得能在产品里感受到。

WorkBuddy 最近这么火，日活已经超过 1000 万，

这里面有产品本身好用的原因，我觉得也有 Hy4 这波模型进步也十分关键。

最后，

这场 AMA 看下来，我能感觉到，他们知道自己哪些地方还不够，也愿意把做过的取舍、准备怎么改讲出来。

这让我觉得，混元团队确实很值得期待！

挺踏实的，哈哈哈。

希望越来越好，期待 Hy4.x。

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a85aeea5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557871%26idx%3D1%26sn%3D1a05cb154047c4d3d68292ef1037d06f)
