---
title: "让AI给口播配画面，我做了一个可无限复用的开源Skill（附6模型实测）！"
source: "阿真Irene"
category: "人工智能"
score: 72
published: "2026-11-20T13:08:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247499049&idx=1&sn=0f4d06a3be471004da73546df09d2e4b"
tags: ["口播画面Skill", "Gemini 4", "模型实测"]
---

# 让AI给口播配画面，我做了一个可无限复用的开源Skill（附6模型实测）！

博主开源口播配画面Skill，并用Gemini 4、Opus 5.5、GPT-6.2等多款模型实测从脚本到视频的生成效果。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247499049&idx=1&sn=0f4d06a3be471004da73546df09d2e4b)

## 内容

原创 阿真 2026-11-20 13:08 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c7d8ab0f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fm1eibvmmT3sibDt5E7xoJCFAyu8OvC3yz38OIQHQdsDH7H7UnKkZvmqibMc4lMibaDU1EUGKLy3k9ed7icViavSs3VbMS3AicztMcXmK3skKKvWdZQ%2F0%3Fwx_fmt%3Djpeg)

Gemini 4 Carbon/Neon我爱了。

![attachments/口播画面Skill七模型实测/01.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d12a8de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fm1eibvmmT3s9otXsQChJoGf4PCoicialt6mjMhzBRo8SARDiaaufiboqXMWHzRS8P9YvUEKO2ojoyDic2zGYgRNrRSV7V0S4jV7kQ1Inhh1ZhasJo%2F640%3Ffrom%3Dappmsg)

嗨大家好！我是阿真！

最近在用 Gemini 4 系列模型做代码搓视频，尝试了一下发现确实都挺聪明的。这个是在 Antigravity 用 Gemini 4 Carbon 做的，给大家来一首《我的底薪没我带的 Agent 贵》。👇

今天分享个实用的（其实是拖拉好久一直没有写完）。

前一阵我的 Claude 十二世还在世，Opus 5.5 刚出不久，我正好想用它来给我做口播视频的一些配套画面，要尽可能可控不用过多调整，比纯怼着我的雷霆大脑袋一直给观众看来得更有意思，于是我做了个 Skill。

后来就遇到它狂轰滥炸封号，我的十二世没了，于是也没机会用 Fable 5.2 做输出效果测试了。

![attachments/口播画面Skill七模型实测/02.gif|180](https://wechat2rss.bestblogs.dev/img-proxy/?k=31916e45&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Fm1eibvmmT3s8O49kEQgib197aUIASl2NniaX3Ub2YJcrKQFJtJxnfPwI5rq9aozs3YCtdknVtouEgQcDAFSMvOgoeH4PLQ1NHYqxSva1P2ib1Yc%2F640%3Fwx_fmt%3Dgif)

这个 Skill 最初做的时候用的是 Opus 5.5，后续 Skill 优化用了 Fable 5.2。

下面都是调用同一个 Skill 后，给到一条资讯，比如 APEC、或者是 Genie 4 之类的简单的一两句话的资讯，它自己完成从脚本到配图到视频的流程。

这是 Claude Code-Opus 5.5 Medium 直出 0 调整版。👇

Antigravity-Gemini 4 Carbon Medium，它的元素出现消失和转场的微动效都很丝滑。这次我让它调用了 grok 生成演播室效果的视频放到其中，还让它调用 Suno 生成了 BGM。👇

Antigravity-Gemini 4 Neon Medium，**不得不说 Gemini 最近这几个新模型真的都很不错啊。** 👇

Codex-GPT-6.2 Astra 中级，它自己去找官方视频和图片素材放进去了，然后我觉得可能会有点单调，也尝试了让它调用 Grok 生成视频作为画面的动态背景。👇

**国内版本也可以做。下面都是 Skill 直出，没有另外要求加视频和背景音乐。**

千问办公-Qwen-4-Max，最开始它选择了放插画大图，比较吸引人。👇

WorkBuddy-HY4👇

完成这个视频速度最快的是 Codex，快其他工具好几倍，其他包括 Claude 都要几十分钟，具体时间我没有仔细计算了。

上面所有工具都遵循了我 Skill 的流程去完成代码转视频，整个流程是这样的。👇

![attachments/口播画面Skill七模型实测/03.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=708b56d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fm1eibvmmT3s8hic17A8hTcSUSPNwPwBS52RtJGLzZdem7XOsrwRVhicULKrcRObpLoOCj89C8qzNyRNxibNlG247c8DwT3kYggyAeqmpkZbLYNc%2F640%3Ffrom%3Dappmsg)

这里调用的工具，比如 LibTV，其他的工具也是可以的，看你自己的喜好。但是 LibTV 是最方便的，因为它可以把图片、视频还有音频全都包办了，并且可以选择的模型也多。

大家可能看到前面的视频以后觉得太简单了。这个我做这个的时候要求了让它不用整太多花活。**酷炫的动效用来做宣传片之类的会更合适。**

**该克制的时候克制点。我想要 Skill 在排版相对美观的基础上，用比较稳定的视觉呈现，让大家在看到这几秒画面的时候，能够更清晰地接收信息。**

做了 Skill，以后只要给到一条资讯，一份文稿和要放进图片中的素材，或者给到飞书 CLI 链接，就可以直接继续制作这样的不同的视频。

可以做一个，就可以做 100 个 1000 个，不需要每次都反复调试，最多可能就改改文字排版细节或者替换图片之类的，就可以每次都按照这个格式做视频素材画面。

但是它每次也不是完全套模板，它会基于内容改变插图、动效等。条件允许的话，可以增加人物口播视频、还可以让它调用工具生成视频素材放到其中增加丰富度。

![attachments/口播画面Skill七模型实测/07.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=baf57979&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fm1eibvmmT3sibJuqnHFNwpW60qTfBl4r4BibkrcPzg1CiaxvLIEiaZ3p6loePc5x9tIrHAomYJHMicJ3MUwohJ8Ovib0Bol2FEGibsOXcCsfhribSmOY%2F640%3Ffrom%3Dappmsg)

**右下角的小圆形也可以替换成自己的录制视频，这样露脸也可以有了，全屏的人物口播视频也可以穿插其中。**

接下来和大家说说我是怎么做出来这个 Skill 的。Skill 到使用，我大概经历了十几轮对话，下面是对记录的归纳。这其中我也走了一些弯路。

↕️滑动查看长图

![attachments/口播画面Skill七模型实测/08.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=ed5ba835&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fm1eibvmmT3sicBudv6hLkm7PUibkLfibia3enmrSf7Svz10qPf1LzRkMu2wfBD4F47LKU0dSe4HsQqbMHuMddIkXLRmgU0fr7iaHtEPaykoW8kwrc%2F640%3Ffrom%3Dappmsg)

整个 Skill 制作过程中，我基本是给了 Claude 足够的自由让它先做，做给我看，我再做下一步的修改要求。

分享我个人的一些小经验，但是这些也不绝对，可以看情况而定。

**第一，要求不要限制太死。** 如果限制每一个画面的格式或者非要它先做模板后面填内容，输出也会很死板，会像 PPT 一样无趣。有一些排版要求比如标题字号、间距、字体这些可以在最开始就规范清楚，这样以后就不用一点一点去抠细节调整。

**第二，要么给足够的参考，要么直接让 Claude 自由发挥。** 我不断提醒自己，你还能有 Claude 懂行？该放手让它发挥就让它发挥，结果往往比我自己做得更好。

**效果很牛逼 Plus 的那些代码视频，要做出来只有三要素：参考，参考，还是参考。** 给参考的范围可以很广，参考图或者动效视频什么的都可以，告诉它你想参考什么，可以是动效、排版、配色等等。

在参考的基础上，也可以告诉它参考哪里、修改哪里，给出自己的一些想法和建议。不要纯抄，多思考一点。

**第三，给 Agent 更多可调用工具。** 我给了 LibTV 的插件（可以生成图片、视频、音效、口播音频）、Remotion、Suno、Hyper 3D Rodin，还可以加上数字人和语音克隆等等。这个 Skill 里主要调用了 LibTV。

第四，不知道大家有没有被 Claude 自己初始合成的机械音调恶心过，反正我觉得那个大多数时候听到是很难受的。

其实也有很多开源音效库，做 Skill 的时候可以让它去收集一些开源音效，选择一些合适的，或者可以先让它合成很多音效，然后选择自己满意的。后续让它使用我们自己选择的或者自己准备的。

最后，大家可能会好奇和关心的一个问题，这个 Skill 用其他的模型去写可以吗？也可以的，但是就我的尝试来说，这个模板用 Claude 来做是最高效和最好用的，能用 Opus 5.5 和 Fable 5.2 写后续会省事很多。

不过比较简单的，用 6.2 Astra 或者 Gemini 4 Carbon 等各家旗舰模型尝试也可以效果不错的。

Skill 做出来以后，后续使用反而轻松不少，大部分模型都能正常产出。

这个 Skill 目前也不算完成，后续我可能还会进一步优化和调整，这里阶段性分享一下它的做法。包括生成视频这个我也没有固定在 Skill 里面要求，这个大家可以做之前要求生成一些画面，做多少视频就丰俭由人。

目前这个大家如果感兴趣的话，让 Agent 在 Github 搜索【azhen-blue-mg-video】可以找到这个，我开源了个改了颜色的版本，大家感兴趣也可以看看，喜欢的话可以给项目🌟一下。如果给大家能带来灵感也是很不错的。

![attachments/口播画面Skill七模型实测/09.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=e7b4d464&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fm1eibvmmT3s9WKnBucNXzW4zJXM2ibgJKuTH82bp8y2YlibKgOkMnbo3Notu8uXnC7PicjL3WWicZOxzeZp8CjxB1dh7axz9PkzVOiadX1ZeFL5MQ%2F640%3Ffrom%3Dappmsg)

今天的分享就到这里，期待大家的猛猛三连，这对阿真真的很重要～

下期见～～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fae00e53&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkxNzYzODgwNw%3D%3D%26mid%3D2247499049%26idx%3D1%26sn%3D0f4d06a3be471004da73546df09d2e4b)
