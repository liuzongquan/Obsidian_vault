---
title: "Claude Code 核心工程师长文预警：AI 时代，最先失守的不是岗位，而是人的判断力"
source: "深思圈"
category: "人工智能"
score: 78
published: "2026-11-30T10:21:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247495949&idx=1&sn=5d2489cd78f6edcdec96c66be21ba7ae"
tags: ["Addy Osmani", "认知投降", "Claude Code"]
---

# Claude Code 核心工程师长文预警：AI 时代，最先失守的不是岗位，而是人的判断力

转述Addy Osmani长文：模型越少出错，人越易滑向认知卸载到认知投降，Anthropic每日合并超3万次改动。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247495949&idx=1&sn=5d2489cd78f6edcdec96c66be21ba7ae)

## 内容

深思圈 2026-11-30 10:21 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f3ca602&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAku4Rx0lTjzWC1XGVKbvCkK2sXNpCgx3zqPNyQg5bw7nkDa9CHLYUDwVDkphYCrL2RqXLCSibJaVSic3I4JxCUryyrWfhlWIN0Osg%2F0%3Fwx_fmt%3Djpeg)

Claude Code 核心工程师发长文，剖析多 Agent 时代的认知投降与意图债。Anthropic 每日合并超 3 万次改动，仍严禁 AI 替人签字。测试全绿后，人如何守住判断权？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b672d60e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksXx0x0l5pGQu1iaG0lkDMsgbQv6ARKWVRib8eIUuib1h7x2QfHEeJxLiatMT4ib4Kcwe9XQr5ajyAH0IZrEe5XPYwNk3JDQWIVdlyY%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e423addd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksw6pD5cFbNnpTyEiaejN93Otuu8h0DE1e1JpUahV2xOT3BbLutwEH8Wia0n5ThHQSULmceBVqr3VDOO0icXNtyosa1ibw4OMGKSys%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da660034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkuyLFYZ6mibkr6uNKaBGlHDLRRqz683ymmZYoeK0b5mGhjibXaWqNUE3JcABxYGia1ZH2eicwLsBN6lhx8Gxo4ddFHaXo2o0Gc6MFQ%2F640%3Ffrom%3Dappmsg)

你有没有过这种体验，把一个有点麻烦的活丢给 AI，十几秒后它交回来一份排版工整、逻辑通顺的方案或者几百行代码，你扫了一眼觉得挑不出毛病，顺手就点了确认。等过两天同事问起里面某一行为什么这么写，你盯着屏幕愣了两秒，发现自己居然答不上来。

11 月初，工程师 Addy Osmani 在 X 上发了一篇谈 Agent 时代批判性思维的长文，短短几周就拿到了将近 800 万次浏览和接近 7 万次收藏。他在 Google 工作了十四年，长期负责 Chrome 开发者工具，今年加入 Anthropic 参与 Claude Code 核心研发。有意思的地方在于，他本人就是重度 Agent 用户，Claude Code 自己大约九成的代码都是 Claude 写的，他一点也不反对大家把活交给 AI。恰恰因为每天都在最前线跑多 Agent 并行开发，他看到的隐患比外面喊口号的人具体得多。模型越变越聪明、明显犯错的时候越来越少，人反而越容易在毫无察觉的情况下，把原本属于自己的思考和判断一点点交出去。

**模型越少胡说八道，人越容易滑向“认知投降”**

过去大家担心用 AI 出错，防的主要是它一本正经胡说八道，编造不存在的接口，或者写出根本跑不通的代码。那种错其实并不可怕，因为一眼就能看出来，人会本能地停下来查证。现在麻烦的地方在于，前沿模型交出来的东西十有八九像模像样，语句顺畅、结构完整、测试也能跑通，人每天对着这么舒服的反馈，警惕心自然就松下来了。

Addy Osmani 把人对 AI 的依赖画成了一条从上到下的滑坡。最上面是认知卸载（cognitive offloading），你把繁琐的执行交给 AI，但自己依然握着结果的最终决定权。中间一层叫顺从（deferral），AI 吐出来的东西不再是需要检验的假设，直接变成你下一步工作的输入。滑到最底下，就是沃顿商学院（Wharton School）两位学者 Steven Shaw 和 Gideon Nave 提出的“认知投降”（cognitive surrender），AI 的输出悄悄变成了你的输出，你甚至觉得已经没什么需要检查的了。

这种滑落很少是一步到位的，每一步看着都合情合理。上一次回答你逐字核对过，质量很高，下一次你就扫一眼大纲，再下一次只看个标题和结论就签字通过。沃顿商学院那项覆盖 1372 人的实验给出了一个挺吓人的数字，只要旁边有 AI 可用，在 AI 故意给出错误答案的测试里，73% 的时候受试者都照单全收了。更反直觉的是，哪怕一半答案都是错的，受试者的自信心反而比没有 AI 时更高。模型说话总是用非常笃定的陈述句，人会在不知不觉中借走这份自信，当成自己的把握。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85891ca1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkvoXO5afTa2pRatEWic4ibcjUCD64ZKvoUxGvoblvSvzbWIS071LNbpUpWXbricBsuIwrPTicasiafOibZ7Eib9APnU7KiakvnshIxd53w%2F640%3Ffrom%3Dappmsg)

从认知卸载滑向认知投降的三层光谱与沃顿商学院 1372 人实验数据

这就像平时开车用导航。一开始你只是让它帮你算路线，自己还盯着路牌和路口；用顺了以后，哪天它让你拐进一条早就封死的单行道，你可能方向盘已经打过去一半才反应过来。放到写代码和做产品上，类似的瞬间每天都在发生。Agent 交上来一个 600 行的改动，变量名整齐，测试全绿，你扫一眼就批了，结果中间藏着一个事务顺序的细微调整，或者某个边界条件的默认值被悄悄翻了过来。又比如线上报了个看不懂的错，你把报错信息直接贴给 Agent，它给个补丁，跑通了你就关掉工单，两周后类似故障再次冒出来，你才发现自己压根没弄懂当初的根因。

当然，把事全权交给 AI 未必都是坏事，关键看犯错的代价落在谁身上。Addy Osmani 前阵子录课程，要在三家评分差不多的酒店里挑一家当场地，没空一条条翻住客评价，干脆让 AI 帮他拍板，最后效果挺好，下次他还会这么干。但换到家庭理财、给孩子职业建议，或者工作里决定做什么功能、这次改动能影响多少用户、上线安不安全，这些事一旦出错，替你买单的是团队和用户。错得起的小事大可以放心放手，后果需要别人来扛的判断，必须攥在自己手里。

**开二十个 Agent 看着很忙，其实卡死在人这一双眼睛上**

现在行业里很流行晒自己同时开十几个甚至二十个 Agent 并行干活的截图，看着满屏进度条同时往前跑，很容易产生一种产能翻了十倍的错觉。Addy Osmani 在今年 Google I/O 的一场讨论里说了一句很直接的话，同时跑多个 Agent，并不会变出多个你。

多 Agent 工作流里藏着一个被很多人忽略的不对称。启动一个 Agent 极其便宜，敲一行提示词就能跑起来，可替它收尾却非常贵。总得有人检查它交回来的东西对不对，看看它和另外几个 Agent 改的代码有没有打架，最后决定能不能合进主干。干这件事的只有你一个人，而且你只有一双眼睛。

写过并发程序的人对这种结构都很熟。Python 里有个著名的全局解释器锁，线程开得再多，同一时间也只能有一个线程拿到锁去执行核心代码。放到多 Agent 开发里，人就是那把唯一的锁。计算机领域的阿姆达尔定律（Amdahl's Law，用来计算并行加速上限的经典规律）早就证明过，一个流程里不能并行的那一段，直接决定了整个系统的速度天花板。Agent 把写代码的环节加速了十倍，可判断、审核与合并依然是单线程的。优化一个本来就不是瓶颈的环节，只会把待审核的半成品堆成一座山。

Addy Osmani 把 Agent 产出速度与人能放心签字的速度之间的落差，叫作“编排税”（orchestration tax）。他坦承自己过去一年靠这些工具交付的东西比以往任何一年都多，但也比以往任何时候都累。这种累有很具体的来源，每切过去看一个后台跑着的 Agent，你的大脑就要把上一个任务的上下文清空，再把新任务的背景冷启动装进来。电脑切换上下文只要几微秒，人切一次要花好几分钟，还总在脑子后台悬着一根弦，担心哪个没顾上的线程正在悄悄跑偏。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cac9208&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAksa2iaheEd881630WWIIe1YHEib4apYrdoEdxM83dNXic6MsbQgwBMzdVlmANibYRiaE1n62a3SxU7jvVbRFNbEvp0agN911bIVTO58%2F640%3Ffrom%3Dappmsg)

多 Agent 并行开发的编排税：并行产出的代码流最终都卡在人类单线程判断力这一把锁上

靠熬夜和硬扛解决不了结构上的瓶颈，这笔税最后总会以另一种方式收走。当后台堆积的成品远远超过你能消化的量，你的审查就会被迫变浅，最后滑回前面说的认知投降。产出一旦超过你敢签字背书的限度，你就不再是在做审核了，只是在祈祷它别出事。

**绿灯亮了不代表没问题，最难还的账叫“意图债”**

既然人看不过来，很多人自然会想到用自动化测试和机器验证来兜底。Claude Code 创始人 Boris Cherny 说过，让 AI 干好活最重要的一件事，就是给它验证自己工作的手段，比如跑测试、跑构建，或者截一张界面图跟设计稿比对，这么做往往能让结果好上两三倍。

这套办法确实管用，但验证本身也会让人放松警惕。以前人会问“有没有证据支撑这个结论”，现在很容易退化成“测试亮绿灯了吗”。Agent 写测试的成本几乎为零，屏幕上很容易出现一片让人安心的绿灯，可如果测试代码和业务代码犯的是同一个理解错误，绿灯照样会亮。一个绿灯顶多证明某一条规则跑通了，远远不等于整个功能没毛病。

顺着这个思路往下看，软件工程里一直有三笔账，学者 Margaret-Anne Storey 把它们总结成三重债务模型，分别是技术债、认知债和意图债。技术债留在代码里，比如模块缠成一团、为了赶工期抄的近路，这笔账大家最熟，而且现在让 Agent 去重构，还起来比以前便宜多了。认知债留在人脑子里，也就是系统里堆了一大堆代码，团队却没人真正理解它怎么运转。这笔账其实也没想象中那么绝望，Claude Code 团队自己就公开说过，团队里没人能在脑子里记住整个代码库，也不需要记，哪天要改哪一块，让 Claude 花几分钟把那一小块的现状讲清楚，按需重建理解就够了。

唯独第三笔账，Agent 帮你还不了，那就是意图债（intent debt）。它指的是“为什么当初要这么做”的目标、约束和取舍，没有被白纸黑字记下来。以前团队人数不多，大家在茶水间聊两句，或者在代码评审里留几条批注，老员工待上三四年，脑子里就装满了各种前因后果，靠口口相传也能凑合运转。

引入 Agent 以后，这套老办法立刻失效了。团队相当于一夜之间多了一倍没有长期记忆的新人，每次开启新会话都是冷启动。代码里有一处 300 毫秒的防抖延迟，Agent 根本不知道这是当年反复打磨的用户体验决定、压测跑出来的数字，还是谁随手敲上去一直没改的。更要命的是，模型很少老实承认自己不知道，它往往会顺着上下文编出一个听起来极其专业、极其合理的解释。

意图债在平时几乎感觉不到阻力，爆发的时候却让人特别无力。比如 Agent 为了修一个报错，顺手删掉了一段保护逻辑，团队翻遍提交记录，没人说得清那段逻辑到底是保命的防线还是早该清理的废代码。又比如你想搞清楚两个服务之间为什么用消息队列而不用直接调用，最后问出来的最诚实的答案是，当时 Agent 建议这么做，看着挺合理就用了。代码只是答案，意图才是当初要解的题目，而 AI 最擅长的，就是给一个你忘了写下来的题目，交出一份看着很完美的答案。

**面对暴涨的代码改动，Claude Code 团队怎么留住人的判断**

这些问题听起来很棘手，Anthropic 自己每天就在承受最高强度的冲击。在 Anthropic 的核心代码仓库里，每天合并的代码改动从今年 5 月的大约 2500 次，到 9 月已经超过 3 万次。单看 Claude Code 自己的仓库，从 6 月到 9 月，合并的代码请求数量翻了一倍多，需要回滚的比例反而下降了 40% 以上。

他们并没有为了追求速度取消审查，而是把大量常规的阅读工作挪给了机器，把人的注意力省下来，留给只有人能拍板的地方。过去代码审查是最后一道关卡，写完代码、提单、等同事慢慢看。现在大部分审查在正式提交之前就完成了，写代码的 Agent 自己先跑测试、看运行日志、对照设计稿，再拉一个全新上下文的子 Agent 来专门挑刺。

团队把改动按风险分了三档。改文档、改文案，或者藏在功能开关后面的低风险改动，自动化审查和安全扫描通过就能直接合并，不需要人点同意。普通的产品功能改动，以及缓存、自动更新器、系统提示词这类敏感区域，至少要有一个人把关。最高风险的核心代码，必须两个人签字才能放行。

这套流程里有几条定得很死的规矩。Agent 的审核通过永远不能顶替人的名额，需要人签字的地方，机器过一百遍也不算数。谁给 Agent 下达了任务，谁就对这份改动承担全部责任，和自己亲手敲出来的代码一视同仁。另外，只要后面又推送了新的改动，哪怕只是 Agent 顺手修了个小毛病，之前的批准就会立刻作废，必须重新确认。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6b4f821&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksLDhLe5Q6gxS9sp4Hqtb8U9EBibGVqxibEiaRXRPsDaIqwY3pEGG6P48tm9LOLXCsxdHtGyg1Df02aNK0SH7nCnbx9nPUAMiaHhII%2F640%3Ffrom%3Dappmsg)

Anthropic 核心仓库与 Claude Code 团队三档风险审查机制及人类签字铁律

机器审机器的过程中，他们也踩过很有意思的坑。有一次一个命令行工具的改动，写代码的 Agent 和审代码的 Agent 互相较上劲，一晚上来来回回审查、修改了五十多轮，直到第二天早上工程师上班才把它们喊停。事后查记录发现，审代码的 Agent 后面几轮反复挑出来的毛病，有将近六成其实第一轮就已经在代码里了，它只是每轮多抓出几个旧问题。后来团队干脆定下三轮上限，三轮还过不了，机器就停手，让工程师退一步重新想方案。

把这套流水线跑顺之后，留给人的工作其实非常明确，包括决定一件事到底该不该做，把关计费和自动更新这类出不起错的模块，定下会影响后面所有人的架构规范，以及核对真实的运行证据。团队里有一条特别实在的判断线，如果你说不出自动化检查会漏掉什么，那就老老实实找个真人认真审一遍，别顺手点通过。

**会用 AI 的人，正在靠“先猜再问”和反着较劲拉开差距**

同样一把工具，有人越用越顺手，有人越用越发虚，差别往往就在每天顺手养成的几个小习惯里。Anthropic 做过一项学习新代码库的对比实验，让两组工程师用 AI 掌握一个陌生的工具。直接让 AI 生成代码的那一组，后续理解测验的得分比对照组低了 17%；拿 AI 来追问概念、探讨不同方案利弊的那一组，理解水平一点没掉。工具完全一样，站在让它替我想还是让它帮我想的位置，结果差了一大截。

Anthropic 在内部调研过 132 名工程师和研究员，大家日常工作里用到 Claude 的比例一年内从 28% 涨到了 59%，平均效率提升了 50%，可超过一半的人表示，真正敢完全放手交给它的工作只占不到两成。很多受访者都提到了一个很现实的尴尬，叫“监督悖论”（paradox of supervision），意思是想管好 Claude，你得先具备扎实的工程功底，可如果什么都交给它干，用来监督它的那套功底恰恰最先退化。

Addy Osmani 在自己的日常工作里攒了几条很具体的防退化动作，执行起来都不复杂。开口问 Agent 之前，他会先在脑子里写下自己的猜想，哪怕猜得很烂也没关系。一旦先读了模型写得滴水不漏的答案，人的思路很容易被锁死，再也想不出别的可能。遇到开放性的重要决策，他会故意让不同的模型站在反面挑自己的刺，把反方意见听完再自己做决定。

收到 Agent 完工的通知时，他习惯先跳过那段写得很漂亮的总结，直接看它实际跑了什么命令、终端返回了什么原始输出。面对改动很大的任务，他会让 Agent 把过程中擅自替自己做的小决定和隐含假设全部列出来；还有人习惯让 Claude 写完改动报告后在末尾附几道小测验，全答对了才肯合并代码。每次觉得复杂任务差不多收尾了，他还爱多问一句“我是不是漏了什么”，听着有点傻，可模型经常真的能再翻出两三个被忽略的死角。

除此之外，他每周会刻意留出一点时间，关掉 Agent 亲手写点代码，当成给自己的手感做校准。每个月也会列一张清单，看看自己已经不再亲手做哪些事，确认哪些是心甘情愿放手的，哪些绝不能丢。就像他以前问过一个很直白的问题，如果明天 AI 突然消失了，你会不会当场抓瞎。

**我自己的一点思考**

这件事早就超出了写代码的圈子。现在做产品调研、写商业方案、整理几十场客户访谈，每天都会碰到一模一样的局面。模型交出来的东西格式工整、用词自信，过去我们靠写得通不通顺、逻辑齐不齐整来判断一份工作靠不靠谱，现在这个信号已经完全失效了。当所有半成品都穿着成品的衣服交到你桌上，能不能看穿里面有没有偷换前提、漏掉关键约束，就成了唯一值钱的本事。

我最担心的其实是刚入行的新人。Anthropic 那次内部调研里，有一位资深工程师说得很直白，他今天敢放手用 AI，是因为自己当年一行行踩坑，早早攒出了“一眼看出答案该长什么样”的直觉。老手就算手生了，真遇到硬仗还能慢慢把手感捡回来。新人如果从第一天上班起就在一片绿灯和漂亮总结里长大，从来没经历过自己卡壳、翻文档、推倒重来的过程，等几年后需要他们来监督更强的 Agent 时，手里用来衡量对错的那把尺子，可能压根就没长出来。

换个角度看，这也给所有用 AI 干活的人留了一个很清楚的分水岭。哲学家 Andy Clark 把人和 AI 的关系分成两种，一种是单向委派，一种是双向协作。同样是让 AI 帮忙，单向委派跑完一轮，模型越来越懂这个项目，你却越来越糊涂，最后只能靠它续命；双向协作跑完一轮，你对问题的理解反而比动手前更清楚。工具大家用的都一样，半年以后拉开差距的，可能就是每次点确认之前，你有没有多停那几秒钟，自己先过一遍脑子。

**结尾**

也欢迎大家留言讨论，分享你的观点！

觉得内容不错的朋友能够帮忙右下角点个赞，分享一下。您的每次分享，都是在激励我不断产出更好的内容。

**欢迎关注深思圈，一起探索更大的世界。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da660034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkuyLFYZ6mibkr6uNKaBGlHDLRRqz683ymmZYoeK0b5mGhjibXaWqNUE3JcABxYGia1ZH2eicwLsBN6lhx8Gxo4ddFHaXo2o0Gc6MFQ%2F640%3Ffrom%3Dappmsg)

**- END -**

**往期文章**

[两个“特别坑”的AI产品创业方向，你知道吗](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487112&idx=1&sn=536a697321489223a6893e4a565123d4&scene=21#wechat_redirect)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483795&idx=1&sn=41fde9cbffc00fc498b97d44e2e2111e&chksm=ceca9850f9bd11463d673f37f6bce26465c3e20584bbcb0a81ff92a38f451ca827f91edb7859&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bce835f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F15Dz37YtAksB33oqO6waE4CcO2SRKprgGwhiaQG47UvgcUfVMfKBKCkqKhJLLM165iad4INMDMCy3VlU16LmM6iaEnBd4kd17waqKeiaQd5bkEc%2F640%3Ffrom%3Dappmsg)](href)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483795&idx=1&sn=41fde9cbffc00fc498b97d44e2e2111e&chksm=ceca9850f9bd11463d673f37f6bce26465c3e20584bbcb0a81ff92a38f451ca827f91edb7859&scene=21#wechat_redirect)

[速度将成为AI时代唯一的护城河](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487823&idx=1&sn=1673f78279211c04a14e9dcf157f4721&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6fb99d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAkv01kaFUryHQCBJibxnPP0A1x3jZIphCMjNPvC6W9zFhXnuibbgQkJSKh26oNrjbWASkXT1nC3PAXHyDdB4sNDc36UbsbQYJNP1Q%2F640%3Ffrom%3Dappmsg)](href)

[a16z重磅预测：Vibe coding赢者通吃？错了，垂直专业化才是未来](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247489057&idx=1&sn=708c6673da1ab453f1586c729713139f&scene=21#wechat_redirect)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483847&idx=1&sn=5333d3019a54be79d65d0d0987bb202d&chksm=ceca9804f9bd1112514043c11114ca78f732c7815a61371f058444c365891bd9b352a21c37b2&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e35b090d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F15Dz37YtAktticcozyPycvqbtqzGQ5JAgsyiavicWBQCQTjz0Y63YkJMoRWxjJyibxasbvTCp4MTuA5oftMpkWWp5ibyvE14Hlwnrs87siavTAPibo%2F640%3Ffrom%3Dappmsg)](href)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483847&idx=1&sn=5333d3019a54be79d65d0d0987bb202d&chksm=ceca9804f9bd1112514043c11114ca78f732c7815a61371f058444c365891bd9b352a21c37b2&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a0cce0e8&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NDc2MjQxMg%3D%3D%26mid%3D2247495949%26idx%3D1%26sn%3D5d2489cd78f6edcdec96c66be21ba7ae)
