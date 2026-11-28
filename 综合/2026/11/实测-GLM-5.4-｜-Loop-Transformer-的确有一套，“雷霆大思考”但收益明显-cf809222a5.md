---
title: "实测 GLM-5.4 ｜ Loop Transformer 的确有一套，“雷霆大思考”但收益明显"
source: "硅星人Pro"
category: "综合"
score: 84
published: "2026-11-28T11:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635941&idx=1&sn=8832c7cfa2fd48fad7e71865ef5384df"
tags: ["GLM-5.4", "Loop Transformer", "KV Cache共享"]
---

# 实测 GLM-5.4 ｜ Loop Transformer 的确有一套，“雷霆大思考”但收益明显

智谱发布GLM-5.4，采用Loop Transformer让28层网络循环两轮，配合门控渐进更新与KV Cache共享控制显存；实测已给出。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635941&idx=1&sn=8832c7cfa2fd48fad7e71865ef5384df)

## 内容

原创 董道力 2026-11-28 11:20 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b4b9fa3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FgdEn3pxzatTWcRfF887wpswnvCicT01czs5FMrPic0IIopiamRtdibqdtyjwl3AU4TG9SQvM4sDjQ5HQQtaicd9HD5l014fTAibtcyibqZR715diaU0%2F0%3Fwx_fmt%3Djpeg)

GLM-5.5 不得起飞咯

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bef9988a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQ3pAGhHSicLXUXHvuqMk5ps6p00pYaVl4u8jec1WRHHJS7lFT89vRkJrdZ8MxGjRzzaHmWYPrdWqnhdI3AAhEUYFiculiajw7zQU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者*｜*董道力

GLM-5.4 正式发布。它最大的亮点是采用了 Loop Transformer（循环Transformer）架构，让 GLM-5 基座模型中的 28 层网络进行两轮循环计算。这相当于让模型在回答前“多想了一遍”，据智谱描述，这个操作让 750B 参数的模型，发挥出了媲美 2T～3T 级别超大模型的智能水平。

GLM-5.4 做的示意图

当然，让模型“多想一轮”并不是简单地把代码跑两遍。为了不让算力和显存爆炸，根据智谱官方披露，背后有三项核心技术改进：

1. 门控渐进更新： 避免反复计算导致数据失真，模型学会了“第一轮先看清全局大意、第二轮再精细打磨”的分工；遇到越难懂的词，第一轮就会投入越多的注意力。
2. KV Cache 全局共享+滑窗独立： 多算一轮却几乎不额外占用显存——第二轮直接复用第一轮的“全局记忆”，只为当前正在处理的局部内容单独留出一小块新内存。即便处理百万字长文本，部署成本也依然可控。
3. 复用稀疏注意力索引： 第二轮计算直接沿用第一轮划好的“重点索引”，不用重新扫描全文，在几乎不损失效果的前提下，省去了翻倍的检索开销。

目前智谱尚未公布 GLM-5.4 的跑分榜单，但根据 30B 的小模测试，在考察数学竞赛（AIME25）、博士级科学问答（GPQA-Diamond）、长文本推理及指令遵循的基准测试中，**Loop版本相对基线有明显提升。**如果跑分提升的幅度可以一比一迁移到 GLM-5.4 上，那也是挺吓人的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4445ca1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatTaiaQgT0LeNKjwySjDdq9fXwUGXS6HHGicypRI2uyzY9foRwPbLz3ibKzNCcAadHvRJ8dUAB5pDvm8iaicvn4C0DHeYeV7MW3diaNdU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1

**实测 GLM-5.4 Loop Transformer 的优势体现了吗？**

## GLM-5.4 VS Kimi K3.1

首先我们测试一下，GLM-5.4 和真正大参数模型2.8T 的 Kimi K3.1。任务是之前测试过的 html 网页《万潮之门：潮汐退去后的巨环海城》和 blender 动画《木星轨道上的巨舰维修船坞》。

**测试1：3D 网页动画《万潮之门：潮汐退去后的巨环海城》**

我们把当初交给 Kimi K3.1 Pro 的《万潮之门》题面原样交给 GLM-5.4。录屏从海湾全景出发，切到广场、调高和调低潮位，再切蓝调与航道视角。右侧的 Kimi 原件可以离线打开，画面随操作改变。

GLM-5.4 首跑在 704.5 秒结束，5 次重试，未写出 HTML。按原题复跑时，第一份 HTML 因 JavaScript 变量重复声明而停在解析阶段。它随后重写了页面，但第二份 HTML 初始化三维场景时仍遇到未定义的 y0。**左侧是 GLM-5.4 的实际录屏，控制面板出现了，海城没有画出来。**

第二轮修复后也不是一帆风顺的，之后又发现着色器编译错误，修通渲染后还出现过曝等，模型随后调了太阳方位、雾色方向和泛光算法。

虽然生成过程有波折，但 GLM-5.4 的水面、建筑的精致度感觉比 Kimi K3.1 好点。

**测试2｜Blender 场景《木星轨道上的巨舰维修船坞》**

这题是要求模型在 Blender 里建模，同样的提示词。GLM-5.4 首跑用时 325.0 秒，服务重试 15 次，未生成工程。第二次请求在 48.5 秒内重试 10 次。第三次改为只交 Blender Python，输出 75,059 token，代码第 780 行有语法错误，末尾也缺少生成入口。第四次按原题用工具执行 429 限流退出了。

反正，我们看一下最后跑出来的模型。

和上一个任务一样，GLM-5.4 生成的效果，倒是真不输 Kimi K3.1 ，而且从主视角的布局上，GLM-5.4 的场景更加合理，有专门的平台让宇航员通行，巨大的环状建筑的照明灯也都打开照明，非常合理。

## GLM-5.4 VS GLM-5.3

上一轮我们测试了 GLM-5.4 能否和真正大参数模型扳扳手腕，发现有些地方还真有说法。那么接下来，我们直接比较 GLM-5.4 和 GLM-5.3，同一个基座模型，GLM-5.4 的新架构和新技术，能不能带来质变？

首先需要注意的是测试时候，ZCode 几次遇到服务器限流（429）或过载（529），所以 ZCode 可能会在记忆上记住了前几轮失败的案例，对结果产生微妙影响。

**测试 3｜修改代码，给《万潮之门》加一道闸**

我们先来测试一下模型修改代码能力。我们把 Kimi K3.1 做好的 3D 海城网页《万潮之门》交给 GLM-5.3 和 GLM-5.4。两款模型拿到同一份代码和提示词，在内港和外海之间加一道闸门。闸门一关，玩家拖动滑块让外海涨潮，内港的水位不变。

功能上两个模型都锁住了内港水位，船也都停下来等。但看闸口，区别就出来了。GLM-5.4 的四节闸板从上方展开，落到水面，开闸时再向上收回。GLM-5.3 的面板也显示「等待」，水面上却看不到闸板。复查三维坐标才发现，它的闸板在开、关两种状态下都藏在水面以下。

在提示上 GLM-5.4 做得更好，玩家一眼就能看懂船为什么还没走。GLM-5.3 只用一行小字显示通航状态，而GLM-5.4 使用更明显的提示条，红色表示「等待」、绿色表示「可通航」。

**测试4｜Blender 动画修改，增加拆卸动画**

我们把 Kimi K3.1 做好的《木星轨道上的巨舰维修船坞》交给 GLM-5.3 和 GLM-5.4。两款模型拿到同一份 Blender 工程和提示词，要给巨舰加一段 15 秒的拆卸动画。先打开舰尾舱门，把发动机吊到舱外的检修架上，等架子托稳了再松钩。

这个测试中，我们也能看到 GLM-5.4在效果上完胜 GLM-5.3 ，虽然都有对应的动画，但 GLM-5.4 明显更加完整，且在审美上和合理性上也比 GLM-5.3 好。但这里要注意， GLM-5.4 由于各种原因中断过，所以提交了四次，很难说会不会影响结果。

**测试5｜空中货站只有一块电池，怎么把货送上飞艇？**

最后一个任务，我们从 0 开始做一个小游戏，不再让模型中途接管任务，按理说会缩小loop 架构带来的优势。

货站只有一块电池，短关里，货箱已经在高台上，插上电池、接好通往飞艇的栈桥就能发货。长关的货箱还在仓库，玩家得把它推上升降台，通电锁好配重，升起货台，再接桥、把飞艇固定在泊位上。

玩法上两版打平，在给玩家的提示功能上， GLM-5.4 做得更清楚。长关刚开局，我们什么都没准备就点「发货」。GLM-5.3 提醒「先 load 再 raise」。而 GLM-5.4 一次说清了四个问题，货箱不在高台上、栈桥没接、飞艇没锁好，货站也没电。

从游戏审美上，可以感到 GLM-5.4 远好于 GLM-5.3，素材分件清晰，色彩多样。

最后，我们来对比一下两款模型在完成这批任务时的时间与 token 开销。统计口径只计算每道题最终成功交付的那一轮，耗时完整包含工具执行与等待时间。合计下来，GLM-5.3 共用时 28 分 02 秒，而 GLM-5.4 则花了 1 小时 19 分 09 秒。

拉大总耗时差距的“罪魁祸首”，集中在 Blender 动画这一道题上——仅这一项测试，GLM-5.4 就比 5.3 多跑了 43 分 14 秒。仔细翻看执行日志会发现，GLM-5.4 在保存好两种尺寸的动画文件后并没有直接收工，而是主动回头反复调整检修架位置、重新核查舱门间隙。这一轮里，GLM-5.4 共有 107 次模型请求返回了用量，而 GLM-5.3 只有 28 次。由于多轮工具调用会将历史代码与检查结果不断滚入上下文，来回修改不仅让输入 token 滚雪球，新生成的调试代码也推高了输出消耗。

但只要把这道“死磕细节”的 Blender 题剥离出去就会发现，其余任务中 GLM-5.4 虽然耗时略长，但幅度并不夸张，输出 token 反而更省。循环架构必然带来计算延迟，而智谱引入的门控机制恰好让模型学会了“简单任务快思考、复杂任务深推演”，这一点在实测的耗时与用量分布上得到了直观印证。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b557a971&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatTCPkiaPHCkodTcAQjdUcC1Ue7BrtibKSUlHJtpW86meC8OZZkupkPf1kGVCcvxEicWKdymSvUicHN0hSibLnmJnD2PdSia0BKaV1gnM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

经过几轮高强度实测，GLM-5.4 引入的 Loop Transformer 确实拿出了实打实的价值，在最终交付水准上完全不输 Kimi K3.1 Pro。如果与同基座的 GLM-5.3 横向对比，进步则更加肉眼可见，无论是视觉审美，还是对用户隐含提示、工程结构合理性的推敲，GLM-5.4 都明显更胜一筹。

不过，“多想一轮”同样是一把双刃剑。**在部分复杂场景下，反复推演反而容易让模型陷入自我修改的“过度思考”陷阱，**比如在首个 3D 网页测试中，模型就在反复调整中引入了阻断运行的 bug。同时，**一旦遇到复杂的工程难题，多轮循环叠加上下文滚雪球，也会让时间和 token 消耗成倍放大**，这也正印证了智谱在官方文章中调侃的“雷霆大思考”。所幸，在绝大多数常规任务上，它只需多花一点等待时间，就能稳稳换回更高的交付质量与更精炼的 token 消耗。

总体来看，新架构可以给到人上人，这也让人更期待它被用在更大尺寸上的表现了。

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635941&idx=1&sn=8832c7cfa2fd48fad7e71865ef5384df)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cda3235&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQpZNMp85ZTQyLpbDYMYyyUlU9EDYfhS0Ts4WIAdPnMIV1bhCO1DYiaicDorELLWRBH4Z0mYBmMtiaWRibS5A6VpzCmEXicRtyOSFNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=1&sn=702aef38829fece86bdbdaeb2afd0318&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=520c293b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSA8W52SW84PRpJru2I9uzZl0evejsQoP4XVud4ibicp05xMDlbKbFOK6aoPRfcuDzCwhMcqt4BIFfPaNVyS0Vbic6uxGz7n9WU2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=2&sn=ad03e238fe7692931c2ef36e96b8194a&scene=21#wechat_redirect)

点个**“爱心”**，再走吧**

[阅读原文](https://www.pingwest.com/a/319978?preview=Ypmwh7q1Z1mRiampoaWhqZmNhYQO0O0OO0O0O)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=dfb9720a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247635941%26idx%3D1%26sn%3D8832c7cfa2fd48fad7e71865ef5384df)
