---
title: "这 6 个 GitHub 项目是刚开源，但是 Star 攀升很快的几个。"
source: "逛逛GitHub"
category: "技术工程"
score: 72
published: "2026-10-30T12:11:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05"
tags: ["DeepInfer", "DeepSeek", "3D Model Anything"]
---

# 这 6 个 GitHub 项目是刚开源，但是 Star 攀升很快的几个。

汇总6个新开源项目，含DeepSeek开源推理框架DeepInfer与手机扫描建模项目3D Model Anything。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)

## 内容

原创 逛逛 2026-10-30 12:11 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08abecc2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU1azN5X5mZTuaOkLwShUUVmnL0nV3h3EHNFsfwM60IibcvKaEq11M7XicpH9TU712ymrm4YbJpNCJ1Aya0yjzV2libR3keMGXH7QA%2F0%3Fwx_fmt%3Djpeg)

**01

**拿手机扫一圈房间进行 3D 建模****

3D Model Anything 这个开源项目有点意思。

你手机扫描扫描一下你的房间，然后用 Agent 进行 3D 的建模，目前有 **2K 左右的 Star**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa5c585f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU2ujjxftrrmSZOphKbNr8Gghvuk7XOwaIYvKWtYbjgY0jDDwBXEdnYQ0eWPaia6log5tibQdiaibreH3SKsHyZEmSYgDFcUxcFN7iaA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

用带 LiDAR 的 iPhone 或 iPad 采集房间，再交给 Agent 逐步重建。

就能得到一个可继续修改、并在浏览器里查看的 Three.js 场景。

采集时，手机会记录墙面、门窗和家具的大致位置，同时保存照片和空间测量数据。

接下来，Agent 根据这些资料建模，把渲染画面和原始照片对照，再继续修正形状与材质。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e32165b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FM2ibDBMdECU1P9eiaV4pQdabBdcfFy7DSeE4Fw1YCD7sO6yWFHicArqJs71yianBXibEKjy8Xu2eIzyROc8I7qaGN0SbG50cpBjWyfeVLG2ZCM3A%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这个 GIF 就是通过这个开源项目建模的办公室。

目前看起来效果还是挺顶的。

```
开源地址：https://github.com/wesbos/3d-model-anything
```

**02

**DeepSeek 开源了自己的推理框架****

DeepInfer 已经获得 **2 万多个 Star**。

DeepSeek 把用于大规模生产服务的推理框架开源了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=27502038&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU3SicvqYhxqD2Rf8X7Gv4bBeyaI2LMa41N4rksOHwHrcJ3RffgX2t54vffg4qPF61ReUvOq7bhibK9BdmIAyhuoaxGrjn9BLDezg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

大鲸鱼才是真正的 OpenAI ，直接把自己看家的基建都给开源出来了。

这个开源框架解决的就是把计算分给不同设备，还要尽量减少计算过程中的等待。

DeepInfer 在计算内核、分布式并行和调度上做了优化，也能约束生成结果的格式。

比如应用需要 JSON 输出，就可以把对应要求交给推理引擎处理。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9a717e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU02GdZE1J8kJQQTYuxZQZDZvUxvTfJJibCnRLWxYfDMavia6MnFNCG51Rwqu3Sbficu3BuBZ1cKZHDTz1ZQlMnpPcB8PuXpZTW7FA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它的价值更多体现在模型部署和推理工程上。

当前开源版本主要围绕 DeepSeek-V4.1-Flash 的离线推理，硬件覆盖 NVIDIA SM100 GPU 和华为昇腾 950 NPU。

```
开源地址：https://github.com/deepseek-ai/deepinfer
```

**03

**让 AI 生图更重视文字和排版****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c69986e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU270ycs5zEAMandVTXoiacVia0VJ5Awu6DosoQLxXTx7QTKuhf0pTg720Gj9rBg9OE6iaGv79AYIfiawVaa0XWrppE1iccpQeaDYozI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MOSS-Image 是一个图片生成的模型，但是它在图中有文字，包括有一些版式的这些场景下，效果比较好。

目前有 **1800 多个 Star**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=25e7417b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3iaxowXhhd3RiaebbpgM4xlxMf4RB4ppbfQUpxky4eKGbibegkF0Biawcyc037zibMibXPHAME8ZteMu1thxwhGaeicuM7aku7RPIosA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

经常做海报、带字插画和信息图的人，可以研究研究这个开源项目。

而且如果你把文字、物体的描述和位置分别写清楚，模型参考这些安排生成画面。

这对带文字的生图需求，效果确实要好一些。

开发者公开了 Base 和 SFT 两个版本，也已经有 ComfyUI 接入和社区微调工具。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=462b844f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU21acOn1dGx1s7sbp0iaybCia55cIgIOQXssFA5u7jMRrzlbPIFcl0Gvn3QZmibBu6wbEtvzjs9TZeicSLbI2OVatDiaUwicH37CicVibo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)

```
开源地址：https://github.com/OpenMOSS/MOSS-Image01
```

**04

**清理电视 APP 的首页****

这几天，CleanYourTV 已经拿到了 3**万多个 Star**。

它能通过 Wi-Fi 连接 Android TV 或 Google TV，停用广告和多余的预装组件，再换上一套 Apple TV 风格的桌面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0401c37&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU18tsTzj5qgc2reEyQTfdlicMX6x7icdFcYM9Cte8XKVO3VvShTMsocnBEdoprgKAM5HiaVsacnarBIHuQ1f3BBj86icHicfKrTDUqQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

常用应用放到在首页，其他应用可以都收进收纳列表，看起来会更清爽一些。

这个开源项目还附上了一份给 Agent 工具使用的提示词。

电脑和电视连上同一个网络，打开电视的调试功能，再把提示词交给 Claude Code、Codex 等 Agent 工具，就可以按设备情况处理。

它会借助安卓调试工具 ADB，先备份应用清单和设置，再根据你的需求决定把哪些组件停用掉，并通过截图检查结果。

整个过程不需要 root，也不需要刷固件。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52c01f43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU3s8EUTxHsYfGSwy32icQhJjKEfGGQ47OJ8Xsrba7W8lWjQrwmOcEDIytGPZ9CU8iacswcDz5PNJ157cSCSrMXbRWCXJm6T2VslQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

被停用的那些组件没有完全删除，如果想恢复也能支持。

不过，厂商对系统的限制会影响安装和清理效果，有些设备只能完成其中一部分。

它也主要处理电视首页和系统组件，视频应用播放时插入的广告，不能指望靠换桌面一起去掉。

```
开源地址：https://github.com/Gathin23/cleanyourtv
```

**05

**国产电视，也能换个清爽桌面****

而这个开源项的目标是国产的安卓电视 APP ，目前有 **5000 左右的 Star**。

下面这个图就是效果。

它可以让你打开电视后，整个的桌面变得非常清爽。只有核心的应用，没有广告和那些 Feed 流。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5a8de13&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1HUKoNh2gWibGuNwbiagS4blcPwgGlQoseYFYqiaZldu2BnIfWFzicfrNYxc6xwS0Ku0NCxCx6n7dLxNZqhtsGezhpFubxBBdBjVE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

你完全可以把你常用的 APP 直接放上来。

还有一些固定的入口也可以放到首页。

背后这些壁纸既能每日图片，也可以从你手机上传照片。如果你电脑闲置的时候，还会播放航拍的屏保。

![航拍屏保](https://wechat2rss.bestblogs.dev/img-proxy/?k=100b1331&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU3iayZLWzgUs1RRmlp5alsjdmjIsiaiae13NOrRF3S6S48KLEhZo4fmlr4KB8s7jLicb8jAwCwqtZMic3gnhI5bbP2jM3Giad2nlefms%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)

![个性化面板](https://wechat2rss.bestblogs.dev/img-proxy/?k=4bf72f42&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU0H4PMeyqCichmkwLYURnvQo8QuVqiaXbNkJPXxjlkGQHX8hvZBpk8Z5w5ica7UtVibrzUmIODmbHiam710jMGBx7Sy5HxqNpthjDaE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)

![往下滚动后的应用网格，中间有一个文件夹](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc5f6084&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU0U7o0Jdicia3CBPl4482L9V8eYyHTAiaODdXTgHCQp5ERoMDNuLbNYIW9oDBCia8hppQesnLSXh3pqxJibAtXCwom3QGyDiazrqDJ3g%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538171&idx=1&sn=cd8f63d5332497b649d72590298e1a05)

有的电视待机后会清理第三方应用，有的总要跳回原厂桌面。

Aerial 为这些情况做了接管和恢复机制，让适配的机型在开机、待机恢复后更会回到新桌面。

不需要 root，也不需要卸载系统应用。

```
开源地址：https://github.com/pengchujin/aerial-tv
```

**06

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1448ea81&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247538171%26idx%3D1%26sn%3Dcd8f63d5332497b649d72590298e1a05)
