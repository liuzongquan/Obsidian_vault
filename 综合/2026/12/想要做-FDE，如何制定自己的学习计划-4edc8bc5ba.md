---
title: "想要做 FDE，如何制定自己的学习计划"
source: "人人都是产品经理"
category: "综合"
score: 60
published: "2026-12-02T12:42:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651935643&idx=3&sn=4f0210a4c41d6a23143be970d80d5a77"
tags: ["FDE", "学习路径", "岗位需求"]
---

# 想要做 FDE，如何制定自己的学习计划

作者结合人才报告数据给出FDE五层学习计划，从现场发现到交付的进阶路径。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651935643&idx=3&sn=4f0210a4c41d6a23143be970d80d5a77)

## 内容

原创 半杯丿清茶 2026-12-02 12:42 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=243f53e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQEOtjjBGZqD8dr7z85veoHF2F3sZEtgBL6S4UAhaMWoXiaozzElCQu2ncHnYZx2MnTS9cTRuIXmn3z804VHlEibUbMKFwWIGRQibk%2F0%3Fwx_fmt%3Djpeg)

这一行现在不缺会写代码的人。

前阵子有人问我：想做 FDE，先学什么。

我说这个问题问的顺序不对。他愣了一下，说不然呢？总得从工具开始吧，Python、RAG、Agent 一个个刷过去。

这就是大多数 FDE 学习计划失败的地方——不是学不会，是学完之后发现手里有一堆零件，还是拼不出一个能交给客户的东西。

猎聘的《2026 FDE 人才供需趋势洞察报告》里有两个数字：今年 6 月，FDE 相关职位发布量环比增长 237.21%；近一年新发职位的平均年薪 40.8 万元，年薪五十万以上的岗位占比 28.25%，同期 IT 互联网技术类是 16.11%，全行业是 6.84%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c85104af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FibEdImMv0CQFCwicCs9ydolqt8Fg3ZqSwPMIgRU1LfcxvCqj6ml6ehiaOWKEPtnJRtiaEjjVyDzzMPV0NjcBl9icYYeCMlUSxskEnvZkJZ9iahHto%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8300bdb9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FibEdImMv0CQGiayz4jt8gnic0yaW0ZuxkOt6Wy2eGDicoJb3JDbDNEHUwKUYavurOAQ2AqwdDjyJPOPce0ibLkibibhFgsBiaulQHRuq7E7My7wJLew%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e33a167&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FibEdImMv0CQGL98d9G7cs1jsun4icLiag5rEYCKYu398GMIicWVRkDvZde5OpXtzPtiaBWYwmehxVj6TtP2j7OaiaDgnoib3FSw6k2g12vyWrOFreQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

← 左右滑动阅读 →

下面五层是我自己走过来的顺序，每层配了书和材料，也写了怎么读、读到哪儿可以停，可以参考一下。不过注意：第一层的功夫没下够，后面几层全是空的。

## 第一层 · 现场发现

去了现场别急着记需求，客户嘴里的“系统不好用”，翻译过来可能是十件事。

我习惯先坐下来看人怎么干活，看他们什么时候绕开系统用 Excel，那才是真东西。

访谈的时候注意不要特意引导。不要问“是不是审批太慢了”，对方一定说是。要这样问“上一次这个流程走完花了多久，中间卡在哪儿”，才能知道你想要的。

还有一件事，把听到的话分成三类：事实、判断、诉求。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98e8ae90&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQEg8MXwelw1ibDeLuZeiaJUTSuJZibSQzCG7yQI7N6XxyRakoKWXMzdfAuP1915CEQuiaMZzA0ljexAf6hLxCHvQG30acQeia6BKlmw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

《The Mom Test》，Rob Fitzpatrick。推荐它是因为人的嘴最会骗人，尤其当你带着方案去问的时候，对方出于礼貌会一直点头。这本书专治这个——教你怎么问出让对方说真话的问题。不用从头读到尾，前面讲“怎么问不出假话”的几章吃透就够。读完拿去约三个人练手，问完回来对笔记，看看自己有多少句是在诱导。

《关键对话》，Kerry Patterson。推荐它是因为 FDE 的现场几乎不可能风平浪静，客户高层和质量部门当着你的面吵起来是常事。这本书给了你一套在高压和利益冲突里把安全感先搭起来的方法。留给冲突现场读，真遇上了你会想起里面的路数。

视频和文章看什么。

Palantir 那篇讲 FDE 一天的长文，重点看他们怎么跟客户坐在一起。

地址是：<https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1>

## 第二层 · 价值诊断

会做不等于该做。这一层我花了很久才补上，因为产品经理出身的人容易跳过它——你太知道怎么把东西做出来了，就默认做出来就有价值。

进现场第一件事是问基线。现在多久、多少钱、错多少。没有基线，后面所有 ROI 都是编的。

跟老板聊，别讲架构。他关心的是这三个数里哪个能动，动多少，多久见效。你把代码翻译成这个，他才会给你资源。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef79f066&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQH4WEMf3vGRicjxzPIHZGe3uE0O4UQ0RgsT9wIicWYzlfwsgu9NgGZrRc91GYia7Q1p0ib1NveEr7noMmhtzcuRjSibMI8kk7o0iaNUg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

《金字塔原理》，Barbara Minto。推荐它是因为现场收集来的判断是一堆散点，你得让决策者在三十秒内听懂。结论先行、以上统下、MECE，这三件事 FDE 天天要用。只读这几章就够，剩下的靠写。我后来的做法是每次汇报先写一页，再往上加证据。

《Lean Analytics》，Alistair Croll。推荐它是因为不同阶段该看的指标完全不一样，用错了指标会带着团队往沟里走。它按阶段分指标，你只读自己当前所在那段，别通读。

《定价制胜》，Hermann Simon。推荐它是因为 FDE 最容易掉进的坑就是按人天算钱——你把活干成了外包，还没法规模化。这本书讲的价值定价能把你拽出来。重点看价值定价那部分。

视频可以看 a16z 那篇讲 FDE 商业模式的，重点看它为什么愿意用利润率换护城河。

地址是：<https://a16z.com/the-palantirization-of-everything>

## 第三层 · 系统与流程

客户给你的流程，十有八九本身就是坏的。你把它原样写成代码，只是让错误跑得更快。

我拿到一张流程图，第一反应是把那个所有人都等着它的节点找出来，问这个节点能不能删。删不掉，再谈优化。

还有一个反复吃的亏：每个部门都把自己那段做到最优，整体反而更慢。局部最优加起来不等于整体最优，这个道理书上讲得很玄，现场看一次就懂了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6600d27f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQHQkNgBhdVu5BWAzGbJWHqibv0iblF7pCz0J0Y5DvticVib9dc2iadtKicvnoX2G1X6EEDQPS2bibEUDoVwUvFWuqcSQ0p4FQhPfqQsBM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

《Thinking in Systems》，Donella Meadows。推荐它是因为 FDE 面对的都是别人的流程，你得看清存量、流量、反馈回路，才知道往哪儿插一脚才有用。只读前面讲这几样东西的部分，后半本偏理论，做项目时用不上。读完试着画一张客户流程的因果回路图，画不出来说明还没看懂。

《目标》，Eliyahu M. Goldratt。推荐它是因为它用一本小说的篇幅，把约束理论讲透了——找出那个约束，其它地方优化全是浪费。当小说读，一个周末能看完。看完记住这一句就够。

《企业再造》，Michael Hammer。推荐它是因为它回答了一个要命的问题：信息技术到底该复制旧流程，还是重新设计流程。书名容易让人误会，它真正落在一句话上——先问该不该做，再问怎么做。

还可以看看 Bob McGrew 那期访谈，重点听他讲为什么 FDE 模式要贴着客户建。

地址是：<https://www.ycombinator.com/library/Mt-the-fde-playbook-for-ai-startups-with-bob-mcgrew>

## 第四层 · 领域建模与工程

同一个客户，在三个系统里有三个 ID，状态的中文名一样但意思不一样。这种事不解决，你写的每个 Agent 都会在关键地方答错。

这一层的核心是把业务语言变成稳定的软件边界。我一般先做一张领域词汇表，把客户嘴里那些词的准确含义写下来，让业务方签字。后面所有争论，都回到这张表上。

再往下就是状态机和补偿。客户问“失败了这个单子怎么算”，你答不上来，就别谈上线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5df4c87&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQFKnD8lsynXX2Nu0bgwAgIP9k78qGFcMcKpFUnwZCibW5ckgGibygTNutDuDqUGUE2bJd5X8OybhuyUbMQw7MQZoa7W13mA1vmxg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

《领域驱动设计》，Eric Evans。推荐它是因为 FDE 最常见的翻车方式，就是把跨部门语义冲突当成技术问题解决，改来改去都改不对。统一语言和限界上下文就是治这个的。书很厚，真正要用的就这两章，读到能画出你那个项目的边界图就行。

《数据密集型应用系统设计》，Martin Kleppmann。推荐它是因为客户现场的系统一定会遇到复制、事务、分区这些事，你不理解底层，出了问题连定位都做不到。当字典用，遇到实际问题再翻对应章节，从头读会忘光。

《Building Evolutionary Architectures》，Neal Ford。推荐它是因为 FDE 交付的系统要跟着业务一直变，一开始就把架构做死，后面每次变更都像动手术。看适应度函数那部分，它解决的是怎么让架构跟着业务变，而不是每次都推倒重来。

视频和文章看什么。

Latent Space 那期讲 FDE 和软件工程未来的，重点听 Sierra 怎么看“系统做完之后谁来负责”。这一层的人最容易忽略这件事。

地址是：<https://www.latent.space/p/forward-deployed-engineers-aiewf>

## 第五层 · AI 原生交付

前面四层做扎实了，AI 那部分反而没那么难。难的是接受它就是不稳定——同样的问题，两次答案可能不一样。

我做完一个 RAG，先攒五十条黄金测试集，再谈演示。问对了没有，引用对不对，答不上来的时候有没有老实说，花了多少毫秒多少钱。这五个数记下来，上线前才有底。

工具要分只读和会动手的。查数据的随便调，发邮件、改订单这种，一定留个人工确认。降级路径也得提前想好——模型挂了，系统怎么接着跑，别等出事再补。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dad791cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQF86o4pvFbWcbzZibh3v9BeOluMNtTBrqGzZ2E84xSun35qCyibjvfJNX487dJd5ica1KymMJlvRcsib7l4qV6x6ndESZstlcGgwME%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

《AI Engineering》，Chip Huyen。推荐它是因为它是少数从工程视角而不是科研视角写 AI 应用的书，从评估、RAG、微调一路讲到 Agent 和上线运营。当主线读，它会给你一张完整的图。

《Designing Machine Learning Systems》，Chip Huyen。推荐它是因为就算你用现成大模型，数据分布、反馈回路、生产监控这些思路照样成立，而且是你判断“这个系统上线后会怎么坏”的底子。挑这几章读。

《Generative AI Design Patterns》，Lakshmanan & Hapke。推荐它是因为现场拼系统没时间从零设计，你需要一套现成的套路库。当工具书翻，RAG、多 Agent、工具调用、护栏这些模式，用的时候直接抄。

《LLM Engineer's Handbook》，Iusztin & Labonne。推荐它是因为 LLMOps 这条流水线光看概念永远学不会，得跑一遍。代码多，跟着做一遍比只读有用。

官方文档跟着最新版走，MCP 规范、模型价格、安全说明这些，书来不及写。

文章和论文看什么。

The Pragmatic Engineer 的 FDE 专题，重点看真实项目里怎么翻车。

地址是：<https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers>

Attention Is All You Need 和 ReAct 两篇论文，后者一定要读。

地址分别是：

<https://arxiv.org/abs/1706.03762>

<https://arxiv.org/abs/2210.03629>

## 走到第五层之后

五层走顺，我花了三年多，前面两年基本卡在第四层。建模和工程那部分，看书补不上，只能靠项目砸，砸坏几次才知道边界该划在哪。

如果只能给一条建议：先在现在的公司找一个能碰到真实客户的活，哪怕是陪销售去见客户、去实施现场待一周。书可以晚上读，现场感只能在现场长。等你能在客户说完一段话之后，当场判断出他真正卡在哪、这事值不值得做、大概要几个人月，再去面试 FDE，带的就不是一份学习清单，是几件说得清的事。

这一行现在缺的不是会写代码的人。

缺的是能在会议室里坐得住、听完一屋子人吵完，还能把问题收敛成一个方案的人。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a59598d4&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTEwNjI2MA%3D%3D%26mid%3D2651935643%26idx%3D3%26sn%3D4f0210a4c41d6a23143be970d80d5a77)
