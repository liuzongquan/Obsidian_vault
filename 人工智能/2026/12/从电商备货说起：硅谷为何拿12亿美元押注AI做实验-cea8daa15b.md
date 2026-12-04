---
title: "从电商备货说起：硅谷为何拿12亿美元押注AI做实验"
source: "有新Newin"
category: "人工智能"
score: 80
published: "2026-12-04T11:50:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503414&idx=1&sn=604a07e51ab2bf6ca76dd24730274074"
tags: ["Discovery Loop", "Jeff Dean", "12亿美元融资"]
---

# 从电商备货说起：硅谷为何拿12亿美元押注AI做实验

Jeff Dean 创办的 Discovery Loop 完成12亿美元种子轮，目标让 AI 自动跑实验并据此决定下一步尝试。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503414&idx=1&sn=604a07e51ab2bf6ca76dd24730274074)

## 内容

原创 有新 2026-12-04 11:50 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e7cb571&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPQ3MNFbl39cicA4uOdaWjXs0W3ibvsTw5SxXIeo0skfbtX6sib9SmFstzZohpFcosdRTgcHaJeroJI1c2L6d22cB6ibtGh571lwAicaGcdpFqxHE%2F0%3Fwx_fmt%3Djpeg)

美国当地时间 12 月 2 日，谷歌前首席科学家 Jeff Dean 创办的 Discovery Loop 宣布完成 12 亿美元种子轮。它想把类似的试验过程用到科研和工程里，让 AI 不只提出方案，还能跑实验、看结果，接着决定该试什么。团队先拿自己的机器学习研发开刀。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4a4f21a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39fiaBLf3LFLZWpYF7GHh9VuGEO7jpsazrwsf6egVLGmzFibqljbjpBe9gnLqV83NTIbPG1oJeGrdLfZviapw2UW35QVezA0JYxxkQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2bce34a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39dQa0Apd45H4QGuibXt1wK9ggqkliawz47nYZGXoQyImG9H9AvIib8CJPwa1h3wzBUvnu3ibmopVQ5VdicNemAy7gcibN4EyLQunoTzs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

“检验一切知识的办法，是做实验。”——理查德·费曼，《费曼物理学讲义》

荷兰电商 Coolblue 在蒂尔堡有一座中央仓库。货从这里拣出、打包，送往荷兰、比利时和德国。公司承诺次日送达；如果库里没货，再快的配送也没用。

Coolblue 的数据团队给谷歌的一款 AI 工具出了道题：把未来 28 天的销量估得更准。但不能只看这四周的总量。假如月底一算总数对了，第一周的畅销品却没备够，预测对仓库的用处就打了折扣。

他们把前 7 天和完整 28 天一起纳入评分，还规定：低估需求，比高估需求扣分更重。 两边都是算错，但对这家公司的代价不一样。AI 要比较的不是哪份报表最好看，而是哪种预测方法更符合这门生意的要求。

用谷歌的 AlphaEvolve 试过约 200 轮后，Coolblue 的数据科学家说，新方案比当时在用的方案降低了超过 5% 的加权预测误差。这个数字衡量的是预测，不是实际少缺了多少货，更不是多赚了多少钱。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d30ddc6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39dKZgwiaV2c9YmFo6tECJRPRLffUqpApFLASznu2pOibYUgmDUic1vKVXMyibAOY4MINyJI7RLx9PzickQxdUXvnZqibu0KPKkGD6aicA%2F640%3Fwx_fmt%3Dpng)

仓库发运作业，Coolblue 官方仓库

做这次试验的是 Coolblue，用的是谷歌的工具，而不是 Discovery Loop 的产品。不过，它把后者的一个问题讲得很明确：当 AI 可以不停地试新办法，谁来定什么算进步？上一轮的结果，又该怎样用来挑下一轮？

美国当地时间 12 月 2 日，谷歌前首席科学家 Jeff Dean 创办的 Discovery Loop 宣布完成 12 亿美元种子轮。它想把类似的试验过程用到科研和工程里，让 AI 不只提出方案，还能跑实验、看结果，接着决定该试什么。团队先拿自己的机器学习研发开刀。

# ▍实验不用线性等待了

在斯坦福和李飞飞对谈时，Dean 描述过一个研究员熟悉的场景：一项实验半夜结束，要等人起床来看结果，下一项实验才会开始。哪怕实验只跑了一阵，下一台机器也可能空等几个小时。让 AI 看完结果就安排下一轮，先帮团队省下的是这段等待。

假设现在要让一个模型回答得更快。AI 可以改一段代码，也可以换一种处理输入的方法；但想知道到底有没有改好，还得拿同样的题给新旧两版做一遍。速度上去、答错的题也变多了，这个改动就未必值得保留。

这和网店的题很像。只考全年平均销量，模型就不必优先管下周会不会缺货；只考运行速度，研发工具就可能把正确率丢到一边。评分不是等实验做完再填的一张表。你选什么来量，决定机器会往哪儿试。

Coolblue 的改动不只是让模型反复报数字。根据谷歌披露的案例，AI 改过哪些信息拿来做预测，也试过把几种预测模型的结果合起来。每个候选办法都拿同一套规则比较，表现好的办法才值得继续改。在这组实验里，AI 改的是备货前的预测方法，不是采购单。

Discovery Loop 想接手的，是研发里类似的接力：写出候选改动，提交给机器运行，把结果记回同一个项目，然后把下一批实验排出来。Dean 在斯坦福展示，实验可以同时进行；一条暂时放下的路线，如果后来的结果对它有利，也可以被捡回来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69c73b4b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39eXx6lpic1o8ianaECWBicjUwWtc69VsHU4SJIHGasRKRYzPPAs4Vqa1TTQSJagkSXWic2d9PSgQUe5wcAed10B4y9JTRzbWyGKS3Q%2F640%3Fwx_fmt%3Dpng)

多组实验并行，斯坦福 HAI 公开演讲

这和请 AI 一次列出二十种办法不同。一次性生成的清单并不知道第一种办法为什么失败；连续做实验的系统，至少要能把失败与那次改动对应起来。是这段代码本来就不行，还是跑实验时换了硬件、数据甚至测试题？不弄清这件事，跑得越快，越容易忙着追一个假进步。

Dean 也区分了这和「递归自我改进」。用 AI 反复试出一个更准的读片模型，是把一道题做得更好；连负责提出实验的系统也被改进，并用新版系统继续改进自己，才是他谈到的递归。Coolblue 的案例属于前一种：变好的是销量预测，不是负责想办法的 AI。

# ▍先拿自家研发来试

这轮融资由 Radical Ventures 和 Khosla Ventures 共同领投，Lightspeed、Kleiner Perkins、Doerr Capital 和 Alphabet 参投。公司还列出 200 多名个人投资者，包括 Geoffrey Hinton、Yann LeCun、李飞飞和诺贝尔化学奖得主 Jennifer Doudna。但最能解释这支团队在做什么的，不是名单，而是新公司头几天就开始搭的四套工具。

一套记住每次代码怎么改，一套让不同机器能取到文件，一套给排队的任务分配机器，还有一套让写代码的智能体分头做事而不把彼此的改动弄乱。四件事都不新。问题在于，以前它们主要给工程师用，现在得允许 AI 把这些动作接成一条能反复运行的流程。

举个例子，如果两组训练同时跑，后来只有一个数字变好，团队至少得找得回两组实验当时用的代码和数据。否则，下一轮 AI 学到的可能不是「这一招更好」，只是「这一回恰好换了一台更快的机器」。把这些记录保留下来，影响的是上一轮的结果能不能真的用到下一轮。

这也是四位创始人过往分工的用处。Sanjay Ghemawat 参与过 Google File System 和 Bigtable，做的是怎样让文件和数据在很多台机器上可用。Quoc Le 和 Oriol Vinyals 做过序列到序列学习，后者也参与领导 Gemini。Dean 的经历横跨谷歌的大规模计算系统和模型研发。新公司要把这两边再接起来：一边改模型，一边让机器和软件跟得上实验的速度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7762bb4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPQ3MNFbl39chls4pLLWiab7e1KNymeoRG4ALUQ6kU2P2IYp4Xd6bcJJCKLoBz93Yqa5xG5xEdvj85paJEyrQTj0aZD6gmuickjgp4UacRRUdI%2F640%3Fwx_fmt%3Djpeg)

创始团队分工，Discovery Loop 创立公告

团队从 8 月成立时就说，先做自己的第一批用户。自己的程序和数据能直接拿来跑，机器怎么排队也能自己定。遇到一项有用的改动，第二天就可能用在公司自己的开发里，而不用先等客户开权限、迁数据、定验收。

到 12 月，Discovery Loop 有 43 人。公司说已运行 5,000 多轮自动改进，题目包括自己的模型、运行实验的工具和一些正在探索的小问题。它也开始把部分早期结果拿给少数企业看。5,000 多轮是公司披露的尝试次数，不是 5,000 项发现，也不是 5,000 个付费项目。

新公司自己做实验的一个好处，是可以走完最后一步：判断要不要真的把改动用上。对外卖同样的工具，会多出几道工序。客户的上一次实验可能写在一份内部文档里，新一批结果又存在另一套系统里。AI 要是看不全，能写出新代码，也未必知道那条路上个月就试过。

这也解释了为什么公司最早自建的是版本、文件和调度这些基础工具。在一台机器上重复试十次，手工整理还说得过去。多个智能体分头改几百次，哪一项改动可以保留、哪一项应当回退，就得让整个团队找得回证据。

在斯坦福的较早一场公开对谈里，Dean 提过约 20 个自动改进流程正在运行。这个数字数的是「同时有多少道题在做」，融资公告数的是「累计试过多少次」。把两者放在一起看，有用的信息不是算一个增长率，而是看见这套工具不只跑了一次演示：它已经进入团队日常做实验的过程。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7af0c8cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPQ3MNFbl39dnDab4G3t6I17iambzH4Acbzib94TFdp8TDeL8DWhYnqqTju5Oa1DRnvFy2hQgqdYsjg6nPhGtWk1ia3qke7csxr6fk3d8Hcia3G0%2F640%3Fwx_fmt%3Dpng)

早期实验进展，斯坦福 HAI 公开演讲

Dean 在融资公告里还说，按团队的一些指标，他们的人均产出至少是此前经验的十倍。公告没有给出那些指标和比较对象。对外更容易解释的一件事，是它能把过去停在「等人看结果」的活儿接着往下跑；这和一名研究员一年能多交出几项成果，还不是同一个数字。

# ▍客户的钱会花在哪儿

回到 Coolblue。对网店来说，备货不是一场算法比赛。少买一批畅销货，可能丢掉的是几天订单；多买一批慢销货，占住的是仓位和现金。预测准确对它有用，是因为这个数字会被拿去做采购决策，而不是因为数据团队多了一张好看的图。

也不是每个预测得更准的地方都值一样多的钱。比如有些商品隔天就能补齐，预测少了十件也许问题不大；如果货在海上要走几周，错过一次采购时点就难补。反过来，某种商品即使一周销量报得很准，最后多买的货只能打折出清，也未必值得。同样是「误差降了」，要看错误发生在哪儿、出了错有多贵。

研发预算也有对应的账。团队本来就要花工程师时间、租机器、买测试工具。在一轮实验可能拖几天的项目里，少等一晚，多排一组有用的对照，价值可能比把便宜的实验再多跑一百次更大。另一方面，给 AI 更多机器，让它什么都试一遍，也可能让账单先涨起来。

因此，和「AI 帮研究员写东西」相比，更具体的入口是原本就有人付钱做比较的环节。软件公司每次发版都要测改动是否更快、有没有添新问题；模型团队也一遍遍比较训练设置。测试已经在那里，前后的结果有办法放在一起看。能从这些活里省下重复操作，或者让团队更早放弃一条走不通的路线，才容易说明买这套工具有什么用。

以软件团队为例，一次改动能否过关，不只取决于跑分。测试机器上快了一点，上线后如果让旧用户的配置失效，这轮优化还是要退回去。好的试验不只给出一个更高的分，还能给工程师一份可对照的结果：改的是哪几行、在哪些条件下快了、原来能跑的东西还剩哪些能跑。

买方付的钱，也未必来自新设的「AI 创新」预算。更直接的对照是：原来谁在重跑测试，谁在翻日志找原因，以及更早发现错误能少花多少机器时间。只要那项工作原先已经有人、有费用，客户就有现成的账可以比。

另一条路则不是卖工具，而是团队自己用这套系统做研究，把有用的结果拿去合作。前者像给研发部门提供一套试验台，客户看的是它能否接入自己的代码、数据和设备；后者卖的更接近成果，客户在意的是得到什么、能不能复现。Discovery Loop 目前公开的是内部使用，以及给少数企业展示初步结果，还不能把两种生意里的任何一种当成它已经跑通的收费方式。

先做能在电脑里运行的实验，也意味着最初的优势未必能原样搬去所有行业。改一段训练代码，快不快可以在机器上比；但芯片设计通过屏幕上的模拟，不等于工厂做出来一定能用。AI 能帮人先筛掉一批候选，真正需要交给工厂或实物测试的那部分时间，仍得算进去。

Coolblue 没有把「多跑 200 轮」当成成绩，而是拿改过的预测和原来的版本比。Discovery Loop 把自己的研发放进这套系统，也是在做类似的事。当试一个办法变得更便宜，真正贵的还是试错后的账。网店算的是缺货和库存，研究团队算的是时间、机器，以及少绕了多少弯路。

# 资料来源

[1] Our Seed Round，Discovery Loop

[2] Announcing Discovery Loop，Discovery Loop

[3] Confronting Our AI Future: Closing Keynote “Discovery Loop” with Jeff Dean and Fei-Fei Li，斯坦福大学以人为本人工智能研究院

[4] Solve harder problems with AlphaEvolve, now available to everyone on Google Cloud，谷歌云

[5] Infrastructure，Coolblue

[6] The Feynman Lectures on Physics, Vol. I, Ch. 1: Atoms in Motion，加州理工学院

**✦****精选内容****✦**

**[AI让软件更好做了，一家英国初创公司却融了5亿美元去收购老软件](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503363&idx=1&sn=a5db71e5cdf982a5da7170ecd700c57e&scene=21#wechat_redirect)**

**[前苹果首席CPU架构师获Coatue两亿美元领投，押注AI数据中心CPU](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503348&idx=1&sn=ca355bdf526b28714f94fc46b5721f22&scene=21#wechat_redirect)**

**[办公 Agent 卡在“最后一公里”，腾讯 WorkBuddy 决定直接接管桌面](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503339&idx=1&sn=ce1b2493e2e55ade3843b76aa4b7a769&scene=21#wechat_redirect)**

**[何小鹏重押物理 AI：明年 1 月量产人形机器人，跨过从算法到制造的分水岭](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503305&idx=1&sn=854fceb9db760b7e97ddcc7bb7fd18a4&scene=21#wechat_redirect)**

**[FSD v15 与 Optimus 共用世界模型， 特斯拉复用了什么、又绕不开什么](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503247&idx=1&sn=302e39172655b6bd639bce8d528149c3&scene=21#wechat_redirect)**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df26114d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39cWjXFaSNHSSTejrdUeN3GRfDic9HcFgTgrEV9xEExS7B7XDrMMBMETR4ibqIBXbLuNLj5P4lFWQ1vYUBVpL8HBoQkeWkOhcwM0k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b9b985a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39d45nB0UrXRrcQic6uEW8ia5SsKAyicRafceHnYnx7aaGrDGJLiaZXX969HMg00BL5xxYj2EkCAWICCXGYlX4nC8riaIT4up2JibXwyc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0e098b1e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NDkyMTQ5Mw%3D%3D%26mid%3D2247503414%26idx%3D1%26sn%3D604a07e51ab2bf6ca76dd24730274074)
