---
title: "龙王归位，Gemini 4 Argon正式炸场上线"
source: "夕小瑶科技说"
category: "人工智能"
score: 85
published: "2026-10-14T00:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIwNzc2NTk0NQ==&mid=2247622414&idx=1&sn=d2e5ece668ecb2236a5e86103e0ccc0f"
tags: ["Gemini 4", "SVG临摹", "实测"]
---

# 龙王归位，Gemini 4 Argon正式炸场上线

夕小瑶总结Gemini 4 Argon上线信息及开发者在SVG临摹、体素建模等方向的实测。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIwNzc2NTk0NQ==&mid=2247622414&idx=1&sn=d2e5ece668ecb2236a5e86103e0ccc0f)

## 内容

原创 丸美小沐 2026-10-14 00:20 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc201611&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHMnmwTEq0EbwEqbCNXP3KEjLib6JWHn4aiaAXVLlRBONIo6Sl6JiaKJnRswqNOtPbHXRTYXiaicTQYkQ3Os101LaVAH5QFrzbCldic8U%2F0%3Fwx_fmt%3Djpeg)

刚刚，Gemini 4 Argon正式上线，目前已在AI Studio、Vertex可用。

从9月30日官宣以来，社区几乎天天在数着日子催更。

大家被各路预热吊足了胃口，终于等来了正主——**Gemini 4 Argon**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aab124b9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHPkBgIX7S8NxrULIfwgG2mMntoAo5S1jFLHPia8OwpA4PDsiaZg2DeiatGft54Jl7iaUqnZWSU5yJZZ6hbO7c5SpJKqg4ibFHdszs50%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

官方还没完全走完过场，各大技术论坛便已被各路实测刷屏，“Google 终于支棱起来了”的欢呼声四起。

先给大家回味下当时的跑分：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8f890a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHOzNBNoVbLIzVYPN2ldOWH5xbsb9EC8HK2pmIwtH3EoQiap9Y6odKSok0vJxeyaS7BFXpiasnBicKQ8KD4ibia8edOU36JPoT53anics%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

名列前茅，对标6 Astra、Fable5.1，直接杀回第一梯队啊！

但毕竟 Benchmark 不是产品，我们不妨抛开官方滤镜，看看全球开发者在拿到权限后的这几天，到底用Gemini 4搓出了什么神仙东西。

## ◈初音 SVG 临摹：1500 个矢量元素逐步叠加

先看第一个案例。

社区用户 Chiao 发起了一项高难度测试：**用纯 SVG 矢量代码临摹初音未来参考图**。他给出了参考原图、两版 Gemini 4 的结果，以及 Opus 5.5 的对照：

他给出了参考图、两版 Gemini 4 的结果，以及 Opus 5.5 的对照。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fdbe3d71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHMorrickiaPVzjCWR4M5DHUiarEVBDRIJMKyKmQgTWS1g65ufCRN2fskffGGjJSLG8P0PzVeiaKKjl7T4TQkWOyia1zQibtk85CeBw4Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对比三张图，Gemini 版本的轮廓拿捏明显更贴合参考图，衣服上的光影渐变和发丝笔触层次也明显更细腻：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecfadde1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F0hd8MxUumHOAAOALElJDG9UGOyB3N9jOyIsaPd2Yz8UXsqjk5ZupYZFju29xQ0e9Z8FjnPZf139YiaicKfsVib5fgZj32YcFiaAGgug3ruUZB3A%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

打开部署页的绘制过程可以看到，多达 1500 多个独立矢量元素的层层追加，线条、明暗与质感都是在动态中精确构建出来的。

## ◈太和云阙：院落、殿阁和塔楼，昼夜切换不穿帮

第二个案例。

Chiao展示的另一组作品。任务是用体素构建中国古典建筑群。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b587e59&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHMdm60YicHkA8KtnWkaL5iaacGZ1Tg3mxSf3Eb6CqjaZEgicP7mQyf4nsqviaP0NsScnHtia1Xxvy2TicrwBcriaHxiavJicgkibvZCibWOwc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

院落、殿阁、塔楼形成了完整的空间场景。镜头可以环绕，能切换日景和夜景。

点击切换到夜景后，屋檐挑灯与楼阁内景同步泛起暖光，月色冷光漫反射自然铺开。在持续的运镜旋转中，整个建筑群各组件间的透视遮挡与空间拓扑关系始终稳健。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03b9efc9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F0hd8MxUumHNsaKkBgTsu2qC1rMJ2icIEVTXrHJOOf45gd1zvmYwDcDEb0NK6x7bqGPGR5yTV2384NxYslOeicBTH9xXIjrjViazMmliaYBJ77Bk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

同一建筑群在不同视角和光照下，空间关系是稳定的。

## ◈琉璃机械孔雀 vs 徕卡相机：细节提升一眼就能看出来

第三个案例。第一组是琉璃机械孔雀。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3719acd6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHM5BjhkgWUWac0ib8ARuiaoJkiaJIZVYvDdxpl9JicnoApuRQFjPUehvF4YicOVrURwrfekAuibXRp1uKz174hU8AKCrdTCD5fia4Erf8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

左侧是 3.8 Flash，右侧是 Argon。右侧孔雀的身体结构、羽片穿插层次与晶莹剔透的高光配色，层次丰富度明显上了几个台阶。

第二组是纯 CSS 绘制徕卡 M 系列相机正面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8f14eca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHOEE82V7rPDyR2CPWNnwrM1go9YbQLf3icma9Y2IneHgn0jVjK9cCvHJnVC7F62pqbC4ILpLal875MTicWd54pPTEXOYfJvDzlYI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

完全不依赖外部图片素材，纯靠 CSS 样式属性进行拟物绘制。右侧 Argon 搓出的镜头光圈刻度、取景窗通透度以及机身蒙皮的细腻质感，细节提升一眼可见。

## ◈三屏天气 App：信息层级、曲线和组件统一性

第四个案例。

任务是用 HTML 呈现首页、15 天预报、空气质量三屏。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7dcc4cd1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHNnc6vqps1v3YjcHX3PrlP0ianOD9EXLOKXGhUZGGiaXQxXeFrDFiafwXGIBDUFFvgzDxvIank9r9ZmEAR94O8y0VR5hp3gwzxLO8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

三个屏幕的信息层级清晰，曲线和组件风格统一。

作为前端界面任务来说，信息层级、组件统一性、交互完成度都到位了。

## ◈Lyra 的三组交互演示：玻璃球、巫师棋、海洋小行星

除了单点场景搭建，Lyra 还公开了一组重度侧重交互逻辑的 3D 作品集。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52c95619&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHP5rx0AZMnpuNnIriczG4ic6Obrrw8DcZ3aGa6AjCqGMxlAoibkJ0uIs4czdxuMztzKSmyxHDY6Fd9xjhvaNPEFk94ng8yy9eRvdA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Pocket World：玻璃球里的微缩世界**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9ad122c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHPO1cYClqL058ibUhhHBHkNNlh3LErc70jQ7v2uSictb8ibdn4JEbTyUsOcWv3EHToGeAahbFEUEPIP7CiczoYVLCdBdeQ140uB6lE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

页面呈现出一个双层半透明材质的玻璃生态箱，内部包裹着精细的海岸悬崖、悬空村落与守望灯塔。

微缩景深的渲染质感很不错。

**Wizard Chess：教堂里的 3D 巫师棋**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=423d58ca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHNuDVVjGEdrPib0zscWugUsRXZS7dFJ8tRZ5aPZ37sz5jwYjOdKLNoFWclwvWjG9z9S6N99LS0EdaS1nTWCbia63lcCsibT1zCZkk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

把场景搬进哥特式大教堂大厅。石质穹顶与地砖反射下，立着一套具备立体浮雕质感的巫师棋子。

**Island Builder：球面海水、沙滩和树木**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=299c0a99&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHPTl4APXDylsgiboqaZ31KGXEWRW82gcpkUajeLHMPkQ5nM82hNoRWFwUWWqRDTA8IeFUUucU0Mm5CKCJRF4ibZYuQwGMVx4jDnk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这是一个微缩球形星球的沙盒建造器。球面上波光粼粼的动态海水、白沙滩与椰子树实时渲染，下方则提供了沙土、海水、植被与岩石等实时喷涂笔刷。

整体交互设计相当工整。

据 Lyra 透露，这批早期演示使用的是 barium-b 检查点，而后续的 carbon-c 版本在复杂代码和交互逻辑上还将有进一步强化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=01e1f6c0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHO9o0ZeOa0stLjRDoTYt6VfhleXwg868ryLDX8cdiatLu3Sp95003FmQA5fQfH5t7M9G9RnD80YQMibgSIfzSuic02q7U3fy4d1M8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ◈铁路镇：列车沿轨道跑，昼夜切换灯光跟着变

最后一个视觉案例。

Chiao的同批作品。我打开了演示页，看到列车运行，并点击了昼夜切换。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=76ccb019&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHOdeJJX4Mf2y8Jgwc9yCwwWXPYLp4qibZiaIr6ffWV45AOfH5Uia4V4CXCO41fKcaQcvNpibaGTvl7G39s15mPCqgoqLb7s6JlNH0w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

场景内集成了石桥、河流、车站与紧凑街区。

最核心的是动态事件逻辑：一列迷你列车沿着预设铁轨平稳行驶；切换夜景后，街道探照灯与列车车头灯随之点亮，投射出动态光锥。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bc2cca93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F0hd8MxUumHNyPjZZHceuq02KTib8Cnv45IoxaodR6duGkLvfgQ3bC2s57x88icgQmYcpwB0zTtmHGQpBvkZKY2Qib46WalP4bdWIhCdNZspSg0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

小火车是真的在闭合铁轨上动态巡线狂奔，环境光照和投射光晕也能一键实时联动。前端事件驱动与物理运行都不错。

视觉案例看完了，接下来看跑分数据。

Artificial Analysis 的模型页显示，Argon High 的 Intelligence Index 为 53。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c63ed290&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHMibic6QPKb3TwAv2HGhW4k6WicmfVlVAAW1wMEj8eicItsYbibKbyGicjDO9iaTmjWktCrPRjX6icJTwAQyZbT1gsu6nmicXjuHhzNeib8Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Intelligence Index 是 AA 跑的一套综合智能评测，分数越高越聪明。单项任务平均成本标为 1.99 美元。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c7ac956&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHM09pWFqnliaonfpUl30uavpB8Sicj15EBTdBePNGrpqDvBZyW9DaoX0SicxSdq7n1hWERtGic1PmaoBPEnicS1XAZjyuiche4zAFfcs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Andon Labs Blueprint-Bench 2（空间与蓝图推理）**：仅凭多张室内实景照片推导重建 2D 户型平面的空间智能评测中，**Gemini 4 Argon 斩获了 0.544 的高分**，在前沿模型中高居首位，紧咬人类受测基准（0.586）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13a8d9ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHOCFnlqticF7HcznFkdIKjcRmaqllicEty7tHdEBibuUKNtqtG80uX0OruEQuAYEE0oMPqyrlNtHWbGRtFmicicOSbfzyvRU0ia23UWg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在全能前沿基准对比中，Argon 在代码、数学、视觉推理与 Agent 工具调用等多维度，与当前顶尖梯队的 Opus 5.5 以及 GPT 系列并驾齐驱，交出了一张漂亮的答卷。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=22a4e6d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHMMHedezciaXWdSEPz6oHzD1IftnA7HnG1GkqcCh4FKiatmPicdqicbic03SqkIjLLWLexgiaia8vQ020uHcBpeNliamXiaMib4j5VByTX8Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

总结下来：跑分屠榜、代码炸场、价格甚至只要：输入2美元/输出10美元。

一切都很完美，堪称教科书级别的“龙王归位”。

现在摆在 Google 面前唯一的悬念只剩一个了：**到底什么时候才能把让大家在网页用上货真价实的模型啊。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fed4e51b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHPMa4xdqKUb3qdOicHE4r6kicibEaO42OYbBibYU4JL0ztQqluanVnccalY4kb5UYq3ZiaRQE0ZSvS6hlzOcWFaFarhq8SZVpI9KGA0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

毕竟在 AI 圈，“鸽王”和“龙王”，往往只有一念之差。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9545437e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5fknb41ib9qEyDKnkjcT4bd38ljNdEGscMzUYibunoJ8KWC3aUv6EUpdes1rbU2Kp7TQXqFwMicLuciaz9q7tiaI3UQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=10b29297&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIwNzc2NTk0NQ%3D%3D%26mid%3D2247622414%26idx%3D1%26sn%3Dd2e5ece668ecb2236a5e86103e0ccc0f)
