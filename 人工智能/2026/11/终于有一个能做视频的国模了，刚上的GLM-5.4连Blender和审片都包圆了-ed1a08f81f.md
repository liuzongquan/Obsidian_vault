---
title: "终于有一个能做视频的国模了，刚上的GLM-5.4连Blender和审片都包圆了"
source: "AI产品黄叔"
category: "人工智能"
score: 84
published: "2026-11-23T21:38:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451430878&idx=1&sn=96b0eef313feb65381a62b222f68d1c4"
tags: ["GLM-5.4", "智谱", "Blender视频"]
---

# 终于有一个能做视频的国模了，刚上的GLM-5.4连Blender和审片都包圆了

KOL实测智谱GLM-5.4，累计约900次请求、2.3亿Token完成3D场景光影重做与Blender全3D视频生成。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451430878&idx=1&sn=96b0eef313feb65381a62b222f68d1c4)

## 内容

原创 AI产品黄叔 2026-11-23 21:38 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=523e406e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fj5GjAevlWGmicGeaFf2icLbR58FdhyIV7VBj6Tc2XLYobH2xgs7FVBNLXYuJRl8Tn4GVBiaWCf3S73UklJrwEhzQxgzywg6bWl9VgnqPPHSmcg%2F0%3Fwx_fmt%3Djpeg)

可能有些朋友了解，黄叔最近用Claude Opus做了很多视频，不到2个月的时间获得了500万的流量，涨粉1万+。但是一直还不大好给社群用户去推，主要是Claude确实使用的门槛还是有的。

　ㅤ

直到看到群里说 智谱 悄悄上了新模型，我就顺手把手头压了好阵子、一直懒得动的两个大坑丢给了它：

一个是把社区网站首页那个有点“纸板味”的 3D 小镇重做一遍光影；

另一个更狠，只敲了一句话，让它调 Blender 从头做一条三分半钟的全 3D 视频。

　ㅤ

说实话，丢完需求我就干别的去了，压根没指望它能一次跑通。

结果回来一看记录，我愣了一会儿：两个活加起来跑了近 900 次请求，烧掉 2.3 亿 Token，硬是全给我啃下来了。

　ㅤ

在背后扛下这 2.3 亿 Token 的，就是智谱刚放出来的旗舰新模型 GLM-5.4。

话不多说，直接上这两个刚跑出来的真实场景，保真。

　ㅤ

# 场景一：不改一个模型，把“纸板小镇”改成电影感海岛

说第一个让我头疼很久的老项目，先看视频：

　ㅤ　ㅤ

我们 AgentWork 社区首页有个 3D「山海小镇」，之前是拿GPT6 Astra模型辅助搭的。能跑是能跑，但画面一直透着股“纸板味”——光打得平平的，海水死气沉沉，一到晚上窗户就是几块干巴巴的黄方块。里面牵扯十几个模块，我怕改崩了线上代码，就一直犯懒拖着。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=100e38ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGmoybNDd29T7wO3O666MsOuNWMB7jhxzMw0RCop8UUibBnq9icPXicqcWzo6KMpYxDZoyfzlY9ddLgrmxbiaIkb3aiaAIJBUjdGnFJs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

昨天打开 ZCode，我直接把整个项目丢给它，还顺手用了个激将法：

请你仔细阅读代码，目前我们首页的3D场景，用了blender，但感觉还不够酷炫，你帮我思考方案，我要更加华丽！那会用的还是 gpt 6 astra，你比他更厉害！所以请发挥

　ㅤ

本来以为它会先糊一页套话方案。结果它埋头干了 27 分钟，把底下的代码和模型全翻了一遍，直接告诉我病根在哪：不是建模不好，是光影、水面和后期太素了，Blender 最拿手的光影烘焙压根没用上。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=b7483c0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGn1tibVqCAQicDXdWl3PmqBDkJib7cgw0WUtBLUcXIjbeSmu4GqCZyouXs7G9fWP6vzm55XlH44IgFuOsqNIvcp3t72evte2uDJHE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

更绝的是，还没等我回复，它自己先在旁边搭了个测试页，一个模型都没动，先把换完光影的第一版效果跑出来给我看。

　ㅤ

中间还出了个挺逗的插曲。我想让它连服务器看下最新配置，结果防火墙没放行。我当时确实是懒，直接回它：「我懒得登录了，必须要我去弄吗，你弄不行吗？」发现真绕不过去后，我又问：「那回头咋传上去？」

　ㅤ

结果它二话不说，完全没动我正在改的主目录，直接在旁边打好了一个几百 KB 的压缩包——告诉我回头拖进宝塔后台覆盖就行，甚至连一键切回老画面的开关都给我留好了。

　ㅤ

看它这么省心，我干脆把想要的四个效果一口气全点上：

海水 2.0、Blender 烘焙贴图、随时间变化的天色、开场镜头 这些都给我做了，然后要截图，做和线上版本的对比

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fd4ed88&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGk9pAERtWZjHvw5yzJnhP8Rp1mkPb4DFUhe5l55OrVLSiciaZSIoxUiaeGBuklS8cnAOxuZQhtG3CMZ5PEs7ssxQGRsib6dSCqHIwM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

一个半小时后，它真把电脑里的 Blender 调起来全干完了，连前后对比图都拼得整整齐齐。

　ㅤ

以前房子像飘在地上，把阴影烘进去之后，屋檐底下、墙根、山谷缝隙全有了立体感：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=95042c65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGlUGrDibc5ATuFRibk2GCxo119FxwZ9FWGIJS2iaDibCvKOVudchnaD5C7M3fqKA0HyQOfVibicsvViaa5ksB8By8TmcmFTvbpgju4Ric4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

死气沉沉的海面有了涌浪和岸边的碎浪；天色还会跟着访客电脑的真实时间变——从清晨破晓、下午五点的黄金时刻一直过渡到深夜月光，右上角还能自己拖滑杆看不同时辰的景色：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=90741226&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGn1DVlQMTV5By2Gic4rxjnhSibAIp7t2YhTvkQiaKf7ic8epH8G97j4nUfSghiaUnCFmYM2V75DJvowxBse3XWPBOacdffwbe3CGGQI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=80242f65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGleRahobvDiaYQ8avuXMkW6xUOnM8Q4KuUr8jRSM1LnVbzjQboqcEtlg89AMDJAPwX9AY09Ek4zJjTo96q5ibLaWkwfl3y6J550I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

一打开网页，还会先来一段 5 秒多从海面上空推到全景的开场运镜，电脑和手机预览全跑满 60 帧，一点不卡：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1f1e597&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fj5GjAevlWGmMVSrNCb5B5tsicZ7vUBDM6jekia2ICicSdiatM74acGjA9UJfmNZ3slxKsX5rzqdBPSYIicRoOnUG06hSgDia4bO44ibkTAvf3eXWYc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

这一单连改十几个文件，跑了近 1 亿 Token，一次没崩。

　ㅤ

# 场景二：只丢了一句话，它肝了 10 小时做出全 3D 拆解视频

　ㅤ

第二个场景更夸张，我是真想测测它的极限在哪，还是先看视频：

　ㅤ

这个是一把出来的，出来后我是真有点震惊，因为最近在更《持械入宋》的解读视频。半个月前做过一期讲大宋冷兵器「清河弩」的视频，改了五版一直扣着没发。为啥呢？当时里面的 3D 弩是我让 Opus 5.5 写网页代码拼出来的，看着太像简陋的木头玩具，也没法把零件真正“炸开”讲清楚滑轮和三连发结构。

　ㅤ

昨天我在 ZCode 里新开了个窗口，只敲了这么一句话：

你看一下t9里，我记得有清河弩的视频内容，帮我构建一个3D版本的清河弩视频，可以用各种工具，比如blender，我要做一条爆款视频！

　ㅤ

敲完我就去睡了。除了下午断了一次连、我回来敲了两个字「继续」，全程没插过一句手。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5b0e14d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGlB2UE1tqg4keH7ZMYDI17FFM6p5ekcZM0L6EibhBKyXa1arF4U9yBnBRIAwNAeJQhejGF3XnregUicnQvC95PiaibK4LYNk2dtvSI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

醒来翻它的干活记录，我是真有点被惊到了，完全像个成熟的导演加后期团队在自己推进：

　ㅤ

先去移动硬盘翻出半个月前的老工程，读完修改记录，精准抓到我嫌旧版“不够高级、要有零件炸开感”的痛点；

接着自己打开 Blender 试了两种渲染模式，嫌快速模式像塑料，主动拍板用质感更好的光追；

　ㅤ

没有现成 3D 模型，就直接写代码在 Blender 里把三代清河弩全造了出来——十几个独立零件能在半空炸开，再飞回来组装好；

最后连重写竖屏文案、调我的克隆音色配音、卡准每个字的字幕标签、配战鼓音乐和射箭音效，全自己一条龙包圆了。

看看它造出来的封面和清河弩特写，金属拉丝、铜铆钉和木纹，跟之前那个塑料玩具完全不是一个物种了：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac374868&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGlKYREAOL4EkXTaxGOJicae1p7eobN6cBdrlHR8y08Xe1oc9G6bAPtTPico1IL9VdMquuibmPeLMIqIH3LRBjKPrmibCS3DibpUnwW4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

再看几张成片里的动态画面——开场弩箭破甲擦出火花、三支箭并排躺在箭匣里、整把弩在半空拆开零件挨个标名字：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=7699eca5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fj5GjAevlWGmFl3ecmUHAuhovkSnpf9qzdYF6aWMtUzhhuLjOib2Q3cmtG7VXPLEaKc31PzLahXibROlMGNVhDWo60Lj7V5ibzepLck6YsSibXw4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=df9537f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGnzJHvBth2OMmIZuKrSEbIhTkRRJJ06pXia3B2qU95iby6t7ibJkXadEiaSw4WHic0kgYaq7mRl1VetPKUKV6LnFdeU7Inr7tqQGj18%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=709ccca5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGmr5neFUSwiaJiaU7zQ81FxRssdPD9PsZEH1ZfmKzy1f9LjYr2KlxUv4JKG6Z6HicsI1ChUSMuQGfzjR9pToqicNJgm5LtF0vTzowE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=22a25da4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGl7Sv2dkyWfCgYt0fr2HTJFBsWIM2uYJHyITgWWavwXxMDCsR3zSeCIttZVCVDU9I0HZRmSCgpk2oIdJiacltUNu8FckOYqB44s%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

肯定还有一些细节需要优化啊，但一次就出这样的效果，我觉得比Opus5.5还要更好。

　ㅤ　ㅤ

## 更逆天的是啥呢？它居然会自己看画面审片

以前让 AI 写代码做视频，最烦的就是它是“瞎”的——代码没报错就说做完了，点开一看字全叠一块，或者镜头压根没对准东西。

这次 GLM-5.4 补上了视觉能力，干了件特别神的事：全片 39 个镜头，它一边渲染，一边自己把画面截出来挨个审片，挑出 5 个不满意的镜头当场推翻重做：

　ㅤ

* ㅤ

  开场第一版机位太正，前 1 秒看不见飞出去的箭，只有一面墙；它看图发现不对，把镜头往侧面挪了 40 度，这才拍出弩箭横着擦出火花的效果；
* ㅤ

  箭匣特写被弩臂挡住了视线，它看了一眼就把机位抬高改成俯拍；
* ㅤ

  零件炸开那幕，小零件掉进底部的字幕里了，它又调亮灯光、改了方向重跑一遍。

　ㅤ

甚至中间 Blender 连续跑太久崩了两次，它也自己续上了，完全没叫我起来救火。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8cd01d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGkcu6RN5PmKrEzz3hibg07QBXQU0P5kmsQDc7wTN5teyCILVgRPicAw8icc5vbdXzHyQlKbcIQXRuE3lMdd7fiblCQtCFhAc0Tl2rQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

最后，480 多 MB 的成片和四张封面整整齐齐躺在文件夹里。我问它一共花了多少 Token 和时间，它直接拉出了这张账单：实干 10 小时 05 分，调了 627 次工具，烧掉 1.35 亿 Token。中间我的Mac崩了一次，所以实际干活时间是6个小时。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=df1d7a58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGmTycUibSmcmbw7vu0WqeDIlQVFnoTuTVibVosCkjoW1TmKg2ibIKgB9V0BiclYBv3CkwQFQSfGE4BfmiaBS69FpNbjllmbiaOxWJ8W8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

　ㅤ

# 玩了快两年 Vibe Coding，聊三点真实感受

　ㅤ

黄叔从 24 年 8 月开始坚持不写代码玩 Vibe Coding，跑完这 2.3 亿 Token，有三点感受特别深：

　ㅤ

## 第一，“泛 Coding”真来了，代码成了操控一切工具的遥控器

以前大家觉得 AI 编程就是写网页、写小程序。但你看昨天这两个活：网页里的海水光影、Blender 里的三维零件、视频运镜和配乐卡点，背后全靠代码驱动。

一旦模型有了“眼睛”能看懂画面，它写代码练出来的拆任务、查错、返工能力，就能直接拿来做 3D、做视频、做游戏。而且跟抽盲盒式的 AI 视频不同，代码做出来的片子，哪句字幕歪了、哪个镜头不爽，单独改那几秒就行，非常可控。

　ㅤ

## 第二，不硬堆参数，靠“多想一轮”把超长任务稳住了

挂机跑过大任务的朋友都知道，最怕模型跑到一半“断片”，改了后面忘前面。

GLM-5.4 这次没靠盲目堆参数，而是跑通了原创的 Loop Transformer 新架构。简单说，就是遇到复杂逻辑时让模型在脑子里多转一圈、多推演一轮，用计算深度换更高的聪明程度。反映在体感上，连跑 10 个小时做 39 个镜头，前后逻辑依然稳得住，平时对话反应也刷刷快。

　ㅤ

## 第三，老读者的真心话：国模这口气算是提上来了

从去年的 GLM-4.5 一路测到 5.4，我算是看着它长起来的。说实话，虽然在最顶尖的审美直觉上跟海外第一梯队还有点距离，但日常高强度干活，大家太需要一个长链路不掉链子、性价比高、还不用操心封号限流的国产主力模型了。

而且这一代没涨参数，光换架构、补齐视觉就已经这么能打。顺着往下想，等这套打法放进网传更大规模的下一代 GLM-5.5 里，后面确实很有盼头。

　ㅤ

# 一些小槽点

当然，用下来也有两个实在的局限，给大家交个底：

* ㅤ

  真上 3D 光追还是得熬时间：模型规划得再快，几千帧高清画面在我的 M5 Max 上还是老老实实渲染了快 7 个小时；同时影响速度的我觉得和模型的思考我拉到最高也有关系。
* ㅤ

  有“眼睛”了，但“耳朵”还得靠人：它能截图看构图歪没歪，但听不出背景音乐燃不燃，像剧里「镫弓箭」「札甲」这些生僻词配音念得准不准，最后还是得我自己戴耳机审一遍。

　ㅤ

# 写在最后

　ㅤ

回头看昨天这一天，我其实没敲几行字，完全像个甩手掌柜——丢一句话过去，看着它在 ZCode 里自己翻硬盘、调 Blender、看画面返工，最后把成品端上桌。

　ㅤ

目前 GLM-5.4 已经在 ZCode 和 GLM Coding Plan 上线了，Coding Plan V2、V3 和团队版用户的额度还直接提到了 1.5 倍，把模型名设成 glm-5.4 就能直接用。

　ㅤ

好不好用，看十篇测评不如拿手头最头疼的活试一把。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a5696a1e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODU1MzQzOQ%3D%3D%26mid%3D2451430878%26idx%3D1%26sn%3D96b0eef313feb65381a62b222f68d1c4)
