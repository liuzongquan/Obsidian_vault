---
title: "9 个神级 GitHub 项目助你蹭上抖音、小红书 Vibe 知识大赏热点。"
source: "逛逛GitHub"
category: "技术工程"
score: 68
published: "2026-11-04T10:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538274&idx=1&sn=0b2d8c70537e8a4a1c0c7012140e676c"
tags: ["Agent短片", "开源项目", "动态设计风格"]
---

# 9 个神级 GitHub 项目助你蹭上抖音、小红书 Vibe 知识大赏热点。

逛逛GitHub盘点9个可配合Agent生成短片与动态设计的开源项目，含多种艺术风格模板。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538274&idx=1&sn=0b2d8c70537e8a4a1c0c7012140e676c)

## 内容

原创 逛逛 2026-11-04 10:02 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=93c56481&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU2bdILcxAP5w1h4lAVEvuicicEicdN2JqedYQ8Jj3nQlaBcdHMV17kek8CbibZR1qxoxMuRSHPYzicJcQp1qODOTLRCqica01oYSk9ia0%2F0%3Fwx_fmt%3Djpeg)

**01

**让 Agent 按主题做短片****

这个接近 1 万 Star 的开源项目在 X 上火得一塌糊涂。

这个开源项目有 66 种影片风格，每种都附着制作说明和代码样片。

白板科普、像素故事、水墨短片、剪辑与纪实等等都有。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=39be94d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2iaNGbdQUGDXQtLM5KS6HQ3nlMJicmmKCbNMVIxos37YercAYvHMnVfwl82BibGpGia9icasMARkvpbk73Khp3b4cyw12HaeYlZqRQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不多说了，直接看几个效果你就能看出来了。

但是呢，这个开源项目一定要配合 Claude Opus 5.5 用啊。

原理就是 Agent 把画面写成能按时间绘制的网页，再逐帧导出，配上声音和字幕。

某个镜头不满意，可以修改相应代码，相对来说比较可控一些。

而且现成画风也能继续调整，保存成以后可复用的版本。

```
开源地址：https://github.com/lemomo-ai/lemo-opuscar
```

**02

**花叔开源的 Skill****

花叔开源的 huashu-art-motion，能做艺术动画，也能根据口播生成一个讲解视频。

它整理了数十种艺术风格，包括白板、Vox、3Blue1Brown 等解说方式。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=64080c7d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1FJoOkL3sOPZ2odBJ8YicKLGqsZteicPvcODtvuNGlxQ2q9qy9ng2yhcrgIuXCjUkACW3teLB5LGPwq9tOOqJVTJeQ2TnB5jMDg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

比如下面这个 100 秒的短片。

《Clawd 博物馆奇妙夜》就是基于这个开源项目搞出来的。

Claude 的像素角色夜游博物馆，进入不同名画。画风随场景不断变化，就是同一个角色把整段故事串了起来。

所以，你可以让生图模型生成角色，然后让代码进行合成和动画的编排。

先让 AI 把大纲和分镜大概的思路画出来，你确认后再正式开搞。

```
开源地址：https://github.com/alchaincyf/huashu-art-motion
```

**03

**15 种动态设计风格****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99d258fc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU1c6lfCHPf8R3JETzc1icAHX6N8icFRWs7KicwuRiaLFicTfickFor0RDBGgdAw0aQt2Nzjqy1O3NpF6CNYoueAcsPlHX1LSUVsxibEdU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

mg-styles-15 这个开源项目公开了 15 种动态设计风格。

每种都有一支 10 秒样片。现在已经 2500 多的 Star 了。

这个项目包括完整提示词、画面源码和声音制作文件，看这些就能研究喜欢的效果怎样做出来的。

选中一个风格，把对应提示词交给 Agent ，就能开搞。

里面附带的渲染和声音工具能继续复用的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=407e1624&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FM2ibDBMdECU3XoUS7sBibbP6J6GlTzYhDe7NagtCTZI4iaWbD0jU1YfJuD3PY1MiboggAic5W3UrQ3Ql3wJKKJu4XT6zb5Z4HQwzXGicMLUULiaaS0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

```
开源地址：https://github.com/Vincentwei1021/mg-styles-15
```

**04

**制作产品宣传片****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f37174e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0icm1zP5l2vwal80bBR1s20mxg1DCOW1xBvOibQbC9fnibkDeauib30BIP7NlxqL9I2sKUrtgMSzrFbGuhibpibYLCESgyeMicNDMObQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538274&idx=1&sn=0b2d8c70537e8a4a1c0c7012140e676c)

把你的产品网址或页面交给 Claude Code、Codex 。

video-shotcraft 这个开源项目就能采集真实界面、安排镜头、制作动画。

再加上音乐卡点和音效。

它适合软件发布、功能展示和 AI 工具介绍这种场景。

里面有上百张镜头配方卡，界面特写、动态文字、图表都有这种样式组件啥的。

而且里面也有一些模板，你可以把替换成自己的截图、文案啥的，就可以看一看效果。

交付时除了成片，还有后续能继续修改的工程。

```
开源地址：https://github.com/Vincentwei1021/video-shotcraft
```

**05

**用 Coding 绘制插画****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84a7243e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1mlRKOeNsrzibBK4Kd31C3RUAXUaIl5oQzaoztXkhB7ntMGSbaic1ibQn4hsHMP3YFKCiansicHuib4icdzOV1QdyAONkKRnxQ7UicvRc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个 1200 人点赞的开源项目是用代码绘制插画和动画的。

可以选择铅笔、水彩、粉笔、蓝图等 32 种风格。

线条和颜色按绘制顺序出现，从视频上你能看到一张图逐渐完成。

比如下面这个猫头鹰。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3dafcdcb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FM2ibDBMdECU1Dnf0wibCfvSG7ymczz8dLext26Hwanoo2bem5uQfW7WhqoGrdy4Y32yeicr0z9NicoxM3hrJSd8k3sbfzBAVfn6uUkiagMuMrWh8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

它也能做机器结构、关系图，而且是支持同一个角色跨镜头一致的。

除了视频，还能输出插画、动图和交互网页。

```
开源地址：https://github.com/alexgreensh/anidoodle
```

**06

**任意风格的程序化动动画****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=593ee0c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU3tI1m7z78icGMJXicMYNAtYBHkKaeaB21XO3icpFia40hCFmOwXTsRaCGln6IarBRjwUpb0pjoPdkV21mBibmjVKXuBu71HRVHL3ib4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个叫 animate 的开源项目，能搞知识解释、历史回顾和小故事。

内置剪纸、素描、数学动画、像素等 7 种风格。

如果你上传了图片，也能根据这个图片的风格设计新的画风。

这个流程会让你先看一看这个故事，风格帧和完整分镜，你确认之后才制作动画。所以它上来不会直接去输出，得先通过澄清的方式让你去确认一下。

可以逐帧导出 MP4。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=127a46ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3lRj4ZTT1ePcXvTvic67jqq9zWUnphfbJ70cvGGwVIPN31HSUiahC0Hvve7yibF40mO8Xygib02uFYib7c5YWeDtI6vLSEQ7h9nD2M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538274&idx=1&sn=0b2d8c70537e8a4a1c0c7012140e676c)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538274&idx=1&sn=0b2d8c70537e8a4a1c0c7012140e676c)

```
地址：https://github.com/cth9191/animate
```

**07

**手绘视频生成****

这个开源项目的 Star 数量也不是很高，大概 1000。

如果你已经有一个文章、故事或者一个主题了，可以用一下这个 skill：sweety-handdraw-video。

它可以指导 Agent 写口播、设计分镜、生成插画，最后做成有旁白的手绘视频。

看这个视频就是具体的一个效果：《那条死于愤怒的蛇》

画笔跟着叙事画出角色和场景，旁白与字幕能一起推进，能看到手绘画面怎样配合完整讲述。

插画需要生图能力或自己准备素材。

Agent 会 Coding 把确定好的画面逐步画出来，然后合成声音。

使用前还要准备好配音环境。

科普稿、人物故事和方法讲解都可以尝试改编。文章较长时，先选其中一个知识点做短片，更容易判断表达是否合适。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a0893fe0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU1hhSsU2sCZpoJzicTH91Xx2glN0pb5523OdiaibHUZy54KkJjGD8iaO6VeRfc1icGNOoWujlbdro6TsEphurt4nibHPw5v09ibrWPelQ%2F640%3Fwx_fmt%3Dwebp%26animated%3D1%26from%3Dappmsg)

```
开源地址：https://github.com/threerocks/sweety-handdraw-video
```

**08

**把文字和现有素材编排成视频****

Bang Motion 这个开源项目可以做做知识解说、动态文字、开场和产品演示。

Star 不是很多，算是比较小众，一共 700 多 Star。

这个开源项目会把镜头、图形和文字组合成能播放的网页，还能导出为视频。支持横竖屏解说

如果你已经有一些图片或者视频素材了，也可以搞进去。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ae2c9f69&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU25S0Y8AOSmiaFHbBv8ccImDxGRSnibsA8V1GicBaMsPBsskpoGjoaH0W5VzPqMPMglXTncZ2psy5ljOkEfcf0Yt5NVUtW1fRmOa8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

画面之间的一些连续的关系，他处理的比较好。

镜头跟着对象移动，前一幕的元素延续到下一幕，文字在该强调的时候出现。

```
开源地址：https://github.com/bangtutorial/bang-motion
```

**09

**手绘卡通故事****

这个 2100 星星的开源项目， 适合制作以角色表演为主的卡通短片。

这个 skill 包含了角色、绘画代码，还有一些制作指南。

他能够指导 Agent 先做分镜，再逐个镜头写动画、检查画面，最后渲染成片。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aef5589d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU0vbjVUyP4BoZReyeKGY4XpQ5h1KpiaiaxSpV92dQJtdSdQ4cq5rlXMYNNfPbsj4UqUAUJMKiamZMXHO9fAZlww6jqJRYIXzyy4WY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

附带的 Clawd 角色有 31 种表情，也有转身、移动和姿势等制作方法。

下面这张表情图，同一个角色怎样表达不同情绪。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=375a4941&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU2OO9a839Mmr3xTb6EgYzzgAKZBZ1Oktt7Dbhiczk38yhnmD1FX22NKdwjxHgialfI2YRelcL22dXPytOazJkvtzcibbbX9keQBs4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个开源项目需要本地的 Node、Chrome 和 FFmpeg。

水彩渲染在集成显卡上可能较慢。

```
开源地址：https://github.com/JohnHeibel/ClaudeAnimationBase
```

**10

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e32603df&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247538274%26idx%3D1%26sn%3D0b2d8c70537e8a4a1c0c7012140e676c)
