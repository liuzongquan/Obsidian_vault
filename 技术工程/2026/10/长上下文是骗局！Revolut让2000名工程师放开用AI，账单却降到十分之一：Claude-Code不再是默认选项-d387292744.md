---
title: "长上下文是骗局！Revolut让2000名工程师放开用AI，账单却降到十分之一：Claude Code不再是默认选项"
source: "51CTO技术栈"
category: "技术工程"
score: 76
published: "2026-10-30T18:10:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943565&idx=1&sn=a9f8a292f007b3f0a9b951ae0f9ece9e"
tags: ["Revolut", "自托管GLM", "成本降至1/10"]
---

# 长上下文是骗局！Revolut让2000名工程师放开用AI，账单却降到十分之一：Claude Code不再是默认选项

Revolut为2000名工程师把日常编程任务转给自托管GLM，账单降至原Anthropic与OpenAI的十分之一。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943565&idx=1&sn=a9f8a292f007b3f0a9b951ae0f9ece9e)

## 内容

原创 姜篇 2026-10-30 18:10 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ba989ece&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJcuGXa26AUsMVtZzx4ia8hr3ib7WzEwpnvQm37MIyK54CBWRrhf0zz0CdJlZicCHPE0jMUBCUibF7PibNdrkuC0YXMXs30jD1zkFA8%2F0%3Fwx_fmt%3Djpeg)

David Abitbol：有工程师每月花1000美元，也有人花到1万美元。我们只好先设预算上限。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6a4647d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE0kIP9qbF1iaY7EoZpaic6IojvbXibd5ZGiatxmjtibQRcVbGAPM9Ijvp66yQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=34713ee6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZhxqo7xEfgJZTT6GlRF9gwaWPNia596lX4s1coVRyUYZ7Dib74MBkVLxcMlZMq7qu2jOAlcMKd5pEo0n9OnSnw71V4HpqpoRXJibS4ibzf6Bpgk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

编辑 | 姜篇

> David Abitbol：有工程师每月花1000美元，也有人花到1万美元。我们只好先设预算上限。

> David Abitbol：现在这张账单，大约是过去付给Anthropic和OpenAI时的十分之一。

> David Abitbol：工程师的卡点未必在写代码。让他们少花时间翻邮件、处理Jira和Confluence，也能加快交付。

说这话的是Revolut的AI运营负责人David Abitbol。

面对约2000名工程师，公司没有靠继续压低额度控制成本，而是把日常编程任务转给自托管GLM，Claude Code和Codex仍可用，但不再是默认选项。

David展示的配置用了56张B200，混合Token成本约为每百万0.30美元。GPU没有增加，首Token等待时间却从14.26秒降到1.68秒。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6cca6dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIT4j9ibuicv6GGhckAkXZricnB28qWVXM2ibGlMk7Pq1OoSgZZg2ib8jkjm1tticib0WW0ZVSSK3eC7zibasFWc01XgHbINFovDojBMWQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*David谈早期高额花费与严格额度*

下面按David的演讲展开；数字均是他报告的Revolut内部数据。

## **Claude Code刚推开，账单就把额度卡住了**

David先展示了一张覆盖约2000名工程师的内部曲线。图里有两条线：一条是编码时间，另一条是交付周期，也就是工程师接到一个功能，到代码合并、准备部署之间隔了多久。他关心的是后面那条线有没有缩短。

Revolut早先用Gemini帮工程师查资料、读文档。后来团队推广Claude Code，花费很快变得难以预测。

> David Abitbol：我们看到有工程师每月花1000美元，也有花到1万美元的，但没看到相称的回报。所以最初推出时，我们设了严格的预算上限。

预算上限控制住了账单，也给工程师传递了一个信号：Token很贵，先留给最棘手的任务。查一份旧文档、理清Jira里的来回讨论、从邮件中找前因后果，这些零碎工作仍由人自己做。

> David Abitbol：我们接着问，能不能用低得多的成本，给工程师足够的Token，让他们不必带着“花钱的负罪感”使用AI？于是我们开始看开放模型。

他之后又说，额度松动时，工程师不必再把Token留到季度末，或者只在最难的任务上才舍得调用模型。模型能否进入日常开发，价格本身就在决定。

## **把GLM当日常选择，前沿模型留给例外**

Revolut从2026年4月前后开始自托管开放权重模型。最初在团队里跑的是GLM5.1；David展示当前配置时，提到用56张B200服务约2000名工程师，运行GLM5.3。

这里的“自托管”是把模型放在自己选择的算力上运行。权重可以自行部署，GPU和运维仍然要付钱。

> David Abitbol：现在开放模型是Revolut的优先选择，账单比较平稳，月底不会突然冒出一笔吓人的费用。我们当然还用Codex、Claude Code，最新模型很强，只是把它们留给更适合的特殊任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd92dd0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJtQiabxXrmdo4mibPyIiaqXJokWBUmud3czL86VsJI1NHe9XElx1WCefEZ2KnYOzmjB6AibkTQqF7BRzG3gRpyWLMnXdG6V5JCPxc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*David解释Revolut的模型分工*

演讲幻灯片还写出几个运行指标：约2000名工程师、首Token尽量在3秒内出现、互动速度约每秒200个Token，以及每百万Token约0.30美元的混合成本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e0d1875&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FZhxqo7xEfgJDRIFL8bWVK3nN2FHMrvraQkRhEkr6YfmtpZa0z5QiaOLe7dicOfKibEN5cYlAduXVKwfWIuwZvu6kHibbEChnfvwjHkPAUROnwvI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*原演讲的指标页。要点：56张B200服务约2000名工程师；首Token目标低于3秒；混合Token成本约0.30美元/百万*

> David Abitbol：自托管GLM后，我们算出的混合Token成本是每百万约30美分。现在这张账单，大约是过去付给Anthropic和OpenAI时的十分之一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c3f49ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIEC28NwYC6SIb7cPVzDvoP8zzXr07cE0E0Swc124IwRnSRx0OKIPttgCmk5ZwDXxFjI4ot1JWGwcHChpMkSm1lMaAzT6KGzHE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*David报告Revolut内部的账单对比*

这也不是“换成便宜模型，就能直接省90%”。56张B200要花钱，机器也得有人维护。

David给出的，是Revolut在自己的使用规模和部署条件下算出的结果。

## **GPU一张没加，先把等待时间压下去**

自托管之后，工程师会碰到另一个问题：模型便宜了，等它开口却要十几秒，也没人愿意反复用。

David说，他们把首Token出现的时间作为重点指标，目标是3秒以内；超过5秒，抱怨就会涌进他的Slack。每秒生成约200个Token，对当时的互动任务已经够用。

工程师习惯常并行启动任务，稍后再来看结果，不必一直盯着屏幕等模型逐字输出。

> David Abitbol：如果只是买来GPU，把模型权重装上去就开始推理，性能会很糟。你怎么设参数，取决于工程师真正发来的请求。我们得先把现有机器调好，而不是立刻加机器。

他拿出一页调优曲线。迁移阶段，首Token等待为14.26秒；稳定配置阶段降至1.68秒。同期请求量上升，图中报告每秒请求数提高76%、首Token延迟降低88%，GPU数量始终是56张B200。图里的两个时间点对应迁移中和稳定后的状态，并非一次单独调参的对照实验。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0489cc6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJr1FeOMzwnx0feQMGZR5slPfwfUxlICUHWMfUBBGicic83noBBtAwpGFuUiaX8ldAsFnUuDFr46Hiaqcia6REXgv3fleibYA6Nqxq2Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*David强调调优期间没有增加GPU数量*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebd1f71d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FZhxqo7xEfgK5OT6XWiaI2UutXsFhrsYr7ggShPDhG4asDD2fQ48n8pS7Qud5wUcvaGqGIEP6puAwfytcUqJjvAQibA8u8oTlGLoh6syhAz2HY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*原演讲的性能曲线。要点：同为56张B200，每秒请求数上升76%，首Token等待从14.26秒降到1.68秒*

## **百万Token上下文，David说先别开满**

讲到调参，David直言：长上下文是个“骗局”。他在反对什么？

> David Abitbol：模型即使支持百万Token的上下文，也不意味着每个编程任务都要按这个长度来配。你得认真看实际请求需要多大的上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=090ddd65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIntEzFTdvQkEM8qV9WmndmZD9giaATfmavXic6IblF7eJiaIRn459Hl1Zf3JssAcQbB3e4icNK6BQz15mt4qnWDxHP9n1vuqUrD6c%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*David提醒不要只看模型支持的最大上下文*

模型处理更长的输入，需要在显存里留出更多空间保存中间状态。给每次请求都预留超大的窗口，同一批GPU能同时接住的任务就会变少。David谈的取舍是：根据编程任务实际使用的长度设窗口，再看缓存能否复用那些反复送进模型的代码上下文。

量化和并行方式也在这笔账里。他提到，在自家的Blackwell硬件上使用FP4；一个大模型的权重即便能塞进4张GPU，若留给KV缓存的空间不够，实际负载下反而可能需要8张。听起来像是“多用卡”，目的却是别让显存被权重占满，导致并发请求排队。

这些都是Revolut那套模型、设备和请求分布下的选择。David反复强调，先看负载，再调配置。

## **写代码的模型，没必要顺便负责看图**

自托管的主模型侧重文本编程，有的任务却需要读设计稿或识别图片。David没有为了让一个模型包办一切，改用自己认为编程能力更弱、但能看图的模型。

> David Abitbol：我们会保留更适合写代码的模型，再想办法处理图像。可以让本地路由器把看图的请求转给Gemini等视觉模型，主要的编程任务仍交给GLM。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=008c9f3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZhxqo7xEfgLUzXSETNQjic5bkKPNk8zqA2WXPSFGyrpJck54fibt9EXjPJVOYtkfJtD25VeSuCaaic0nX6nLGOZE30V84nubvpX7Guc27rMqzQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*原演讲把生产环境分成文本模型、视觉模型与工具入口*

接入端也不能让工程师换一套陌生界面。David说，他们使用兼容OpenAI接口的服务，让自托管模型能接到OpenCode、Codex等编程工具里。工程师看到的还是熟悉的工作入口，背后调用哪一个模型，则按任务来分。

这样，工程师不必为了读一张设计稿，就把日常编程也交给不擅长代码的视觉模型。

## **Token便宜了，节省时间的地方变了**

回到开头那张曲线。David口头介绍说，采用自托管模型后，编码时间改善约60%，从接手功能到合并待部署的周期改善约70%。但他的幻灯片又把交付周期改善标为60%。两处口径不一致，不能拿其中一个数字写成已经核定的统一结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c30e106&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZhxqo7xEfgI3nnicqgN8S8mbLRLBqDhacFaNL56va7HYLoiacF0okmc9yum69LbaialYr8HQWNbCmRsnqNvtnA9zSGV3SQmj7aZAqdfavqUWJw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*原演讲展示约2000名工程师的编码时间与交付周期曲线*

他从曲线里读出的变化倒很容易理解：工程师一天的工作，不只发生在IDE里。找一封旧邮件、看一段Jira讨论、翻Confluence里的历史决策，这些事分散在写代码的前后。AI便宜到可以随手用，才有机会帮人接走这些零碎步骤。

David Abitbol：我们发现，工程工作里的卡点不一定是编码。你可以少花不少时间翻邮箱、处理Jira和Confluence。额度宽松之后，工程师才会愿意把这些任务也交给模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef5fdef1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJHjQASNXHZ6dTv8aqUXiaJZ25uuVLO0fUE4In3ltGa5wRGV0ibzJcf3H0QnTDPEA0BH1FZPuJVetlZwLvrRyJRblRO6jqq49DYw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*David谈工程师在编码之外花费的时间*

这仍是David对内部曲线的解释。演讲没有提供排除其他变化后的对照实验，不能说交付周期的改善全由GLM或自托管造成；可以确认的是，Revolut把编码时间和交付周期分开测量，没有只拿“写了多少代码”衡量这次投入。

## **写在最后**

56张B200不是多数团队的起点。看见“账单降到十分之一”，也不必马上去排GPU采购计划。

先导出一个月的编程Agent账单，看看哪些任务每天都在重复调用模型，哪些只在疑难问题上偶尔出现；再量一下工程师实际要等多久、请求通常塞进多少上下文。高频任务和少数难题能否分开跑，决定了便宜模型有没有用武之地。

Revolut最初用额度控制成本，工程师便开始攒着Token。后来账单、等待时间和工具入口一起变了，他们才敢把查邮件、翻文档这些事也交给AI。对开发团队而言，省钱只是起点：省下的Token，究竟让哪一段工作真正快了？

参考链接：

<https://www.youtube.com/watch?v=Ok6QdZHCcI8>

`——好文链接——

“界面已死”喊早了！谷歌CEO皮查伊谈Agent时代的界面：Agent替人办事，但是屏幕还得留给人

造物主权限已到手！谷歌重磅发布Genie 4，真正的交互世界来了，大型语言模型的消亡正在逼近？

npm创始人认为AI正在改写工程师这份工作：程序员的下一个瓶颈已经到来了，未来的资深工程师来源堪忧

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d52b63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJo8IcibL07wriaiaN0t4iaYt405QJQd52S3ibRhia2KIgKORYE0Fibf2smpbtn7vlCWnC9qiaXkOggBurrHtVqM78x2BBrQpCP5bO3UyQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a648489b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE08WAbJJdTMja6PvLXj2wheGNzev6OjG8Csq3SHErQQICIXKiatydK3xw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)`

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d2ad4a7d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODI5Njc2MA%3D%3D%26mid%3D2655943565%26idx%3D1%26sn%3Da9f8a292f007b3f0a9b951ae0f9ece9e)
