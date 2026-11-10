---
title: "把你的 AirPods 当鼠标用，这 3 个黑科技 GitHub 开源项目有趣。"
source: "逛逛GitHub"
category: "技术工程"
score: 60
published: "2026-11-10T13:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538431&idx=1&sn=74a9f0be88c711205e42507b6b8e2b92"
tags: ["AirPods", "开源项目", "头部追踪"]
---

# 把你的 AirPods 当鼠标用，这 3 个黑科技 GitHub 开源项目有趣。

盘点把AirPods、Apple Watch、MacBook边角改造成鼠标或快捷键的三个GitHub开源项目。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538431&idx=1&sn=74a9f0be88c711205e42507b6b8e2b92)

## 内容

原创 逛逛 2026-11-10 13:20 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=975cfd67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU0vG8RKXy0aF71soa5dvMjZVDwXVtuPiaMUDAqg0NLj1bJL13teeFIuYkkA5SHxyAm0N7gPACZgMF1LrgRyPHJyRUBr0yk6XMXQ%2F0%3Fwx_fmt%3Djpeg)

**01

**把耳机盒握在手里当鼠标****

有人把耳机盒搞成了一个空中鼠标。

手里握着 AirPods 充电盒，通过手腕和手指对盒子的操作，就能实现类似空中鼠标的效果。

这个帖子在外网确实还挺火的。

作者说后面会开源，但目前还没开源。不过我找了几个非常类似的开源项目，可以看一看。

比如这个就是把 Apple Watch 手表搞成一个鼠标。

指向屏幕即可移动光标，轻点即可点击，长按即可拖动。

```
开源地址：https://github.com/umarz317/WatchPointer
```

还有一个是把智齿头部追踪的 AirPods 变成 **Mac 的鼠标**。

戴上耳机后，转动头部就能移动屏幕上的光标。

点头可以点击，摇头可以暂停或恢复控制，也可以进入滚动模式，用转头来上下左右滚动页面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0eaece7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU05IfoUcQCTeGSDTCW1JQU45BpLKP4m05uffTQmxiaosA9bc8SyWVqicGNdRKk1LdiaFXjAOibxd7NdseWLg7dIcYNibajuSic7hmbG4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
开源地址：https://github.com/m-afham/AirCursor
```

**02

**戴着 AirPods 做口型，尝试辨认词语****

这个开源项目有点意思啊。

你带着 AirPods 耳机，不出声就动动下巴，就能分析你的口型，判断你说的什么词语。

而且这个开源项目没有语言模型，纯靠传感器数据。。。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c09908c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU01YxKuqIiaLEFFO7WooVp6bD5HCEqxXcCG8cbicRHJs7agicD6zEFteVicpnMeibcwWg4Wsr40pu9Yy9SdqNcctiaRrkIL7cPzPjFhs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

原理就是用到了 AirPods 原有的头部运动感知能力。

AirPods Pro 等支持头部追踪的耳机，可以向 Mac 输出姿态、转动速度和加速度等数据。

头部追踪空间音频会利用相关能力感知头部姿态的变化，这个开源项目就是捕捉做口型时伴随出现的下颌和头部运动。

尝试从更细小的变化中找出能够区分词语的信息。

不过，这个开源项目还在验证思路的阶段。

使用时，你需要先戴着耳机，对几个词分别做几次口型，让软件保存对应的运动样本。

识别时，它会把新采集的数据与这些样本比较，尝试判断你刚才表达的是哪个词。

它采用小词表的样本匹配方式，不使用大语言模型，还能检查识别结果是否比随机猜测更准确。

而且重新戴耳机后也可能需要重新采样。。。

```
开源地址：https://github.com/joeblau/subvox
```

**03

**把 MacBook 的屏幕边角做成快捷键****

LidTap 可以把屏幕上的几个区域分别设成快捷操作入口。

当你将左上角和右上角分别设为切换到前一张、后一张桌面后，就能通过轻敲对应边角的方式，在工作空间之间来回切换。

其他区域可以关联播放音乐、打开笔记或启动应用等操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ca4e0a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FM2ibDBMdECU1rxSt77ico2Ij9HYMpALcTtkTPqSrPOpkibYo0JyQLCqKvQnbZjzu6Z7rYO4lGYibvNou2wXEkmfPqpV9KOCOZAKKAXsdAyKibXT4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

我研究了一下。

它的原理是判断敲击位置时，利用的是电脑内置的运动传感器。

部分 MacBook 的底座内部装有加速度计和陀螺仪，能够记录机身的运动与转动变化。

手指轻敲屏幕时，敲击产生的力会通过转轴传到底座，让整台电脑发生很轻微的晃动和扭转。

开源项目 LidTap 就从这些变化里寻找与敲击位置有关的特征。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=439b7860&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1TkyNAvv5ibkibuzR4LUlNKnwmZKTuUT0E8rO7ENnpl4OrM3fNlQsrsiaoiahh1G6q9WNZtDaq5ibChicYz9aJnVPZKfIrNXYRVIQYw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
项目地址：https://github.com/harsha20599/lidtap
```

04

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=59619e95&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247538431%26idx%3D1%26sn%3D74a9f0be88c711205e42507b6b8e2b92)
