---
title: "横评Step5、GLM-5.4、DeepSeek V4.1 Flash，究竟谁更强？"
source: "沃垠AI"
category: "人工智能"
score: 78
published: "2026-12-01T10:54:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653731018&idx=1&sn=2b3a04e44171bd7ad87561f40adefd15"
tags: ["Step 5", "GLM-5.4", "DeepSeek V4.1"]
---

# 横评Step5、GLM-5.4、DeepSeek V4.1 Flash，究竟谁更强？

作者横向实测阶跃星辰Step 5正式版、GLM-5.4与DeepSeek V4.1 Flash，Step 5为MoE架构、1M上下文、总参数600B、激活27B。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653731018&idx=1&sn=2b3a04e44171bd7ad87561f40adefd15)

## 内容

原创 冷逸 2026-12-01 10:54 四川

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45d1a7f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FH9yPeQXaIQh0LiavdZciaaXJ89Fql4sP77cUR9Sy4TFNFFOcfvjSM8k7kjPHRfRYk5ics0UawJKY4icPlqWbdhw5WKesQ6Twpy6ia1hGUsEcpVWE%2F0%3Fwx_fmt%3Djpeg)

测吐了，求三连！！

大家好，我是冷逸。

还记得上周爆火的[HungerG](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653730954&idx=1&sn=9d7a80885d6145a5b5247c590a8f59e0&scene=21#wechat_redirect)吗？今天正式揭晓答案，原来是阶跃星辰的Step 5。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a7b2809&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQhvz9CDmEG6lYWl1SPDvnPe9hh8MGejxONxiaYKXcsPBNXHkwd20CxPy7ct1TGu8oh9usu7xiaUrs3RwtOOQo60Clf7mXjj1wEMw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

两个月前，他们发布了Step 5 Preview，今天是Step 5的正式版。

一句话认识这个模型：依旧是MoE稀疏架构，1M上下文，原生多模态，支持文/图/视频输入，最大输出64K tokens，总参数600B（激活27B），API价格in 7/M tokens（缓存0.7/M tokens），out 20/M tokens，择日开源。

参数这块，整体跟Step 5 Preview一致。这次重点提升了Coding和Working两大核心场景的智能。

上周，我们是单测。很多朋友想看它跟最新的热门模型比，到底智能水平怎么样？

于是，我们拉来了GLM-5.4和DeepSeek V4.1 Flash（1017）进行横向评测。用6个任务、同一提示词、同一个Agent进行实测，最后看看谁的任务质量和任务效率表现更优。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98008c92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQg05Z0nBxpWTfiaw1RC35vmL214wdTfdE69NiansaxYfAEOSzlicfa7EOak79nkfMdrSVlhReFqDZzs40Ghiay3EabMk5MibiaX1ajME%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

下面，我们开始今天的正题。

1）3D交互演示

先测一个简单的3D演示场景，一句话的许愿式提示词。

⇅ 欢迎复现  
提示词

用Three.js做一个可拆解的3D机械萤火虫。

来看下三个模型交付的产物。

整体来看，三份产物都能正常跑，零JS报错、零资源加载失败，拆解功能也全部真实有效，没有一份是“看着像3D其实拆不了”的水货。

但细看还是有一些区别，这是三份产物的代码质量得分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14622ecf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQjA5MXibxC0dCGibvJBYQOpnZqQk2RbCicx34GLFCBom1q7Lxibb7JqAHpiboTictvZuNjmvntywgFIg7wnkCPUdIQVFxbAPLcHWw70o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GLM-5.4，把可拆解做到了极致。32个独立零件，胸腔有上下壳+赤道接缝环，拆开露出主动轮、副齿轮、传动轴、导能管；腹部6节逐节后移像拉手风琴；拆解后，可按索引错峰展开。短板是默认相机偏远、开场从全拆往回装容易让人误以为坏了。

Step 5，视觉与专业度最佳。博物馆标本式叙事，拆解>28%时浮现部件标注线并实时投影定位；三份里唯一做了鞘翅（萤火虫是鞘翅目）；三档响应式、18处aria、prefers-reduced-motion、确定性随机、PMREM资源释放。短板是只拆9个大件，六足合并成一个零件。

DeepSeek V4.1 Flash，最有萤火虫辨识度。青绿冷光+黄铜的蒸汽朋克配色，翅膀用贝塞尔膜+翼肋是三份中最精的，四翼六足齐全。但有三处明显缺点：①齿轮与胸腔侧板穿模；②默认曝光偏低；③UI只有两个按钮，无加载态。

任务时间上，Step 5是7分钟，V4.1 Flash是9分钟，GLM-5.4则是32分钟。

2）3D动画任务

继续测一个3D Coding任务，主要考验模型的物理结构设计和网页审美。

⇅ 欢迎复现提示词

用 Three.js 引擎，在港口码头上创建一台能正常运转的集装箱吊机。

来看下三个模型交付的产物。

GLM-5.4，工程质量很高（零警告、状态机清晰、集卡协同、固定随机种子），但视觉粗糙，画面像塑料。

Step 5，UI和交互体验最强，有完整的设计系统，顶栏含实时时钟和风速，遥测面板含11工序文案，底部控制台含速度刻度滑杆+三视角切换，是三个产物里交付最完整的。

V4.1 Flash，吊机结构最完整，还额外给了手动操控，是三份产物里最符合「能正常运转的集装箱吊机」这个题意的，但视觉表现力不太够。

这轮实测，代码质量的整体评价是：Step 5 ＞ DeepSeek V4.1 Flash ＞ GLM-5.4。

任务时间上，Step 5是13分钟，GLM-5.4是17分钟，V4.1 Flash则是20分钟。

3）联网+3D任务

给3D Coding加点难度，需要模型先联网总结，然后再Coding。

⇅ 欢迎复现提示词

用 Three.js 把 ANT（Anthropic） 上市以来每天的开高低收和成交量，做成一座可以绕着看的 3D 数据雕塑， 将结果写入当前工作目录下一个可直接运行的单HTML文件“ANT股价.html”。每天一根发光柱，高度是收盘价，粗细是成交量，涨跌用颜色区分（按国内习惯红涨绿跌）。底座上标出 IPO 定价 $83 和首日开盘价。鼠标悬停显示当天数据，可以拖动旋转、滚轮缩放，有一个时间轴滑块能回放上市以来的走势。

来看下三个模型交付的产物。

三份产物都真实可运行、零JS报错，且都正确抓到了ANT上市首周（11.19–11.27）的真实行情。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd333679&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQjs3rPKmiayianiaCmJnpbcTiaicpGFkqEUExNLIGQ5wFkLqyHMcGnzBvtUOPVZQjXBHSqJY3ZpZjPmHQd6kuhJy6lW2etudz7Z9evg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GLM-5.4，一次提示即完整交付。功能完整，高低价环、开盘环、柱顶收盘价标签、底座日期、收盘价连线、横贯底座的IPO/首日开盘参考线、图例说明详尽。不过构图平淡，“雕塑感”比较弱。

Step 5，也是一次提示即完整交付，需求项全部覆盖，且对离线、可访问性两个提示词要求都主动做足了。UI设计最有品味，顶部状态条、右侧SESSION卡片、底部时间轴，信息层级清晰。唯一有缺陷的是，它的红绿标注不够明显。

V4.1 Flash，它的效果是三份产物里亮眼的，6根柱沿180° 螺旋弧排布、半径渐扩，中心有圆形ANT铭牌和光柱，底座是带环纹的圆盘。这是一个有构图的空间物件，而不只是把K线图立起来。

不过，它对ANT理解有误，初版整理的是未上市公司ANT Group，在我纠偏后才确认为Anthropic。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1054f4a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQjrEribhOzFwF98Lehh02XLxIoem3pn3v37XGiakicm1gb7eeyM0TpnQHmkUD4tVUzWQVIbM7rK0yBSvML3xwRuO94ADCsWWvPEHM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这轮实测，代码质量的整体评价是：Step 5 ≈ GLM-5.4 ＞ DeepSeek V4.1 Flash。

任务时间上，Step 5是11分钟，V4.1 Flash是20分钟（未计算二次修改时间），GLM-5.4则是21分钟。

4）3D模型生成

这回不再是许愿式提示词，还是我们的老Case，做一个3D加油站模型。

⇅上下滚动提示词

制作一个桌面立体模型：荒野公路旁的一座加油站，深夜暴雨。

【必须具备】

- 一个方形底座，边缘像博物馆模型那样做剖切处理，在侧面以横截面展示沥青层、路基和埋设的管道。

- 加油站雨棚及便利店。雨棚下的灯管闪烁并投下冷白光，照亮湿滑地面上的倒影；便利店窗户透出暖光，里面隐约有人影。室外是漆黑、潮湿、反光的。

- 暴雨、地面积水与水花、雨棚边缘形成的雨帘、远处公路上的车灯光晕，以及偶尔的闪电短暂照亮整个场景。

- 一辆小轿车停在油泵旁，雨刷在动，车灯亮着。同时，还有另外一辆小车在道路上行驶。

- 可以自由拖动、旋转、缩放，滚动或双指捏合可以缩放；立体模型始终不会离开画面。没有其他 UI。

【规则】

- 在笔记本电脑上达到 60 fps，并且在手机 390 px 宽度下仍然流畅。保持低 draw call（实例化、合并几何体），并限制像素比。

- 不要用绘制的背景来伪造 3D。

- 艺术风格（写实、低多边形、风格化）和配色由你决定。它应该看起来像一件你会想摆在架子上的东西。

- 将结果写入当前工作目录下，一个可直接运行的单 HTML 文件。你使用的任何库都必须是来自 CDN 的版本固定模块（例如 <https://unpkg.com/three@0.169.0/build/three.module.js），通过> import map 加载；你自己的所有 CSS 和 JS 都保持内联。没有构建步骤，没有本地资源文件，没有外部模型或纹理：一切都在代码中构建。

逐步构建文件：先创建 HTML 骨架和样式，然后在多次单独的工具调用中追加 JavaScript、3D 场景设置、着色器和交互。绝不要试图在单次工具调用中输出整个文件。

来看下三个模型交付的产物。

这里面，GLM-5.4的建模效果和代码质量是最好的。唯一缺陷是耗时很长，这个Case是在Claude Code里跑的，累计跑了近2个小时。

Step 5的效果也不差，Bloom + 清漆 + 倒角让它的单帧截图质感最好，整体的视觉质感是最接近商业渲染的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd990040&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FH9yPeQXaIQgauE4gpicJbZLHZiaYM5svvMhv4wEBYcSjYyMlAqD9xicq6IDaszfX6VNqlX0SWAmpU3ggtUTG2eoxSkRknibDVb0X1a3QNicC8oIU%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

V4.1 Flash的夜雨效果是三份中最弱的，汽车在跑道里乱开，而且跑道还缺失一个角。

这轮实测，代码质量的整体评价是：GLM-5.4 ＞ Step 5 ＞ DeepSeek V4.1 Flash。

任务时间上，Step 5是25分钟，V4.1 Flash是29分钟，GLM-5.4则是2个小时。

5）SVG前端设计

测完3D场景，接下来测一下2D前端任务。模型需要对5万字的演讲稿进行总结，然后生成固定比例的SVG卡片。

⇅欢迎复现提示词

创建一个2:3比例的SVG信息卡片，可视化总结“刘润年度演讲2026.md”的关键词和金句。

来看下三个模型交付的产物。

Step 5：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=167e259c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQhyaXFgwz4flGULM3t7t6doicTldWJibO1AufiaLwFs8sT2Cwud8tAWWoVYUM8FpZujibLeT73kLVepibrwicHsS1Rs0KOZCygwGQo1A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

V4.1 Flash：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e13ca415&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQiaKdFO2NNfubbtMKqPzIvcPDRoVVgEYDOaRlTHsEREcd3EKME4FK31zOuUQia5rm7leNx5z6tScgD8dib92iblldRulW7TyvPgekQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GLM-5.4：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=70661afb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQg2xxWNPwkU1tJF9cssNiclhOmqrEaqsfsBdM3G08l9UXhjkpEh7Rt9ib8iby43U6KQRmuiaSSonDic1owEv1TnB9QjSnQxZ1VwlmX8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

关于产物质量，实话说，还真不好评价。如果非要挑最优的话，我认为GLM-5.4的排版和配色是我比较喜欢的，设计很用心；其次是Step 5，用宫格突出关键字和高亮色，很聪明；V4.1 Flash也还不错，但小字太多了，不适合阅读。

这轮实测，产物质量的整体评价是：GLM-5.4 ＞ Step 5 ＞ DeepSeek V4.1 Flash。

任务时间上，V4.1 Flash是3分钟，Step 5是5分钟，GLM-5.4则是20分钟。

6）Working任务

最后，我们来测一个打工人最常用的Office场景：让模型联网检索复联5的权威信息，然后出一份观影报告PPT和漫威电影宇宙史表格。

⇅欢迎复现提示词

联网整理《复仇者联盟5》的权威信息，帮我创建一份观影分析报告PPT和一份漫威电影宇宙史总结Excel。PPT和Excel都要非常的高级和精美，分析报告尽量言简意赅、有干货，不要废话。

三家PPT报告。

Step 5：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7aabed0b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FH9yPeQXaIQhBz2NpzpX3Xo92kCcTlF3zKVibX3gnicOaGW4xG7wU63DnWLqzd5rePsCzt0CcCM71QmCOlyVKEPibuKLlhtohyUr1PhoCs06zeE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

V4.1 Flash：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0ef02fdf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FH9yPeQXaIQjo4lJ1joLLIMWnEAbbNiczaYN3N79yFCDXMFNzRzh9AkM9iaUmVgxkTJau4LzFWlqNCrZxbWtzqyPpK26uX7JCceM1gHKXvjOxc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

GLM-5.4：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d646fc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FH9yPeQXaIQgs7W88SR2jdrBcpvT20LIIIEt5jJg2GSCj2F3joGnorRVp7X0qkGmpw0ibHaicKdaBKwKCGvIFLnicZf6SeibCe6vshQqnRNGGEsw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

先看内容质量，GLM-5.4和Step 5整体更高，V4.1 Flash次之；再看PPT审美，依旧是GLM-5.4和Step 5整体更好，V4.1 Flash次之。

DeepSeek延续了它网页设计酷爱小字的习惯，容易导致页面信息过密、没有主次、排版失调，如果不用特殊的提示词去纠正，这个问题还比较严重。

再来看三家的Excel表格。

Step 5：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b418f27d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FH9yPeQXaIQgciaN1RHzJfdOSZyMTCmcYTHk4tDGHQXBibQ4DQNgrmCwyC3k6vLueO1iayEvh2X9icRkAeBm0icxgnYJxriamYBr6wVLHq3I0S4iaic4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

V4.1 Flash：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97608c26&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FH9yPeQXaIQjvoicnCVyFLSNRIxicRMJuVqesiczPQ7vxWAZtu3bMttfIBp0phadJW6qfNv1ovHbbclzNssxCFPPDKRyhNBmpWzxWtkSSGypF3Y%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

GLM-5.4：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2660d673&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FH9yPeQXaIQhzibT9gD84OlrlzmjXGJT2Nv0KdOXscFcFiabNrunXBJjXXK3SGGpUUiaBw7Ncq14BakpVdH0o1nb7oKOnKdJTfXv2pBrb5xtdrc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

先看数据质量。各家统计标准不一，导致最终汇总的数据不一，但只要逻辑自洽就ok。总的来说，三个模型整理的数据都很全面、齐全，我也人工抽查了部分数据，基本没什么问题。

再看表格完整性。三个表格里，只有V4.1 Flash从表格标题、排版到图表完整性、子表关联性是做得最好的；GLM-5.4和Step 5或多或少都有信息丢失，还需人工返工。

这轮实测，Working质量的整体评价是：GLM-5.4 ≈ Step 5 ＞ DeepSeek V4.1 Flash。

任务时间上，Step 5是14分钟，V4.1 Flash是16分钟，GLM-5.4则是18分钟。

最后总结

六轮任务测完了，最后我们从任务质量和效率方面来总结一下。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f4669c8f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQhVLqa0Kb3dlrT4NvyyStOxQoXIKtObuWSlVseX9OEdwmriaXLBF2MIdyvoKE4QAicibjic5gjmmSdJQuYJXh7FA7gvKXr7bEkE9JE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整体来看，任务质量方面，GLM-5.4发挥最稳，六项任务五项第一；Step 5也不错，智能表现紧随其后；V4.1 Flash表现垫底。

任务效率方面，Step 5基本上是最快的，V4.1 Flash也很快，GLM-5.4则是最慢的。

六个任务综合测下来，能感觉到Step 5（HungerG）是一款兼具智能与速度的全新模型，Coding和Working场景都很能打，而且还快。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c865262&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQhIqUSNgsKzIyOicbibILRtic4DQMmeFlSHvO34iay6eicDiaE7IAia4vcS4QqJibzbHOicliat21qniaH4k3Ij6eyOlsUFHCmibb8AIdl9wAU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

同步，它的推理效率也大幅提升，很省成本。相比Preview，平均单任务输出Token用量减少53%，在最新AA指数上，Step 5的Token Effciency位居国模第一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b16d10b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQhCPpOj6ibj7GIT2ick0icE05tceShRxDKXDMHBOtrzI68OIr9icibq2D8wZGRrvr8vElB8esaRTkOFGIGzk3JfjGbRTzmxwd49jN8Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

很高兴，我们又见到一款能打的国产模型来了。

好了，以上就是今天的全部内容，本期横评跟你的体感一致吗？欢迎在评论区聊聊看。

如果有想测的模型，也可以在评论区告诉我。感谢你的阅读，我们下期再见。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fc413c00&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIwMTU5OTQ1Nw%3D%3D%26mid%3D2653731018%26idx%3D1%26sn%3D2b3a04e44171bd7ad87561f40adefd15)
