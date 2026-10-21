---
title: "一套可进化的绘图Skill，我的豆包工作Agent起飞了"
source: "PaperAgent"
category: "综合"
score: 72
published: "2026-10-21T16:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512874&idx=1&sn=df7ec32b62b05ce0a7525469fa887a82"
tags: ["豆包工作", "无限画布", "Agent Skill"]
---

# 一套可进化的绘图Skill，我的豆包工作Agent起飞了

作者用豆包工作无限画布与Seedream 5.0 Pro搭建可迭代的论文绘图Agent工作流教程。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512874&idx=1&sn=df7ec32b62b05ce0a7525469fa887a82)

## 内容

PaperAgent 2026-10-21 16:45 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=47fb5519&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCBPfjDSLRnhia5p8Hn8VzSMAHratO6iahwmrCspU40hZ4hwQTwu4RhKo8ROq7WBUR568zDtleq4aReBicXujLZfGUDlWdDXnAH4I%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

挖到一篇不错的论文****Work2Skill****，想用Agent做个分享或汇报，但纯靠对话，有个致命伤：做图或海报就像一次性盲盒，细节调不动，还要来回切换App。

![打工人专属：把真人日常操作提炼成可复用的Agent Skill](https://wechat2rss.bestblogs.dev/img-proxy/?k=37eb2bf1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDkpynaV2h97Ea3yicYrcCovLoiadIo3qPIlcoqx5WckE7icFKibXcUplCibJTx7sial9C3XvR7bIthHMmUAUVsaIRBShjfnib7y9DBCQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

打工人专属：把真人日常操作提炼成可复用的Agent Skill

这次换了个打法，我用****豆包工作****最近上线的****无限画布****，摸出了一套****可进化的绘图工作流****。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d132da39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAWLTZIP4kCN46Tvhib7p7XDnuHHX04D5DJibUOzFcRb2NH7puTmpaLibBWvveIP7icCpZEUiakThjSHVaAibjPgk6wqol6rPjfib7kX4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

让Agent先出初稿，你来调整整体布局，再让它按选区做局部修改；甚至能从画布直接跳回对话，带着****上下文****继续死磕细节，不用切换App。

先看Work2Skill论文的最终成品。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=34fb5a17&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCG5KP8ic64v2nLvDIt3ibfJibLuILe91R3NZyzojWHzJfj6s4dIxFwzovoz0Yd8h5LkklFBNzjKMWA6lqBsEc7JjsjhJfo46aFzQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这套流程走下来，很丝滑，****无限画布不再是一次性图片****。

下面咱们手把手复现。

## **建一张论文解读画布**

打开豆包工作，输入斜杠，选择****创建画布****。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a7c520c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAFJNFmJicTRalu6ptUz9WiadOxU33BxdibXYAUtojsFcHgwy11YD3zpKt2ZsMxIRFib2MglzLeC3GE9ooBurpCUxX45ictK6CXic5AE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

左边是对话区，右边是无边界画布，可直接添加图片或视频图片生成功能，支持最新的专业模型****Seedream 5.0 Pro，Seedance 2.5****。

我把论文的标题摘要页、方法节、原图页、结论页、参考文献首页截图拖进画布。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdc81800&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAPhMyCuxIzAYmnHNgK8gq1pvYXvr10z299xvUiawkSCz9HENJbV3HQ2QTVxC7T7QyNK5AuUzoTRjhvjAibOCDDxgyEk0r1SHrbA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

画布上同时有原文和成品，后面每生成一版都平铺在旁边，改到哪一步一眼看清。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0dfbd55&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD8pNQ8XARhMebVEgyZFOQiaNDpy2lwtCqNss7UicBysiaPGCkPXSNUqeXsFnEa6C27qSEDLW1VMn0tMvVpEshQKLZwvSKTqxTCZM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这样，****原文、草稿、成品并排，不用在PDF阅读器和设计软件之间来回跳了****。

## **生成论文速读卡**

提示词我写得很详细，从论文中抽取的关键信息，卡片的UI布局：颜色，版式，大小。

*从论文提取关键信息*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=83bb0f23&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwBOSiaShUlQDPdTAaHJkvwibCK4DVrdchSBW0icyDhzAFg2ibCoGm9PYWMLjNnVC02wrLvsF8kHnkibQFU8R5FKbmBfzwiaTvP1yZmak%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

输入的指令内容，豆包工作全都get到了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b695297a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAunRaKzvscbSoeAduiazSOA0KDuQJU4sTQAU5ZS9acW6PibDp6AZHMcLQubW8ZMZdM0MkkmFK6s9Zb1h1iaTaPLkqMIXuNFPAfR4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

一会儿，速读卡落到右侧画布上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f41deffb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCkDZTdwQPibTib8zv8xY3YmQJPibfIDPeS614YrIagPYmCBsFltPeMZwSkvYqllT34MmfjXg4A42icibB1srWF5HP9Udw1dAOCj83c%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

我放大核对了几条：Work2Skill摘要（把真人电脑操作提炼成可复用的Agent Skill），方法核心都对得上，卡片没有自己加戏。

## **可进化的分图层改图**

第一版出来后，一些细节我是不满意的：“AI就会了”，不如”Agent就会了“来的好。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce789cc2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDd2iaHia5ZFKS5Qtr9AuDmrDYtuWYkH1ibGw8ToDfn343kyJB6nLmX1gmNN8PlFliaezeQkF9Q4s75icsK4U7YIWGd3wMJHkq1ONicM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这时候我没有重新生成整张图，而是选中这张速度卡点****分图层****。画布上这张图被拆成一块一块的，分得非常细致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79a96bb8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD6aficqOM8iccTU1l1pyHmAEzxfwqkEERICVE7F1blialGGmiaEkFSfYlxPLzNBUFCT3zur8Sq6FGjVtECkSw5iauoIjGdqOQZq5oE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

我选中“人做一遍，AI就会了”文字块，直接在画布上输入修改指令。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=00cb00f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBiaUaUjFPDPavib1icYFvQIaALcPrf1ouDF1atiaQXvrNtibqb7CJxRYFA7S7jaPNwj8A2FPfnZAMqHdN9ib0LA8WZicS72XlgfibLuibc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

之后，豆包工作按要求只单独修改分层后选定的区域，速度很快。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b08c8eb4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDKlL0PU4Jp78icnzvgWrS1Xyls9D3e1tfMM17e7CIDkViaZ90hswoG3ZpXykvA6rBO5Gia9rYAHgohiahVrSyOOUamibQicWZVADEWA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

改完再让豆包工作多出两版不同排版，并排摆在画布上，一目了然，挑一版中意的就可以继续下一张了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c822be90&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA6CeEMEb7lP6LtchqTCiauyENPCnb1dFstcfkM9nFJfvyq2mx2hguswoF6hFj0Pb95wjMdgDvHdLfcU0Vpdx8ibe4vhMibTic4ibKw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这个过程，****无限画布的优势立刻显现出来了，审稿意见式地改一处，不牵动全图。****

## **做一条30秒论文讲解视频**

速度卡素材都在画布上了，接下来，让豆包工作把它们串成一条视频。

这里提一下用到的****Remotion****技能，它是面向Agent时代的开源视频工具Skill，用React代码生成视频。

![https://github.com/remotion-dev/remotion](https://wechat2rss.bestblogs.dev/img-proxy/?k=c932d11a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwANYwKchESVACL8XmhCK9zRKux2FEyAox5JeRHicIwvukhsYAClLNudnwf1xGTia0Qugus9AnoMTLEKyYWvVCeJBargTSqkKWm7w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在****插件-技能-伙伴****管理页面有多种方式安装该技能。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4afdfa8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCyrVBlUibtoiaCX60ZMM73tr4GCdXP2Z6icSs4KmlsF5szDp9Fp9lMWFZ68QMB6E3udwaxOPice3YO9B216DbxMnmQpuQ5DfyQUac%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

选中用到的素材后就出现在****豆包工作的对话框****，接着输入指令调用****Remotion技能****做一条30秒视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fd2e0a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBibjBudicSfwWiamqJhHticrp0vsqp7A5u8GJU0YaCHfE25yDZ4HpJWZH8cd93P89vdrOhIyFUicQepKNXKMuOibEdDa3tGUEkHaxFo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

豆包工作把整个任务拆成三个大步骤执行：准备脚手架，编写5场景30s轮播，导出MP4。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e387cbf6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCebOkouEMjTkCTMiauvYCdfJeSx4EWMH0WOcHzgjXfV8SPZtGOcP61oGa5ibDFLk9BO4Y1mX5v5Yk7pQo2IokqP8yV7XjDuUdlE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

中间经过抽帧，渲染，画面校验，时长校验，分辨率与帧率校验等多个更小步骤，非常专业，整个流程大概20多分钟。

![没有用浏览器录屏，画面用画布里的速读卡，](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c7f5c2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwD7BjhATxIL2wrWNPqszQk6eMeNvWBvPtBxCwps8LAH8fbVM7eS0XAXJxA7gicojicOz4n5hKPCaSls9gK9tarLwexkHSC5ia6mwM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

没有用浏览器录屏，画面用画布里的速读卡

视频生成后，我抽了几帧看是不是符合预期，整体上和素材保持一致，质量非常高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c82aa5cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCKd3k7PaiaFQspTuvcyWEy23kA97Z97rRic9ich10rmugCY8VYB4I2ib59iaXyWlQdicvUZ653LNJEpwqfzTWqeZ92s0MRBg8xWuSCc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

视频最终成品效果：

## **说点真实感受**

三件物料都在一张画布上完成，PDF截图、速读卡、视频分镜并排摆着，改哪一版、哪条对应哪页，一眼能回溯，分图层改图注也比整张重生成省事。

从图文到视频一套下来不换App，****一个豆包工作搞定****，很省心。

从****Skill****到****Loop、Harness****再到****Jev、RSI****，选一篇你要分享的论文，跟着做一遍，这套流程是可复现的。

网页搜索豆包工作下载电脑端，新用户可以领30天会员权益。老用户可以每天上线领额度，3个月内累计签到30天，比会员额度更高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=547377be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAM5qdM0bWJRpMRPFPyjvEgtR2M6G0icyy3DmLhjwiaDGHId7oSKT1ztMmRWcmWicPzq3BdZrehNAIcfPhaDFU1d0FJdxRlDZAujw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a79e7399&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512874%26idx%3D1%26sn%3Ddf7ec32b62b05ce0a7525469fa887a82)
