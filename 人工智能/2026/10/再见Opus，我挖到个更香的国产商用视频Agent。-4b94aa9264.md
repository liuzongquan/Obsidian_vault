---
title: "再见Opus，我挖到个更香的国产商用视频Agent。"
source: "袋鼠帝AI客栈"
category: "人工智能"
score: 72
published: "2026-10-20T11:35:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247521687&idx=1&sn=43de7cf717e6b47430d24cbd0436288e"
tags: ["Fotor", "代码生成视频", "Opus"]
---

# 再见Opus，我挖到个更香的国产商用视频Agent。

作者对比Claude Opus的代码生成视频方案成本后，实测推荐国产商用视频工具Fotor。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247521687&idx=1&sn=43de7cf717e6b47430d24cbd0436288e)

## 内容

原创 袋鼠帝 2026-10-20 11:35 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8a35a1a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PRib3GTr2DLLZiakfBpNMsYGzG3xibsNbIdepEGqV4mWdY6Eak89IR0Ec2MXfV3R7ibFWNYj7rmzFa7n4RMoMMvEDD8Kn0MPaMNF2o%2F0%3Fwx_fmt%3Djpeg)

商用视频再也不怕甲方反复修改了！

大家好，我是最近被Opus视频刷屏的袋鼠帝

我的X和朋友圈几乎被它刷屏了，产品宣传片、数据动画、手绘风科普……动效都很丝滑，字和图表清清楚楚，看着还挺高级的。

有人还在GitHub上专门建了个仓库收集这些视频，到10月12号已经收了418条，提示词700多条。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd0e86f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRErJicEmQxB4uHV8MzMFWcvIKp3OuK1nqx4B4OITFC8adoK2Cakqk4PhU4pW9HeCKicr3UTFjEES2WQW9OKn8YegjLvLKSFuTe8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可能大家会比较疑惑，新版Opus是Anthropic 9月下旬发布的，它是个纯文本模型啊，怎么生成视频的？

先和大家对齐一下。Seedance、可灵、Minimax 海螺这些视频模型大家应该都比较熟了，它们是直接生成画面。

Opus走的是另一条路-- AI 驱动的"代码生成视频”：它把视频理解成"任意时刻 t，画面应该长什么样"这个编程问题，用 HTML/Canvas/Remotion 等写出一个能渲染每一帧的程序，然后用无头浏览器逐帧截图、FFmpeg 合成 MP4。所以它和视频模型完全不同——视频模型是从数据里"想象"画面，Claude 是靠代码"计算"画面，好处是文字精准、时间精确到帧、改起来只需改代码～

简单来说，有点像小时候在课本角上画小人，每页画一点，哗啦一翻就动起来了。这就是最近大家说的代码生成视频。）

因为字和图形是浏览器一笔一笔画出来的，模型不用去猜，所以放大不会糊，文字也不会乱码。

这点我还挺有体会的。之前尝试让视频模型做一段游戏界面，界面里的小字就出现了乱码和变形。。

不过，我的Claude账号被封了N个，想用Opus，还是挺困难的。。。

我看有个知乎作者用Opus做了两条15秒的视频，换算成API费用，一条81.77美元，一条102.32美元，分别跑了2小时44分钟和4个多小时。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8a53a191&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTxuHiaK5DFCicl9V3U1xBRhc3Iweib5mIgAia15MmrP1kia0e6KFNA1FkZ4BXZicKXy1JbX4Z1kS7CeC64wOAmFvVCia1SWbMbILlfnI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

卧槽，15秒，五六百块人民币。。这不是比Seedance2.5还贵嘛。

而且想改需要接着跟它聊，再渲染一遍，这谁顶得住啊🤦‍♂️

不过我最近发现，一个国产的、能做这类视频的工具，叫：Fotor。

*PS：是最近为数不多的非常惊艳我的一款工具。*

fotor.com.cn

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8051ccb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTv536CVSbv2Q4cF4pzia3a3htBe8SyBF87oW3ibdheXNlj8opzpsYogLZ7PN18h6nGrvOh33wZibQNTHCsBnfu5oR7jHXkOw3k9M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

试了一下，是真香！！下面这条就是我用Fotor做的～

效果非常nice，简直就是商用级别。我还发到了我的视频号，流量还不错，到现在有2.5万播放～

还有下面这个手绘拙趣风的奶茶宣传视频，也是相当nice。

而且哪里有点问题，还可以直接在Fotor手动编辑，一些小问题，根本不需要用AI。既快又稳定。

说起来，它其实出得比这波Opus视频还早。8月31号它就在海外上了Product Hunt，拿了当日第一，比新版Opus发布早了三周多。现在国内版也正式上线了，算是率先把代码生成商用视频带到了国内。

不用学AE，零门槛，描述清楚需求，就能做出原生4K高清的MG动画，生成的文字也精准，不会乱码。

最让我惊喜的是，它输出的是能编辑的工程，自己想改哪就改哪，不用再通过对话修改费token了。这何尝不是一种省钱策略～

做过视频的朋友应该都知道，不管是商用视频还是自媒体短视频，画面好看是基础。想用视频做清晰的表达，MG动画基本少不了。

以前这类效果得在AE里慢慢搞，要么自己学，要么找外包，流程又长又贵。所以像产品宣传片、年度汇报、数据播报、知识科普，还有我们博主自己的科普类视频，我感觉都用得上Fotor。

ok，话不多说，我来教一下大家怎么用。顺便再展示我做的另外一个视频～

**1、游戏风格的账号栏目预告**

提示词

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2cd7b1f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTy0KibNATJ2B5UFMWYzPYUl3adqdEBDWPhC6YH2DjfGsxiaMu6xQfibriazCbo65UDNe5ET1NuibkwicMoHoMTVxrJkWA7GiabRibhwXc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以上下滚动的图片

整个视频音乐卡点卡的不错，各种动画效果也有。我一个不会AE，不会剪辑的人，能做出这样的成片我自己也是很欣慰了。

我这个提示词出来的成品几乎一次就达到了我的心里预期，后面也没有做过什么大的修改，我后期只调节了文字和特效音。大家很好奇这样的提示词是怎么出来的（之前的文章大家也总是提起过提示词该怎么写），我这里有个小技巧。

简单给大家说一下：灵感中心里有很多样片，找一个和你制作目标接近的，点进去之后有“参考这个”按钮，点击之后就能看到这支样片的提示词结构了。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b8e877e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTywGy1dDQ7IicR3HKokmwVasdxtSBNucHk5pT16tDXhe1iaNpvmw6TibCiaTW76KuddscF9OM7tfNvpMtJ8sN9SjCsgar85N9vuYs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=3fcd6881&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTW7LKicyzHnHZiaSLV5EyXddRI8ow9iaU0g1VibCYEcApxl517ujaJsibvbcaV8yXpLN71Lo9sb9EqloNmME6wXLS1r2D0G4f6Yd5o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

把原始提示词复制下来再根据你的产品做调整。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5c133e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSCH4wYeLjeGib00L9yicHDL0YqlVG8lzWCM9XbdYR63zASjKZ0w893kbwl03m6ibdk3A4DQwsKKsDf7PqFQT7pjG4kAAhL9jV148%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它不会一上来就闷头生成，会先把脚本和分镜规划好，在关键节点停下来跟我确认，然后再去生成画面、配音、配乐、字幕、转场和MG动画，最后把这些素材自动排到多轨时间轴上。

这类动画最怕的就是反复修改。甲方有时候就改一个字，以前要么回AE里改完重新渲染，要么拿AI重新抽卡，运气不好整段都要重来。

不过，Fotor Agent最后生成的工程文件是最让我惊喜的部分～

这个界面大家是不是有点眼熟，经常用剪映的小伙伴可能一眼就看出来了，视频，背景音乐和音效素材都由Fotor Agent生成并排列好的。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=57a6a63c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSv9QEqwA0168icA3B8eTibwRqmhkvlfkHOXrRBzSFuowBqF7NZMktte6eslKT4OEvpePdaw8r32gNxEnNNtZanJkCksagdqvVo8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

同时MG动画是零件级的，文字、数据、图形、背景颜色这些元素都能单独点进去改，改一处不会触发整段重绘。

成片也直接摊在多轨时间轴上，视频轨、音频轨、字幕轨和MG动画轨是分开的，可以直接拖拽、替换、重新对齐。

这意味着你哪里不满意可以自己手动剪辑。再也不怕甲方反复提要求了，交付起来更轻松～

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3a0be24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRWQwBmPR15icpPPhz8eUYL5MRIAMJA7ZLLRaV0PCdzAUTZUWgPG1NWicMK7NzZpicJ76RCz9t8aOiaibacc52sff1HQd5ab9tp2Rag%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0e44c3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQzenLKWnvuDsAibiaYyrLJXowZuqp9tezVUibajZh4lm0hngVm4Wz298WY3fPjX4Cj2yk6gp9M7wsibqHMOxTYjllF4VtJlbONgEA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以及，整个创作过程都在Fotor中完成。

以前要做这样的视频，还要在各个AI之间来回切换，生成图片和视频，再导入到剪映里面加合适的转场和音效，甚至还需要用到PR和AE，非常繁琐。现在则简单多了。

做完之后还可以导出原生4K高清MG动画：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=2278a894&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRtWAKV4cIGQnleDhvGBxkEPYpLr0V5siabHhYsKvFw7R5EiaRMwa7OWpIicLIuvag2qKwic08vHpLuCS0RkSa1K65rWR3CgxFhylE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不过目前加了图片或者SVG制作的视频无法导出为4K，只能导出1080P。

**2、手绘拙趣风的奶茶宣传视频**

拙趣风的手绘社媒宣传图在小红书上一直都是个热门话题，流量都很不错。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=29188edb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPF8icWqEe2PRaKVJPCMwrponUIV7iaicLtddWeAL7MmxxfdJE5nYDMztC3OcETMqzx7CiavYt6kc8EiclNNLyb4yo4N4mF04fCPI6sWwB6ic9TQYI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

可见大家对这种风格的喜爱，尤其是年轻人。我也制作了一支这种风格的奶茶产品宣传视频。

效果还不错吧，是不是有那味儿了？

提示词：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=02c60278&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQiboo48hnNtOHYFN3EPB70l13aMbCnWNgM6XicW9AR9Nop0ib2ibZArHHGlhrPQzVNQ2hzPL8McI6q94uDlnP5rGYHBQRQcuVJ2hw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以上下滚动的图片

整个短片的制作难点在于手绘线条感的呈现和一些趣味动作的创意，有些镜头可以看到手绘线条是一笔一划画出来的。

这种风格特别适合用来制作年轻人感兴趣的手作产品宣传图，比如：奶茶，甜点等。既能清楚的展示产品原材料，也能符合目前年轻人的审美主流：趣味性，留白。

我给Fotor Agent的就是一段提示词和一张风格参考图，最后的成品我也只给个别片段加了滤镜。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d53e693&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTyZJ0Bbp9DqvV1rJWBCECDokZ4jUf00jbFibHtCtzdMOicPBcSIsfghdc55SuEWBous9D1Hst0nYUrxyV3zm7MqNbmvcbiaAOgYE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**3、12K Star开源项目宣传片**

顺便说一下，我开源的仓颉Skill目前已经快12K Star啦～

我给它也做了个宣传视频：

可以看到视频里面穿插了很多动画效果，整个视频节奏很快，画面也很丰富。

同样的，这支视频也是直接由提示词一次性产出的。

提示词：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2cb77ff8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRdfbUUZRNKW3Ej75ysIXhyfR6IE40ATgyTUpj0FPIZfG0kwNoZnc4Qf5PamtheCTojpDSNt33HyF2Tk1NkV7QYl2nOtOrtODg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以上下滚动的图片

效果比我之前用Opus一次直出的要好不少，大家可以访问仓颉Skill的GitHub主页对比一下。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a4c70e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSVewn9R2TpZEKMB8JLwlMr17lpHGWsaiclZiaY1QBaxantsrUib97Ozicp6AqUwjEjDQ27Tdic7MWah2IYdVjaX7iaV3VcBWTtWSYG4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

再说一下大家关心的成本，Fotor Agent的MG动画制作成本大概是0.5元/秒。

8月我横测视频模型的时候我查过，H3的768P API也是0.5元/秒。同样的价钱，H3给的是768P、改不了的视频，这里可以给原生4K、还能无损耗精细化修改的MG动画。

至于在AE里做同样一段要花多少时间，做过的人都懂。

**「最后」**

坦白讲，代码生成视频也不是万能的。

它擅长文字、数据、图表、流程这些信息，真要拍真实的人物、电影感的大场面，还是视频模型的主场。我7月做的AI美剧、8月的山海玄幻短剧，那种画面现在代码还真画不出来。

但这两个月折腾下来，我感觉AI视频其实已经分成了两条路。

一条是Seedance、可灵、H3这些视频模型，直接生成视频。

另一条就是代码生成视频，Opus生成的视频、Fotor Agent都属于这条路，生成的是一份能改的工程，更擅长把信息通过视频讲清楚。

而商用视频里，大部分镜头其实都在讲信息：产品卖点是什么、今年数据涨了多少、流程分几步。

这些恰恰是视频模型最容易翻车的地方（比如前面说的小字乱码），换成代码生成视频就稳多了，成本也更低，改起来很方便。特别是甲方需要反复修改的时候，代码生成视频都不需要抽卡，而是直接在时间轴和画布上手动改，这也是我觉得它最实用的地方，效率上去了，还特别省token。

所以我觉得，代码生成视频最先跑通商业化的，大概率就是商用视频和知识类的自媒体内容。

这两条路不太会是谁取代谁，而是会合到一起（更加互补）：

做一条商用视频，可以是视频模型出画面素材，代码生成视频做MG动画，再由一个Agent把它们排到同一条时间轴上。现在其实Fotor Agent（fotor.com.cn）就已经可以做到了。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=19c453d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPF8icWqEe2PTJWYSU3jiavL8JbdgBzt2ozREjwISCvdVyNKVFlriaRa3YibsvVlhPBdpVyUtJDkuolHeaVmyMRicPooZ67hWnNqd91mFzbylU5icw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

所以不管你是要做产品介绍、年度汇报的公司和商家，还是做科普、做知识分享，我都推荐你去试试Fotor，是真滴好用～

你最想用MG动画做一条什么视频？欢迎评论区聊聊～

我是袋鼠帝，一个致力于帮你把AI变成生产力的博主。我们下期见～

能看到这里的都是凤毛麟角的存在！

如果觉得不错，随手点个赞、在看、转发三连吧~

如果想第一时间收到推送，也可以给我个星标⭐

谢谢你耐心看完我的文章～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6e58ee37&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzE4NjU5NA%3D%3D%26mid%3D2247521687%26idx%3D1%26sn%3D43de7cf717e6b47430d24cbd0436288e)
