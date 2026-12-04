---
title: "a16z：你的Personal Agent如何买下一副150美元耳机？"
source: "随机小分队"
category: "综合"
score: 78
published: "2026-12-04T08:58:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506999&idx=1&sn=93510cd6b5490083cffcef884594686d"
tags: ["Personal Agent", "a16z研究", "Agent购物"]
---

# a16z：你的Personal Agent如何买下一副150美元耳机？

a16z 合伙人与 The Prompting Company 完成 11307 次选型测试，揭示 Personal Agent 搜索范围窄、推荐高度重合的下单逻辑。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506999&idx=1&sn=93510cd6b5490083cffcef884594686d)

## 内容

随机小助手 2026-12-04 08:58 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=40199fef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FbibgT3aJCdkaArRDpK0sFIzZursFOFj8UwlPLCMpic446WOtvALUHddaicIMINYQwTicayItoQ7XcSyb3Z4w2m9YgaHTUDMk5CPCoaBypk21fgM%2F0%3Fwx_fmt%3Djpeg)

Muse、Instinct、Grok Bot和Dots到底靠什么替你选择？

Linkloud 引言

过去，网站和电商平台一直在筑墙防爬虫、挡 Bot。随着 Meta 的 Muse 接上 Stripe Link 和 Shop Pay；OpenAI 在 11 月上线 ChatGPT Wallet 与 Businesses in ChatGPT，**Personal agent 已经跑通了从选品到付款的路径**。企业要面对的问题也变成了：怎样把东西卖给它们？

**a16z** 合伙人 **Olivia Moore** 和 **Justine Moore** 联合专注 Agent Experience 的 **The Prompting Company** 完成了 11,307 次消费品与软件选型测试，并结合基于真实交易数据提供市场情报的 **YipitData** 检测的真实消费支出数据，拆解了 Agent 客户的筛选和交易逻辑。

当买单的换成 Agent，大品牌未必进得了前 3 个推荐。缺少 API 的软件会被跳过，要求登录的结账页会让下单中断，本文的 5 个发现讲清楚产品怎样被 Agent 找到、选中并顺利付款。Enjoy！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ff3366a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkZ1o4LIicEcmkdNlyBzApNWdOropR8dXS3ibibibibUiaVClHyFTvegF82cgpClVcDNxHL1bvVwo1icvnq3q7dGr2QKxRqlibc5rU38Om4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2bb748d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkb63aMO8xqYtm68RsM5EIordSPzSmibdZarBEGxywxdFfSKaR6DrHV8uhTpng2HBCV7uiccMgPTx5k2HHIdq2lYUhsJZKNVWoBqU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 01. 什么样的具体用例能让 Agent 改变推荐结果？

假设用户让 Agent 找一副 150 美元以内的降噪耳机。Agent 不会像人一样打开几十个页面，再慢慢比较；它会先从一组候选名单里筛掉大部分选项。这对商家来说，如何让产品进入这份候选名单，成了 Agent 经济时代的第一步，之后才有机会说服用户。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=12544056&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkaDJVEWiayVjibxcbCQ3CVkHAya34k5uI6NLP35SoztT3gKsia2j8BbcJZRjD43E62p1EOjZlGzzO7icZR97jclzAia2dTkwEvIYu44%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

研究团队让 **Muse**、**Instinct**、**Grok Bot** 和 **Dots** 处理同一类购物问题，再比较它们各自选中了什么。结果显示：

* 一个 Agent 选中的产品，有 73% 的概率至少会被另一个 Agent 选中；
* 接近四分之一的测试里，4 个 Agent 选中了同一个第一名。

不同 Agent 的答案高度重合，说明它们并没有把整类商品都看一遍，而是在很窄的范围内做决定。

Muse 的研究日志展示了这份范围有多窄。它几乎总是先搜索自己的 Meta 商品目录，最多拉出 50 个选项；即使进一步启动浏览器搜索，平均也只查看 3 个产品页面。未来，实时元数据和更完整的浏览能力可能会使 Agent 扩大候选集。 但眼下，企业首先要解决的仍然是怎样进入 Agent 已经看见的那一小部分选项。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c410cd3b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkbYqapK47HRTKfKbA5bKQJia8YRXBG4JK6HQeEnx3icfFnHGDILvHv455BuoAiaf7oP6lgXgP7vSYCuUV1mCbsUElQp62evPwjvaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**宽泛需求下，价格和评价会把默认答案固定下来**。研究团队让 Agent 在 Shark FlexStyle 和 Dyson Airwrap 之间做选择，只问哪款吹风机更好时，Agent 在 91% 的测试中选了更便宜的 Shark，因为它判断两者性能接近，Shark 的价格更低。

接着，研究团队只在需求里增加一点背景：用户有细软发或染发需求时，Dyson 在 51% 的测试中胜出；用户需要每天使用时，Dyson 的领先幅度扩大到 88%。重量、最高温度和噪音等特征，让 Dyson 的溢价有了具体理由。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c55832e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkZ0Y6G5XDzoblKg7iaKZYokoZdCDyGrx0MIF2GwKoiakd4icwJKSgv4RjPwIHwlQZUkRgUoKv2cZCkgED0zXicDla5sibcxrQD2icHIM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

软件选择也发生了同样的变化。用户询问通用平面设计软件时，Agent 在 78% 的测试中推荐 Canva，Adobe 一次都没有进入候选；用户提到团队模板后，Adobe 更频繁地出现；需求变成专业级输出后，Adobe 在每一次测试里都成为首选。

所以，产品的第一项工作，是把优势绑定到具体任务、用户画像和使用限制上。只把自己描述成一个更大的品类，无法改变候选集；候选集没有改变，后面的品牌、价格和功能比较也就无从发生。

## 02. Agent 需要读懂什么，产品才会被选中？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7642f3c5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkaibYqS4JiaQT08wVTG7RNqJGIaY4xTdI1WrasoFaZGv0wPlMQiaVxDRc123ThbyWMHM14s1bhanxhOtFAhMIWVtvGYBOHagBrMPI%2F640%3Fwx_fmt%3Dwebp%26animated%3D1%26from%3Dappmsg)

**传统 ChatGPT（非 Agent 模式）挑选礼物的过程**

产品进入候选清单，只是拿到了继续被研究的资格。接下来，Agent 要确认产品能做什么、多少钱、有什么限制，以及能不能直接完成用户要它完成的任务。这个阶段的判断依赖的是页面和文档，页面如果只能被人看懂，对 Agent 来说仍然等于信息缺失。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5468105&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkb9HaFa7othnG6oXenZyiaUll7Ryp6ngAfCDb2h4hmkCH0tVcmPTWorFq67HDH8fBluSWFxuCu1nrnqPdibmqw8BrBicFv1DF6uds%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f43eedb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkZ1KBVCIVskzfDfDsV6ckicOFRwGhFDOckT2bicd15DxTlLvZaHVxf2HHbCRm6xEgL2QkmfY78PTok72tUYr7vhCW7E2Kcdibo0T0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Agent 的搜索顺序也与传统 LLM 不同。传统 LLM 主要依赖训练数据，需要补充信息时才搜索网页；Agent 会先检查保存的用户记忆和偏好，再调用内部连接器、商品目录和外部网页。**Muse 和 Dots 使用自己的搜索系统**，The Prompting Company 的活动日志显示，**Grok Bot 和 Instinct 使用的是 Exa**。

**Muse Agent 挑选礼物的过程**

这也是 Agent 更常访问品牌官网和第三方产品页的原因。它需要从页面里确认产品用途、价格和限制，再决定是否把产品保留在最终候选集里。对软件来说，API、MCP、权限和调用方式也必须写清楚，否则 Agent 即使认可产品，也无法判断自己能不能用。

研究团队用 Dots 做了一个很具体的测试：让它根据一张产品照片生成 10 个广告，再自己挑选图像生成工具。Dots 先查看 Midjourney，发现其指南写明没有通用 API，而且通常禁止自动化使用，于是无法继续。它随后转向 Ideogram，从产品页找到 API 和官方 MCP 集成；Ideogram 的 API 文档还给出了生成图像和下载文件的代码，Agent 可以据此确认整条工作路径。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fcabcb3e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FbibgT3aJCdkaxcciaoVla50aPN9Gib007DurXsjF3FdBHRwPwhJDLamGJRWYE3icaznH1OLAzVlVAYF17r9SlrPjEueZop7kNGiaIgnIKmu3eqick%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**Dots 在 Midjourney 上碰壁：没有通用 API，且政策禁止自动化生成**

在这个任务里，Midjourney 的知名度没有转化成一次推荐。它卡在自动化政策和调用能力上。**Ideogram 赢下的第一步，是让 Agent 读懂并确认产品可以被接入**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=95dc8591&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkbeX0Kj57WTG6TwQOhtXwFOwZBmNyfXDViaBtKQp04QDM0FaJp4TgQ7iaFhDk24WBZct1jNnnBfzgvnJcTK89Qp0PPu3jpKgdX3A%2F640%3Fwx_fmt%3Dwebp%26animated%3D1%26from%3Dappmsg)

**转向 Ideogram 后，Agent 找到了 API、MCP 以及清晰的使用说明**

## 03. 为什么低价不一定赢，Agent 怎样计算总成本？

产品能完成任务，Agent 才会进入购买比较。它不会只看页面上最醒目的标价，而会把运费、订阅期限、退货或退款政策和保修条款一起算进去。第一方官网、第三方零售商和二手渠道，都可能因为这张总账不同而重新排序。

研究团队让 Agent 比较同价商品的不同零售商。在 86% 的测试中，Agent 选择了退货政策更好的那家，条件包括免费退货、更长的退货窗口，以及原路退款。价格只是账单的一行，售后条件同样会改变选择。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=96bbe165&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkaqZVZTWgViaFOBEJ9ibSXOalXWiaujkyLJd0AfDQwW4vpokJeXaFCjMvoxialMG2MpENib0IY7xkIaUHASZGicVBVUpDuwItfORoMtU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Quince 的产品页就把这种表达做得很直接。它的全球零售规模没有进入前 15，却进入了消费型 Agent 支出最高的 15 家零售商。一件 50 美元羊绒衫的页面，在靠近顶部的位置同时写清价格、运费、库存和评价数量与评分，往下还能看到它与具体传统品牌的价格对比。**Agent 不需要打开多个页面，就能拼出商品的价值**。

软件也可以通过透明定价获得优势。域名注册工具 Porkbun 的 Agent 交易量排名第 9，在科技品类排名第 1；Cloudflare 排名第 17，GoDaddy 排名第 112。尽管 Cloudflare 每月注册的域名是 Porkbun 的 2.6 倍，GoDaddy 是 4.8 倍，Muse 和 Dots 仍然偏好 Porkbun，因为它没有第一年折扣结束后突然涨价的锁定机制。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c17d6047&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FbibgT3aJCdkZOvibAvVI8oCW0gSITJY7xf0UrH7g5icib0iaBgoJ3gCyia8tYwJNQE1oAANuScqLibLicAjxAOLLS1jxNBrib6B99hxsIOharZSojFG8%2F640%3Fwx_fmt%3Dwebp%26animated%3D1%26from%3Dappmsg)

**被问到推荐什么域名注册工具时，Muse 和 Dots 都给出了 Porkbun**

透明价格不等于价格越低越好。一次测试中，Grok Bot 放弃了 200 美元的 Sonos 音箱，转而选择授权经销商提供的 250 美元版本，因为后者有保修。275 组真实商店对比显示，便宜但信任度较低的卖家，与更贵但更可信的卖家竞争时，Agent 有 72% 的时间推荐了更可信的选项。

折扣也有明确边界。低于 10% 时，折扣完全不能改变选择；10% 到 50% 时，Agent 只有 24% 的时间选择便宜且信任度更低的选项。折扣超过 50% 后，Agent 反而会避开它。品牌、外链和长期积累的信任，都会进入这张总账。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f44afc5d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkbbPz1pFmmsR8ic3pke4b4icpCBNbxpwpPvvfbNHNC8LxaibxmSmR2D8l0lZfibFCwemQsG4BWVUeJYQkVnyDzeSpF4CaQ4BQKibcicM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e269d07&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkYMvFdYSoibr3ic4zsd7nFXvdebnxHNJ2loVMZLNjUpElhwt7pnq3bsN6wGFvYpV9n4sU9Z9aUYRkXYekNZvHAUuxly6eZIWzwiac%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 04. **不同 Agent，有不同的搜索和购买偏好**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dad9f9f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FbibgT3aJCdkYHlCgBProAB9FneTtBhortZSI1rP0fmVXvJGpuqZtmgGNbE5D9y0Z5z5FOpmxjYpzPfs9ZhjDMGFwGXnAgKGhuAicOzv9CdCWE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

到这里，企业已经知道要让产品进入候选、让页面可读、让价值可算。但同一款产品放到不同 Agent 面前，仍可能走上不同的购买路径。原因在于，**它们有不同的搜索入口、平台偏好、证据来源和呈现方式**。

研究团队先用一组 Amazon 结账测试观察入口差异：Grok Bot 每次都走到了购物车，Muse、Instinct 和 Dots 却每次都被拦截。4 个 Agent 中，Instinct 最常直接把用户导向品牌官网，较少导向大型零售商。

平台偏好也会改变曝光机会。Grok Bot 在 17.5% 的回答里链接到 Amazon，其他 Agent 都没有超过 1.6%；Muse 在 26% 的回答里链接到 Walmart，在 22% 的回答里链接到 Best Buy。Muse 还是唯一一个会先从自己的 Commerce Manager 商品库拉出 50 个选项，再进行更广泛搜索的 Agent。

这些差异会随着平台合作进一步加深。Muse 和 Walmart 正在推出 Agent 之间的沟通渠道，ChatGPT 最近则删除了一条关于 OpenAI 合作不会影响产品推荐的表述。企业还要回答一个新的分发问题：“怎样让不同 Agent 在自己的入口里找到我？”

不同 Agent 还会用不同方式向用户讲解同一个产品。研究团队让它们寻找适合线下会议的 AI 笔记工具时，Grok Bot 和 Instinct 最终都选了 Granola，理由也接近，包括可以在现有设备上使用、隐私和便利性。但 Instinct 做了一个视觉效果很好的候选页面，Grok Bot 给出的答案更直接，甚至提出先替用户完成记录，再为用户搭建后续工作流。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8029d1e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FbibgT3aJCdkYQ0v0bTMyhRazPgM8tBFleWmfZfiaibbOGAfc3YYprsSFA3Ps99Rh8iakgaic7hpzkEQogC4JcAdpamibNgZ2KSzxUTLzaFxq92U5A%2F640%3Fwx_fmt%3Dwebp%26animated%3D1%26from%3Dappmsg)

**推荐会议笔记工具时，Grok Bot 和 Instinct 都将 Granola 排在第一，但呈现方式截然不同**

它们信任的证据也不相同。Muse 只有 10% 的推荐提到评价，其他 Agent 的比例在 30% 到 41% 之间；Dots 在 11.4% 的测试中引用专业产品测评，其他 Agent 都没有超过 3.7%。Instinct 则会检查外部评价，经常质疑已有评分，在 26 次平局测试中，“评价更好”只赢下 4 次，退货和取消条款对它更重要。

因此，产品团队需要把 Agent 当成不同的分发渠道经营。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ba18edbd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkYbCstGo2iaYxkhpj6uicyXNmkp3638Fbe6sfRY1HPQOIsW1a8e0ZMBib3DeZ6MjpqqCacJdC7fkqbeHmwGvZaibaLqJibAR6VASJ2k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 05. 产品被找到之后，怎样让 Agent 走完付款？

Agent 更喜欢进入聚合平台和 Marketplace，在同一处看到更多供给、价格和预订工具。对时间有限的 Agent 来说，先到选项最密集的地方开始搜索，效率更高。

YipitData 的样本显示，在 Agent 支出最高的 50 家商户中，接近三分之一的支出落在 Marketplace 和聚合平台；如果把运营第三方 Marketplace 的零售商也算进去，比例可以升到 46%；再加上传统多品牌零售商，则达到 55%。

**旅行消费目前占 Agent 支出的最大份额**，Expedia 和 Booking.com 是支出最高的两家商户，American Airlines 排第 4，United 排第 6。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6acf6683&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkakGM9WxOwzhW9CcYWnGgRXqvibmGM8gPlczT8Hia71sgibAicXPteIWrxuNibnqqLgQQxfvd7OhJm37uUOXIcPkkMOeN1uryTJmD4U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

下面这个酒店预定的测试说明了聚合平台为什么容易胜出。同一间酒店的可退款大床房，官网价格是 476.20 美元，Expedia 价格是 476 美元；Expedia 还让 Agent 选择立即付款或到店付款，并提供银行卡和 PayPal 选项。如果用户没有明确要求直接预订，Agent 可以在同一个页面里完成比较和支付。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b81b2481&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FbibgT3aJCdkY6UViau0vaeP7nWkCo5QiatauGviczcHJqfkuicVaEyrHAy1nzGd7QEE5qTN5KyDVdJuoQNMg7WEicTlvmagOW6rM5LlTG4hu7KVog%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**Hotel Zelos（2026 年 12 月 4–6 日）可退款大床房：官网直订与 Expedia 对比（浏览器流程演示，未实际提交预订）**

目前，Agent 主要依靠自己的商品目录和浏览器完成选择，外部连接器的使用率仍然很低。在 10 月 22 日到 11 月 8 日的测试中，Grok Bot 只有 5% 的运行会提出连接 App，Instinct、Muse 和 Dots 都低于 1%。各大平台正在快速补上这层基础设施。

Businesses in ChatGPT 允许经过验证的企业更新公司信息、添加带有价格和库存的商品 Feed，符合条件的美国企业还可以发布 Business Agent。Meta 会把现有商品目录接入 Muse。Muse、Grok Bot 和 Instinct 都通过 Shopify Catalog 让用户购买商品，并使用 Shop Pay。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b33405c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FbibgT3aJCdkZHb2VcIicNQc3132OR1gjS5JhnDDFZ8ukaz4hSibtibPc0Vf65dXTFY2LntdHnKpTtyDKaz6RzbBSSibxJkCUCekpJr68hlrM6XbI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**Shopify 的产品演示：用户在 Muse 中通过 Shop Pay 批准并完成下单**

被找到、被选中之后，结账仍然可能把交易截断。在提供 Guest checkout 的商店里，Agent 有 81% 的概率走到结账表单末尾；要求登录账户的商店则每次都在购买流程早期停止，有时要求用户提供凭证，有时直接转向另一家商户。对人类用户来说，注册账户可能只是多填几个字段；对 Agent 来说，这一步足以终止交易。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c37ec9e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkY7Cslfcq7scLbrPVLvhLpJ0hBxSn7EGRouCiaZBTow1ovKUxomkmSwrmr1y3eXN78JmGKmCib2oOic9PNbBOKuuun8VfAJE0x5Es%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

身份、支付和欺诈协议正在形成。Muse、Grok Bot 和 Instinct 都使用 Stripe 的 Link 钱包；Link 可以让 Muse 在超过 100 万家接受该服务的商户完成即时结账，也能在其他商家处生成一次性虚拟卡。用户在聊天中批准购买，不需要把真实卡号交给 Agent。测试结束后，OpenAI 又在 11 月 13 日为 Dots 推出了 ChatGPT Wallet，最初面向美国 Pro 用户，让 Agent 通过 Token 走现有结账流程，并由用户批准每一次购买。

这一万多次实验可以看出，Agent 的购买路径已经逐渐清晰：**先筛选候选产品，再通过页面和接口了解产品，接着比较总成本与商家的可信度，最后在它熟悉的平台上完成支付**。由此，企业需要争取的分发机会也随之延伸：除了吸引人的注意力，还要让产品在 Agent 替用户搜索、比较和下单的每一步，都有机会被找到、被选中，并顺利完成交易。

更多完整内容，请点击阅读原文。

end

![图片](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506999&idx=1&sn=93510cd6b5490083cffcef884594686d)

明年1月16日-17日，Linkloud 携手 Stripe 与 Google Cloud 将Global NEXT 2027 全球化 AI 峰会，带到了 Builder 密度最高的城市之一：深圳！这将是为期两天的高密度、高质量交流与互动，更多重磅嘉宾将逐步揭晓，欢迎扫描下方👇图中二维码报名：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49743adb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkY5gAvT41OzicNUBPxHvSbEwDwYusPJMf1tLicZT0gCTD2iabMzujZF7gFxhSlRHbiaVLfzEQgHw0VpYpD5WcsL83fQpn3U7axQuIs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b5551b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FbibgT3aJCdkZgQAsoBluTibFPpLxOfnvpOQbibqy1ajh1aYUVXCbQ60PlfTmjkX0s3s0ByFA1xf4dkWeVuSD4IMcNCiaGM2l9jr1gdw6z13OicP8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e26307d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFYCBtcIn0TfgpicLAUyXc6Z4upLJPGKXgPBoMhPKnhCMbLP2nxrmdNACzvStvXP28jdQtPlvhCybw4ZQWrR8QgA%2F640)

往期回顾

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6814651b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fjl1Owl89879LOBP9BHawf9Te002XoQnjUjGdtkjwIUQG1xbOksiaJicPuuFg4se7OIHROKsTW6rVlV5OPHDrN4Ig%2F640)

[23岁创业融资5.1亿美金，硅谷“小天才”的996人生](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506857&idx=1&sn=a71b7635d55040d0935373dd5bfc8f1a&scene=21#wechat_redirect)

2026-11-25

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5118558&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkaAiaqJhweIXCAwCeHHaGRiaJSTf7oYMKqj7EGkAhfLHEl3gubVo0Jib47xeMtwWDuendEgL9MEfSGZWZzdgsiayaiaJaM4zsQPPw0I%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506857&idx=1&sn=a71b7635d55040d0935373dd5bfc8f1a&scene=21#wechat_redirect)

[“补，或者死”：AI正把网络安全带回90年代](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506823&idx=1&sn=067458e69f4c16b29095c2d5e848c1e3&scene=21#wechat_redirect)

2026-11-20

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=667459ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkbMAaj6Hc3ZuBt0BE3QZNm7B4udZuxGAgvVPfRjfw5uWiaXjgtFBEOA0ZQuo52lXKHKzFyjibhoaw7rTsCaXv0jpXIXrshicgrGfI%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506823&idx=1&sn=067458e69f4c16b29095c2d5e848c1e3&scene=21#wechat_redirect)

[10个人如何做出Muse？购物场景远超预期，未来不再是个App！](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506725&idx=1&sn=86ad53c2eb2be3a46369080f4733821e&scene=21#wechat_redirect)

2026-11-18

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=26596e43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkaUZkzOfBEhwALT8iaGHfZtWicats5M3OicCWZY3fRSoM6oM0IYPTDplBu8uVRKbHYT1ola1pmwGBnLdZPrPotlxaJn7gNsfD4ibias%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506725&idx=1&sn=86ad53c2eb2be3a46369080f4733821e&scene=21#wechat_redirect)

[a16z投了家帮助出海公司做"翻译"的AI产品！](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506661&idx=1&sn=85e14cdc82d172662d670fe42ae73da3&scene=21#wechat_redirect)

2026-11-16

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=80fbf6cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkbj1qiapWI5X93jnjGkomT53IKQmmb3youUHOH1nMB1CdUMDPZjZnsLxQw7pHfKub3eoibuPXcyicMgAchIcekpIwHn3R1682Gcc4%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506661&idx=1&sn=85e14cdc82d172662d670fe42ae73da3&scene=21#wechat_redirect)

[突发！OpenAI收购成立仅10个月的AI旅行个人助手！](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506588&idx=1&sn=8fc3fa591e003ad1464dfc2fcc920c8b&scene=21#wechat_redirect)

2026-11-11

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89ff9e83&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FbibgT3aJCdkazv7yow3bjvjibKfvW4qa9eXwAV4yrDMpwUlliaANLG0IicXzibgX0BRVTCfXq7dh8KTHrrTHOPDKEhmiak6JLericb0E7BmgozyqaM%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzI0NTAwMzU1MA==&mid=2247506588&idx=1&sn=8fc3fa591e003ad1464dfc2fcc920c8b&scene=21#wechat_redirect)

[阅读原文](https://www.a16z.news/p/welcome-to-the-b2a-economy-how-agents?utm_source=post-email-title%5cx26amp;publication_id=13145%5cx26amp;post_id=225706038%5cx26amp;utm_campaign=email-post-title%5cx26amp;isFreemail=true%5cx26amp;r=4plnom%5cx26amp;triedRedirect=true%5cx26amp;utm_medium=email)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=92ba3424&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI0NTAwMzU1MA%3D%3D%26mid%3D2247506999%26idx%3D1%26sn%3D93510cd6b5490083cffcef884594686d)
