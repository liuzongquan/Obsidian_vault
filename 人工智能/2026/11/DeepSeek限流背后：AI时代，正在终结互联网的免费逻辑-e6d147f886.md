---
title: "DeepSeek限流背后：AI时代，正在终结互联网的免费逻辑"
source: "硅星人Pro"
category: "人工智能"
score: 72
published: "2026-11-30T16:54:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636002&idx=3&sn=d7fd258a32e836b1d5dd4f7adce6443f"
tags: ["DeepSeek限流", "推理算力", "免费模式"]
---

# DeepSeek限流背后：AI时代，正在终结互联网的免费逻辑

分析DeepSeek调整使用额度背后的推理算力成本，讨论AI免费模式与算力分配逻辑。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636002&idx=3&sn=d7fd258a32e836b1d5dd4f7adce6443f)

## 内容

值得关注的 2026-11-30 16:54 北京

以下文章来源于：腾讯科技

**腾讯科技**

腾讯新闻旗下腾讯科技官方账号，在这里读懂科技！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1198b4b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatQCy2f1du6vCuM1OAXBtx0Il5WjyO2L0O86rfArGGE5ACyLWyqsoUVUvcskYZb0njx4fp8VZjPTtPkGOwJ1KztUzSKTr3DgyBc%2F0%3Fwx_fmt%3Djpeg)

用户越活跃，AI公司越难赚钱？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0b5dfdc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatRZB6pQemIMLjDAMou8yWmoTSLBpeDwJcicyiafo0GLicQGKE4zmUldBuz7KAXZaQOXlWHCQjzhKHVkHtzIKmKEbmPgMeqsNGxibnw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

文章转载于腾讯科技

文｜上海期智研究院首席研究员、智羽慧科技创始人 李彪

11月16日，DeepSeek对App和网页版的使用额度进行调整。部分用户反馈，连续使用不到两小时后收到额度用完的提示，单次输入上限调整至4万字左右，超过7天未使用的部分长对话无法继续。

DeepSeek方面表示，此次调整与服务器负载及算力资源有关，主要涉及App和网页版，按量付费的API服务不受影响。据第一财经报道，截至报道发布时，DeepSeek尚未公布具体的额度管理规则及后续调整安排。

目前，从海外的ChatGPT、Claude、Gemini、Grok，到国内的腾讯元宝、豆包、千问、Kimi等，主流AI产品仍在不同程度上向普通用户提供免费服务，但各家厂商在模型访问权限、使用频次、上下文长度及高级功能等方面都采取了不同的使用策略。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6cecce56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw25jEB8ia1SibFH5RuJ0VkNDsDlPoicWu0EtR2sJ38ianyNjibgszmJ7EbLOkBEStKDtoW1kcOqumf1uWXhgrhphLEnpZebiaKQ8Fwuc%2F640%3Ffrom%3Dappmsg)

从传统互联网的商业逻辑来看，AI似乎正在经历早期视频网站曾经面临的成本困境：免费服务难以长期覆盖成本，引入会员付费成为一种自然的商业选择。

不过，这种解释忽略了AI与传统互联网之间一个更为根本的区别：**在互联网时代，平台追求的是用户规模的最大化；在AI时代，平台还必须考虑有限算力资源的使用效率。**

过去二十多年，从通信、搜索到办公、软件开发，越来越多的互联网服务向用户免费开放，免费服务的范围和额度也在不断扩大。2004年，谷歌推出Gmail，向用户免费提供1GB的邮箱存储空间；2016年，WhatsApp取消每年约1美元的订阅费用；2019年，GitHub向免费用户开放不限数量的私有代码仓库。

**支撑这一商业模式的，是数字化服务相对较低的边际成本，以及规模效应和网络效应带来的商业价值增长。用户规模越大，企业越有机会摊薄成本、扩大收入并建立竞争壁垒。**

AI正在改变的，恰恰是支撑传统互联网商业模式成立的经济基础。

当AI逐渐成为一种通用生产力工具，问题就不再只是免费还是付费，而是：当算力无法充分满足所有人的需求时，谁有权优先使用AI？市场价格是否应该成为决定算力分配的主要依据？

这或许才是这一轮AI限流现象背后，更值得讨论的问题。

1

**更便宜的Token，更昂贵的算力账单**

同样是服务一亿用户，让一亿人观看同一部电视剧，与让一亿人向AI提出不同的问题，是两种截然不同的生意。

前者只需要制作一次内容，再将其分发给不同的用户；后者则需要根据每个用户的需求，实时计算并生成内容。

这一区别，决定了AI很难简单复制互联网时代的降本路径。

大模型推理则不是搬运现成文件。推理侧也有缓存，但最多省掉重复的那段输入；上下文和任务一变，回答仍要在算力集群上逐字现算。带宽可以靠就近复制摊薄，推理却每次都要实打实地消耗算力。

目前，推理的单价每年都在下跌。研究机构 Epoch AI今年9月的报告估算，2023年以来，达到同等能力所需的价格每年降至上一年的约十三分之一。但agent让单个任务的 token消耗翻了几个数量级。斯坦福数字经济实验室介绍的一项研究发现，agent完成编程任务消耗的token，是代码问答的1000倍量级。

英国经济学家杰文斯在《煤炭问题》里指出，蒸汽机更省煤并没有减少煤的消耗：动力变便宜以后，用煤的地方更多，总消耗反而上升。算力正在重演这件事——价格逐年下降，总消耗却在暴增。今年4月，GitHub暂停了Copilot 个人订阅的新用户注册；11 月，DeepSeek开始限流。

互联网的用量受人的注意力限制，成本会收敛。AI的用量则来自可以不断扩张的自动化任务，只要每次推理都要消耗算力，算力就会一直紧张。

1

**用户越活跃，AI公司越难赚钱？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e267b105&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw2ibzBtVdq0kw60K8uJPL8LHKpb8icGjgbbvvgVn4t8yNMGfLds42bzlFezoNAO520opJhLOzXb9cph1doOyJNibF2VQwTp5s9LRM%2F640%3Ffrom%3Dappmsg)

2026年4月20日，GitHub暂停了Copilot Pro、Pro+ 和学生版的新用户注册，并收紧个人用户额度。一周后，GitHub宣布Copilot 所有套餐自6月1日起改为按用量计费，按token消耗扣减额度。官方博客的解释是：一次简单提问和一段持续数小时的自动编程，过去向用户收的是一样的钱，上涨的推理成本很大一部分由GitHub承担，这种模式已无法持续。

不止GitHub。据PCWorld 2026年3月的一篇报道，Anthropic在高峰时段悄悄收紧了订阅用户的会话额度，几家头部厂商都在反复调整包月上限。国内的智谱则在2月发函调整Coding Plan 价格，整体涨幅30%起。

免费扛不住成本，照搬互联网的会员制同样行不通。

传统会员制之所以能够成立，一个重要原因是用户使用量的差异：大量轻度用户贡献的订阅收入，可以分摊少数重度用户带来的服务成本。但随着智能体的普及，单个任务的token消耗较普通问答高出几个数量级。当越来越多的用户开始使用智能体，固定订阅收入与实际推理成本之间的平衡就可能被打破。

在传统互联网商业模式中，重度用户往往是平台最有价值的资产；但在固定价格的AI订阅模式下，重度用户反而可能成为成本压力最大的群体。

以维基百科为例，随着参与者增加，产品本身的价值也在不断提升，并由此形成竞争壁垒。但在目前以独立交互为主的大模型产品中，一个用户使用模型的频率更高，并不会直接提升其他用户获得的服务价值。

早年创投圈常讲的“数据飞轮”，至今没有在AI应用上兑现。没有网络效应锁住用户，聊天框几乎没有转换门槛，哪家模型更强、更便宜，用户随时可以搬家。光靠向用户收费，换不来行业的健康。

1

**AI付费不等于用户权益保障**

1998年，谷歌的两位创始人佩奇和布林在搜索引擎的奠基论文附录中提出过一个警告：依靠广告获得收入的搜索引擎，容易偏向广告主的利益，而非消费者的实际需求。由于搜索质量本身难以评估，即便是专业人士，也很难察觉这种偏向。

近三十年后，随着AI逐渐成为新的信息入口，这个问题再次浮现。

在AI服务成本持续增长、直接向用户收费又面临诸多挑战的背景下，许多厂商仍然选择提供免费服务。

向用户收费是困难的，很多产品选择继续免费。可边际成本真实存在，免费的算力一定有人买单。商业世界里，谁买单，产品就对谁负责。

对于不直接向普通用户付费的AI产品，目前主要有两种商业化路径。

**一种是通过API等付费业务支撑面向普通用户的免费服务，**DeepSeek便是其中的代表。但这种模式存在明确的成本和资源约束：当免费服务与付费业务、模型研发争夺有限的算力资源时，厂商就需要重新调整算力分配策略。此次DeepSeek限流针对的正是免费的App和网页版，按量付费的API服务则未受到影响。

**另一种是延续互联网时代的商业模式**，通过引入广告、交易佣金，或依靠其他业务的收入补贴免费AI服务。用户虽然无需直接付费，但其使用行为可以通过其他渠道转化为商业收入。

两种模式的区别，不仅在于谁来承担算力成本，还有AI产品的商业利益与谁绑定。

传统搜索引擎主要影响用户的注意力分配，而AI正在越来越深地介入用户的判断与决策。

在传统搜索中，即便部分搜索结果是广告，用户仍然可以浏览不同的信息来源，进行比较并作出选择。而AI将信息检索、筛选和分析的过程整合起来，直接向用户提供一个看似客观的结论。用户更难判断哪些信息被优先呈现、哪些信息被忽略，以及背后是否存在商业利益的影响。

2026年1月，OpenAI宣布在免费版和8美元的Go版里测试广告，并承诺广告不影响回答。目前厂商们已对商业化与回答独立性之间的边界作出明确说明，不过，相关机制在实际运行中的效果，仍有待进一步观察。

免费的AI如果靠广告和导流买单，受影响的是用户托付给它的决策。

付费模式能把这层关系改掉一部分。按OpenAI的方案，20美元以上的档位不含广告。付费，让用户从被出售的流量变回了客户。但客户的权利也有限：价格、限额、模型优先优化什么，仍由卖方决定；8 美元的 Go 版付了钱，仍在广告测试范围内；包月额度可以被悄悄下调。连是否付费也是卖方决定的——DeepSeek 用户说愿意付费，有人建议推出月卡，可 App 里连付费入口都没有。

付费回答了谁来承担AI的成本，却没有回答AI应该对谁负责。当AI逐渐成为人们获取知识、开展工作乃至作出决策的基础工具，用户有必要追问：我付了钱，这个AI究竟对我负有哪些义务？

1

**AI付费不只是商业行为，也是一种资源分配**

11月22日，数学问答社区MathOverflow上出现了一则引发广泛讨论的求助帖。

一位在发展中国家工作的纯数学博士后表示，自己和同事甚至负担不起ChatGPT Plus的订阅费用，仍然依靠纸笔开展研究。在越来越多同行借助AI进行科研的背景下，他们今后该如何继续发表论文？短短几天，这则帖子获得了近百个赞。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df82acf3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQmK3dYQtkw05cchswxIxkf0yS7MSZjaW6BX3R0gaYl6DxqVYmIvInnCZqCcRicBS4wdImjYVHV9pMMmbk2kZg9hOLziav4zgCdviaOLg8LuwlM%2F640%3Ffrom%3Dappmsg)

评论区的Daniel Teixeira算了一笔购买力的账：Plus和Pro的订阅费，在美国分别不到博士生津贴的1%和5%，在巴西大约是5%和25%。还有人补充，就算付得起，受制裁影响，服务方根本不向他所在的国家开放。

同样的AI产品、同样的订阅价格，对不同国家的研究者而言，却意味着截然不同的使用门槛。

与此同时，AI也在改变学术研究的竞争环境。

英国莱斯特大学数学副教授Bogdan Grechuk建议申请OpenAI面向学者的免费计划，他还出了个主意：去专门发布AI生成证明的预印本网站，找那些“人类理解程度”标为“部分”或“无”的论文，联系作者，提出由自己把证明彻底读懂、改写成同行可读的论文，再共同投稿。他贴出自己的一篇预印本，页面标注“主要由AI生成”，人类理解程度“部分”。

期刊编辑Gordon Royle在同一个帖子里说，其所在期刊的投稿量激增，编辑和审稿人却没有增加，愿意审稿的人反而更少，拒稿率比以前高得多，受影响最重的是那些没有把投稿量提高到五倍的人。即便一名研究者的专业能力没有下降，也可能因为其他研究者借助AI大幅提高了产出效率，而面临更大的发表压力。

当AI成为一种能够增强个体认知与生产能力的工具，能否获得充足的算力资源，正在成为影响个人发展机会的新变量。

这也让AI限流与付费的问题有了另一层含义。

当算力供给无法满足所有人的需求时，无论是通过限额控制使用量，还是通过价格调节需求，本质上都是对稀缺资源的分配。

关于AI付费，一个值得重新审视的观点是，付费能够保障高价值用户的服务质量，并促进产业健康发展。但这里的“高价值”，究竟应该如何定义？

如果这里的“高价值”是以用户对厂商的收入贡献来衡量，那么，优先保障高付费用户的服务质量，不过是企业基于商业利益作出的资源分配选择。这符合厂商的经营逻辑，却不足以说明这种分配方式有利于行业健康发展。

如果衡量的是用户借助AI所创造的实际价值，那么，价格并不是有效的衡量标准。支付意愿受到支付能力的约束，能够承担更高费用的用户，未必能够创造更大的经济价值、科研价值或社会价值。

当AI成为增强个体认知与生产能力的工具，单纯依据价格分配算力，就可能将原有的收入差距进一步转化为能力差距，进而加剧发展机会的不平等。

回看过去二十年，零边际成本的复制加上网络效应，造就了一个极为特殊的免费时代。它持续得太久，市场和用户都把例外当成了定律，也忘了定律原本的样子：当有成本的东西不够所有人用，就得有人来决定给谁用。

AI让资源分配问题重新凸显，而这一次，被分配的不再只是信息资源，而是能够增强人类推理、分析、创造与决策的智能资源。谁为算力买单，关系到AI优先服务谁的利益；依据什么规则分配算力，则决定了谁能够获得AI带来的能力增益。

所以DeepSeek 限流之后，真正值得讨论的，已经不只是AI该不该付费。“免费”的例外到AI这里结束了，接下来要回答的是：谁有资格用机器思考，这个资格由谁来配给。

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636002&idx=3&sn=d7fd258a32e836b1d5dd4f7adce6443f)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cda3235&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQpZNMp85ZTQyLpbDYMYyyUlU9EDYfhS0Ts4WIAdPnMIV1bhCO1DYiaicDorELLWRBH4Z0mYBmMtiaWRibS5A6VpzCmEXicRtyOSFNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=1&sn=702aef38829fece86bdbdaeb2afd0318&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=520c293b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSA8W52SW84PRpJru2I9uzZl0evejsQoP4XVud4ibicp05xMDlbKbFOK6aoPRfcuDzCwhMcqt4BIFfPaNVyS0Vbic6uxGz7n9WU2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=2&sn=ad03e238fe7692931c2ef36e96b8194a&scene=21#wechat_redirect)

点个**“爱心”**，再走吧**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=cad9256c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247636002%26idx%3D3%26sn%3Dd7fd258a32e836b1d5dd4f7adce6443f)
