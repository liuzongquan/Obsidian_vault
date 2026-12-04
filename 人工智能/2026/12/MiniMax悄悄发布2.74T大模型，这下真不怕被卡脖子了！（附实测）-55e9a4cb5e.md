---
title: "MiniMax悄悄发布2.74T大模型，这下真不怕被卡脖子了！（附实测）"
source: "袋鼠帝AI客栈"
category: "人工智能"
score: 80
published: "2026-12-04T15:54:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247523314&idx=1&sn=ca36a40c92b506a251d9fd76a4e03a81"
tags: ["MiniMax M4", "2.74T", "实测"]
---

# MiniMax悄悄发布2.74T大模型，这下真不怕被卡脖子了！（附实测）

KOL实测MiniMax新发布的M4模型，2.74T总参数、66B激活，并称其多项表现接近国外旗舰模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247523314&idx=1&sn=ca36a40c92b506a251d9fd76a4e03a81)

## 内容

原创 袋鼠帝 2026-12-04 15:54 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e7455c2a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPF8icWqEe2PTdn4YwSUwWE8bmHnUusbxPGt0YFK1CTwvpczJSCCWA4yMd57TX7uBO4a0pKWmrj9sVUWnia6B1bemOFrqAlvn7yj9YibDndLhQ0%2F0%3Fwx_fmt%3Djpeg)

国产AI新王诞生，我们又追上了！

兄弟们，没想到这么快我们又追上来了！！！挠头

大家好，我是最近猛猛测模型的袋鼠帝

就在昨晚MiniMax发布了他们最新模型：M4

M4参数量来到了2.74万亿（2.74T）激活66B。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3244168c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSdiaQDYNlBJ5OEz6bD31USSWscPSjlJiaibiaTyvjwasysjwicVN45hJiaDHGb7wHO2kCNQpl7ovn8JPXXXibpPkrJbMWYV4UNnwlouY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我本来以为只是一次普通的更新，没想到跑了几个Case之后，我感觉MiniMax这次新模型（M4）能直接干到国产模型的SOTA，而且我体感上，跟国外最强模型Claude Fable5.2的差距都比较小了。

卧槽？上周我[横测完国外御三家模型](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247522796&idx=1&sn=f28642cec2cff050e33261fc301e8090&scene=21#wechat_redirect)，才说国产模型跟国外模型差距又拉大了。。

然后大家纷纷都在说是因为国内缺卡，得再等等了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fab6b548&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSA0Jjpl3p1icSdNVwCWiaAuzs6jsjNWY2pFI0X9yLlYtfVXiboJkdociadicNmfnjjoBY7SfgFUrGMWmqSc60LeaT72BqCOPImLo1c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

结果没想到MiniMax这么快就跳出来打脸了！

并且，我感觉官方的跑分还是比较真实客观的：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1a31555&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSTN9PK7QgrINb3opAPwdw3maz3tZOAZBxkI0O0j1HU5icGqIOJlJBWhTEofBFUbXMd5TlXVaFVsvXr0n750HCmYR8zoGVdWDPI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

来不及解释了，我迫不及待想给你们展示一下它到底有多🐂🍺！！

下面的案例，都是在MiniMax Code上用M4一次生成～

**一、纯代码做游戏**

### 剑斩龙渊

先来看看这个模仿3A游戏的中西结合的剑斩龙渊。

这个是纯代码生成，不管是建模，还是打斗特效，都已经做的很不错了。

之前我用国外御三家最强模型都跑过类似的游戏，其中Fable5.2效果是最好的。而这次M4跑的case其实更加复杂，可玩性更高，甚至还有很多技能，包括大招，每个技能释放之后还有CD 😄。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f29286bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRPkra2BibwJicYFZzNM1dNF25Vuib0Yo62d93BgYfHI5SIHibsKkxebLXicv6TiaYQ0M4OX0pia8oZGj2AVzAJ3fRrKxCjeHMbicMCfXA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

提示词也很简单，大家可以拿去复刻一下～

```
帮我用 Three.js 写一个单文件 HTML 的 3D 动作游戏，尽量往 3A 大作的画质、光影氛围和打击感去卷！核心内容是一场热血的打 Boss 战：- 主角：一个东方仙侠风的角色，穿着飘逸的古风仙侠衣服，手里拿着一把剑。- Boss：一只长得非常帅气、非常霸气的西方巨龙，带一对大翅膀，体型要够大、压迫感拉满。- 技能和战斗：主角和巨龙的技能招式都交给你自由发挥设计，越酷炫越好！要有基础的移动、闪避、普攻、技能释放，加上血条、技能特效、受击反馈和镜头震动这些，打起来要爽、有来有回。所有 3D 模型、场景和特效都直接用 Three.js 代码生成，别用外部模型或图片链接，保证我直接保存成一个 HTML 文件，浏览器打开就能丝滑开打。
```

不过M4做的很精细，这个案例我在MiniMax Code上跑了57分钟。Fable5.2当时跑类似做了1小时10几分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc62f846&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRyvHz9ia4Pmib2vAgND7MbJYkY0PVMouUhsLUqiaTDYg4h1Tlh6ZUYtmeUWm89rz7AibxZvHUrDh7Y3icO9eS7xUHPCibqjsNEG9DUA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 2D游戏烬灯 EMBERWICK

以下是M4做的通关演示视频（小怪和boss设置了无伤，仅为了通关演示boss和机制）：

别看这个游戏是像素级别的2D游戏，但是这个游戏机制非常完善，关卡也特别多，内容是很丰富的。

几乎是可以直接上线的程度了。

然后我自己也玩了一下，但打不过哈哈（很有趣，M4的小巧思很多）：

PS：以下是我自己玩的录屏

起因我在X上看到人家用Fable5.2做了一个这样的游戏：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0033201&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTaYRK9uE6Dyos3avpQz9koYsyYQPGwGyqZABC7h8MIU9Okm5D0y53dArz6z3jmiatcngutfvZrk5gibtdiav84vcDicxaoV4V2rp0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我就直接复用了人家的提示词，看看M4有没有这种能力跑这种非常完整的游戏制作和调度。

```
Build a high quality complete pixel style metroidvania game in the browser.Platform and constraints: It should run in the browser. Graphics drawn using webgl. Gameplay engine built on top of webgl as well, no external libraries. you need to invent all the code to make and run the game great.First part: Research. It needs to be a Metroidvania, so research on how they look like and what are the gameplay mechanisms, camera movements, world design, Techniques to build it. Webgl things to understand. study the existing games for some references. Read ENGINE section below for what more to research on that.Second part: reference & Design. Use PIXELGAME.jpg in main-ref folder as the source of truth. Use available models on FAL MCP to generate more reference images as you need, or any video that you need. The first part of the process is to explore reference ideas and have a concrete plan of what to build, along with what it should look like. And the entire theme should be consistent across the game. generate more levels and different interconnected places, different lighting environemnts, enemies and gameplay constructs and beautiful parts as well. generate player design, generate player animation using video models for example to create each animation in motion, then using those frames to code that animaiton procedurally into the engine's character. same for animating other characters in game, enemies, game world objects etc. TO MAKE THE REFERENCES correctly, first design the game theme and story and characters, enemies, locations, and the whole world. build concrete ideas, generate refrences for them mulitple, select the ones which fit the theme of the world and lock them. use the locked references as input guides to generate any further ones and so on.ENGINE: As said, naive browser engine on top of webgl, lightweight and extendable. It needs to be render the game as stylized pixels like in the PIXELGAME.jpg reference. Game is supposed to not be fixed sprites but everthing rendered as pixel elements. build tools to make the process easier and flexible. for example building assets and game parts exactly the same as relevant reference image, and making them able to have physics, motion, animation, colors, lights, etc. build a high quality and performant lighting/shadow system (so the refrence image lighting looks can be rendered rasterized and not fully hard coded). same for physics, animation, and whatever is needed for such games.Building phase:fan out subagents and ultracode. split the work among subagents. use builder agents to make things, specialist critic agents to verity exactness strictly against the references across metrics like style, design, motion, performance etc.build tools to handle things, and upgrade/fix tools if they are not performing correctly perhaps.Do multiple rounds of build -> review loops. After each round, diagnose what needs to be fixed and fix that in the next round along with other things which the critics have mentioned. Revert any changes which make things bad. Maintain a global status markdown file along with other relevant logging and tracking systems. So the entire history of what changes have been done by different agents is tracked. After every compaction or long rounds, read and write to the tracking files to maintain context.Go back to research phase again, if builders are stuck with bad refrences or guides or some information is lacking to progress.
```

这个游戏，它跑了7个小时（我很少能遇到跑这么久还能稳定完成任务的模型，其他的要不就是陷入了死循环，要不就是根本跑不了多久），这次做的不是Demo，而是直接把整个游戏全做出来了。

而且它并不是一个Agent在跑，它是调动了一整个团队全力协作

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=53983121&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PR5JX1Obr2miaCHJT0RR76PLAibpVdarHX35VfhsutEXdia6icujibSH5q5Uwk2do9jpicBNuv359bgKF8sB8RGRsvoUSfHbHjicvn6A8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个任务中，主Agent作为领导调用了40多个子Agent，太牛了！能把任务分的这么细。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdb56bda&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSupLUhAlFZibahesmr4iaEOw3uzWv0Larn5l7pBUH89ddyfhiaESwZ8EhfLooDOea4w3Xj8nkGrUhAEvpyZWdhcaNH6nVomyeNMo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以上下滚动的图片

给每个Agent分的任务都是特别详细的，就和人办公是一样的，提供了相当详细的上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=631a72d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PR3zcA1COicg8c21lxJ0tUvJdoicvZyqSQVKicfJvBobJemlxZq2Kt1ia9wrtv9Oc0u6JicToHupeJfYiazAECA0ia8ofNxAsD0I24d8I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=938546ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTich1ZCVxeYQdErRMEM6KOyibN8NnUibhc8Fc51OmROaVOQcFBXibJ4Z4YM65aaBqWBbNKDYXp0lVyz2PlicpV3dnB3FkxVlpW9UZw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我全程没给任何素材，从动画资源，音频，UI全部是它搞定的，我只是一个想法的提出者。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=697f3423&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRhNaGpxxPa9HTye0AMJKspzV91tlskZNbUWeRh05zwSBomsWENdEUfyI7Rd8sgV1nbpicRee2WQv4tHibnj7DRfb0SCsQM5dLzA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它对每个部分都进行了冒烟测试

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a4a24f81&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRTxLKvhSNuFXdChjYnibqonqzvwnqvacuFXLIprvyAGkemPj1k6bZ6MVwkw6GYwL987sOyNJu8oDEqb798diaA29zLoWTSce6qM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它会充分理解提示词，并按照提示词给出精准的资产提示词保证素材的一致性

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3cdbf3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSzSB0obPjVRreEdRyWtVxstQ4OaicD0Pd4PHoT4nElmmYywLyugavtGCmkmfeP4tDEkiapqEoV7ibfxpcNicNmAI2k4LN6D1WiaheY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9ad1bf7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQgGZEQkdZxZud4mibcicib6u3GxGB7mskia1jeGe2RLax4jOBIAuwbSiaqrb1CTJxE8ibx8P74drZdB6W9K0djRJLxxibExezjicOk9xA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d0eafef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PScehXFXD8MV0PyzU78ibejFxpElBendvRhv3rcVPA1CCKZTXhCicRpySlpWCF0xYxZb8SE0laria9Tt8uElghSbwiayGTSNXjH1yA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它还设立评审委员会，当每个阶段结束就会启动评审委员会进行评审，然后返回结果看是修复还是改进

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5291d555&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRBR7CGbMo2YMRZbby5BVy1X10KDqRR9NJnZucEFmO96LupmF8Uf3icMvhKTowe5YhawaxpNX0wmzysc2c3cEWjBf9OQibj11gvw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c336020f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTCuc3mIqV99KPicqEFg91eD23s6hiaGoBUz2ebTVDiaLKMWaHuhX7p3zRgEexnDTHpQaYg7DlCusRBJO6ucr4CX9DfNcSa1y3Nqk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最后生成的，整个文件夹才有1.25MB。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aad6b5ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PS1aS9T5ibEnVSQ6j6uJRafw2cu4nKvdbcQk05jr5ia9TnmKIkuye3OGCDbJu4tPxCg0yDdc0tV9JPUKbbTN2pVoiaeZaNKLBziaFo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最后，Token消耗也来到了惊人的1.5亿（游戏生成结束时已经150M），真是慢工出细活，有时候也要学会等一等AI～。用来跑睡后任务绝对爽！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a889ad1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PS2ZvVkGQ0pUiaBQo3mt9S8e9qT3LcGvGp6kta8nj3O90NCqXAJ4v7jHBRaDAHRLzT2ZOFE53sep9GSLaPPeQF9JB3Fx8JJIjB8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**二、纯代码生成视频**

### M4模型宣传片

然后还通过刚刚做的烬灯这个游戏，做了个M4模型的宣传视频，哈哈哈。效果真不错。

### 仓颉skill宣传片

### MiniMax Code宣传视频

成果：

视频上的一些交互都是我让它自己想的，我也没说要做什么效果，结果自己做出来的审美还挺棒的。

### 视频剪辑

这个视频是M4剪辑的，也跟视频相关，所以我就放进来了。

横测御三家最强模型的时候我也对比了他们三家视频剪辑的效果。

我就直接说结论吧，我觉得Fable5.2剪辑的还是要更好一些。

然后M4和GPT-6.2 Astra、Gemini 4 Carbon的效果差不多，不过仔细看，我自己感觉M4要更好一丢丢。

**三、纯代码生成网页**

### 海底世界

我去，M4这个海底世界很逼真啊，而且这个光影绝了，各种海洋生物的建模也特别棒～

这个海底世界的HTML网页，我之前也用国外御三家最强模型跑过，说实话，各有千秋。

而M4跑出来的效果，同样非常棒。

### 复刻网站

测到这里我突然想起一个超炫酷的动效网站：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1b34148&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSb0ZKLDvwcAzzFghwz7SLUJNagDqCg8pRicEWuEib3WsZNS70pHD7ed5fO5ydo1bzkG7JicaxL0USTptFqeZOapWaQ2MWc9jpHwY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

然后我让M4复刻了一下，效果还不错，我感觉除了那种动画特效外，基本都百分百复刻了。总得来说复刻了大概70%，已经是非常大的进步了。

因为在第一季度末，我用当时的国产第一模型复刻，只能复刻出将近30%。

M4速度的话我测下来其实不算很快，感觉跟国外最强的几个模型速度差不多。

但是价格就香麻了：

国内 API 是每百万 Token 输入 5 元、输出 20 元、缓存读取 0.3 元；

海外 API 是每百万 Token 输入 0.8 美元、输出 3.1 美元、缓存读取 0.05 美元。

这个价格，说实话，相比国外的那些AI来说，简直非常实惠啊。

**「最后」**

看到这里，可能有些朋友会说是蒸馏的。不过就像下面这位朋友说的一样。

咱们不必纠结蒸馏不蒸馏了，有没有可能结果更重要。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a00ce9cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRGmvxvIZqZIGpwBzZYHjMtBOEWD2ia8WmwR3q8MCoqwGib7xibFd8xUfc8qiaoUUsVNN83jjFtrfTbN0ZRPJhOLMqRqzkpmDM5pRs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

而且，目前好像也并没有被缺卡影响到。MiniMax用了极短的时间，就又缩小了差距。

并且，M4 作为 2.74T 级别的大参数模型，据我所知已经完成了对华为、阿里芯片的推理适配与优化，可以在国产算力上高效运行。

最关键的是，M4 还是目前唯一能进行大规模 RL（强化学习）的 2.74T 级模型。一般来说模型越大，RL 的工程难度就越高，但 MiniMax 已经把这块硬骨头啃下来了。这意味着 M4 远没到天花板，随着后续继续加大 RL 投入，它在复杂推理、代码和 Agent 等任务上，还有很大的成长空间。

再加上国产芯片已具备大规模扩展的条件，MiniMax 完全可以持续拉大训练规模，让模型能力不断跃升。

所以说，哪怕美国一直在对中国进行算力限制、蒸馏限制，也挡不住中国 AI 的前进步伐，甚至貌似连让我们慢下来都做不到😄 

外部的封锁或许反而成为了中国AI的催化剂，因为我看到中国 AI 正在跑出属于自己的加速度！

我是袋鼠帝，一个致力于帮你把AI变成生产力的博主。我们下期见～

能看到这里的都是凤毛麟角的存在！

如果觉得不错，随手点个赞、在看、转发三连吧~

如果想第一时间收到推送，也可以给我个星标⭐

谢谢你耐心看完我的文章～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=28f51f02&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzE4NjU5NA%3D%3D%26mid%3D2247523314%26idx%3D1%26sn%3Dca36a40c92b506a251d9fd76a4e03a81)
