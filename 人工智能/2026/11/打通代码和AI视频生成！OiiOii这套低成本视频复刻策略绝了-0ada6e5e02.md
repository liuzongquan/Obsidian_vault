---
title: "打通代码和AI视频生成！OiiOii这套低成本视频复刻策略绝了"
source: "花叔"
category: "人工智能"
score: 66
published: "2026-11-03T09:01:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492728&idx=1&sn=403812de779601a2986c1a1eeebf4a38"
tags: ["OiiOii", "一键替换素材", "代码渲染"]
---

# 打通代码和AI视频生成！OiiOii这套低成本视频复刻策略绝了

作者实测OiiOii一键替换素材功能，视频模型与代码渲染在同一Agent对话中协同复刻参考视频。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492728&idx=1&sn=403812de779601a2986c1a1eeebf4a38)

## 内容

原创 花叔 2026-11-03 09:01 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f3a5741&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWicmflMM15tTLIamfqdTk9e2C171A381yicfKvfboCvu13v5HpTrl3iaibm7OH8FGTjw7kCSictF5N0uD9k6smhBzRicp45Ve4pJJdp8%2F0%3Fwx_fmt%3Djpeg)

我有一个做产品宣传片的skill叫huashu-motion，它的15秒介绍片是这样的：倾斜的3D卡片墙滑过去，终端里一个字一个字打出命令，铜齿轮微距、机械层爆炸展开，最后落在大字标题上。

昨晚我把这条片子丢给了OiiOii，让它换成我另一个工具huashu-chrome的发布片。20分钟后，它给了我这个：

卡片墙、终端打字、齿轮爆炸图都还在原来的时间点上，只是「定位」变成了「登录态」，命令变成了「/huashu-chrome帮我把后台本月订单导出成表格」，结尾换成了GitHub地址。成片是1920×1080、30帧，字清清楚楚，因为这条片子是OiiOii的Agent自己写代码、一帧一帧渲染出来的。

这是OiiOii这次上新的**「一键替换素材」**。首页切到电商、广告、游戏页面，入口就叫「一键替换素材」；在个人/自媒体页面里，它叫「全能复刻」，是同一个功能。上传一条参考视频，用大白话说你想换什么，人物、商品、场景、文案、语言都可以换，原片的镜头节奏、转场和动效会保留下来。

最近国内视频平台的「vibe知识大赏」类视频大火，其实主要是因为大语言模型通过coding做视频的能力被逐渐解锁，开始涌现了。而且这条路和常规意义上的视频生成模型差异很大，两者各自适配不同的场景。我觉得OiiOii这次更新做得很聪明的是，它把现在AI做视频的两条路径都覆盖了：**人物和场景交给视频模型，文字、界面和动效交给代码，Agent在同一个对话里把两边配合起来。**

我昨晚用它跑了一轮，挑6条说。

> 哦对，他们目前还有个限时特惠：10月28日到11月4日，OiiOii新客首次开通会员，Seedance 2.5等20款热门模型免费畅用7天。

## 一、三步上手

**第一步，进全能复刻，传参考视频。**首页输入框下面点「全能复刻」（我截图用的是个人/自媒体页面），一次可以传1到5条。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35fa6b75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWic4CyeK4H4NYCpPIgItw3yaEEicfNlL6kRK3WUwaicwjg2ibHmEgRic3nVNMAF3VxDLmhTop1omOt6LFXZf9xBp1qVROh7e7p30ibNY%2F640%3Fwx_fmt%3Dpng)

**第二步，写清楚换什么、留什么，先选480p。**我的习惯是把「留什么」也写出来，比如「参考原视频的纪录片口吻、镜头节奏、章节小标题和字幕版式」，它就知道哪些别动。分辨率建议先切到480p试，效果满意了再出720p、1080p。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32eb342a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW90ibLaF4hHicO3FNGibL7bKWl2FzexZmibN1HC9XjHLac6icGgdAE7Bm5qDo0Wmo9ZMHynYFibxRt0jiaVEFGUst8wNbIEibOVlKuUgsU%2F640%3Fwx_fmt%3Dpng)

**第三步，等它拉片，确认报价。**Agent会先把原片拆一遍，找切点、看镜头、听旁白，再决定怎么做。要花盒饭（OiiOii的积分）之前会弹确认，写清模型、时长和预计花费，你点了才开跑。

## 二、字多的片子，明说用代码

开头那条huashu-chrome就是走代码路线做的。人物、场景多的片子它默认交给视频模型，再用代码补字幕、修字；想整条走代码，提示词里明说一句就行，我写的是「这条片子里大部分是文字、终端界面、卡片和动效，请用代码工程（HTML/Canvas逐帧渲染录制）来复刻」。

它写了一个网页，一帧一帧渲染，15秒录了450帧，配上原片的音乐。中间先低帧率试渲染，自己看网格修了开场和终端字号；渲染完又每0.1秒抽一帧检查，发现2.3秒的故障切片样式丢了，只重渲那几帧补上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=179ce320&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW9zjG8MKOrVCdLeNhsS25ibRmvqMYPEoPib0QzjkSv2tLYwfo2olSvhPjMkticaktOlAAqZbUXrj5ujBwg2Jdu22HebUZp1wHo7dk%2F640%3Fwx_fmt%3Dpng)

## 三、一个工程，一句话出多个版本

代码路线做完，网页、渲染脚本、时间线都留在项目里，想出新版本不用重新生成画面。

我在同一个对话里说了一句：画面、节奏、配乐都不动，只把中文换成自然的英文。它复制了一份页面，中文版原样留着；英文比中文长，就把几处大字调小、长标签的引线收短，全片重新渲染，确认画面里没有一个中文字才交付，6分41秒。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d6618cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWicMUtoiaCkG2kw6M9z1A8R74qutxJVjLlSHjfLf1AKJDFibsMf0YHheicpL9PP9KsdIvG7Pyf9MpftlHmicxxevibVlTfHOQgwA5S2w%2F640%3Fwx_fmt%3Dpng)

两版的画面、时间点、配乐完全一样，只有字变了：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=496f0d42&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW8BHPejfJzs9E9TyhRVZpp5BxfHduDXefxiaKMY9Riaibrs5QJALY1wJveZzhh3gZ7LD4wpicbE7R1hy94efVqV76lianicyGic41YhGA%2F640%3Ffrom%3Dappmsg)

这一版花了154盒饭。同样15秒的1080p，用视频模型带参考整条重新生成，大概要1560盒饭。所以很多场景下，如果走代码的生成逻辑，不只是生成速度更快，消耗的盒饭还能省大概90%。

## 四、电商场景

我过几天就要开启一段巨巨巨长的南太平洋邮轮之行了，要去夏威夷、大溪地，中间还要在邮轮上漂很久，最近没少看旅行以及海岛相关的电商广告。所以我这次试着自己测了几段。

电商广告有个很现实的麻烦：一条口播跑出量了，想换个商品、换个主播、换个语种再投，以前就得重新约人、搭景、再拍一遍。一键替换素材是拿这条跑通的片子当底，说一句换什么，镜头节奏和口播结构都留着，人、货、台词换掉。

**换主播换商品。**原片是一条面膜带货口播，我让它换成一位穿亚麻衬衫的三十岁中国男生，卖长途邮轮用的记忆棉U型颈枕，桌上换成颈枕、眼罩和收纳袋，背景架子上加地球仪、邮轮模型和草帽。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=717abb05&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWicJBRoT4uo0UUe1OgdmnD9oVefC9Cia2pGc3xtrwlBQ6iaialDdtduqAGImaKxb4hOoOcsXmSbEkHcgkFAwU5XOicMYznxLSVQ68qQ%2F640%3Ffrom%3Dappmsg)

架子上真的多了一艘邮轮模型，台词全换成了颈枕的卖点。它生成完把成片转写了一遍核对台词，还顺手补了一句「下单送眼罩和收纳袋」，交付时也说明了这句是它加的。

**换语种换场景。**原片是一条中文防晒乳vlog，室内窗边、百叶窗的条纹光，我让它换到夏威夷海边，主播换成一位戴扶桑花的当地女生，美式英语口播。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=783c68a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW9LyTyeNuqLd5zOsmibB45z8a3laTkwT1ibDEoE86xoquBGGfV8I2qAd0Hs7tOANlvpgxlzJyfchGT8TeZl7a2hcWaOIXYtVZdg0%2F640%3Ffrom%3Dappmsg)

百叶窗的条纹光换成了棕榈叶的影子，最后的产品特写从厨房台面搬到了沙滩上。英文字幕是它按口播逐词的时间用代码烧进去的。

## 五、App还没做，先拍发布片

独立开发者做App，宣传片常常是最后才顾上、也最磨人的一环：找参考、做动效、配旁白、剪节奏，一条15秒的片子也要折腾好几天。一键替换素材让我换了个顺序：拿一条喜欢的发布片当模板，把题材换成自己的App。

前两天我给自己的桌面App「桌面星球」做了条上架片：草原当桌面，牛羊当图标，纪录片的口吻。我截了15秒给OiiOii，让它改成一款叫「桌面海洋」的App：草原换成阳光穿透的海底，牛羊换成鲸鱼、海龟、水母、小丑鱼，UFO换成黄色小潜水艇。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7cf1737b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8RRZ5Ym30n3A5R7U5xUcJWoRbz1TbnQ3JZ1tDOZtDOJfl2iajQIWpnU9o7X4mjflDibWbkBCsoSticCMZJJHLgFuDU6sPoXlfY3g%2F640%3Ffrom%3Dappmsg)

灰狼换成了鲨鱼，「中国牛能飞」换成了「中国鱼能飞」，章节字卡都在原位。生成完它自己抽帧验收，把画面里该跟着换的字用代码一处处换掉，再逐帧过一遍才交付。

「桌面海洋」现在并不存在，但发布片已经有了，发出去看大家想不想要再决定做不做，比先吭哧吭哧做一个月靠谱多了。

## 六、15秒，16种画风，主角一起换

做MG动画最怕改主角：16种画风，每一格的猫都是按那个画风单独画的，换成狗等于16格全部重画。品牌换吉祥物、IP换角色，碰到的都是这个难题。

《艺术史速通》是我之前做的一条MG：一只橘猫从四万年前的洞穴壁画一路走到2026年的扁平插画，中间穿过埃及壁画、希腊陶罐、浮世绘、梵高、包豪斯、波普、8-bit像素，一共16种画风。我的提示词只有一句：「参考原视频的镜头节奏和画风变化，把主角小猫换成一只柴犬，其余不变。」

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd11c44a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWibciaL61aVA1qfmYIwrA8V75GsRFibr3W82MljYVC7CtO6boM8LzXMicf7sKPWupLcmAQe1icELIaibWh1JNxuyTqqCuDygVD3C6wmM%2F640%3Fwx_fmt%3Djpeg)

这条它做了29分钟。第一版生成完，它自己放大关键帧检查，发现主角还没换成柴犬，就先画了一张赤色柴犬的角色图锁定长相，用原片加角色图重新生成；还没换干净的段落再从原片里切出来并行重做；立体主义、包豪斯、波普这些一闪而过的格子，它直接逐张改图；结尾用首尾帧单独生成柴犬跳上桌、碰倒红杯子。最后按原片时间点拼回去，配原声，一段段确认都是柴犬才交付。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=50fb727b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW9hLTCb36QZu5icn7Y5emQAsjY5yl4Yssg68SQIfIXibgWlDkeSaEAy7Db7p0NxSiaeibUbUzTrgSXIicLSkxh1LEia1nZjnQHQPWe9I%2F640%3Ffrom%3Dappmsg)

左边是它逐格改图、拼回去、再复查的步骤，右边画布上是改好的那几格。

## 七、几个用法，和花了多少

1. 先出480p，满意了再出高清
2. 把「留什么」写进提示词：镜头节奏、字幕版式、章节结构
3. 换主角先给一张角色参考图，或者让它先画一张
4. 字多、界面多、动效多的片子，明说用代码
5. 要多语种、多版本，先把第一版调满意，再在同一个工程上一句话改
6. App还没做，先拍发布片

花费上，视频模型这条路15秒480p带参考整条生成一次是270盒饭，只重做某几段就按那几段的时长算（参考片段也计费）；代码这条路没有视频生成费，只按对话用量算，所以越是字多、版本多的片子越划算。

这次几条片子大概花了多少，放一张图：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=469e4f57&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWic96TSWniatYyllwpKYRkOIDPB2FUc58CzApGJYBdxGhFSLJuXYrNkrTficOqeF7YfrnMkGOh1bz2LP5eR1PDjiaSnH7OHg1BpibYQ%2F640%3Ffrom%3Dappmsg)

## 最后

一键替换素材把代码这条路接进了复刻里，字、界面和动效能做到1080p，生成完还会自己回头检查、自己补。

手上有做过的片子、收藏的爆款，或者想把一条广告换成自己的产品，可以去跑跑看：

www.oiioii.tv

限时特惠还在：10月28日到11月4日，新客首次开通会员，Seedance 2.5等20款热门模型免费畅用7天。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0c5cfecb&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247492728%26idx%3D1%26sn%3D403812de779601a2986c1a1eeebf4a38)
