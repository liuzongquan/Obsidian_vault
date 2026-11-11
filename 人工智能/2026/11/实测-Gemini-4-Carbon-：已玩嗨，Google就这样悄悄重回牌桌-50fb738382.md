---
title: "实测 Gemini 4 Carbon ：已玩嗨，Google就这样悄悄重回牌桌"
source: "硅星人Pro"
category: "人工智能"
score: 84
published: "2026-11-11T10:56:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635261&idx=1&sn=86412514b899a7ce6ba07629f8ddaac1"
tags: ["Gemini 4 Carbon", "Antigravity", "成本优势"]
---

# 实测 Gemini 4 Carbon ：已玩嗨，Google就这样悄悄重回牌桌

KOL实测Gemini 4 Carbon九个case，认为其回到一流水平，并强调单任务成本低于对手。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635261&idx=1&sn=86412514b899a7ce6ba07629f8ddaac1)

## 内容

原创 周一笑 王兆洋 2026-11-11 10:56 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f251b46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatTdnuh0mQatAibxKlsSJ5PxKn7fZGvHiaBxJoSNiajIvfpQMVlLF3ibB0jRQXLFQmf5xj7vBEPHgVFTyKNdf1zByDBE2cDkkEiccjGQ%2F0%3Fwx_fmt%3Djpeg)

下限很稳，回到一流，接下来，需要的是惊喜。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7808c078&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatQtIJI8GpXGhNuxKQMvGWkzL4qqXcCjcOpYXPYC93XTY8pdZII8lSDQF6K9xSPAibL2WwUNtsJDrmdCddns8ZBS4Gibz27eZUJl8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者*｜*周一笑（微信smiletalker）  
编辑*｜王兆洋（Geisterspiele）*

Gemini 4 Carbon 深夜正式开放，第一时间实测之后，我不禁发出感慨：它最好的上线时间其实是两周前。因为差了这么几天，它就被 Fable 5.2 抢走了各种 Benchmark 第一。

然后我就发现，这个感慨本身，其实最能说明它在今天模型竞争里的位置，以及这个模型对Google的重要性。

在最近几个月的模型竞争里，Google可以说“内外交困”，团队动荡和模型策略上一度的误判和调整，让它明显掉队。Gemini 4系列憋了很久，外界甚至对它也没太大预期。而我们了解到Google内部这一段时间一直在补上这一课，包括对coding与多模态的权重判断的重新校准，对一些最基础工作的重新规整和努力让全员“back to the basics ”。

所以，这次正式公开推出的措辞里，Google 的说法也不再强调"最强"，而是反复强调"单任务成本比第二名低一半以上"。纸面上它确实打不过 Fable 5.2，但价格却只有对方的四分之一。Google也把姿态放低了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=43dd5aa5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatQkYEibibFoYSlLVDibD9ZFFFQLZS4c3blDlrRu2BpHuPYXAw9EcsVJLfdJ7ICNRqbyTktS5tia1zghC9yuicRsGYJZUNnfmunWiazQc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

但这反而让人对Gemini 4 Carbon的预期更符合Google的期待，它上线的第一时间，我们直接上手跑了九个 case：照着户型图造一栋能逛的楼、给 iPhone Duo 做拆解展台、手写布料物理、逐帧复刻 Claude 的宣传片……全部在 Google 自家的 Antigravity 里完成，思考强度统一设为 High。

总结的话，实测这九个 case，让人有惊喜，而且表现很稳，它的确还拿不到最高分，但已经很显然重回正轨，回到牌桌。

1

**实测一：大闸蟹户型，一张图纸变成一栋能逛的楼**

来看实测。

九个测试里最让我意外的，是给了 Gemini 4 Carbon 一张香港的“大闸蟹”户型图让他做成向 3A 游戏里面的可交互的 3D 场景， Prompt 要求的很笼统。

```
Prompt：把这个图纸实现出来，做成 3d 的，目标是就像真的一样，同时是可以交互的，你可以理解为有点像3a 游戏里面的一个场景，其他你看着办
```

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b48124e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatSDY7cyxz2QibzQuhtURUYPy0PIJrM1ms3kF23S4CBib12StM1d1yM3Vbn2m6Y36WWcSYHKuEIUWNSfzxd8ibaA9DNwNDZEUnqcaw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

耗时约 1 小时（构建+测试），Carbon 交出了一栋能走进去逛的楼。剖开看，斜伸的住户、中央的电梯楼梯、各户隔断，空间关系都对得上；切到第一人称，能沿走廊走进住户。它还自己补了家具、炉灶和昼夜变化，甚至在一间建筑师工作室里，把原始图纸摊在书桌上，旁边摆着这栋楼的发光模型。

离“3A 级”当然还远，家具简单，材质重复，光照和远景都不够真。但惊喜是成立的，它把空间搭起来之后，还主动想了想，人走进来以后能做点什么。

1

**实测二：拆解iPhone Duo**

接下来让它给 iPhone Duo 做一个可交互的 3D 展台，旋转、开合、爆炸拆解、点选零件、演示铰链。

```
Prompt：Create an interactive 3D product exhibit for an imaginary unreleased device: the iPhone Duo.Present it as a beautifully designed dual-screen Apple-style concept device that feels plausible, refined and premium.Start with the fully assembled device. Let me rotate and zoom in to inspect it.Show the device in closed form, then let me open it into its dual-screen state.Include an "Explode" button that smoothly separates the device into its major components: outer shell, dual displays, hinge mechanism, battery modules, camera system, logic board, speakers, Taptic Engine, MagSafe components, and internal frame.Keep all parts aligned to their original positions and make the construction feel physically understandable.Let me click individual parts to highlight them and display their names.Include a "Demonstrate" button that shows the device opening and closing, the hinge working, and the interface transitioning between single-screen and dual-screen modes.Include a button to reassemble the device.Make it feel like a premium industrial design museum exhibit or a secret prototype presentation, with convincing materials, lighting, precision, and elegant motion.Build the actual interactive 3D experience, run it, verify the interactions, and show me the live preview.  
[duo.mp4]
```

完成度很高。（完整演示效果请查看链接<https://pingwest.feishu.cn/wiki/MD5jwvXmiiUv8YkGXiPc8kQnncb?from=from_copylink）>

点 Explode，屏幕、框架、电池、主板一层层拉开，还留着对齐参考线。点一下电池，两块同时高亮并弹出说明；一键又能组装回去。最像真产品的是开合时的屏幕交接，外屏渐暗、内屏亮起，界面从单屏铺成双屏，而且和铰链角度绑定，拖滑块也能复现。

不过破绽是屏幕内容层的直角会戳出圆角机身，内部零件打光不足，和真机并排，质感也差点意思。以及整个过程约 40 分钟，后半段都在逐项测试、反复调书脊弧度和拆解间距。

不过这已经能让人交互和互动不停，要知道Gemini是最早喊出生成的内容应该是某种交互界面的模型之一，现在它终于沿着这个路线往前走了。

1

**实测三：布料物理，丝绸上的书法**

Google 公告里引用客户评价，说 Carbon 是“困难的布料模拟上最好的前沿模型”，那就让它从零手写布料物理。

```
Prompt：用一个完整的 HTML 文件，通过 import map 从 CDN 引入 Three.js，做一个实时布料物理模拟：- 一幅竖挂的丝绸长卷，上面用书法风格写着"碳基生物"四个字（文字用 Canvas 生成贴图，只用系统字体）- 长卷顶端挂在一根横杆上，在风中自然飘动，风向和风力随时间缓慢变化- 鼠标可以抓住长卷任意位置拖拽，松开后自然回落、摆动、逐渐静止- 按住 Shift 拖拽可以把长卷撕开，撕下的部分受重力落下- 布料不能穿过横杆；光照下要能看出丝绸的光泽和褶皱阴影- 右上角提供风力滑块和"重置"按钮- 物理用自己写的质点-弹簧（Verlet）模拟，不使用物理引擎库
```

约 17 分钟后，看上去效果很不错，浅金绢面、装裱纹样、朱红印章，横杆还有木纹和金属轴头，全是 prompt 没要求的。交互上，拖拽起皱、松手回落，Shift 一划，运行流程。

当然极端情况下还是有一些问题，用鼠标大幅度拉扯，丝绸折出尖硬的角，像揉皱的薄片，撕裂是沿鼠标轨迹一刀切开，模拟的不太真实。

1

**实测四：让 Gemini 复刻 Opus 宣传片**

这个测试把 Anthropic 一支 20 秒的 Claude Opus 宣传片丢给 Carbon，要求“不惜一切代价，逐帧还原”。

```
Prompt：https://www.youtube.com/watch?v=1f13Bl1sYkw&pp=0gcJCS8MAYcqIYzv 不惜一切代价复刻这个视频，做到逐帧还原
```

Carbon 全靠代码重建，着色器生成材质，Canvas 画插画和文字，再逐帧渲染。拆解相当细，它标出了 37 个硬切点，拿原片核对，帧变化的峰值都对得上；圆弧构图、文字递进、越剪越快的节奏也都保住了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e87d62c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatToKTwzoicbH3mLIoxInN4MrezyF5AzueX2kOWhlZhv793YMbZ1I8c8U7geHqbjr5JSXXSXkGUyl49iae1qGQAZibTn8xwyJUbu6s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整体不错，能让人感到惊艳。不过，依旧是细节上有地方差点意思，比如赛马成了矢量图，繁复的蕾丝成了一排排重复小花，植物切片规整得像几何图案。节奏是逐帧还原的，画面没有做到逐帧还原。

1

**实测五：8D 魔幻重庆，魔幻但低配版**

接着我还让 Carbon 还原 8D 重庆的一个场景，给的是一份详细清单，让山城地形、轻轨穿楼、吊脚楼、跨江大桥、江雾，还要能切第一人称跟着轻轨穿楼。

```
Prompt：用一个完整的 HTML 文件，通过 import map 从 CDN 引入 Three.js，做一个可交互的"8D 魔幻重庆"夜景：- 山城地形：城市建在陡峭山坡上，楼房高低错落；至少有一栋楼的 1 楼和顶楼分别连着不同标高的马路- 一列轻轨沿高架轨道行驶，中途穿过一栋居民楼的中间楼层，然后继续前行，循环往复- 江边一组吊脚楼风格的建筑群，层层叠叠贴着崖壁，夜里亮暖黄色灯光，倒映在江面上- 至少一座跨江大桥，桥上有车流（移动的车灯光点）- 江面和低处有薄雾，随时间缓慢流动- 鼠标拖拽旋转视角，滚轮缩放；按 C 键切换为跟随轻轨的第一人称视角，穿楼那一段要能清楚看到是从楼里穿过去的- 不使用任何外部模型或贴图文件，所有几何体和材质都由代码生成- 在普通笔记本上帧率保持在 50 以上直接输出完整代码。
```

这个生成的结果带来一种奇异的可玩感，它单纯看质量，显然不及Claude的用户经常展示的效果，你说这不是重庆吧，你也能认出来，毕竟把洪崖洞都写上去。一切都像是低配版的，高楼铺满一模一样的发光窗格，山体和道路大片隐没在黑暗里，楼怎么依山而建、上下两层马路怎么连，根本看不清。

但它的亮点是轻轨穿楼，横梁、灯带、站台标识，掠过，再冲出楼外，运行也很流畅。这能让你玩半天，停不下来，所以它就像是一个功能全做到了的开发者，缺的是一个美术。

1

**实测六、七、八：鹈鹕骑自行车、最美网页、狗熊哆嗦毛**

鹈鹕骑自行车是 AI 圈被测烂的老题，我们也交一份样本，prompt 只有一句“做一个鹈鹕骑自行车的 svg，要求，秒杀世界上其他模型的同类作品。” 挑不出什么毛病。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6968d56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FgdEn3pxzatR76xWue3BiaZDFY29nwnP1WYKuHV6v9dtZWAvUPaPybx51dehTSyGs8jtLpdpIcMHytb36v8rDenPw1x50DQdiaZQgiczfmL8I24%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

最美网页这题不设限：Create the most beautiful and stunning single HTML file you can possibly imagine. 它交出一套宇宙主题，珠光球体、金色光环、满屏粒子，第一眼华丽。但光太满，细节被吞掉；跑了几次，都是类似的宇宙、粒子、珠光加精致的英文排版。放开让它自由发挥，审美反而有一套固定模板。

我还拿几段“狗熊哆嗦毛”的翻跳视频，让 Carbon 拆解动作、解释难点，再比较不同版本。然后让它把结果做成 HTML，并与原视频合成跟练视频。

```
Prompt：附件是几段"狗熊哆嗦毛"舞蹈的翻跳视频。请完成：把这个舞拆解成一份新手也能照着学的分步教程：每一步写清楚手、脚、腰各自怎么动，节拍怎么对，附上在第一段视频里对应的时间点。指出这个舞最难做到位的两个动作，说明难在哪里。对比几段视频，评一评谁跳得最标准、谁最有个人风格，分别给出理由和对应的时间点
```

动作理解和解释的还不错，但跟练动作和视频有一些错位，没法同步跟练，但它抓住了“抖”的精髓。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b21d6b31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FgdEn3pxzatSxhrRjdSniaA73l0jpiamyDJFesqcOpEqJgEhG5KHLtgMQQe58cQJZKJTXJEDvIWh8MaybTMNWia85PuTOnV7U2iaxhr2cpibtBUk8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

1

**彩蛋：15 秒艺术史，它“作弊”了**

最后是流传很广的做一条 15 秒艺术史的任务。

```
Prompt：Create a 15-second high-speed art history speedrun animation. Show a person sitting at a small table with a drink, and a cat nearby, continuously repainted in rapid succession through major art styles across 40,000 years. Each style transition is very fast. Corner text labels the year/era. Throughout the video, the cat is doing its own little subplot, and in the final 2026 frame the cat knocks over or breaks the cup. Keep it playful, fluid, and cinematic.
```

第一版用了约 28 分钟，看得我一愣，岩画、马赛克、彩色玻璃、油画一路切过去，猫从桌边溜达到桌上，最后一爪拍翻杯子。

但问题在于画面精美得不像代码画的，后来一问，确实不是，它直接调用了生图能力，生成图片再拼起来。严格的看，prompt 也没说不许，于是就做了。

第二轮补了一句“只用代码”，这就能看出它成了一个低配版。还是有待提高啊！

这些测试大部分都是一次生成（one shot），能看出没有一个完全崩掉。这是 Carbon 最稳的地方，交代的活都能干完，功能、交互基本能完成，这也是很多早期测试者说它“不再偷懒”的地方，在 Antigravity 里的体验也不错。

整体用下来，还是会唏嘘Gemini 3 到 Gemini4 的空窗期太长，以及也能明显感到Google对算力如何分配的苦恼，这就是一个有全栈业务同时也有对外要获得营收的云业务的大厂的烦恼。这一次，它全面开放，但也依然设置了门槛，付费更贵的Ultra先可以用，也说明了很多Google目前面对的挑战。

但总的感受，这是一个让人想要用的可以依赖的模型，对此刻的Google，能先回到牌桌，就是最重要的了。而且在测的过程里，有很多场景你会有用的停不下来的感觉，这对Gemini系列来说久违了，因此它也甚至有理由让你期待，接下来能不能再来一次当初Gemini2.5和Nano Banana的戏码，往上再去够一够，也再来由Google引领一下新的风骚。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9902f114&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FgdEn3pxzatR97pT4n76CedmUDgbpClkqoiat7iboBEMKDQxYibSibfyVETvgrphcv9O95oKfkiaRgzCW2uJOCibYJMC2Ix8yI280UgA2VuibVzibRnY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d69138d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatT7tUPtTEzRP8ywicKtv1Xp0PMtbB3rurzCUOic4Zf6nnPpevgsicHibMDIkmsUDEdC5Vfibibnkfvwe0aA7XR2WqldNnEn9b3Ud0Kt4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635261&idx=1&sn=86412514b899a7ce6ba07629f8ddaac1)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c055403&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQibNUAosEGKmDSxGq0WEExCUlg3AOIIavibJaJNQOWjtG6r1on2Y3nzldbicJJWZDfriaWg65u2hT80nJkfGnwU0rH8TbpsDTic7hs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635198&idx=1&sn=85fef7166556f11f006725dd8edc78a3&scene=21#wechat_redirect)[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0fcabc76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatS7kWpUAotslxzniaAsxuPRckfL9leNjfzrqB2yQUjwxsibzAVHPosmFno5bLlCe7Y8GGgb8iatLkGe8Ns6r80mIMHHM2gqZF4Bia4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635158&idx=1&sn=b592e2b9ea19991f80c32ec809cb6e61&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=11b79dae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQLQp6t5VvgZtOwmbG3SeWrx0CJy5DHZSicKDFsHLiapaVwjcrLbxVEWuTrtHzdHRzT7UbT42YK4EITO1rd0UmKvndes1Yv1rxoM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635123&idx=1&sn=164345c481d72ea588d8701934489a27&scene=21#wechat_redirect)

点个**“爱心”**，再走吧**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c5986754&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247635261%26idx%3D1%26sn%3D86412514b899a7ce6ba07629f8ddaac1)
