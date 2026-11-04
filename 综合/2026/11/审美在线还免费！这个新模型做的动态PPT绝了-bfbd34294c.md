---
title: "审美在线还免费！这个新模型做的动态PPT绝了"
source: "花叔"
category: "综合"
score: 72
published: "2026-11-04T11:52:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492774&idx=1&sn=21be55aeb2175b12020afb848ee9a144"
tags: ["SenseNova 6.8", "动态PPT", "Blender建模"]
---

# 审美在线还免费！这个新模型做的动态PPT绝了

作者实测商汤SenseNova 6.8 Flash，展示其动态PPT、海报与Blender自动建模等办公场景效果。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492774&idx=1&sn=21be55aeb2175b12020afb848ee9a144)

## 内容

原创 花叔 2026-11-04 11:52 美国

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97f7aa43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW9Iz3fnXuZhQeiaaadm1RlONOPbMialreTBIWclXrm1SRldTM4FbUPJnGSckDlbOrH3Ods8XKDjaXKJNZ0dCm1RTXu8xcbohyyPo%2F0%3Fwx_fmt%3Djpeg)

前天晚上看到SenseNova 6.8 Flash正式版发布，据说审美和办公能力很不错，我的读者里非程序员背景的白领挺多的，所以我当然需要帮你们测一波了～

从那会儿到现在我就一直在玩它，Studio里开了24个项目，又用API跑了十几个网页，1分钱没花...

玩下来最强烈的感觉是，它的功夫下在了审美和办公交付上，做动态PPT、海报、3D这些日常工作场景需要的东西，出来就是好看，几轮点名修改下来，就是能直接拿去用的样子，而且现在能免费用（小浣熊里限免到12月1日，API在公测期也是免费开放的，入口我都放在文末了）。除了在SenseNova Studio、小浣熊里直接用，它的API同时兼容OpenAI和Anthropic两种格式，也能接进Claude Code这类agent里干活，下面不少案例就是这么做的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=677ce543&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8ACPh05kQJ15ulzW0GAa51zeZXdDicJkzZoTKiaLlFFdVWRFI7NfFUhBHlcX5tAvDlWVm9mT9r8meK5U2C6OTAq6KSlibv5oAhTI%2F640%3Ffrom%3Dappmsg)

这次我主要测了两类东西，一类是3D，从建模、换光线到拿3D做海报，看它能做得多酷；另一类是办公里天天要用的动态PPT和数据分析汇报，看它做出来的东西能不能直接拿去开会。

## 一、让它自己开Blender建模

3D这块我想先试最硬核的玩法：不给任何模型文件，让它自己写Blender脚本，从零把一个真实的地标建出来。

我选了伦敦泰晤士河边的威斯敏斯特宫和大本钟。具体做法是把它接进Claude Code，让它在我电脑上自己开Blender，每建完一步就渲染一张图，自己打开看一眼，对着真建筑查比例、查屋顶有没有悬空，有问题先修再往下走。

下面就是它从体块一路搭起来的过程：先是几个方盒子定好位置，再长出塔楼和屋顶，然后是密密麻麻的哥特窗格和小尖塔，最后上材质、加上泰晤士河和威斯敏斯特桥。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7095523e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FaNEfzwzDSWicAfuO4ibI17Qe7QKOOyH8ZBpuibW1Bcgjm80icOGtlsN9UCAn7uywrs7A3teOhIXdymMia0DCMYUcicyTFsxZR77rc2ca9zVMsH3ics%2F640%3Fwx_fmt%3Dgif)

建好之后，同一个机位我让它换了四种光线，清晨薄雾、正午、黄昏金光和夜景。我最喜欢夜景这张，大本钟的钟面亮起来，整排窗户的灯倒映在河面上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a0614c3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FaNEfzwzDSWicQ1uyqglzs45VoasoU6xsKFkIIQEuic7m6zftIxgWYVRdwxmHopkFoCtfVd9GjYM7p8t8AibKjH9p7w1wOx1h0S5qaFwoxaU9QI%2F640%3Fwx_fmt%3Dgif)

它还渲了一段8秒的镜头：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7dd4c3fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FaNEfzwzDSWibRNK2UwwDdryKmkeDnHPalXiaYSqyzJZiaVLyZ5sE5YicRBmq8QibiatI1osMoWqiabcAicnI2vibveA87qyKYC1pYHNM0WqHoYd7bxaQ%2F640%3Fwx_fmt%3Dgif)

另一个是凡尔赛宫，从大运河方向回望宫殿，前景是两个像镜子一样的大水池。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=88d463ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSW8NYkN0Afy5eHYE1vynLfu7cvgNibFNPeBGgGLPB2QW738QnH3gPnxLZU0icBlgyylETmpjaPiaL46jGaB13QjH2wZo6pz1TEk6Dw%2F640%3Fwx_fmt%3Dgif)

这段镜头从大运河上空一路飞过拉托娜喷泉，推到宫殿正面：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f0d7e1a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSWib0WOvvqqpjWr6xZS29dDGmQe7pVsDVKlNCvyVA2pGprPWIibDwriaGTHvkD9XGtlvKC8depkSgtBUY5pmzdLwkfKevcs1iaglS8Q%2F640%3Fwx_fmt%3Dgif)

最后交出来的除了图和视频，还有一个能在Blender里继续编辑的工程文件，想改机位、换天气，打开接着改就行。

## 二、拿3D做海报

3D建模好玩归好玩，真要用在工作里，我觉得更直接的是拿它做海报。

我给了一个虚构的城市摄影活动「雾都夜行」，要一张8秒的竖版动态海报，主视觉是实时渲染的3D大本钟：薄雾从钟楼前流过，钟面亮起来，宫殿的窗户一格格亮灯，最后标题浮出来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06f52e43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FaNEfzwzDSWicf5w61RFlpluymARsLOog5xEkibIwml3H1u5QvlHibBKAnpm39nsB62zuvicRHtPsU8syhpE3rwklHFmLtaUGkHickMhmDsyNquJc%2F640%3Fwx_fmt%3Dgif)

另一张是给一家虚构的咖啡馆「慢半拍」做的开业海报，主角是一台3D的意式咖啡机，镜头绕着机器转，零件沿竖直方向分层展开，停一拍再严丝合缝地合回去，然后店名浮现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5ec581a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSW9HQUczeEee94fibTWGelQwSkp2dTCEibwVhnEzpRPGrKpadAXlxZg7pXib0DrZaf3naOfzZZcuIKnv9lQa8RCLAj0LwjDY6Rz6xw%2F640%3Fwx_fmt%3Dgif)

这种海报拿去发朋友圈、小红书，比一张静态图抓眼球多了，而且整张海报都是它写代码做出来的，不需要我准备任何素材。

## 三、做数据分析和动态PPT

办公里的数据分析，最后大多要做成一份PPT拿去汇报，动态PPT说到底就是把分析结果讲得更清楚，所以这两件事我放在一起测。

最常见的情况是，你手上只有一张表，自己也还没看出什么门道。

我给了「慢半拍」三家门店一整年的月杯量，社区店、写字楼店、大学店各12个数，只说了一句「先自己分析，找出最值得老板知道的3个发现，再做成6页的动态汇报」。

它找出来的三个发现是：2月三家店一起往下掉，大学店跌了69.5%、写字楼店跌了42.7%，社区店只跌了3.7%，春节是全年最大的共同变量；大学店跟着校历走，2、7、8三个月加起来只占这家店全年的7.8%，9月一开学环比涨了327.6%；社区店是唯一一家全年往上走的店，12月比1月多卖41.5%。

每个发现一页，标题直接写结论。动画也是围着结论走的，第一个发现先把2月那一段用灰色带标出来，三条折线画到那里一起往下掉；第二个发现先把寒暑假的底色铺好，再把假期那几根柱子单独标深：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6a99429&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSW8ZgRpKiaz8sfOLjV9ASuWIENXJMxdjEVzgomINyyGDSEd0VPmpzkzApcrPck7pJstyFNm33XibQWOTEfdZTewXVIUy9eeX6aQZQ%2F640%3Fwx_fmt%3Dgif)

最后一页它针对三个发现各给了一条建议，比如把春节当成固定档期提前排班备料、大学店单独做一套假期方案，都只写了方向，没有自己编新数字。

如果结论已经有了，只是想讲得更好看，它也做得很好。比如季度复盘，我编了一家公司六条业务线四个季度的营收，让它做一份7页的复盘，要求每页拿一个结论当标题、图表当主角。它在暗色的舞台上用三维的分季度柱子做封面，后面几页柱子按季度依次长出来，增速排行的横条从0拉长，新业务孵化冲到第一：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ac7c96d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSW8ck5dtoAWONkDia7B011u24o8DT7EKyIcvDQnKabzxGibBdvTIs1wvIWW1JGAU84bMkhWwAutNM4gicL6qM8krd10fm219bZ0vuk%2F640%3Fwx_fmt%3Dgif)

全年合计、各条线的增幅、Q1到Q2的环比，这些数都是它自己算的，我按原始数据重算了一遍，完全准确。

同样是办公汇报，我还试了把它接进Claude Code、再让它调用我自己的设计skill huashu-design去做。比如这张一页纸的项目周报看板，我只给了两条业务线四个季度的营收，它先读skill里的设计规范，再写页面、自己截图核对，前后6分钟、30次工具调用，合计、增幅、占比、环比这些数都是它自己算的，我逐个核了一遍，全对：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ffe48db4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW8gFMVsNxTLIJDFKogQtich6W6aoXoHk0v2vmVXgfbovTxhFhOdT6QQ9JpicUnDucdic512FSalSiafiaHFhc3cJiaVibv8pMy6stIZxw%2F640%3Ffrom%3Dappmsg)

## 四、看一眼评测

审美之外，它的基本功也挺扎实，发布时给的这组评测，覆盖办公自动化、团队协作、数据分析、做演示文稿和联网检索，六项里TeamBench和数据分析两项排第一，其余几项也都离第一名很近，算是目前Flash模型里相当出色的成绩了：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3fda61d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW9MStz5flR3PlKk672PmnluZ933M4CL40BnuMY8XJtAbHra5y6FYydgsENm3wej3umQoV1FI18TKGTjUFxfHA5d66s0In3m2hM%2F640%3Ffrom%3Dappmsg)

## 五、写需求和改稿

这两天在Studio里一共开了24个项目，攒下几条我觉得最管用的：

**1. 只给事实，并写一句「不要补任何我没给的数字和功能」。** 复盘、汇报这种要拿去开会的东西，数字一个都不能错，这句写上之后它守得很好。

**2. 动态的东西，按秒写画面，把自己当导演。** 雾都夜行那张海报我写的就是0到3秒雾怎么流、3到5秒钟面和窗户怎么亮、最后标题什么时候出来，写得越像分镜，出来越接近你脑子里的样子。

**3. 有真实素材就上传，记得给每张图选图片用途。** 动态PPT、海报、网站三类的选项各不一样，网站默认会把第一张图当成头像，上传后文件名也会被重命名，所以prompt里最好按上传顺序写清楚每张图是什么。

**4. 在同一个项目里点名改。** 保留做对的，逐条点出做错的，描述现象就够了，三四轮基本就能到可以发的程度。

**5. 大任务拆成几步交。** 比如做一个能开车逛的3D西湖，先要湖面和地标交一版，再加昼夜切换，再加交互卡片，比一口气全要更容易先拿到一版能看的。

**6. 接agent的话，max\_tokens给足。** 它的思考也算在输出里，写长文我给16000，生成单文件网页给64000。如果不走agent、直接调API一次性生成复杂网页，最好自己接一个运行、把报错喂回去再修的循环，Studio和Claude Code里这一环是现成的。按它的文档，OpenClaw、Hermes Agent也是推荐的接法。

## 写在最后

现在在大多数模型疯狂卷coding能力的时候，有个国产flash模型愿意如此在办公场景和设计审美上下独特的功夫还挺难得的，尤其考虑到它现在居然产品和API的Token Plan都是完全免费的，这是什么赛博活佛呀。当然，相比看我写的这些东西，我觉得你丢一个你正在做的数据分析、写报告、做海报的需求，让它试试，你会更有深刻的体感。

体验入口：

* SenseNova Studio：<https://unify.light-ai.top/>
* 小浣熊：<https://xiaohuanxiong.com/> （模型限免至2026年12月1日）
* API（SenseNova Token Plan，公测期完全免费开放）：<https://platform.sensenova.cn/docs>
* SenseNova Skills：<https://github.com/OpenSenseNova/SenseNova-Skills>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a7264f01&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247492774%26idx%3D1%26sn%3D21be55aeb2175b12020afb848ee9a144)
