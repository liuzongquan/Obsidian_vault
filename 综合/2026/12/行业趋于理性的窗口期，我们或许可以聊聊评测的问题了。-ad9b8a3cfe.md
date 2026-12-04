---
title: "行业趋于理性的窗口期，我们或许可以聊聊评测的问题了。"
source: "硅星人Pro"
category: "综合"
score: 72
published: "2026-12-04T11:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b"
tags: ["具身评测", "benchmark", "LIBERO"]
---

# 行业趋于理性的窗口期，我们或许可以聊聊评测的问题了。

具身算法研究员结合多方访谈，讨论具身智能评测维度单一、打榜为结果等问题及改进方向。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

## 内容

天南 2026-12-04 11:26 北京

以下文章来源于：天南具身公园

**天南具身公园**

大模型及具身算法研究员，通俗易懂讲具身智能的技术&产业。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e1bfa93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FNibXhSic14fNj745sa0u1WkW1C8SgkAaZYKgaKS766ArgzyiaYhRcK6jE5icMP3lVeILLJGgaPfy7yrXbVibbM17ISjbzy1p1yNFpnV49wkKhPZ4%2F0%3Fwx_fmt%3Djpeg)

**我一直有个暴论，评测是目前各个领域最大的卡点，也是实现广义 RSI 的最大卡点。**

尤其是在行业还不太成熟的阶段，更需要评测来告诉大家问题出在哪里。

比如AI制药，你有了新的蛋白质结构后，仍然需要大量的实验评测。

比如AI物理，你想造化学分子，AI 出了参数后，你仍然需要现实评测才知道参数是否有用。

比如具身领域，也是同样的问题，目前的真机实验很难实现闭环。

......

所以你能看到各种各样的具身 benchmark 推出，我让 AI 简单查了一下，**去年有 40个，今年有 70 个 bench。。。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8bc72dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FNibXhSic14fNhcuqVkDicdpq9w2ykN3rkZXnHaD1diaHgXjQebHicMUtlsArQ6UzSWq0WVqwpzKOqVbiafAp8R0qgAySuVterc5LHES1nH6lZFic0Y%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

于是我也对这件事产生了好奇，**大家真的用好评测了吗？或者说评测真的对模型进步起到非常积极的作用了么？**

而这个问题的答案，或许就没那么正向了。

**坦白说，我觉得大部分公司在 bench 上打榜这件事，都是把它当结果。**

**可我对评测的认知是工具和手段，结果只是表现形式。**

实际上，我做算法这些年，也刷过很多的榜单，里面一定有非常多的Trick。

而这两个月，我也感受到了行业开始正本清源的迹象。

**或许，在年末的这个时间节点，我们也可以和大家坦诚聊聊真正的看法了。**

于是我们内部联系几位小伙伴。

有了做具身算法的博士和工程师、做真机评测的负责人、做仿真评测的某博士、深耕产业评测的中国工业互联网研究院专家，以及投资人，充分交换了各自的意见。

**我聊下来最大的感受是，具身的评测还没有发挥出它该有的价值。**

所以我也想用今天这篇文章记录一下当下具身评测的现状，也探讨下未来可能的一些方向。

希望大家可以 enjoy ~

1

**评测当下处于非常割裂的状态。**

**你会明显的感觉到具身的评测，当下是非常割裂的。**

评测的核心价值在于帮助研发归因，让人可在评测任务下观测到收敛的可能性，并对进步进行解释。

而和我交流的几位工程师和算法博士，有一些共性的看法。

**1）具身评测维度太单一。**

这是一位有智驾和具身双重经验的博士。

他使用最多的具身 bench 是 LIBERO、LIBERO-Plus 、 RoboColiseum、RoboDojo等等，用他的话说「这些评测是大多数模型都会测试的」，那还是有一定代表性的。

![RoboDojo，下半年关注度最高的 bench 之一了。](https://wechat2rss.bestblogs.dev/img-proxy/?k=28884549&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FNibXhSic14fNiaYDQe12GDknXAZJIEhnh26aBmr09Bl7GtPcWgnr0pweylF7ArLHp6LdoD2uZiau4ykhb0j5N9HiaWibzaWymkFCaOnRBOm2hMfc0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

RoboDojo，下半年关注度最高的 bench 之一了。

指标大多是什么呢，最多的就是 Score 和 Success Rate，但底层上这俩是同一个视角，只是Score把中间过程拆得更细，然后是围绕不同任务的这两个指标（长程任务/灵巧操作），还有的测一些泛化。

一些世界模型的评测 bench 还会有更多的指标，但就和具身本身的操作属性没那么相关了。

他给我反馈说：「**具身的评测还是单一了，以及这些指标对业务的用处不大。**做的好或者坏，在真机上可能又是另一种表现，以及也没办法给业务很强的正反馈。」

如果和智驾、大模型对比的话，会更明显。

智驾的闭环评测有安全、平稳、舒适性一堆约束，感知也有各种检测、分割、准召的指标。这么多指标配合各种损失函数设计，才能最终落到开车这件事上。

**归根结底，这些都是人类可以明确归因的指标。**

大模型那边的评测维度也很丰富，一个专门做大模型评测的同学跟我说到，他们会测各种指标：OCR、Caption、Grounding、QA、Reasoning等等，以及还有各种业务性专项能力。

基本上就是利用模型构造大批量数据，针对不同领域业务特性构造评测集。

**但对语言模型来说，评测其实要比智驾更难。**

因为智驾系统跟人一样，作用的对象都是车，这事好评价，但在复杂和开放任务上，语言模型的评测也很难做归因。

但语言模型评测能更好控制变量，任务本身是连续的，任务对象中间不会产生新的反馈

**而在具身天生是闭环的，新的动作产生新的观测，成功判据的颗粒度要求也更高。**如果只盯成功率，模型就容易过拟合，关注的东西越单一，泛化就越更差。

**这三者放在一起对比，你会有非常非常明显的落差感。。。**

**2）标准不统一，以及真机评测不好复现。**

中国工业互联网研究院马新翔专家重点跟我聊的是工业部署里面的评测标准。

这里的标准分为几方面。

**首先各个应用场景里面哪些环节是具身可以应用，还没有完全定义出来，**以及应用环境确定之后才能进一步设计量化的评测指标。

**其次测评的环境**，测评的方法也都千差万别。

**最后测评过程需要规范**，应尽量减少人为主观判断成分。

......

其实关于标准甚至可以单独和大家聊一次，标准现在是非常大的一片空白，毕竟行业还处于非常早期的阶段。

目前主要由具身智能机器人企业、科研院所主导，还是需要整个业界各单位积极参与进来，才能使标准的价值最大化。

**具身的高校博士跟我聊了他在真机评测上面踩的坑。**

真机评测的可复现性不强：换一台真机、换个位置，实际执行的效果都要再打个问号。

![图源 LIBERO 评测，展示测试条件的变化。](https://wechat2rss.bestblogs.dev/img-proxy/?k=21e7afd6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FNibXhSic14fNhkfT6KMVQMOJsticSE8dJHHB59qfTw5eFsOAqJI7TicibzNz4Daoy48iccYonyYGgChbTZaSOElvO6q6yyFOcVSXRn0G3RbiclPTNU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

图源 LIBERO 评测，展示测试条件的变化。

很多实验室有一台真机，采一点数据拟合一下，真机指标就能做得比较高。

RoboChallenge 的负责人也有跟我交流了很多。

包括真机评测会遇到硬件上的很多问题，比如多次执行后的漂移。

以及成功率本身也有口径上的问题。有的用了 harness 的方案，多执行几次，成功率就会跟着提升，「那这些其实就没有统一的评价标准了呀，但现在都放在一起评」。

在规则允许的范围内，失败后能重来本身也是能力。

**难点在于，试一次和试五次的结果都一张表里统计，也就失去了公平对比的意义。**

**3）评测和模型研发、业务之间是割裂的。**

这是一位具身工程师跟我聊的。

他说智驾在公开数据集上有了结果，差不多是可以给业务尝试的，至少大概率不会是反向的结果；公开 benchmark 统计出来的共性问题，也能泛化到量产上。

**具身还达不到。**

某个场景成功率低，就针对它标注、多 repeat 几遍数据、多 rollout，单个场景的分数能调上去，但也没办法做到其他场景的共性提升。

而工厂场景就更难，他们一上来就问节拍和任务完成率，可针对业务给的指标现在又没办法很好的去定义评测的细分维度。

中国工业互联网研究院马新翔专家也 offer 了类似的逻辑。

在汽车厂房里搬运、巡检、分拣、装配都算应用，但不同的应用难度千差万别，测评的方式肯定也要专门定义，目前也很难只通过某项任务来衡量是否具备应用的能力。

**到底什么样的能力，才算在场景里能用起来，他觉得这件事得先说清楚。**

**所以虽然大家都在堆评测，模型和业务两头真正得到了什么，目前还是比较混沌的状态。**

1

**评测方提供的观点。**

我接着又去找了两家评测方。

就是 RoboChallenge 的负责人，和仿真评测的一位研究者（要求匿名）。

**大家对刷榜的动机确实也都持保留意见。**

> 比如普遍集中于打榜、招投标，功利性的需求，导致评测的结果一定是不公正的。
>
> 运动员当裁判，企业下场做测评，导致公信力受到影响。
>
> 其他的话我也不能多说了，大家能 get 意思就好。

**反正盯着榜单刻意去刷，其实是一种自欺欺人的行为。**

我也分享下从评测那边交流的一些看法，为什么具身的评测会这么割裂，原因出在哪儿。

**1）通用的题，装不下千行百业。**

**RoboChallenge 的负责人给了我一个解释。**

> 学术类榜单可能要考虑通用性，你不能指望所有人都去刷工厂打螺丝的榜单，大部分的 bench 还是会考虑日常频率高的任务，比如叠衣服，pick and place等等。
>
> **这就是非常现实的因素**，如果把 benchmark 做的太垂直，受众就会很少。
>
> 灵巧手评测的话，或许还能复杂一些。

仿真研究者对现在的任务设计就很不满意：「你每天让它叠方块、叠碗……**就是实验室级别的玩玩具。**」

**我问他理想的评测是什么样，他收敛成两件事**：任务定义是真实生活里希望机器人能够替代的工作，指标是在那个场景里什么算好，比如能不能 24 小时不被接管等等。

以及具身的工程师也 offer 了个很形象的对比。

他说老家的工会每年都会办职业技能大赛，纺织工和车工、钳工的考核本来就不一样。

**「人有多少种体力劳动，具身就应该有多少种评测」。**

![通用评测都在测哪些任务，图源 Table30。](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d6d4ef5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FNibXhSic14fNjQWJuKgMbsjID78nCCiaZ8ibly3ngFmCcQN53W7G5pbEkOam4V0yfx46N0huxgO3G6zRONVm92oCQhjtIoHJlLCIb4PNicpuO4KA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

通用评测都在测哪些任务，图源 Table30。

**2）现阶段具身的能力或许还不适合更复杂的评测方式。**

也是 RoboChallenge 负责人提供的视角。

他也认可具身评测维度单一的现状，然后讲了他的纠结：

> 「在一个行业的通用能力还没有很强的情况下，你又提出来很多不同的指标，**那你到底在牵引大家往什么样的方向去做呢？**」

他的意思是，连任务都完成不了，还谈什么通用和效率呢。

**说实话，在聊之前，我没有意识到这个问题。**

以及我也没有答案，我之前会认为评测需要更丰富的维度来描述不同的具身能力。**但听了上面的解释，我也表示认可。**

不过，中国工业互联网研究院马新翔专家给了应用这头的视角：先从真实产线里挑环节，统一测速、测力的仪器，再看节拍、能连续工作多少小时、换一块板子还能不能做。

具体工位上，指标多由生产要求给出；公开榜面向通用能力，还是绕不开上面的纠结。

**只能说抛给大家一起讨论，也听听大家的想法。**

以及 RoboChallenge 内部的评测，看的东西确实也会更多。

比如人工接管时间占比，预训练和后训练设计不同的评测方式等等。

仿真研究者的划分也类似：预训练期待 zero-shot 能做一些事，后训练如果针对某个特定任务，就希望直接做到 100%。

**3）真机 vs 仿真评测，各有千秋。**

关于真机评测和仿真评测的讨论，大家都有自己的屁股。**没有对错，也都是为了把事情做好。**

![真机和仿真的对齐示意图。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a230fbb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FNibXhSic14fNhBictavYYQPzmgamvWBNqhlZcvVCYqu8h04icY1Ln3ibWr5olXTL1AvWayQjqeicwR8CpRaECo3W8b85aHDPozcp8ZibQSmUiaNbDiaQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

真机和仿真的对齐示意图。

RoboChallenge 的负责人强调真机校验的价值。

他的理由是，仿真和真机的结果「**只是呈现一定的正相关**」；仿真还能推一步、停一步，物理世界没办法暂停。

**更麻烦的是硬件**，很多轻量协作臂有齿隙、回差，上午和下午表现都不一样，传感器还有温漂。在他看来这些很难在仿真里复现，团队相当多的精力都花在这上面。

代价肯定是实打实的，硬件的成本、人力和运维的投入都大，真机测试还需要人工介入的环节。

但这些问题你都没办法在仿真里面遇到。。。

仿真研究者的说法是：「**真机决定仿真，而不是仿真决定真机。**」

仿真能并行测试、缩短等待，所以他认为评测会越来越多地放在仿真里。

**不过前提是先把真实工作场景还原进去，并和真机严格对齐。**可对齐太难了，只能说大模型加持下的仿真或许会有新的逻辑。

所以现在大家都能 get 到的逻辑是，仿真的效率高，真机更真实，这两点有没有结合的空间呢？

**或者说，评测面临这么多的问题，也是有非常多现实的约束。**

我们有没有可以尝试进一步的探索方向呢。

1

**大模型进来后的评测逻辑。**

下面，我也分享一些交流之后的浅显看法。

[其实最近我也看到了不少用大模型做评测的 bench](https://mp.weixin.qq.com/s?__biz=MzcwMzAxMDE0MA==&mid=2247487257&idx=1&sn=5aa510b7873b0f024f06f0715d0c979b&scene=21#wechat_redirect)，像之前聊过的 RoboColiseum、Robochallenge 最近推出的 Zero（零样本评测）。

**但大家更多的都是在强调大模型在具身上能实现什么能力，现有的水平到底是啥样。**

所以我也想和大家探讨一下：**在大模型的加持下，评测的组织方式应该怎么转变？**

![AutoEval 评测报告截图。](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c3ad81d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FNibXhSic14fNgXIZZdawjzv3VzmvqAl9eUDK60CyFsDgM9EDMkpQWM2BEP70OiaW3biaS6GicYhpb83YrwfqibexNeLtb6uKEcnQoFkibIXPvKwGco%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

AutoEval 评测报告截图。

开放性的问题，欢迎大家一起探讨交流~

比如让 GPT 出题、分析评测过程的好坏，甚至控制机械臂复位，这样就能省下一定的人力成本。

或者是大模型+仿真+真机，能不能平衡下效率和真实程度。

**我相信肯定有公司已经在做了，也期待有更进一步的评测 bench 推出。**

除此之外，我觉得还有两件事得关注一下。

**1）成功率要和成本一起披露。**

现在最重要的事情还是先把能力提升上去，在这之外，像耗时、算力投入也都可以作为评测的考量，我也看到这些 bench 都在做了。

![因为和RC负责人聊的比较多，所以也看了下他们的 bench。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ac4402b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FNibXhSic14fNjjDDu5aOCGzCZGX6CiaOmDIpDgeEHJwagjQNNDXibHFT9RUnpVnEYRVNNIwytia182jo8zfH3rjDcnZpwdKLSPdTibfDxyh6oicFVM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

因为和RC负责人聊的比较多，所以也看了下他们的 bench。

还有一点是开源模型的能力，我会认为长期值得关注。

内部统一的观点是，开源模型虽然现在的能力没办法媲美闭源，但长期来看肯定是能追上的。

所以这些评测也需要暴露下开源模型目前存在的问题。

不是只说他们能力很差就结束了，**能不能进一步细化分析系开源模型哪里差、怎么差，这个我觉得会比较关键。**

**2）比分数更有用的，可能是失败回流到研发的闭环。**

做场景落地的工程师跟我聊到，塑料件被夹爪捏碎以后怎么恢复、怎么清扫，「都没有人去问过这些事」。

以及内部有自己评测的团队会定期给模型团队做分析。

再往下想，如果大模型能看过程视频、读日志，把失败归类，或许研发可以有一些新的输入。

我觉得会是一个值得探讨的方向。

1

**尾声**

OK，老样子最后再来总结一下。

我在和投资人交流的时候，他很笃定的跟我说**「做评测的一定要比做模型的更懂模型」**。

虽然单看评测算不上一个独立的投资赛道。

类比智驾和其他行业，评测如果想成为独立业务，前提是认证和监管，**说白了卖的是工具和合规认证。**

落到具身上，真机或许更贴合这个逻辑，当下算是刚需的小市场。

长远来看，评测应该得到的投入或许不比研发少。

其实具身的产业是一个非常典型的案例，标准一定是在发展中形成的。

我觉得大家可以留意一个现象：企业自我评价 → 第三方开放评价 → 多主体共同定义评价标准。

这会是行业级标准形成的过程，以及不要让标准体系只关注机器人本体，或许应该建立**覆盖硬件、软件、数据、模型、任务和商业应用的全链条标准体系。**

而今天的文章，我也不想大家看完之后，印象是评测现在做的一团糟。

我想客观一些的分析出问题，以及挖掘下背后的原因，也想着抛砖引玉聊一些浅薄的见解。

**毕竟评测做好，整个行业才能更好。**

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=3&sn=ed553cdfea7fb3871251e9eb9719f13b)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb7e6c6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSicT1KbUaicEPk7OJ1N7ly3kVe7JBgvlbY8XCiaGWyibLS8Mzmce1b24sMNiaGicYcdpicymg44BKQ1zYibFHIX1OQVv0yibL7p3QibmP5c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636136&idx=2&sn=c28e0b61777ced1ab8544aa2c7edf562&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1973aa5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatSCFHlHglHa6Bf15DHvQzibvOIJOw1ASPK74LbrY4wBLGEd48K1WaRBat8zVVWNxGcFxiaiaDT8kknSrhspDI89XGuh4KSzVxLT3A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636064&idx=1&sn=9eb41ea68e167710d1a893ecf219eaa4&scene=21#wechat_redirect)

**点个**“爱心”**，再走吧****

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=bf3cbf31&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247636174%26idx%3D3%26sn%3Ded553cdfea7fb3871251e9eb9719f13b)
