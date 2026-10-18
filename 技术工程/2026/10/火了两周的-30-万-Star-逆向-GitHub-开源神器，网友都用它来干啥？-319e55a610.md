---
title: "火了两周的 30 万 Star 逆向 GitHub 开源神器，网友都用它来干啥？"
source: "逛逛GitHub"
category: "技术工程"
score: 75
published: "2026-10-18T11:08:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537852&idx=1&sn=641d50231c757ac9c628f8657e3024c5"
tags: ["REA", "Codex", "逆向工程"]
---

# 火了两周的 30 万 Star 逆向 GitHub 开源神器，网友都用它来干啥？

逛逛GitHub介绍30万Star的逆向项目REA，展示网友用它配合Claude Code、Codex复刻软件与游戏等12个案例。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537852&idx=1&sn=641d50231c757ac9c628f8657e3024c5)

## 内容

原创 逛逛 2026-10-18 11:08 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84492bbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU1kE7Y44QvXickeicVAxGE2uAvWNePnvM9FPDvekBRmnMVdUpyJfictN7azA12MEpUsichJyAOJIZKkRDgCRkibh1U7phckicn8W7GYI%2F0%3Fwx_fmt%3Djpeg)

这几天关注 AI 的朋友，应该都刷到过 REA。

这个开源项目在 GitHub 上已经有 30 万多左右的 Star，真猛啊。

能让 Claude Code、Codex 这些 Agent 工具去研究没有源码的软件，搞清某个功能怎么实现，再给自己的项目写一个类似的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68e22b6b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2p1tjmV4XQZxffzgWL6fib8KZJhxbKuX6sC9gDyOSoYa1lEkIibBXibu6CfPDm7pqyylmAphox7OZsLBndhSS4C6eTEib11fOXO80%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

项目火起来以后，各种案例也跟着冒出来了。

有人给自己的录屏工具加上自动缩放，有人把《大富翁4》做进了 iPhone，还有人连家里的马桶都用 REA 破解了

不过，先说一下。

有网友拿 Codex 接入尝试 REA 后，自己用了好几年的账号被封了。

具体封禁的原因，我猜是 Codex 底层的风控对于一些偏灰产的操作是有一定的监控机制的。

可能就中招了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=964f3340&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2OvfSh9AqEp7bFXylibLjujXSdicK02lrQsQnsf0SCNwRBDmEfEssYX8m5c9CTfCtpoVZtDUGM0Elh7YFicg11e0IKj6picFAvFB0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个项目已经火了好几天了，今天就集中看看，大家到底用它做出了什么。

**01

**网友 12 个案例****

① 把智能马桶搞进电脑状态栏

先看一个最有画面感的。

有位网友研究了自家智能马桶的微信小程序，让 Codex 配合 REA 找出蓝牙控制方式，然后给电脑做了一个状态栏遥控器。

按作者的说法，坐在电脑前点一下按钮，就能让马桶翻盖。

地址：<https://x.com/thinkszyg/status/2109309251533570509>

前后大概花了半小时。可以看到做出来的控制面板，常用操作都放在里面了。

平时智能家居往往得打开各家的 App，或者去找遥控器。

② 把《大富翁4》做进 iPhone

还有网友拿 REA 研究了经典游戏《大富翁4》，然后让 Claude 用 Flutter 重写，再编译到 iPhone 上运行。

熟悉的地图和界面出现在手机上，玩过这款游戏的人，应该一下就有感觉了。

地址：<https://x.com/iam678/status/2110618564608880843>

研究花了一天，重写又花了一天，自己觉得完成度已经挺高。

不过，把小时候玩过的游戏做成一个适合现在设备的版本，光是这个用途，就足够让不少人想试试了。

③ 把 Claude Code 的背景动画做成自己的网页效果

Claude 桌面 App 的 Code 新会话页面里，有一片缓缓流动的字符背景。

鼠标移过去，字符会跟着产生变化，看着挺舒服。

Henry Fan 用 REA 研究了这个效果，让 Agent 写了一个独立版本，还把代码开源了。

地址：<https://x.com/Henry_Fan_lh/status/2110984628836376688>

字符会形成流动的图案，鼠标点击后还会出现涟漪之类的变化。

旁边有个调节面板，喜欢什么颜色、想让它动得快点还是慢点，都可以自己改。

拿来做个人网站背景，或者给自己的应用加点动效，就挺合适。

```
项目代码地址：https://github.com/Henry-fan88/claude-code-background
```

④ 给自己的录屏流程加上自动缩放

做教程的人，对 Screen Studio 那种录屏效果应该不陌生。

鼠标点到一个地方，画面会适当地放大，镜头再平滑移过去，观众比较容易跟上你的操作。

Simon 聊 AI 就拿 REA 研究了它，想弄清楚什么时候该放大、镜头该怎么移动。

查清一些规则后，他让 Claude Code 写了个简化版本，接进自己的视频制作流程。

地址：<https://x.com/HanZhang415188/status/2109843188341207283>

这段演示，就是用这个工具录的。

它还缺少完整的可视化编辑器，部分效果要靠改文件调整。

但自己经常用的录屏效果，现在可以放进自己的工具里慢慢改了。

⑤ 给电视做一个电脑控制面板

这位叫 greco 的网友，把目光放到了自家的电视上。

他用 REA 研究后，做了一个电脑上的控制面板，可以切换应用和输入源，调音量，也能当遥控器用。

地址：<https://x.com/greco_dev/status/2109842197654692349>

作者还列出了 Mac 屏幕镜像、屏幕时间和画面调节等功能。

一个窗口就把这些操作放到了一起。如果你经常把电视当大屏用，这种控制方式就很顺手，不用每次拿起遥控器在菜单里找。

⑥ 把幻灯片编辑器接进自己的产品

宝玉想把幻灯片编辑能力接进自己的 BaoCut，于是用 Codex 配合 REA 研究 Claude Slides 的编辑器，再让 Claude Code 整理和重写代码。

做出来以后，幻灯片编辑、预览这些操作，就成了自己产品的一部分。

后面想调整界面，或者改改操作流程，都可以在这个基础上继续做。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69438ed3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU15zvDvMFx7hWlgQn2nKQ5Oxia4MrTQoHKc1eqSkq0rZDbnUhnVQibIZGDIeR2gRMgc1rH01vo48RMRvewlQsSCdDckpYNZVdxfs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f5ca7d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU21IzPvwBXttFGwaNSWhfQctDywFiadEK1Shtysu1JOsnudiauD2NzyKeQgHSvEXLZfSsibhCfx2hOeWoJHicl5PBiajGrorpKttYGY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8fb03d0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU2xiczuKqHru2tuKjEtLNuOe1gzS9eEGpckLQh1bfDYUncCdEWM80F1W9TibI4pbQBkn2BrXmanib6Akn3ezKhYB42yQeh5E6pTbA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=af6c9288&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU1rzW5pIA47N5q35cMLFrFVEa6DNrianXh2E2MRjg6lpVY5MeyAzEJ86aibPRblqD7HcOI8YyflXng7fV4SXMvsw6lY580e6qpdg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

地址：<https://x.com/dotey/status/2109151666020794711>

⑦ 做一个自己的 Mac 清理工具

Iceman Shen 用 Codex 和 REA 研究 CleanMyMac，给自己做了一款叫 ClearSpace 的 Mac 清理工具。

它能清缓存、管理应用，也能找出大文件和重复文件。

界面里还能看看，磁盘空间到底都花在哪儿了。已经有一套挺完整的产品界面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1625230d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU19uwZSibsHPZshxG75Mdn9iaXnJMuzvg399cqS2iavic1NNwvxBPp6djG8uibLYpCib1w0FcxHiaWjKHvf9hox5FXlSAPIDvnyy2D9zw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b5c3822&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU2JZrdI0pJHJDWMYatnl1KH2Tk6KbrEjTwxDUqiarxbmCWyI2YS39obFkYrqX84joWKSMiaEud6TmJr2WXyX0yojV1WXFr62kw0k%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

地址：<https://x.com/iceman_shen/status/2109665812017746132>

⑧ 参考 Typeless，做离线语音输入工具

Chris 想给 Typeless 找个替代品，就让 Claude 配合 REA，先看看这个 App 是怎么工作的。

最后做出来的版本，可以按住 Fn 键说话，松开后输出文字，还能整理口头表达。

过程中发现，原版的识别和润色都在服务器上做。

于是，他另外接上本地模型，才把整套流程做成可以离线运行的版本。

地址：<https://x.com/Chris62771610/status/2109887689147421063>

识别还没原版那么稳定，偶尔会漏字。

⑨ 让自己的网页唤起 Codex 评论框

宝玉老师还研究了 Codex 内置浏览器的网页批注功能。

平时选中一块内容，就能写评论、带到对话里，他想知道这中间是怎么连起来的。

于是让 Codex 用 REA 查代码，自己配合操作，再做一个测试网页验证。

最后找到一个已有接口，网页可以唤起评论框，还能把内容预先填进去。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=91ad5a37&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU0ys28rx6YngsLX5hZbDxsD4rtdItLBl6kJpzO6k4LyNskBNAw9CR7F494L01b9L2OZqDJUMZuEZrJ8A3CeN07JuAZHNm855eM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cb1b9240&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU21TyuUVoZ7TXbIEcgup8tmlWcBT8pdWtsFju75G5BNIFS3NFJLWguT2sEbSic1pjiapBFH8k0yDmNicJD1n5l2UFLolPSIEzrrpI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ee2e512&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU2E8JNh0Rib7qiaj9WKADficpyeJw2GTr9S95TjSSxtfMClXibAYBDib5D4mIAz1J6ldCr28Ray3Wk7XkPnP9icGDADOERbeJjHrBQNs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4f32d39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU3oHU51Gz2cMB9f5h1ojgr9ialnczUB42QVXHLvNmOkjiaYcBnsegzukKdGrAkdpUyAcj95cMK9NiamJXnoDC8y8ibUwblCzF79wlU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

地址：<https://x.com/dotey/status/2109417222724600172>

**02

**REA 背后原理****

看完这些案例，就比较容易理解 REA 在做什么了。

它接入的负责分析程序运行逻辑的工具，很多早就存在了。

REA 把它们接到 Agent 身上，Agent 可以自己调用、继续追问，最后把结果整理出来。

它确实用到了不少现有开源项目。

比如 Ghidra，用来分析编译后的程序。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d85ff633&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU1vz2fxvgicCCy594ff9zIjzmQuOhzwwaLZEy8QdrL2aIUHIqOsWG2eicMS1jNHALKNf3o6CXJG8SWnZk6ayOmxxpYFpnNfk5c2c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
地址：https://github.com/nationalsecurityagency/ghidra
```

JADX，常用来研究安卓安装包。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b64a1904&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU1X6JVhcurwibNxP1ZtXW9SELQSpbE2WTxGHe69yH4ia7kicwpiaxNwAbGUjcpIKbrE6pteLcic7CHqH0uQTibddibNx6eQ3fkDlThqHk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
地址：https://github.com/skylot/jadx
```

Wakaru，可以辅助处理部分 JavaScript 重建任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c407d86e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3ErBzfeXIsa7FxRGyBb9S400GVWS17CKFHxKovNJckxBV7meia58x5AoEdL74wR3VPw9nHCZOInFplWwWfdSUEHw11t1gibQcR0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
地址：https://github.com/pionxzh/wakaru
```

Hopper、IDA 这些商业分析工具，也能接进来。

具体用哪一套，要看你分析的目标。

REA 本身包含本地工具，既能从终端调用，也能作为 MCP 服务接给 Agent。

有了 MCP，Agent 可以发出具体操作，比如搜索函数、查看代码、追踪调用关系。

REA 把相应工具的结果返回来，Agent 再决定下一步查什么。

此外，REA 还配了操作说明，告诉 Agent 遇到不同目标该怎么调查。

返回的分析结果里，也会记录依据和限制，哪些查到了，哪些还不能确定，尽量交代清楚。

这对后面判断它有没有理解对、重写得对不对，很有帮助。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29c23ad4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU35sQNS40JFmlbBMxpVRyJaGQq09SXE6Io5eia6Gx3EIULtz2dUqFqx1UFdJ84aE3vu0UfP8f8LCD8cCLTb6OdTy1GNeyTf2ASc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

你提出想研究的功能，Agent 用 REA 去查，整理出规则，再写一个适合你项目的版本，最后测试和调整。

做出来的新工具，是这几步一起完成的。

**03

**怎么安装****

直接把本篇文章丢进 Agent 里面，让它帮你直接装好并教你怎么用。

或者自己先准备好 Node.js 和 npm 环境，然后执行：

```
npx rea-agents@latest setup
```

按提示选中你实际使用的 Agent，比如 Codex、Claude Code 或 Cursor。

它会列出准备修改的配置，你看过以后再确认。

安装完成，重启对应的 Agent 工具，让新接入的 MCP 和配套操作说明生效。

想深入研究原生程序的函数逻辑，需要另外配好 Ghidra、Hopper 或 IDA 等分析工具。

研究部分 JavaScript 桌面应用时，可以先用静态分析路线，不必把所有引擎都装齐。

这些工具各有安装要求，部分还收费，具体按官方文档配置就行。

第一次建议拿自己写的小程序，或者自己有权研究的项目试试。

```
开源地址：https://github.com/morluto/rea
```

04

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=23a8ff41&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247537852%26idx%3D1%26sn%3D641d50231c757ac9c628f8657e3024c5)
