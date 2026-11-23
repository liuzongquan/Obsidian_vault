---
title: "Huashu-Design 3.5正式发布！小程序设计也稳稳拿下！"
source: "花叔"
category: "综合"
score: 70
published: "2026-11-23T06:52:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492905&idx=1&sn=cdc75d11c574a7b705cfac8ee48af153"
tags: ["Huashu-Design 3.5", "小程序设计", "Agent Skill"]
---

# Huashu-Design 3.5正式发布！小程序设计也稳稳拿下！

花叔发布huashu-design 3.5，新增微信小程序设计能力，设计稿可交由WorkBuddy生成实际小程序。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492905&idx=1&sn=cdc75d11c574a7b705cfac8ee48af153)

## 内容

原创 花叔 2026-11-23 06:52 澳大利亚

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89d2c23d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWibDib8OZOxdL8g3Oce5eRmhA5oOaqODXgKbXZITzP613BFicxSTCH0oC0pf2jCNlkM9dX7wicdOA4vo0BBQwecUtMHpzibRWCLRWdk%2F0%3Fwx_fmt%3Djpeg)

是的，huashu-design又又又又更新了...你并不是刷到了一样的文章，你没有出现déjà vu。

2天前我刚刚发了huashu-design 3.4：[3万star！huashu-design 3.4 发布！让你的Agent做出顶级App设计](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492900&idx=1&sn=aada6d640940cc751789bc67490a63fa&scene=21#wechat_redirect)

评论区里问得最多的两件事，一个是能不能做小程序、有没有小程序那种好看的设计：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=160dadfb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWibruCwzmXvgQd7JeeMtg9CM6da5GV7wykQ32ncw9dUeNAff3A5z6DnY4oA6akiaaiccFfLgZ5LmvZdx368maqosufDLFjwLScft4%2F640%3Ffrom%3Dappmsg)

另一个是已经在WorkBuddy里装过的，要怎么更新：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84fe921f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWibX0vqNsSy3lbdPyKjGcMDcTic7uvmMMmK9NApIKRZ2ZpybMjvqj1EOZ7KHzoM9hGdWkdm2bDFdgB1eNncic3gG3f6YySQzEooKg%2F640%3Ffrom%3Dappmsg)

我当时回复说下个版本专门去优化下，所以干脆就根据大家的反馈快速做了一版迭代，huashu-design 3.5今天就正式发布了。

这一版的更新主要是三件事：1）**huashu-design可以专门设计微信小程序了**；2）设计完的小程序，可以直接交给WorkBuddy做成真的小程序；3）我按App Store的分类又多跑了一批App原型的测试，顺手把展示的方式也优化了下。

## Huashu-Design到底是干啥的？

可能有不少朋友是第一次看到这个skill，简单说下：huashu-design是一个能让你的agent做设计做得更好的skill，装上之后跟agent说一句「做个XX」，它会先给你三个方向的真实设计让你挑，挑完再往下做。

目前它能做的事包括：**App和网页的可交互原型、微信小程序（这次新加的）、演讲幻灯片（能导出可编辑的PPTX）、动画（导出MP4和GIF）、信息图和数据可视化、小红书图文和封面、App Store宣传图，以及给一份设计做专家评审。**

至于在哪能用，基本上能装skill的agent都可以：Claude Code、Codex、Cursor、OpenClaw、Hermes这些，DeepSeek Harness可以当插件装，WorkBuddy、豆包、千问办公这些国产agent也都能用。最近很多朋友问我的opencode和pi，它们本身就支持skill，也是一样装。

Grok Bot、dots、Muse这类personal agent，问的人也挺多的。说起来它们支持skill的方式不太一样，但基本上也都是你把文末那句话发给它就行了，跑通了欢迎在评论区告诉我。

## 搞定小程序设计

说起来我和小程序还挺有缘分的，2023年刚有GPT-4的时候我就试过让它帮我写小程序，结果是把我和ChatGPT都折磨疯了，最后也没成。后来用Cursor倒是做出过两个，不过设计这块一直是agent的弱项。

小程序其实和App很不一样，毕竟它是在微信生态里，右上角永远有微信那颗胶囊，用户多半是从一张群聊卡片、一张桌上的二维码进来的，用完就走。所以3.5新加的小程序模块，是按2026年11月的微信规格写的（胶囊的位置、导航栏、tabBar 2到5个、5:4的转发卡片、主包2MB这些），每个设计方向都要先回答一个问题：**这个小程序主要是从哪被打开的？**

我让agent做了三个小程序应用的设计，都是很常见的小程序场景：社区咖啡店点单、羽毛球馆订场、城市徒步活动报名。每道题它先出三个方向，再自己挑一个做成正式版。

第一个是社区咖啡店「梧桐里咖啡」，大部分订单是在柜台前扫码点的。它选的方向叫「写在杯上」，其实就是在设计策略上模拟店员会用马克笔把你的名字和口味写在杯套上的现实场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef8eadca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSWicKdLia3kibSfu7dYG82dYicicRvjBACs4eFvSNfe2t2A5ULZpZLTvLVI18uodGibFqIdtbnLibRZseBW9eb3picC6AiaWD6K0tNt7JxsY%2F640%3Ffrom%3Dappmsg)

首屏最上面还有一条「老样子」，考虑到了熟客的使用场景。以及甚至把转发卡片应该怎么设计，用户点击后用哪个落地页承接都想好了。

第二个是杭州的半日徒步，报名大多来自群里转发的卡片，所以它让每条路线有一个自己的颜色，从群里那张卡一路跟到周六早上领队举的那块牌子：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b094ec8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8qiaXQNt8zibWFTNsMzOZV7CGkVn1aNAictcv3gYcStn69FzAT5QdcJ9BfHoicNxkKfdFGnFAd9PKOFf8xZK0NxlAumMOoLhicYfKk%2F640%3Ffrom%3Dappmsg)

第三个是羽毛球馆，一个老仓库改造的8片场馆。这个方向我觉得挺不错，首页直接就是馆里8片场的平面图，按13.4×6.1米的真实比例画的，拖一下钟点尺，那个时间空着的场就亮起来：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61cd153b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWicMSIE4dVYhibqwBVQXkGqmafIk3dXzWQ0uHDZ3G29fepiao4bHEsCqDuuDichd6j9D4cjk43B4iaC0Tu98KHFOvc47HickV9rVtw2Y%2F640%3Ffrom%3Dappmsg)

## 小程序：从设计到落地

设计稿做得再好看，终究只是设计稿。我之前写过一篇WorkBuddy做小程序的文章，它做小程序的能力挺强的（自带小程序开发的技能，能直接生成原生工程并预览），所以3.5想做的就是把两边接起来。

定稿之后，huashu-design可以一条命令导出一个交付包：每一屏750宽的截图（1px正好是1rpx）、app.json的框架、颜色字号这些设计参数、一份体检（字有没有压在胶囊上、tab数对不对、转发卡是不是5:4），还有一段可以直接贴给WorkBuddy的话。

先说在WorkBuddy里能不能直接用。我在WorkBuddy里说了一句「用huashu-design帮我设计一个微信小程序」，它会加载技能、去读小程序那份手册，然后先问你几个问题，skill里的截图和体检脚本在WorkBuddy里也能直接跑：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=95cbfa38&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW906BicHsZ1aEYNibGWHjotz7tT7dCmcibA2EO0Dibu0j4f3btKcnXWysSrCvicGzHdSy6mXX8nJEicAcgTjL32ZOweJu3Ie1QiacOAeQ%2F640%3Ffrom%3Dappmsg)

然后我把北仓羽毛球馆的交付包交给了WorkBuddy，新建任务，把交付包里那段话贴进去。左边是贴进去的话，右边预览卡里就是它做出来、已经跑起来的小程序：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3f12f9d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW89ndVXbwG23CvIX5sUFSlGyA9lNsScjDVh1BaI1649pnP7ic0ib8qLZsIiaeP7lSqLtt5nQEibpQicHhza5hzFsicLia6B9FZhJ5Dfto%2F640%3Ffrom%3Dappmsg)

用的是WorkBuddy免费的Hy4 flash模型，大概33分钟做出了6页原生小程序，订场、选场、确认订单、入场凭证一路都能点通，订完的数据也能存住。我又提了一轮修改意见，首页有个地方折行了，十来分钟就修好了。

上排是交付包里的设计稿，下排是我在WorkBuddy的预览里一页页点出来的真小程序：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ccd5d1b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW8ObV9VnO8xYdlt3PhfuwjOmUo5BKA4unoBK87R7H0Rv8m8ycvP3VPJeEKwj0ObFviaSiayJNbNkWqkRv7X7l1Dz3YI1DgSGpqw4%2F640%3Ffrom%3Dappmsg)

页面结构、配色、图片基本都是照着设计稿来的，入场凭证上的二维码、钟点尺这些细节还差一点，可以继续跟WorkBuddy多聊几轮。

（这个羽毛球馆其实就是在Claude Code里设计、导出交付包，再交给WorkBuddy的，所以你在别的agent里用huashu-design也一样，做完导出交付包交给WorkBuddy就行。三个小程序的店名、馆名、路线都是题目里虚构的。）

## App：按App Store的分类又跑了一批

3.4那篇主要讲的是App原型，这次我想多测几种类型，所以按App Store的分类挑了6个：财务、健康健美、教育、天气、音乐、新闻，每个分类找一个典型的App场景，分别交给独立的agent（Opus 5.5和Fable 5.2）去做，每道题都是三个方向。

一共18个方向，这里挑三个我觉得不错的。

财务分类的题目是「做一个个人记账App原型」，这个方向叫「这一笔」，一天是一条竖着的时间线，每一笔是一颗带照片的胶囊，花得越多胶囊越高，拍一下小票，识别出来的每一项会钉在那一行上：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=351bb82d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW9jvuqAfFN1nWWGhr22bAkJ9YsxDicKHAah8AaMCxCbHqSViboRyqjmxOiatmp9jDCMesIBtwY70of8MrYw5XnFia9KRgveefJXibwA%2F640%3Ffrom%3Dappmsg)

教育分类是背单词，这个方向叫「例句流」，每张卡是一个遇见这个词的场景，一张照片配一句例句，目标词用黄色荧光笔划出来，荧光笔越浓说明你越快忘：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8efd92e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWicXiaMwAOECZTQjhusjW9DCAWuYmSj4Mpkk5c4TsppjgmBTeksTCLUthJbAC3WSwCsrFhguqtWEasu9VtLRia1Q26ykGFY8oNX9g%2F640%3Ffrom%3Dappmsg)

天气这个是Fable 5.2做的，叫「玄关」，主屏是家门口那排挂钩，今天出门该带走的东西就挂在上面（风衣、围巾、伞这些），天气也只算你在外面的那一段时间：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab6baf8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW9Hia5roT8Y3TGHEVahO7kXn0TGmSAyyibDAoPUVuO0TbIEnZe2x7j7Ep52gsm7l1XlFlp1d2ciaiaqqKmUBtybkIPjcjkcMA1dkbA%2F640%3Ffrom%3Dappmsg)

可能你也注意到了，这些案例图都不是一排等大的手机，agent会自己排主次、放大局部。3.5把这几种摆法做成了一个展示板组件（主次、流程串联、局部特写），三个方向各用一种，展示出来就不会长得都一样。

## 还有几个小更新

* 加了一个离线打包的脚本，用了CDN的设计稿可以转成断网也能打开的单个文件，中文字体只嵌用到的字；
* skill里自带了钉死版本的React和Babel，截图的时候CDN断了也不会白屏；
* 所有截图脚本都会等页面真的渲染出来再截，空白页会直接报出来。

## 最后，怎么装和更新呢？

和上一篇一样，复制下面这句话发给你的agent就好了（WorkBuddy、Claude Code、Codex这些都行）：

```
帮我去GitHub：https://github.com/alchaincyf/huashu-design 安装这个skill的最新版本
```

已经装过的，把「安装」换成「更新」就行。我在WorkBuddy里实际试了一次，本机装的是3.4.2，新建一个任务，发这一句：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4334136e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW8vr3EtJR5XRibZErEEsjwFibUK6WtcgXJm6FFDFaK39X9CyD4ecE6WmI5VkbYgd073AGHs6eT0R99UlSDHMcbWAVUYAacCiaodMo%2F640%3Ffrom%3Dappmsg)

它先去GitHub看了一眼，网页拿到的还是缓存里的旧版本，它干脆把仓库clone下来逐个文件对比，发现多了小程序模块，先把旧版本备份了，再原地更新到3.5.0，前后大概两分半钟：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=de616a5c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSWicFGpIAyDlwcbZTmTgJGCPkXY2azKH2wEuOlmK4Yxgic4NdW4RKQH39Oc9gx9iaj1Xq7DaHRAeoDceMfibfh23dwfQ9RGj1Dv1QhA%2F640%3Ffrom%3Dappmsg)

如果你想了解更多这个skill的信息，尤其是它的更新迭代历史，也可以直接去GitHub仓库页面看，顺手右上角点一下Star；想在新版本出来时收到提醒的话，点旁边的Watch，在Custom里勾上Releases就行。

用了觉得哪里不对，欢迎在评论区或者GitHub issue里告诉我，我接着改，这一版就是这么来的。

如果觉得有用，帮我点个赞、转给身边要做小程序、做产品的朋友，关注一下，下一版出来我第一时间写。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=261e459e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247492905%26idx%3D1%26sn%3Dcdc75d11c574a7b705cfac8ee48af153)
