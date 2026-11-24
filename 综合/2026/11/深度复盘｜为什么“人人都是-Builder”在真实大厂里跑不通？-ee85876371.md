---
title: "深度复盘｜为什么“人人都是 Builder”在真实大厂里跑不通？"
source: "深思圈"
category: "综合"
score: 70
published: "2026-11-24T11:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247495840&idx=1&sn=a9f6d08747b818e63994277c9657e840"
tags: ["Atlassian", "AI Builder", "产品经理"]
---

# 深度复盘｜为什么“人人都是 Builder”在真实大厂里跑不通？

复盘Atlassian十支“全员Builder”小队实验一个月即撤回，并对照岗位数据说明AI时代产品经理需求反增。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247495840&idx=1&sn=a9f6d08747b818e63994277c9657e840)

## 内容

深思圈 2026-11-24 11:03 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6305664d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F15Dz37YtAksAIpqNulYDOcNJIXYrT8aYw4JWL4PVf3e7UekNmtd8d6Hkyv3Hkzaz420HgHnBtAZPEnUu9ObJ0WbErBiahEzzvFVcxGLWOLlU%2F0%3Fwx_fmt%3Djpeg)

硅谷都在吹“全员写代码、人人都是 Builder”，Atlassian 真的拉了 10 支小队试行，结果一个月就崩了。当写代码的门槛逼近归零，为什么团队反而掉进了协调泥潭？AI 时代的产品经理靠什么留在牌桌上？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b672d60e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksXx0x0l5pGQu1iaG0lkDMsgbQv6ARKWVRib8eIUuib1h7x2QfHEeJxLiatMT4ib4Kcwe9XQr5ajyAH0IZrEe5XPYwNk3JDQWIVdlyY%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e423addd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksw6pD5cFbNnpTyEiaejN93Otuu8h0DE1e1JpUahV2xOT3BbLutwEH8Wia0n5ThHQSULmceBVqr3VDOO0icXNtyosa1ibw4OMGKSys%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da660034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkuyLFYZ6mibkr6uNKaBGlHDLRRqz683ymmZYoeK0b5mGhjibXaWqNUE3JcABxYGia1ZH2eicwLsBN6lhx8Gxo4ddFHaXo2o0Gc6MFQ%2F640%3Ffrom%3Dappmsg)

你有没有想过，当 AI 让写代码和画原型的门槛降到几乎为零，软件团队里最先不够用的到底会是哪一种人？过去一年，硅谷最流行的一种说法是“产品经理要完蛋了”。很多创业者和投资人都在鼓吹同一个画面：既然每个人都能用 AI 写代码、做设计，那产品经理、设计师和工程师这三个工种就会合并成一个叫作 AI Builder（全栈 AI 构建者）的新岗位，以后不需要专门管产品的人，所有人挽起袖子自己写代码就够了。

可如果你去看一眼今年年底真实的硅谷招聘数据，会发现完全相反的事实。知名产品播客主播 Lenny Rachitsky 最近统计了全球九千多家科技公司的职位开放数据，结果发现在所有核心技术岗位里，工程师的新增岗位增速从前两年的 29% 和 15% 一路掉到了今年的 2.5%，产品设计师的岗位数量跌到了历史最低点，唯独产品经理的开放岗位比 2023 年的低谷暴涨了 75%，在所有核心岗位里的招聘占比从 16% 升到了 21%。明明大家都在喊“全员写代码、砍掉中间商”，为什么现实里公司反而在拼命找产品经理？11 月 22 日，在做出 Jira 和 Confluence 的企业软件巨头 Atlassian 待了 17 年的 AI 与产品体系负责人 Sherif Mansour 做客 Lenny 的节目，用他们内部真实踩过的一场大坑，把这个反常识的现象拆得明明白白。

**Atlassian 试了十支“全员 Builder”小队，为什么一个月就退回去了**

Sherif Mansour 在 Atlassian 的身份非常特别。他 2009 年加入公司时是 Confluence 的第一位产品经理，后来成为公司历史上第一位杰出产品经理（Distinguished PM），现在一面掌管着全公司二十多款产品的 AI 战略，一面带着 450 名产品经理。面对市面上铺天盖地的“全员皆 Builder”口号，他和团队没有停留在嘴上争论。既然手头有 450 名产品经理和大约 800 名设计师，他们干脆直接拉出大约十个真实的软件项目来做实验，既有从零开始的新项目，也有在老代码库上迭代的产品。

他们从各个团队挑选了一批最会用 AI 写代码的工程师、产品经理和设计师，编进这十支小队里。在这些小队里，没有传统意义上的产品经理和设计师头衔，所有人都是 AI Builder，每天的主要工作就是直接用 AI 写代码、发功能。头两周的效果好得让人不敢相信。Sherif 找其中一支小队的产品经理做一对一沟通时，对方兴奋得不行，说这种工作方式简直不可思议，每个人都在不停地造东西，推进速度比过去任何时候都要快，看来未来所有人真的都会变成 AI Builder。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eaf42274&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksnpWlIoIdQ1gfAfibgXjfQ2ZCscdphddDhocKibLvQm9ib8QOUSpweYBNW7WmIHgGCVQAIss0hLbe0RVtLuIfHKyicibwVWicI52c2w%2F640%3Ffrom%3Dappmsg)

没想到仅仅过了一个月，同一个产品经理又回来找他，第一句话就是“大家都退回去干自己原来的老本行了”。Sherif 当时愣住了，问他怎么回事。对方苦笑着说，事后看其实道理再明显不过：团队在原地打转，因为所有人都在埋头划船，船上却没有一个人看方向。大家每天都在用 AI 飞快地提交代码，可一旦遇到“接下来该先做哪个”“这个方案到底对不对”的关键分叉口，根本没人顾得上做决定。最后那些去写代码的产品经理和设计师发现，想要帮团队解开死结，自己能做的最有价值的事根本不是多写几行代码，而是停下手里的键盘，回去把用户背景和产品方向理清楚。

只要算一笔最简单的账，就能明白这十支小队为什么会卡死。在 Atlassian 的业务团队里，产品经理和工程师的比例本来就在 1 比 10 到 1 比 15 左右，底层平台团队甚至高达 1 比 20。当工程师用上 AI 编程工具以后，原本要写一周的功能现在一天就能交差，代码吞吐量直接翻了一倍。很多产品经理跟 Sherif 叫苦，说现在的 1 比 15 体感上就像 1 比 30 甚至 1 比 40，工程师写完代码回来问“下一步干什么”的频率比以前密集了好几倍。这就好比一艘大船原本装了两台发动机，现在突然换成了八台大马力引擎，船开得比以前快了一倍，这时候船长如果离开驾驶台跑去船舱里帮忙铲煤，整艘船只会以两倍的速度撞上礁石。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f91271e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAktkELudWEzQnI8mU1WLLkWJocSMnXX2vnofLCelhRQkswfhyB91XwTlMUW3Ycw1rzuKAbTDJsxVh0NmFG4yovmM2wDynVYHqOM%2F640%3Ffrom%3Dappmsg)

更有意思的是，Sherif 说这已经不是他在 Atlassian 第一次见到这种幻觉了。十几年前线框图工具 Balsamiq 刚火起来的时候，硅谷也流行过一模一样的论调，觉得画原型图变得像搭积木一样简单，人人都能当设计师。Atlassian 当年也把这类工具发给所有人用，结果得出的最大教训是：产品经理其实是世界上最糟糕的方案设计师。你能打开一个工具，不代表你就拥有了那个领域的专业判断力。AI 就像一个大功率放大器，它能放大你的长处，但也会以同样的倍数放大你的短板。所以三个工种的关系根本不是融合成一个圆圈，而是三个圆圈各自变大了一圈，边缘互相染上了一点对方的颜色，但每个圆圈的核心手艺反而因为产量暴增而变得更稀缺了。

**身在做出 Jira 的公司，Sherif 却劝产品经理“离需求池远一点”**

既然产品经理不该去跟工程师抢着写代码，那在 AI 时代，产品经理不可替代的核心工作到底是什么？很多人会脱口而出“拍板做决定”。但 Sherif 在公司内外反复纠正的一个误区恰恰就是这句话：产品经理并不拥有决策权，产品经理真正拥有的是“决策速度”（decision-making velocity）。

他讲了自己早年刚当产品经理时的一段糗事。那时候他的办公桌前面每天都排着一长队人，工程师和设计师轮流来问他这个功能该怎么做、那个需求排第几。他当时心里还有点暗爽，觉得全团队都围着自己转，说明自己是个不可或缺的明星员工。直到有一次他和主管做一对一汇报，吐槽了整整十分钟自己每天要拍板的事情太多、忙得连喘气的时间都没有。主管静静地看着他，等他抱怨完，只说了一句“Sherif，你得花更多时间在战略上了”。那一刻他才突然醒悟过来：桌前排长队根本不是因为自己厉害，而是因为自己成了全团队最大的堵点。

从那以后，他经常对 Atlassian 内部和外部客户的产品经理说一句话：“离你们的 Jira 需求池远一点。”每次他说这话，台下的人都会笑出声，说你可是 Atlassian 的高管，怎么能劝大家别管 Jira 需求池呢？他的解释非常透彻：当你觉得需求池里的 A 卡片比 B 卡片更重要、必须亲手去拖拽排序的时候，先停下来问自己一个问题，到底是你脑子里多了哪一条信息，才让你看出来 A 比 B 重要，而你身边的工程师却看不出来？如果你能把脑子里的这层上下文补给整个团队，和大家建立起一个“共享大脑”（Shared Brain），涵盖客户上下文、产品与市场上下文、以及公司商业上下文，那么团队里的工程师和设计师自己就能在日常工作里做出 90% 的正确决定，根本不需要排着队等你点头。

为了说明“共享大脑”是怎么长出来的，Sherif 讲了一个 2010 年他在做 Confluence 时的真实案例。那时候网页上甚至还没有 Emoji 表情符号，他们看后台数据，发现很多企业客户特别喜欢在 Confluence 文档里插入各种各样的小图标。如果只看定量数据报表，或者让今天的 AI 跑一份数据分析摘要，得出的结论一定是“用户喜欢图标，我们应该赶紧多做几套好看的图标包发上线”。

但 Sherif 有一个坚持了十几年的死规矩：绝对不独自做用户访谈，每次见客户必须拉上工程师一起进房间。在那次客户访谈里，他和一位女工程师亲眼看到客户在会议纪要里插满了红星星和绿星星。他们好奇地问客户这是在干什么，客户说红星星代表还没办完的事，绿星星代表已经办完的事。访谈一结束，走出会议室的那位女工程师当场就说：“我们干嘛不在文档编辑器里直接加一个能打勾的复选框（checkbox）呢？”放到今天大家觉得文档里带待办复选框天经地义，可在 2010 年，整个互联网上还没有任何一个网页文档编辑器把任务勾选框放进正文里。这个功能之所以能诞生，不是因为产品经理写了一份多么详尽的需求文档，而是因为工程师坐在客户对面，亲身经历了那个恍然大悟的瞬间。

我觉得这个故事放到今天比十六年前更有警醒意义。现在很多产品经理特别迷信效率工具，觉得自己去开个客户访谈，录下音来交给 AI 总结成五条要点发进群里，就算完成上下文同步了。甚至在 Atlassian 内部，450 名产品经理里有超过 90% 每周都在重度使用 AI，靠着内部开发的决策审查、需求文档起草、客户全景画像和反馈主题聚类这四类智能体，平均每人每天能省下将近 40 分钟。但 Sherif 依然反复叮嘱团队，AI 可以帮你填补信息差，唯独对用户的共情绝对不能外包给智能体。看一百份 AI 整理出来的痛点报告，也抵不上让工程师亲眼看着客户在屏幕前卡住三秒钟。产品经理把团队带进真实的场景里，把普通的写代码工程师培养成真正关心“为什么要做”的产品型工程师（Product Engineers），整个团队的决策速度才会出现质变。

**当所有人手里的智力都一样，为什么反而是“艺术家型 PM”最吃香**

一旦理解了产品经理的工作是给团队掌舵和建立共享大脑，接下来的问题就是：在 AI 时代，什么样的人最适合干这件事？Atlassian 内部有一套用了很多年的“产品经理手艺三角”（PM Craft Triangle）框架，是公司首席产品官 Joff Redfern 带进来的。这个三角形的三个顶点，分别代表着三种完全不同性格的产品经理：第一种是总经理型（General Manager），满脑子想的是 TAM（潜在市场规模）、商业模式、收入和利润率；第二种是科学家型（Scientist），做任何事都从假设出发，靠数据漏斗和 A/B 测试说话；第三种则是艺术家型（Artist），他们主要靠直觉、愿景和完整的用户体验来驱动，甚至经常反着来，先在脑子里画出一个让人心动的产品体验画面，再倒推回去拆解问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=adb19237&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkvV8nVv1Hdpqe9RfdFUGdWUOBib29HnZvnFnmibp8qiacibzG0WyrsiapO4x2B7VqRYaaozoRFv6XIBP2iaGAwuR2Xy0tUn7w2VvsZs4%2F640%3Ffrom%3Dappmsg)

Sherif 说，在面试的时候只需要问一个问题，就能看出来候选人落在这个三角形的哪个角落：“你最喜欢的一款产品是什么，如果交给你，你会怎么把它改得更好？”总经理型的人一开口就是有一块新的商业机会没被满足、市场规模有多大；科学家型的人会立刻提出几个转化假设和对比实验方案；而艺术家型的人则会直接拿起白板笔，给你描绘一套全新的交互画面。哪怕是没有工作经验的校招应届生，在做课后作业录制的讲解视频里，这种天性也藏不住：有的人前五分钟全是市场图表和商业论证，到了最后才草草带过产品界面；有的人则从第一秒就带着你走完用户的完整旅程，讲到哪一处小细节能让人会心一笑。

在今天的大中型科技公司里，最抢手、身价涨得最快的是哪一类？Sherif 的答案非常明确：艺术家型产品经理，以及真正有品味的设计师。原因很简单，当所有公司都能接入同样聪明的大模型、都能用同样便宜的成本在一夜之间抄完对手的功能列表时，功能本身已经不再是壁垒了，体验和品味成了唯一能把产品区分开的东西。很多人觉得未来所有的软件交互都会变成一个聊天框，跟智能体打字说话就是终极形态，Sherif 却完全不买账。

他拿 Atlassian 自己过去两年半的实战经历举了个例子。两年多前，他们内部曾为了“要不要在 Jira 和 Confluence 等二十多款应用里塞进 Rovo Chat（Atlassian 旗下的 AI 聊天助手）”吵得不可开交。反对的人觉得聊天框在很多场景下是最烂的交互体验，谁会想通过跟机器人打字聊天来填一张表单呢？最后他们还是决定把聊天框发上线，不是因为聊天框是终极形态，而是因为聊天框就像当年电脑上的 DOS 命令行。当年在 DOS 命令行里你也能做表格、写文章、玩游戏，后来高频的需求才长成了带图形界面的专门软件，但命令行永远不会消失，它既负责兜底长尾需求，又是一块观察用户在干什么的开放画布。

上线 Rovo Chat 之后，他们在 Confluence 白板功能里观察用户到底在对话框里输入什么提示词，结果发现了三种截然不同的演变路径。第一种是“提示词变成了按钮”：大量用户在聊天框里打字让 AI 帮自己把白板上的便签按主题归类，但在聊天框里选便签实在太蠢了，团队看到后直接做了一个框选便签一键归类的原生按钮。第二种是“提示词变成了工作流”：用户头脑风暴完，写一大段长提示词想把便签转成 Jira 里的任务卡，结果因为权限和工具没打通经常失败，团队干脆把它做成了勾选卡片直接生成待办的标准流程。第三种则是“提示词依然留在聊天框里”，比如让 AI 从 Salesforce 和云盘里拉出某位客户的反馈贴到白板上，这种低频又千人千面的长尾动作，就继续交给聊天框去兜底。

这套打法直接打破了硅谷另外两条流行的教条：一条叫“永远不要从解决方案出发，必须先定义问题”，另一条叫“千万别把 AI 硬塞（bolt on）进老产品，必须推倒重写”。在 Sherif 看来，对于已经有几百万用户、客户在 Jira 里已经建好了几十亿条真实业务工作流（从打车软件的投诉处理到电信公司的账单争议都在上面跑）的成熟软件来说，喊口号说推倒重写是最不负责任的。这就好像你买了一套带旧厨房的二手房，最聪明的做法不是第一天就拿大锤把厨房砸烂，而是先在旧厨房里住上几个月，做几次饭，看看水龙头和灶台到底哪里顺手、哪里别扭，再一点点把新的 appliance（电器）装进现有的动线里。

两年前他们就是在老的 Jira 自动化流程设计器里，硬加了一个“在这一步调用 Rovo 智能体”的方框。结果客户自己玩出了花，有人把工单分配给智能体做初筛，接着触发营销智能体调 Canva 生成海报，再交给社交智能体发帖，现在每个月有将近 1000 万个智能体在 Jira 和 Confluence 的循环工作流里自动跑任务。半年多前，他们更是从中总结出了一条极简的产品铁律：“任何你能对一个真人同事做的操作，你都能对智能体做。”你能用 @ 提及一个真人同事，就能 @ 一个智能体；你能把一张 Jira 任务卡派给真人，就能派给智能体；你能在 Slack 里跟同事私聊，也能在 Slack 里跟智能体对话。在设计评审会上，只要有团队端出一个专门为智能体发明的全新交互，Sherif 就会反问：为什么它不能直接走真人已经跑熟的那条路？十次里有九次，顺着现有的老路径把客户从 AI 新手带成 AI 原住民，远比逼所有人学一套新系统有效得多。

**硅谷都在停招应届生，Atlassian 却把招聘结构倒了过来**

除了“全员写代码”和“推倒重做”，Sherif 在这次对话里戳破的第三个硅谷流行共识，是“AI 时代不需要再招初级员工和应届生了”。几乎每个星期，都有其他公司的高管信誓旦旦地跟他说，现在招一个懂 AI 的资深员工能顶过去好几个人，应届生写出来的全是 AI slop（AI 生成的粗糙废料），培养一两年都未必能回本，不如干脆把校招停掉，让 AI 当资深员工的初级助手。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2179cb7e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAktN7cjT1vANNfrqpntpvq3yFJia0MIfrSSjrjw9cicVhJwAmBN3ndboicXBG6HBXV8gicrHAI6uklI9fYichK2cbmicf5C09L1jhepc8%2F640%3Ffrom%3Dappmsg)

Atlassian 同样在几千人的研发团队里对这个假设做了实测，最后得出的结论是：停招应届生，回答了一个完全错误的问题。它把招聘当成了算人头产出的吞吐量问题，却忽略了今天所有大中型公司真正头疼的死穴——怎么让手里现有的几千名老员工学会用 AI 的方式重新工作。对于一个在行业里干了十年、二十年甚至三十年的资深专家来说，“忘掉旧习惯”（unlearning）比学新东西难上一万倍。因为他们过去那套工作方法并不是错的，恰恰相反，那套方法非常管用，帮他们拿到了高薪和晋升，他们已经熟练到了肌肉记忆的程度。现在让他们放下老办法去摸索新工具，等于让他们主动接受自己在接下来几个月里变得笨拙和低效。

可有一群人身上完全没有“忘掉旧习惯”的包袱，那就是刚从大学里走出来的年轻人。Sherif 半开玩笑地说了一句大实话：“说得直白一点，我特别想要那些在大学里用 ChatGPT 和 Claude 写作业‘作弊’的年轻人。”你可以站在道德高地上批评他们偷懒，但你也得承认背后的事实：这帮年轻人在过去四年里，每天都在交作业的截止时间压力下，真刀真枪地试探大模型的边界，他们是真正意义上的 AI 原住民。他还举了自己 12 岁儿子的例子。小家伙学编程，从儿童图形化工具 Scratch 直接一步跨到了用自然语言对话的氛围编程（vibe coding），现在已经在用 Replit 自己写一款准备上架 App Store 的游戏了。他完整跳过了背语法规则的阶段，甚至会随口嫌弃某款顶尖大模型“不太行，刚才那一步没做好”。Sherif 在旁边听得目瞪口呆，跟儿子说“老兄，它刚刚帮你做出来的那个东西，以前一个程序员要写整整四天”，儿子却只是耸耸肩说“是吗，反正它刚才卡住了”。在他们眼里，不存在什么旧方法，世界本来就该是这样运转的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b81b7ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F15Dz37YtAkuMGoVHBcRyQ2rCChrfvEnHCJwL8SX2hsLCWrlgjF6WJQ3icoEnR5Dv9QQqS6J59IKoQQEmRicDK5SEaicczLsUdRxqiaQkrXBOCFk%2F640%3Ffrom%3Dappmsg)

Atlassian 内部的研究团队对员工和客户做了一项定量调查，拉出来的数据非常能说明问题：初级员工采用新 AI 工具的概率比资深员工高出 19% 到 38%，尝试新工作流和新工具种类的意愿差不多是资深员工的 1.8 倍。当然，硬币的另一面也完全属实，初级员工确实会制造出很多粗糙的 AI 废料，而且他们自己往往分不清什么是好、什么是坏。反过来，资深员工虽然一开始尝试新工具的速度慢，但一旦用起来，他们从模型里榨出高质量结果的效率远超新人，隔着一里地就能闻出哪些输出是 AI 糊弄出来的垃圾。道理也很简单：资深员工过去十年本来就在干“审核初级员工的粗糙初稿、指出问题、带着对方改到合格”这件事，这套本事拿来审视和调教大模型，简直是无缝切换。

看清了这个互补关系，Atlassian 直接把过去“两头小、中间大”的传统招聘金字塔倒了过来：大幅缩减中间层级的招聘，一头多招没有任何历史包袱的应届生，另一头多招眼光毒辣的资深专家，再把这两拨人故意绑在一起干活。每隔几个月，Atlassian 整个研发体系就会停下日常业务四天，全员同步举办“AI Builder 周”。在这四天里，你总能看到一幅特别有趣的画面：站在台上眉飞色舞展示各种新奇工具、自动化脚本和脑洞 Demo 的，清一色是刚毕业的年轻人；而坐在下面教大家怎么搭评测标准（eval）、怎么拦截低质废料、怎么把通用 AI 做出差异化质量的，全都是经验老到的资深员工。不是年轻人单方面等着老员工花两年时间培养，而是入职第一天起，年轻人就在帮老团队打破惯性。建设团队的目标从来不是找一个无所不能的“十倍个人”，而是凑出一支互相补位的“十倍团队”。

**我自己的一点思考**

听完 Sherif Mansour 这场八十多分钟的对话，我脑子里一直在想一个问题：为什么这几年硅谷社交媒体上流传最广的那些关于 AI 的金句，一旦搬进真实运转的公司里，十有八九会让人摔跟头？无论是“产品经理要消失了、全员都该去当 Builder”，还是“千万别把 AI 硬塞进老产品、必须从头重写”，又或者是“有了 AI 就别再招应届生”，这些话之所以能刷屏，是因为它们极端、干脆、适合做成三句话的海报；但它们之所以危险，是因为它们把所有不同规模、不同阶段的团队混为一谈，抹掉了最关键的上下文。

如果你今天只是一个三五人的早期创业小团队，或者在大公司里负责一个从零到一的边缘探索项目，手头一穷二白，那你当然应该找一个既能想产品、又能画界面、还能用 AI 一天写出原型的全能 Builder，先把东西做出来活下去再说。可一旦你的团队跨过了二三十人的门槛，一旦你手里已经有几百名工程师和成千上万每天依赖你的老客户，你的瓶颈就完全变了。当 AI 让每个人划船的速度都翻了一倍，整个组织最缺的不再是多加两把桨，而是有人站在船头看清楚礁石在哪里、目的地在哪里，并且把海图装进每个水手的脑子里。

这其实也是我最近看 AI 行业最大的感触。技术把“把东西做出来”的成本打穿地板之后，并不会让所有分工和专业手艺消失，反而会让那些原本藏在执行背后的隐性能力浮出水面。怎么帮团队补齐上下文、怎么在功能同质化的时代守住体验的品味、怎么向公司创始人那样提前看到“电影的第十章”再带着还在第一章的团队跟上来、怎么让毫无包袱的新人和经验老到的老手互相喂养，这些事没有一件是靠多写几行提示词就能解决的。划船变得越来越便宜了，看准方向、把一船人拧成一股绳这件事，才刚刚开始变得真正昂贵。

**结尾**

也欢迎大家留言讨论，分享你的观点！

觉得内容不错的朋友能够帮忙右下角点个赞，分享一下。您的每次分享，都是在激励我不断产出更好的内容。

**欢迎关注深思圈，一起探索更大的世界。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da660034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkuyLFYZ6mibkr6uNKaBGlHDLRRqz683ymmZYoeK0b5mGhjibXaWqNUE3JcABxYGia1ZH2eicwLsBN6lhx8Gxo4ddFHaXo2o0Gc6MFQ%2F640%3Ffrom%3Dappmsg)

**- END -**

**往期文章**

[**两个“特别坑”的AI产品创业方向，你知道吗**](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487112&idx=1&sn=536a697321489223a6893e4a565123d4&scene=21#wechat_redirect)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483795&idx=1&sn=41fde9cbffc00fc498b97d44e2e2111e&chksm=ceca9850f9bd11463d673f37f6bce26465c3e20584bbcb0a81ff92a38f451ca827f91edb7859&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bce835f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F15Dz37YtAksB33oqO6waE4CcO2SRKprgGwhiaQG47UvgcUfVMfKBKCkqKhJLLM165iad4INMDMCy3VlU16LmM6iaEnBd4kd17waqKeiaQd5bkEc%2F640%3Ffrom%3Dappmsg)](href "https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487112&idx=1&sn=536a697321489223a6893e4a565123d4&scene=21#wechat_redirect")

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483795&idx=1&sn=41fde9cbffc00fc498b97d44e2e2111e&chksm=ceca9850f9bd11463d673f37f6bce26465c3e20584bbcb0a81ff92a38f451ca827f91edb7859&scene=21#wechat_redirect)

[**速度将成为AI时代唯一的护城河**](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487823&idx=1&sn=1673f78279211c04a14e9dcf157f4721&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6fb99d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAkv01kaFUryHQCBJibxnPP0A1x3jZIphCMjNPvC6W9zFhXnuibbgQkJSKh26oNrjbWASkXT1nC3PAXHyDdB4sNDc36UbsbQYJNP1Q%2F640%3Ffrom%3Dappmsg)](href "https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487823&idx=1&sn=1673f78279211c04a14e9dcf157f4721&scene=21#wechat_redirect")

[**a16z重磅预测：Vibe coding赢者通吃？错了，垂直专业化才是未来**](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247489057&idx=1&sn=708c6673da1ab453f1586c729713139f&scene=21#wechat_redirect)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483847&idx=1&sn=5333d3019a54be79d65d0d0987bb202d&chksm=ceca9804f9bd1112514043c11114ca78f732c7815a61371f058444c365891bd9b352a21c37b2&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e35b090d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F15Dz37YtAktticcozyPycvqbtqzGQ5JAgsyiavicWBQCQTjz0Y63YkJMoRWxjJyibxasbvTCp4MTuA5oftMpkWWp5ibyvE14Hlwnrs87siavTAPibo%2F640%3Ffrom%3Dappmsg)](href "https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247489057&idx=1&sn=708c6673da1ab453f1586c729713139f&scene=21#wechat_redirect")

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483847&idx=1&sn=5333d3019a54be79d65d0d0987bb202d&chksm=ceca9804f9bd1112514043c11114ca78f732c7815a61371f058444c365891bd9b352a21c37b2&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e7262f43&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NDc2MjQxMg%3D%3D%26mid%3D2247495840%26idx%3D1%26sn%3Da9f6d08747b818e63994277c9657e840)
