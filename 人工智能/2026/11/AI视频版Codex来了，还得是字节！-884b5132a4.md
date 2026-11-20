---
title: "AI视频版Codex来了，还得是字节！"
source: "袋鼠帝AI客栈"
category: "人工智能"
score: 76
published: "2026-11-20T08:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247522693&idx=1&sn=5fa464a0bea7832a5720453bde07fc60"
tags: ["Seedance", "Managed Agent", "火山引擎"]
---

# AI视频版Codex来了，还得是字节！

作者实测火山引擎Seedance Managed Agent，称其基于视觉模型自动完成检索、生图生视频与结果核查，似AI视频版Codex。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247522693&idx=1&sn=5fa464a0bea7832a5720453bde07fc60)

## 内容

原创 袋鼠帝 2026-11-20 08:30 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=210db770&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPF8icWqEe2PRBqiaKOyMIwHsnVkiauXKVKjyzQVXe9PMXlElKODCGEq2peCHmib2Vds4IXHpVQeRrmaf7fXm5gFh78icxZGQwk5TfWhSTBBeKfCQ%2F0%3Fwx_fmt%3Djpeg)

这次AI视频真的不用手搓了

大家好，我是沉迷AI视频久矣的袋鼠帝。

今年我做了不少AI视频，两集美剧、西藏文旅片，还有在B站89万播放的《谢谢你，外星人》，算下来也勉强算个老手了。

有个事情我深有体会，最近大半年，几乎所有主流平台都在猛推所谓的无限画布。（经常自己动手做 AI 视频的朋友应该也能感受到）

一打开界面，全屏都是密密麻麻的节点和连线。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e5a1f4e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRayA8JXkjawYdVwQV9TxEwqjaHqibOyukENsqgOseuqzHb4zBrLY8fuzxQzUbdYibY8JyRhz37NejcQVMnzCfNvib3bU4raia2He8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

左边拉个提示词输入框，右边连个图生图节点，下面再挂一堆运镜控制、高清放大、首尾帧重绘...

不是说它不好，其实很多工作流大佬玩得很6，但说实话，对普通创作者或者像我这样原本只是开发者的人来说，门槛还是挺高的，主要我现在容易看花眼😵‍💫。

本来只是想搞个几秒钟的镜头，一进去感觉像在三峡大坝调度室或者机房里理线。

虽然很多平台也在旁边挂了 Agent 助手，但我觉得一直都没有一个用得非常顺手的。

最近我发现火山引擎上线了 Seedance Managed Agent。

它不是新的视频模型，是基于Seedance、Seedream这些视觉模型做的一个创作Agent服务。

体验下来还挺不错的，非常适合我这种懒人～

先看看我用它快速做的一支片子：《如何把老式凉皮鞋拍成买不起的样子》

这部片子整个流程我都没有手搓提示词，以及所有的生图、生视频也都是它进行设计和创作，非常省心。我只是起到一个纠偏的作用。

经常进行AIGC影视创作的小伙伴都知道，AI视频并不是发给模型一大段提示词它就能输出一部成片。

这次 Seedacne Managedd Agent 尝试将 AIGC 视觉创作过程中的复杂需求，通过模型、Harness、Skills与工具的协同，组织信息检索、知识与素材编排、内容生产和结果核查简化提高成片效率。

让创作者把精力留给创意和内容判断。让所想即所得更加具象化。

我看到这个时的第一反应：这不就是**AI视频版的Codex**吗？我一直觉得Agent还得是大模型公司自己来做，原汤化原食。

**如何创建和接入 Seedacne Managed Agent**

首先咱们要前往火山引擎官网进行注册/登录，然后进入“火山方舟”的控制台页面，在控制台的左侧菜单栏就可以看到“ Managed Agents ”的入口。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ab67f02&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTDiaWYRwvWvYJGFyhDYdh4NndlO81mcKib9VgUdib0YXohOu232Mq2sMjPoeXwJibdPCibpSqg2Wf9O3hPLO5Osdbicr0PibIuSdClps%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

进入 Managed Agents 页面，第一步我们点击左侧菜单栏的“智能体”，第二步在智能体页面中找到“创建智能体”的按钮，点击创建。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=096f9e0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQPKayl5n18piax9rOWw5iauwWD2picmKnoice3aun5nd3Ec92qia8zZjZx8Dr6aEoeqgxZt66XSiaIQLr4hK1XJZzIdQeFksUibyTYKE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在智能体类型这里选择“**Seedacne Managed Agent**”，下方的基础信息只需简单填写一下名称即可。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ff3be97&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQO9iaHcIOn9hMjuibleOEKxp1TiaNcdfDlIRf4XOoz8UQtiaicfaU5AfkleBfTBynBHVXodxlN25VEnAX0adiaicOHOCGP1Kqib1CSkVs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里“Seedacne Managed Agent”已经预设配置好了推理模型、视频模型和图像模型和相关模型的Skill（这一点在后续创作过程中它能起到很大的帮助），并且预设了一份非常专业的系统提示词，通常情况下我们不需要调整，左下角会提示该智能体的使用费用预估（会自动从你的火山引擎账号余额中扣费），接下来我们点击创建即可。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff77bff9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRmuS3Irex5jkdaZeXw5KBiaWtYuK5W5q6ceWvPcUyiaLOm4D5CJ4sib5hwP0IYDjvibIsOP73j6GBicQPgEPGJ2DZ2vBnMxjfveFYc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

创建完成智能体后，我们可以立刻开始跟 Seedacne Managed Agent 开始对话创作，也可以从左侧菜单栏的“会话”入口找到刚才我们创建的智能体，点击对应智能体的名称（下图红圈）或右侧箭头处的“创建会话”就可以回到上下文中继续进行创作。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8969efcb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTAPXDh15qFrug3DIcgeJ2bia5Al9ztmAGqrclaRb8399bEuNbHibg6RD1ZyIPOJKE32NCNLFsicO3p8YTYbyWS0qQ6xIFIcBePA0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**分析原版视频和设计视频脚本**

创建完成后，咱们就拥有了一个 AI视频创作版的小龙虾：Seedance Managed Agent 。

接下来可以选择通过 API 把 Seedance Managed Agent 接入到你常用的 Agent 工具如 Openclaw、Hermes，甚至是 DeepSeek Harnees 和 Codex 、Claude Code里使用；也可以直接在火山方舟官网的 Agent 会话框中进行创作，咱们这次途简单，就直接在火山官网里进行了。

这次我打算让 Managed Agent 帮我复刻上面这个“如何把广东省鞋拍成买不起的样子”的脑洞广告，看看它能不能把原片中的奢侈品广告质感、以及诙谐幽默的错位冲突观感给复刻出来，我用最直白最不绕弯子的人话，把视频链接和我想要复刻的目标要求发给 Managed Agent 。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=92a2bf1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTJnQTmqmByOnqToRKOrc2IgUqQACt6DLaKl0fFZEdJWy99OEQxz7FtlaB9uMOHTyx5BNnNePITbHVP9VfpVBNwnVmvwb4lGK0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6df72b27&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQUu8D0POwiaCly6oRID3ibqWGOjVmM1CFmMGcENXMoMrrAP4giaDpTIBEHqfTHDXmNQFpibJous46ibobtrWS4wDaPZsRFV0nHTemE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它先是读取原片内容进行详细的拉片解析，然后总结出原片的成功公式，并且给我设计了老凉鞋版本的复刻方案和品牌名称：**「爸黎世家・PAPACIGA」，**哈哈哈，非常接地气**。**

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1238e025&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQBMFqtLbiblCnlTdakiaT51iasydc3qPz70cM3ibo2soRqZaHc7J4ZY4OJ1v4CzK9c5v3icDfAJ9yqfV06khOcMc4XGg8t8sECyhia0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

后面它还给我设计了视频的 Slogan 和这个复刻广告的创作建议和待确认项目，很有小龙虾那味了。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=20e090f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQd4KbKEAFlrj0VfF61j83gjibVic2LQ924aGhMeN2Okib3GhiaHpmwC4IuczmQvE4sicQoV4tETKhAoAMLT1pf0vau8hzm0LJhic2uE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=c875fd77&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQliajI4CKUAMYk0dAtJCHYsAPStqTSFoKo45ZoNaegetjfSTiaMYSW0SvXUKwgl8CgsD2qQCRptJl9fMIZAtKZUKvdJzHlozrT0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**参考图制作**

信息确认完毕后， Managed Agent 输出了一份参考图创作清单，咱们就先基于这份清单进行制作。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca741515&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSAoRyJR8OYozFo8UAmYdf9BkEf7hjCCdvcZ5BDWfCQN4uCv1eWsddKGhstWwLXo4QM2RKMNDKkoib2vHmveXeGcGdTvYKkguWQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=7461a18f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQw887ib122Y1FSr0tegbgmawNzdFZBiadCTalRv6LibN2NGMUFaa72X508e2gbcgBPA9TFknhlxsHibV2PXFkF0OO07YFZUTCke78%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=fab6c8c7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRXdiahzoZseAWxZrt1p4qfP88A13ZeJbKwpMJibiaS8V7QtPvfiaiciav5ownYJs5OKvLUgvKZaotAEgrnZesNDIaLicIpxSJnRfx66Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一开始 Managed Agent 生成的老式男款皮凉鞋没有达到我的预期造型，我就在网上找了实拍的上世纪90年代的老款凉鞋给它作为参考进行图生图，包括产品主体的多视角合成图与广告男模特的“上半身特写+三视角全身照”，这里我都没有直接给它生图的提示词，而是让它自行设计合成图的画面布局和结构，很顺利就陆续完成了全套参考图资产的制作。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=121350cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTWGO13lS5yw9xg0fFhUvqg12dYgS2chN545hvFqibeIXzz95wf7QoItd2qxu0rNxFSAjZHt1fY4UuhVuAvwZgKC8qExbYfVpdQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**视频制作**

在之前的视频脚本设计过程中，Managed Agent 已经给我们设计一个完整的分镜脚本方案，我大概看了一遍没啥大问题，可以直接基于这份脚本和上一步创作的参考图执行视频素材的创作。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8bfd956e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRSFKFmWTbNfDoJnriaqJANkdNFw9Me2o5q2YJ9B90GSS31UJPC9k1ibkuVJqn3IV1cqH0mVjibhjM7NPKYSQlnX07LpvSkDbHyibI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里我先让它基于 00 号分镜进行视频生成测试，完成后我检查视频的画面和分镜没问题才让它直接按分镜脚本设计视频提示词，并按顺序生成所有的视频分镜。

这里有一点注意，如果你想要使用通过火山引擎的 API 调用 Seedance 2 系列视频模型，需要你的账号余额大于￥200 或先充值 ￥200。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cfb6300&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQ18tWz8ehvbkDh9hCs1z0zBYk8agf6fXneBFdPM4JhRc8ibQFV6xQmeC0LziaX5n5jhmZqJYqFovhID0EJ7bBZ15oXWPaNQePyA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=ba77eb8d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRz7HCYjVE2tdrmHpjnSwRMm4lEl3JrXvD91VpKof6vOTibWMtUE5aiaY1bcIBrjAPNkjNaCqgynSGlApp14h3q1Nl62aib2E7AfM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

另外，这次创作过程中还遇到了一点小插曲，就是由于我们这次创作的是仿真人画风的广告，模特三视图触发了Seedance 2 模型的人脸检查被拦截（今年上半年使用 SD 2模型制作仿真人视频时的痛苦回忆还在攻击我！），无法用于参考图生成视频。

因为咱们这次是直接调用的 Seedance 2模型的API，没有任何的人脸IP和版权审核机制，直接就被API拦下了。

正当我犯难时，我灵机一动，想到干脆让 Managed Agent 自行研究一下如何能绕过 API 的人脸拦截。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=122dece8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRop44LXeg4APXibthic0H6vvgibhtFoq2QtXREewkbBosR0F7UteTC1E6Xu3kiaJLYmRQMRhD2V7hkaPibL6alorATUTKCro6HaMN0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=061a643c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PT1S3ibaOqxKEepMdoUF856uAk8bx6AWS5qD1OcLBskvsqAPhYdmUJc3cBFgtP2nnaYn3yUY1Gfsk6jCKLZjanibvQ2P83Ml8h7Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最让我惊喜的是，Managed Agent 它通过对原版的仿真人模特三视图进行手绘风格化重新绘制，不仅保留了原版模特的形象特征一致性，也成功通过了 Seedance 2模型的人脸检测。

据说今年上半年当时 SD 2模型禁止真人人脸作为参考图时，很多专业的AI短剧团队就是将仿真人参考图重绘为手绘或彩铅风格再作为参考图输入，从而绕过了 SD 2模型的人脸检测，能成功生成仿真人风格的视频。

这就是 Agent 安装了 Seedance 模型 Skill 的作用，让 Managed Agent 不仅精通如何使用这个视频模型，也学会了如何巧妙地绕过该模型的限制。

全部视频生成完毕后，Managed Agent 还非常贴心地把所有视频片段打包好上传至网盘供我下载。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=9afaa88d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQVTupceictLmlicbO0FGZnjr1s2uYCBQdARn7w8rAjxUicmmAjRQXia5JemCibibAehpbEFwxlK8ibjuJGKia0b4OTupVKfXf9Cy7JzRw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f38e306b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQy9KIeBhUQTQomjicdMxGlvGdYE59uyCvIcCmjKapPSepF5ISnI0ZKbFia1xV8yKzP8yWX3AnZibQyGJiapz39kh5Ou6re9ZZwPIU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最后，我再让 Managed Agent 生成一版 「爸黎世家・PAPACIGA」的品牌设计图。最终我选择了下方这一版作为视频中露出的品牌图案。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a38cc73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRBJMFkLXBLppg7arC874NYhKf3OQPqP2VWdfNzfFicJAqic4jAwXANG9IQjAvdOMdBFIbuwINX37roH9A3H63iaCAJvtZxFbwVoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d80ad576&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PR34CVHY0W3MXGuoxvia9W6WFbprr5jhuibLf1ibq7OiasufjJ75Ywmiaumic7mauDXiayyPdcfelmvMX6E6ib2KkUdPNQKvRpyg74gdgs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以上就是本次我使用 Seedacne Managedd Agent 进行完整创作过程。

最后再对产出的视频片段经过简单剪辑和配乐后的成片是相当不错的，很好地复刻出了奢侈品广告质感和诙谐幽默的错位观感冲突。

制作这部广告片的整个流程都是由 Managedd Agent 引导我进行的，包括所有的生图、生视频提示词也都是由它自行设计和创作的，全程我完全没有手搓提示词，只是在对于 Managedd Agent 的产出物没有达到我的预期或需要调整时，我用大白话提出了一些调整方向和参考内容。

我觉得火山引擎基于他们在 Seedream 和 Seedance 这两个国产 SOTA 模型的优势，设计的这款 Managedd Agent 很好的实现了降低普通人进行 AI视频创作的门槛，大大提升了AI图像和视频创作的效率以及减少了抽卡概率，尤其是它较好地解决了参考图清单和分镜脚本设计这两项对于普通用户来说比较难上手的创作环节。

不过这次创作测试过程中，我也发现了一些问题，比如由于与 Agent 的交互过程仍在聊天框中进行，使得创作过程中我想要整理和指定选用图片或视频素材时就比较麻烦，如果能把 Managedd Agent 接入咱们常用的自由画布中调用，相信能给AI视频的创作提升更高的效率。

好用的 Agent 也需要搭配适合的工具（客户端）才能发挥出它最大的作用。

另外就是如果是在火山官网与 Managedd Agent 里进行，聊天记录中的图片和视频素材只能保留24小时（超出后失效），所以如果是日常使用还是建议小伙伴们接入自己本地部署/云端部署的 Agent 工具中调用，就能避免生成的临时素材失效的尴尬。

如果你也想先试试，可以登录火山方舟，在 Managed Agents 中选择 Seedacne Managed Agent，按使用指南就能用起来啦！

我是袋鼠帝，一个致力于帮你把AI变成生产力的博主。我们下期见～

**能看到这里的都是凤毛麟角的存在！**

**如果觉得不错，随手点个赞、在看、转发三连吧~**

**如果想第一时间收到推送，也可以给我个星标⭐**

**谢谢你耐心看完我的文章～**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=00be7be9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzE4NjU5NA%3D%3D%26mid%3D2247522693%26idx%3D1%26sn%3D5fa464a0bea7832a5720453bde07fc60)
