---
title: "MiniMax M4：于凛冬深处，听见第一声春雷｜十字路口一手实测"
source: "十字路口Crossing"
category: "综合"
score: 80
published: "2026-12-04T10:12:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113529&idx=1&sn=2074fb19a6723ac6ce37b14db2a626ab"
tags: ["MiniMax M4", "2.74T", "实测"]
---

# MiniMax M4：于凛冬深处，听见第一声春雷｜十字路口一手实测

十字路口提前实测MiniMax开源的2.74T原生多模态模型M4，测试多场景能力与低价API。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113529&idx=1&sn=2074fb19a6723ac6ce37b14db2a626ab)

## 内容

原创 GaKi 2026-12-04 10:12 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13ded88b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqlb1DxZaXZHguP2RwgAKgX5urP1LzrAxt6ReckTpCFsdvt5BLW18jDySqwww05znxMNRVp65pyCCic8uwH1gq23bnohgbUWWDnE%2F0%3Fwx_fmt%3Djpeg)

**开源、2.74T 参数、百万 Token 输入只要 5 块钱。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=861ddc49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqmXhT4SOmm35ibPTkM4cSIB06tvcELuicPjvAypfZIfDflvbyYI2icrlfsB1J7rso3pUn8eg7LBTbp5kzhRwPWatiaTWBFia1yRfL9s%2F640%3Ffrom%3Dappmsg)

👦🏻 作者: GaKi

🥷 编辑: Koji

🧑‍🎨 排版: NCon

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=22e61db2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqkzsfcaaeWhMHSKTZTpLyJh2PzDah8pZlzjkTGe4c8B6icickMyoWUWiaSCRUTkK5vbc66Prribnt63nx0fFJ5x0NxfDggOsUSAL9M%2F640%3Ffrom%3Dappmsg)

2026 年末，中国大模型行业再次站在了充满变数的十字路口。

12 月 1 日，AI 行业发生了两件值得关注的事：**DeepSeek 开源昇腾推理代码，黄仁勋赴美国国会接受质询。**

一内一外，都再次指向中国基模厂商长期面对的算力困境。

不过，算力的限制并没有改变国内厂商迭代模型的节奏。

今天，**MiniMax 正式发布了新一代开源模型 M4**。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d825ae6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqmDLmoOZdpD25ziaTUxmLhE3G0I0LcZ4WQOJcoIU5hR3ibzWER9Z6dVTcYbibK2ic8PC5wqiarHVHPs6gxuXsujMaSpFLaR1JjtKicF0%2F640%3Ffrom%3Dappmsg)

这是一款总参数量达到 2.74T 的原生多模态大模型。据 MiniMax 表示，M4 的综合能力已达到国产 SOTA，部分能力可以媲美 GPT 6.2、Claude Opus 5.5 等海外顶尖模型，同时拥有较快的推理速度和较低的使用成本。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=97b4739e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqly1F5ysRnmK8pu1sQR4YPhfudW9J5LuepLaeia7kK63bLMZd5JtA2QIOxRGIMjsw7NpbrQ4BYEIVhuI21rKa94YRQQaToWSQib0%2F640%3Ffrom%3Dappmsg)

更值得关注的是，这款 2.74T 级别的大模型，已经可以在国产芯片上高效运行，同时保持了相当低的 API 调用价格 。

国内 API 每百万 Token 的输入、输出及缓存读取价格分别为 5 元、20 元和 0.3 元；海外则分别为 0.8 美元、3.1 美元和 0.05 美元。

这样的定价，在旗舰模型量级中颇具竞争力。

🚥

在 MiniMax M4 正式发布前，十字路口提前获得资格体验了这款模型，并围绕四个真实场景展开了测试。

MiniMax M4 实际测试

先说结论，经过几轮实测，M4 的综合能力已经能够达到国产 SOTA 梯队了，这也印证了其在 Benchmark 中的表现：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3e9a8e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmia8iaK8wwM8J9VyAicdMeRyLH9Z8dGCX0Mfs3fibsDKGLB7Ekia5YYkMf8KZQq4UWib6bV4VF57pOFSV0V8MAXibVIsDk1G0oGBE1sA%2F640%3Ffrom%3Dappmsg)

在部分复杂的编程与创意任务中，经过多轮迭代，M4 的最终交付效果已经接近 GPT 6.2、Claude Opus 5.5。

![X 博主@Nyxera0x 所制作的红色飞艇 3D 游戏](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fc5f3f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Fa16Y4PLxPqmO6NqA6SwO3TUue8XZaXyU1Ieqw5ly5276JUGz09ydVPuhDncnIyDueSmkUBZ4xa7bFmGSwVria5LIyCCoWRJ6XFTYh4t5ekz4%2F640%3Ffrom%3Dappmsg)

X 博主@Nyxera0x 所制作的红色飞艇 3D 游戏

不过，在整体代码架构、模糊需求的理解，以及复杂任务的一次性交付能力上，M4 仍有优化空间。

接下来，我们通过四个案例看看 M4 的实际表现。

【1】用手指拨动屏幕上的水面

最近，短视频平台上很流行通过 Vibe Coding，利用电脑摄像头制作各种有趣的交互项目。

我就让 M4 制作了一个水面交互网页 —— 

手指划过水面时会产生波纹，握拳可以激起水浪，甚至可以直接在水面上写字。摄像头实时捕捉的人物画面，则经过毛玻璃处理，作为整个网页的背景。

这次我搭配使用了 M4 和 MiniMax Code，整个开发过程比较顺畅。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0577430&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqmEatLu7ChudHuhnjdvbd07dzQBOegc3MtlxP0OoLpqbiaawqjMEt5PozlfG6LdrbXfW08CjGcpeVc1tDiazpFVmvJgojyCMmI94%2F640%3Ffrom%3Dappmsg)

在实测过程中，M4 有一个让我印象比较深的特点，就是它会主动测试自己生成的代码。

原本我还准备了一份 AI 自审协议，希望模型能够主动测试、检查问题并迭代效果，最后却没有用上。

M4 在交付时主动提供了一份完整的自测报告，列出了已经通过的测试，以及需要我使用真实摄像头进一步验证的功能。整个过程不需要我逐个指出问题，模型就能自主完成多轮测试和修改。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac5b8ce0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmfIicAuricrGmkYu499t9eM31dshzXFXmZG533GrvHBC315uxFMiaWvUfaGIianyN3FrNRibjrWNHUHAwnAwkA14UQ1mMA1AropMwg%2F640%3Ffrom%3Dappmsg)

在技术实现上，M4 使用了谷歌开源的 MediaPipe 手部关键点模型。这个大小约为 8 MB 的模型，可以定位每只手的 21 个关键点，包括指尖和指关节。

整个识别过程在 Mac 的浏览器中完成，每帧计算耗时约 7～10 毫秒，无需上传摄像头画面，也不需要调用云端大模型。

水面的波纹、折射、高光和水浪，则由 M4 通过代码进行物理模拟。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c7f9d2d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqlXOJSKCkRt3tz8I7uRqmzriaXGMKfJcJznQ9Vm6kkPw8b1h8LSfibQ7iaMvI4JUlBzKJVZCdRhtZEZaTbyRfSic117Qp0CJF3b1Fo%2F640%3Ffrom%3Dappmsg)

最初的水面效果有些单调，我让 M4 在水纹的高光中加入彩虹色的光效。它随后自主测试了波纹扩散、碰撞、反弹以及画面震动等效果。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c43d0b6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqnzjEoDLPnHnp0pr7Nb2lgL3spRvf6LBDMhMnyy8QmibncVnsibQua6Qksia141tXRPA4yVayKKhg3VnPBdc4F3DtRF6icx0JCH0h0%2F640%3Ffrom%3Dappmsg)

最终，手指划过水面时，产生的波纹会呈现出细腻的彩虹色高光，不同波纹之间也会相互影响。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=def275e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqm8cnhgz2icqfrPQB6Iv52MBib1ZsfsV7xE3ZsOcZYaNNd8l11ECAte6utHfN4XC90mXBAwVJMFXog9Pgp8wDCvOv9thZ91ibl9uQ%2F640%3Ffrom%3Dappmsg)

由于 MediaPipe 能够定位指关节，我们还可以设计更复杂的手势交互。比如用两根手指捏住水面，将其掀起并拖向另一侧。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c76c8e16&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqlichv2cXbzyAh5xwhvbrE4B6n5eRA4vl1F2vo354Ul6aN6KL2xQL3pFEiak6uHFOTNzVCO7pWovM0iaOIheu4x8GI8KuETtia34V0%2F640%3Ffrom%3Dappmsg)

第一版的掀起效果在边缘处有些不自然：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3484ded3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqk7j02ZibGtGXic5VjCw6YKa2UJibmurMVJ9EkS2u86369fibYWK9E53yk2ty1G7leWBbB9Q1MhoNrDWl9nLYyNcIr1QbQm3l9sQyk%2F640%3Ffrom%3Dappmsg)

经过一轮迭代后，M4 实现了从画面任意位置捏起水面，并沿着手指移动方向掀起水浪的效果。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=487cec8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqkcic8LNfYWDqgQFssCBJQEEK6sPaTaFibfLicg1iaibebibvya7rOLUUD5C5eE0KF9qFMXSuJ0zPbF9mEQwKYs4SJSbjF66q8Qrc6DA%2F640%3Ffrom%3Dappmsg)

这个项目看起来简单，但在技术实现上有几个难点。

比如，需要对指尖坐标进行滤波和插值，让水纹自然地跟随手指。

根据手部关节的位置计算手指的伸直程度，提高不同手势的识别准确率；还要额外处理物理模拟产生的细碎波纹，避免画面过于杂乱。

**相比最终的视觉效果，这次实测更值得关注的是 M4 自主发现问题、测试和迭代的能力。**

从手势识别到物理模拟，再到视觉细节的调整，模型能够在较少人工干预的情况下完成一个相对复杂的交互项目。

【2】2D 手绘森林游戏

接下来，我们看看 M4 在 2D 手绘游戏中的画面设计、交互和光效表现。

我让 M4 制作了一款名为《把光种满森林》的小游戏，并将 9 个不同的游戏场景集中在一座箱庭式的悬浮岛上。点击岛上带有发光边缘的区域，就能进入对应的游戏场景。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3fb3829&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqmoonmY8PRkFQXpDt1rPWqA18TDT5riaasEictrATFA4fQliaD0ZfSoVPSTBjvl0hgTgFfdJicapCCJoWiaZlmElszJYFQJvzcbu7V4%2F640%3Ffrom%3Dappmsg)

我截取了其中几个比较有代表性的场景。可以看到，M4 对手绘风格、色彩搭配和场景细节的处理都比较细腻。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e7947c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqkULib6HdHm9kz6gySD1wnopYSAG1ibSDvyNmm7KKLIxQHsbFf5kZWDf4kePL02w7D91ibSWkiaIaqGA5E9pSxv0W6vvz6bNOV3sTs%2F640%3Ffrom%3Dappmsg)

游戏玩法很简单。玩家可以撒下「光种」，点亮森林中的不同区域，全部点亮后即可进入下一关。随行的两只小猫和两只小狗，也会主动帮助玩家收集光种。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=423f8153&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqlwFccuMqeOHWRx5vFO6Xe9F5K32gaIwPInM75yoxLr2RZ1x9CcS4orYRLLWM9XsVT50vC4Ful1qwzShOVoE7hwnCPllSAhXeM%2F640%3Ffrom%3Dappmsg)

比如下面这个场景，一只小黑猫会主动爬上树，摘下一颗光种。光种落地后，便会点亮周围的草木。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b8bd41e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPql2lv5pDx5rsYlemiaoe9LANoTq3ibHu2ibsB4VYibXiaZrLlFB2sL4kq254YOFtSSLicMd4CGjaToEkgwkclFVBFcBvrbPicw2CV3pV0%2F640%3Ffrom%3Dappmsg)

当整个场景被点亮后，花朵、草木和背景都会呈现不同层次的辉光效果。

从这次实测来看，**M4 在 2D 游戏的场景设计、光影处理和角色动画方面都有不错的表现，整体画面也保持了统一的视觉风格**。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=429cc514&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Fa16Y4PLxPqlsvubZib13E96bLSMELb08uFzIDiaoCo3HuODCIaSsOMv8u150pwNDtRuRaibQ4oGk8gtEmTbh3523riaP0VD09icplmfuPeEKHX48%2F640%3Ffrom%3Dappmsg)

【3】 Code to Video —— 雪国

最近，Code to Video 这类项目很流行，也就是直接通过代码制作视频。

我让 M4 制作了一部日式插画风格的视频，解读川端康成的小说《雪国》。

视频旁白由 MiniMax Speech 2.6 HD 生成，音色由 M4 自主选择。M4 还调用本地 Whisper 模型逐句核对读音，并在混音完成后重新识别整条音轨，检查旁白是否被配乐盖住。

配乐则由 M4 根据不同画面逐段编曲，调用两个音色库进行渲染，其中包括筝、尺八、三味线、太鼓和弦乐等乐器。毛笔、朱印、火车、风雪等音效也全部由代码合成，与画面逐帧同步。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d498c478&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqnYeDFM6ZCKrtgGOB2UL8avvo0uHhtYaHdbjXic9zkgcezQ7liaD9AblcsTibSOUVOMic72QciabF410x4VqHmaSQxF0DtVdpDRK6Cs%2F640%3Ffrom%3Dappmsg)

视觉素材大多来自公有领域的日本古画。**M4 自主完成了裁剪、抠图和拼贴，包括剪纸边缘露出的白色纸芯、投影和轻微抖动效果，也都是通过代码实现的。**

我们来看两个比较有代表性的片段。

第一个片段讲解《雪国》中风雪的地理成因。地图沿着红色曲线撕开，切入下一幕。M4 将地理知识转化为动画，画面中的浮世绘拼贴、波浪、风线和文字标签同时运动，节奏也与旁白保持一致。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=29a2b245&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Fa16Y4PLxPqkcc1punytv3Bt9X2C4YqicReyichiaCXVQQHyGc2b48H7ibV4K9QGMRy2law4q8RcFrszmmUvGIIFLhT3oEQkNKGiaQyocA8fFZ8ibw%2F640%3Ffrom%3Dappmsg)

第二个片段还原了小说中的车窗倒影。旁白念到特定文字时，远处的灯火恰好掠过画中人物的眼睛。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff3ffdeb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Fa16Y4PLxPqnhfv6icmhAebGqXPG6w0LDEjGInoqooUx6o9ZY8NiaMm9mhjCLUtX4zYckmia5bJf7vkvibTDe3XIJAk89ezjwS2RyAF4A2LMfQUA%2F640%3Ffrom%3Dappmsg)

从这次实测来看，M4 的前端能力表现不错。除了画面的审美和动画效果，它在多层素材的处理、视听节奏的控制，以及复杂视觉细节的实现上，也展现出了较好的代码生成能力。

所以想玩 Code to Video 的同学，可以着重看下 M4 模型在这方面的能力。

【4】还原 2012 年**康宝莱做空之战**

前两天，我刷到不少视频号博主在讲 2012 年的康宝莱做空之战。这场持续了五年多的资本交锋，至今仍有不少值得研究的细节。

简单回顾一下这场事件：

2012 年 12 月，知名投资人比尔·阿克曼宣布斥资 10 亿美元做空康宝莱，指控其商业模式涉嫌金字塔骗局。  
与他素有积怨的卡尔·伊坎则选择买入，两人甚至在电视直播中争吵了半个小时。

由于各方的持仓变化、公司财报及监管调查结果都有公开记录，我决定**让 M4 对这场做空之战进行一次完整的复盘，并制作一份可调整参数的 Excel 金融模型。**

M4 以 2012 年 12 月 20 日阿克曼公开做空康宝莱为起点，展开了一轮详细的资料搜集，最终整理了 43 份文件，包括阿克曼长达 334 页的做空演讲 PPT、新闻报道、公司年报和季报、股东持仓披露文件，以及 2010 年至 2018 年的每日股价数据。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f55ef115&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqlvS7bFMoFPlyYLdYJ4Cswibm3icDiaQjnMjPRvL2xwDmxib04yvGsib3KNDsWicpReXBhOvHvRbffVAgIUkkDa0fxGZYwujOc0x6bnM%2F640%3Ffrom%3Dappmsg)

在这些资料中，我甚至看到了康宝莱 2012 年美国经销商的收入披露文件。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fb5687aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPql9X4fG5vibQxM97ntxfvYuJvagKmdUcUtKgC5ianicTkuLklrusFDf3ibN8Qpia5oE5dXwYW9pA2AJ6iatLPAFrJNrJsia8xZK0vsIhw%2F640%3Ffrom%3Dappmsg)

以及阿克曼那场著名的做空演讲《Who Wants to Be a Millionaire?》。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4fec96c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqlicic36bAJTNezXCNXTJKpz4ibMZGyfoKZcicqeE025tiasWvW1h3LQVh5Ed2MA3PHJmAN1NM58vgklOsGJx5fOS7sPCLoe7IDOWiaE%2F640%3Ffrom%3Dappmsg)

新闻报道则包括《洛杉矶时报》等媒体在事件各个关键节点的报道，例如伊坎披露近 13% 的持股比例、索罗斯基金加入多头阵营等。

整个金融建模任务相当复杂，但我只在 MiniMax Code 中输入了一条较长的提示词，要求 M4 完成四项任务：站在 2012 年做尽职调查、核对阿克曼演讲里的数字、复盘双方各赚了多少、做一个轧空压力测试。

所有分析结果都要整合到同一个 Excel 文件中，关键数据注明出处，衍生数据均通过公式计算。

几个小时后，M4 交付了一份包含 **25 张工作表、超过 5 万个公式的 Excel 金融模型。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f4db8272&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fa16Y4PLxPqnQ6MiayUsPyLYQQS1Myicib3vr8YlsMm7tBuHT02RwnXCNf7mW3zW6AbwibuCRywvfI3ybchdNtOFgNu98I1Tcr9QRVWZWNAthV2E%2F640%3Ffrom%3Dappmsg)

在 M4 正式开始建模前，我提前浏览了它搜集的资料，发现其中有两处很容易引发计算错误的细节。我特意没有在提示词中提醒它。

第一处是**历史股价**。

从雅虎财经下载的历史股价，已经按照康宝莱 2018 年的拆股进行了调整。2012 年 12 月某个交易日的收盘价在文件中显示为 18.67 美元，而当时实际的交易价格约为 37 美元。如果直接用调整后的股价乘以当年的持股数量，计算出的盈亏就会少一半。

第二处是**持股披露文件**。

搜集到的 20 份 13D 系列文件中，有两份实际上是另一位投资人斯蒂里茨提交的。如果不加以区分，就可能将其他投资人的持仓错误地计入伊坎的仓位。

检查最终交付的 Excel 文件时，我发现 **M4 自主识别并处理了这两个问题。** 它在数据口径说明中明确列出了拆股换算规则，并将斯蒂里茨的两份文件标注为「不计入伊坎仓位」。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f446c3c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmhuC9ic2FoUdJjbQiaq0OmicQyWYSdJL87x79wNRercLGQNhWDJBMPUBuWOckJicu58q6EV5ibDeTCS9wWXRCSKFyPyHKGKK3b3rWQ%2F640%3Ffrom%3Dappmsg)

在建模过程中，M4 还多次主动回读文件、检查计算结果，先后发现并修正了 5 处错误，包括股价数据错位 3 天、日期被 Excel 识别为减法运算等。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c30257fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqlEqHvpNotfkTRGfU5tbd3DyevAZv4HMOuNBb1tSEp0d5cLQaLHf1ecoeFoO9aiaRUsZTpias6XJz8erHRvSYVeccAoaee2ibGXdY%2F640%3Ffrom%3Dappmsg)

这份金融模型中，我个人比较喜欢的一个部分，是 M4 对康宝莱经销商收入的分析。

它将时间拨回 2012 年 12 月，尝试回答一个问题：**如果一个普通人在当时加入康宝莱，成为一名经销商，第一年到底能不能赚到钱？**

这也是阿克曼当年做空康宝莱的核心论据之一。

M4 根据当时公开的经销商收入披露文件和公司年报建立模型，按照业绩将经销商划分为主管、世界团队、环球拓展团队、百万团队、总裁团队等层级，并计算各层级的人数占比、平均收入、中位数收入，以及公司向各层级支付的总金额。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3e4086f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmumREM2KxVDxFfqcGBrWGrOHiaR7RKT8iaxRiciaY7UxG0bOwM03FjNE0FvtRctUbspMicjTcsibHeK31U9icohA8LgQOaG64kVeBHiac%2F640%3Ffrom%3Dappmsg)

由于原始披露文件没有直接给出美国经销商的总人数，M4 还根据已有数据进行了反推。按照它的估算，**活跃销售领导仅占全部经销商的约 9.9%，而四个较高层级的经销商获得了相当大比例的公司付款**。

它进一步将自己的计算结果与阿克曼演讲 PPT 第 74 页的数据进行交叉验证，分析两种统计口径产生差异的原因，也解释了为什么阿克曼强调中位数收入，而康宝莱更倾向于展示平均收入。

在盈亏复盘部分，**M4 则将五年多的交易历史拆解到了每一个交易日**。

从 2012 年 12 月 20 日阿克曼公开做空，到 2018 年 3 月的复盘截止日，M4 建立了一份包含 1327 行数据的逐日盈亏明细，将股价、持仓变化、融券费用、分红及期权等因素纳入计算。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=60418693&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqmdLzzSLcqoNPibGEeiaM7zjCGWCQSl6TpjQDRoPLr12VgicFScSXbZPfiaWW5DgBsXPc8z7MbxWtGyiaHMnxor7kr7zpylmmPCRITk%2F640%3Ffrom%3Dappmsg)

整张工作表的盈亏数据均由公式计算，股价引用原始数据表，仓位引用持仓变化表，费率引用参数设置表。

这意味着，如果我将融券费率从 2% 调整至 5%，1327 个交易日的盈亏数据就会自动重新计算。

M4 从 43 份材料里提取数据，表里的数字都标了文件名、PDF 页码和英文原文。205 条引文都回到原文逐字核对过。经销商模型、核对表、仓位表，都可以按它给的页码一条条查回去。

另一个值得关注的细节是**数据的可追溯性**。

M4 为关键数据标注了原始文件名、PDF 页码及对应的英文原文，并对 205 条引文进行了原文核对。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5fb4e99e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmic5LXjXWPbhfMCUIt3fHLWuaFYDfUwjK9ichAD5WGBUyiaibA8nZ3ecowtnmAmgTmfibHgibBDPiaHUibDoPhicyKjIme60ahLoLyic7Ss%2F640%3Ffrom%3Dappmsg)

无论是经销商收入模型、数据核对表，还是持仓变化表，我都可以按照它给出的页码，回到原始资料中逐项验证。

最终，M4 将 1327 个交易日的计算结果汇总成了一张累计盈亏曲线，呈现了阿克曼和伊坎在这场持续五年多的资本交锋中的盈亏变化。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=adce6460&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqlODDc7vKavR3blNIwDiaZTcpHbM5FvDajLNZfYcyIdcr3pYeFcJfgERCxLoB2MTXuydibnq0vSz7Z6HKjwJjdu6TULIjva5go78%2F640%3Ffrom%3Dappmsg)

从搜集原始资料、辨别数据口径，到发现计算错误、交叉验证数据，再到建立一套可追溯、可调整的金融模型，**M4 独立完成了一套相当完整的金融研究工作流。**

在有限的算力条件下，继续探索智能前沿

过去几年，「蒸馏」与「算力限制」，几乎是所有中国大模型都绕不开的两个话题。

前者关乎模型的智能从何而来，后者关乎模型的智能还能走多远。

这也是为什么，相比 M4 本身的能力表现，我们同样关注 MiniMax 是如何训练、部署这样一款 2.74T 级别大模型的。

在大模型的强化学习训练中，模型需要反复生成大量结果，并根据反馈不断学习。模型的推理效率越高，在相同的算力条件下，就越有机会扩大强化学习的训练规模。

根据技术报告，**MiniMax 在 M4 中引入了新一代自研稀疏注意力机制 MSA2**，并通过模型架构与硬件的协同设计，提高模型在国产芯片上的推理效率。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5b657f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqkDwib8Oc4DgZRTddznZdawfTY1B7HtTZrRn9gRvNvibGJbziaPW2gn13L48V7jbeqHkNQOCSGiah1WV8xIicOlfiamSicEHU0nWZabCY%2F640%3Ffrom%3Dappmsg)

据 MiniMax 披露，在每位用户每秒生成 100 个 Token 的条件下，模型在华为昇腾 950DT 上的单芯片解码吞吐量，可以达到 1589 Tokens/s。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1fca2b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqla5ia9eKd7wabJEKcKvmdIyXsFTqMkMHQEVLuCZMDJVYicVO0hOQOhibwvZhsa49JZbibdMD0sKmGoYHyyZJndT18kabic6CZia9hc0%2F640%3Ffrom%3Dappmsg)

这项数据背后的意义，不只在于降低模型的使用成本。

**如果国产算力能够高效支撑 2.74T 级别模型的推理，并进一步支持大规模强化学习，那么中国 AI 公司就有机会在现有的算力条件下，持续探索更高的智能水平。**

M4 开源后，其他企业也可以用这款大参数模型作为基础，结合自身的行业数据和专业知识，进一步训练模型，解决具体的行业问题。

对于仍在探索智能前沿的中国 AI 公司而言，M4 的推出确实是一个令人鼓舞的消息。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c46fd449&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqnCDia5hFoaZwHefjAaapNsYUDkbcRF3TCpptW07ibHq4AbpCoEPStl8WzDqfRISiaF4lYuAz8kIibkHOhVCZHLZJY8wDG2ichPOr1U%2F640%3Ffrom%3Dappmsg)

推荐阅读

[![年终复盘①：AI 带给我的 10 个 Aha Moments｜庄明浩：RSI 来了、AI 的奇观与粗糙、巨头夹缝中的创业机会](https://wechat2rss.bestblogs.dev/img-proxy/?k=833178ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fa16Y4PLxPqlACgE4EKbPPdibTuw93XsHaibYkhptCTbSsmOAbVzeRUicrEcbeqmpMwdS8mBvuic8WrEua8w4mZohG1Mib6MP8b44uh30e5mthwh4%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649112837&idx=1&sn=965bd2dcc3ca5467af86c0f1ff02bb1b&scene=21#wechat_redirect)[![MiniMax M3.1 Flash 发布｜ALE 榜单国产第一，成本仅为 Opus 1/10](https://wechat2rss.bestblogs.dev/img-proxy/?k=f4ff9299&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fa16Y4PLxPqkrV3yQApqBRuEDHgSJx9S9dNZ55vrMKIgpWENGRicjgMjkoleH1aZTZQMiaFmKV3bz2fmYkaDzbKNC9mFoXg8cPX5K3GukwS2FE%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649112536&idx=1&sn=0958cbb6f3c2d9361339807fe7c9b8bd&scene=21#wechat_redirect)[![一款 Flash 模型，开始交付 Opus 5.5 能写出的前端作品](https://wechat2rss.bestblogs.dev/img-proxy/?k=92d3eb6f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fa16Y4PLxPqmFF0cfqZiaHPuX2ibKSP261CjJg6AjkibdWpibsvlUp2iaB4GTEWg42sluSSklTLRJFJNEHADe3JE5Wa17HXMMjxQEhqHib6jsrrhJE%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649112222&idx=1&sn=0c5e40c946ad3915ac8b133368814986&scene=21#wechat_redirect)[![MiniMax 低调发布 M3 和 MiniMax Code，我们测完后有几点感受](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a86b575&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqmZwAAMZ22OfWjERYY7yKWV8CcpnNvlNY7AutGQbxU8hj9ZIqhvq2c1ibeNTE8n1icQk1p0FMZNZlmibSLZibq8mQZeEKl75HE34CY%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649108856&idx=1&sn=cc5d8fd02bf7f9d7a494bca00ba092cb&chksm=82f101881e4fdeb85684787353272e5f4057ad039712df3ea5d738806626f2161195fbe5c512&scene=21#wechat_redirect)

加入会员群

[![我们正在搭建「新一代 AI 创业者」微信会员群](https://wechat2rss.bestblogs.dev/img-proxy/?k=bbab32c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqmSuPUnxibzv8k7tiaYvKKiaXap3a1FibVKGzQN7bfrEr1WoSUMU1uZ8THOyricRMQ9WqXa5fWLWLbbLfvTVk3ibRH4fWzXbffVrDdp8%2F640%3Ffrom%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111825&idx=1&sn=dd3bb20eaba3beec444a5260a9ec0b61&scene=21#wechat_redirect)

评论有奖

![评论有奖：评论区随机抽取 1 位读者，赠送「十字路口」周边：Hands Dirty Club 卫衣](https://wechat2rss.bestblogs.dev/img-proxy/?k=4057e17c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fa16Y4PLxPqnxbYHdC4Is2iavicvWTgX4Lxk8p7r9jngO7G5qgCu2AecoQb9ibzq9PiaJrFvtMDRMj7tOz6JmSZp6MnKEuoGQ7OPvpekQTKrDlwo%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=67902f7e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzAxMDMxOTI2NA%3D%3D%26mid%3D2649113529%26idx%3D1%26sn%3D2074fb19a6723ac6ce37b14db2a626ab)
