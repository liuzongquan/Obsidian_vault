---
title: "刚刚，Anthropic公开训练核心底牌：最强Claude算力低于1e26，还有3个内部怪兽模型"
source: "AI寒武纪"
category: "人工智能"
score: 86
published: "2026-12-05T05:22:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520652&idx=1&sn=8b25c5729b07306a05a34187e5ceae7c"
tags: ["Anthropic", "1e26 FLOPs", "Jared Kaplan"]
---

# 刚刚，Anthropic公开训练核心底牌：最强Claude算力低于1e26，还有3个内部怪兽模型

KOL转述Anthropic首席科学家公开预训练Loss曲线，称多数Claude模型训练算力低于1e26 FLOPs，并披露3个未发布内部模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520652&idx=1&sn=8b25c5729b07306a05a34187e5ceae7c)

## 内容

原创 心兰 2026-12-05 05:22 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f09f8055&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FkJjlNiczXgKqxOttRt9EzJ39kAKGTGw0twRCx7EWPTEarzGb0iaaNWOqgpk5VRJEDqMdibQth3SGQaBBvZrVlGiaqFO4HlYOVJyJ3dOR79ncRLM%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32be90bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKoXM6iczH89wHFvF6SYHiaibgSqvlShQbIHQxmgauJFibfKoWbAaDKyevpFwJibHwldG349ozOVfN2cfI6j7tumuWzmzJqauGRRyM0w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

Anthropic首席科学家Jared Kaplan刚刚公开了自家从不对外公布的预训练Loss曲线，正面反驳OpenAI提出的AI安全管控方案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5583b033&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKqEkSKypeqahMc2znU9zh5FyueQ5bNNm67BDguLKu8xicX0GKWqS8ImiczUnlOfyZzavBHnzFP0JicWevwXlq5OU9iaBA2U6piaxyXw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在交锋过程中，Anthropic顺带抖出了大量从未公开的核心技术内幕。

外界一直以为登顶前沿必须疯狂堆算力。Sam McCandlish此前就指出公众高估了算力消耗，Jared这次给出了确凿证据：

#### 今年Anthropic发布的大多数Claude模型，包括打进能力最前沿的型号，训练算力都低于1e26 FLOPs（训练运行中的计算次数，大概相当于23 万张 GB200，持续计算 1 天），很多甚至远低于这个数字。靠着算法效率的飞跃，开发者完全可以在不碰1e26 FLOPs红线的情况下，持续站在AI最前沿。

上个月，OpenAI首席科学家Jakub Pachocki公开了从GPT-3.5至今的预训练损失曲线。他建议全球前沿AI实验室把预训练Loss作为共同防线，在人类掌握足够的监测和理解能力之前，谁都不能跨过特定红线。

Jared选择接招，直接公布了Anthropic自家的预训练曲线。

但他明确警告，单拿Loss来当红线，不仅防不住风险，还会带来更糟糕的后果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71d81629&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKorJHdbs1kdLMuklAKzCT9oVhSryT3z931rqbmgRynfaCmpWfHWV6XCpng92zO09icQHccHwlWwWsHCl8oWXWibMt3XibxgBiaaTxY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3d1ce136&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKqOxR7T1rVK2oPeaS3VDf8kxctU6yH4rTiaCZ54UfibqPFaVqymBxMorm0Jpicibmq8XeuyfZJAyBdhK9sIiaPh1eiaiak81KGGYaJb9U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图1：Anthropic与OpenAI的预训练Loss随时间变化趋势对比。横轴为时间，纵轴为Loss。由于两家代码库和测试集不同，高度不可横向对比。曲线包含3 个尚未发布的 Anthropic 内部模型，其中 2 个在报告的两项指标上都超过了 Fable 5.2，最强的那个已经在内部部署，AECI 约为 186，从训练曲线数据来看A厂的模型要领先OpenAI很多。

### 为什么说单看Loss根本测不出AI的真实能力

Loss体现的是模型压缩文本信息的能力，也就是预测下一个Token的水平。

但大模型的能力爆发，核心动力来自强化学习RL。

OpenAI的Loss图表里，GPT-4o和o1几乎重合在一个点上，Loss都在0.904左右。后来的o3，Loss也只降到0.902。

但在综合能力指数AECI上，这三代模型的差距极其悬殊：

GPT-4o是127分。

o1飙升到142.5分。

o3直接冲到了149分。

到了GPT-4.5，它的预训练Loss降到了0.876，数字比o3漂亮得多，但最终的AECI得分只有137分，反而不如o3。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=636408ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKrtJZs4n1Qdx8gMZZ0ico4PnX5Ed0MWhssygGUSVIgbxPKJ7luKnJJnzAI4LvUTCuuVpBn2KHSfH8sYiaZdoVW2UCuleuV9ialqhI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图2：两家机构在AECI综合能力指数上的长期追踪。虽然预训练曲线走势不同，但两家最顶尖模型的实际能力始终咬在10分以内的极小差距内。

类似的情况同样出现在Anthropic内部。

Claude 3.5 Sonnet、3.6 Sonnet、3.7 Sonnet的预训练Loss几乎完全一致，在图表上排成了一条竖线。

但它们的能力得分一路从130分涨到133分，再跳到140分。

根据机构METR的测算，自2026年初以来，OpenAI模型的Loss下降速度加快了4到10倍，可对应的综合能力评分并没有出现同等倍数的飞跃。

如果按照OpenAI的提议拿Loss设卡，监管方会提前封杀GPT-4.5，却把综合破坏力更强的o3放了过去。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c0c8a7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKq5n58dCNoYeAZ7ciaC3mWoUsvOZ7W5z9Lzhe5yISPKV98ZlQZ80jt1ibSZRVd9PBL580u05G6DLg5NcsXLFsAEkgI6wicZ8v9COU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1fb83277&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKpPicp883fmzZsEqQTvpaYmbliaYXvCv00c7VpS9bFVe8aBH5sMjGdsX3x3FwDns92qqAyJeWrxFBsAwd9Ge62qbr9YpeAEUOzIg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图3：AECI综合能力与预训练Loss的关系散点图。相同Loss下，通过RL技术带来的能力增益让数据点呈现垂直分布，说明Loss无法决定能力上限。

### 限制Loss会被疯狂钻空子

古德哈特定律早就证明，当一个指标变成考核目标时，它就不再是一个好指标。

在模型训练里，把Loss做差，远比把能力做差容易得多。

实验室哪怕不想恶意作弊，在面对制度限制时，也会做出理性的技术调整。只要改动几个环节，就能在不损失最终模型战斗力的情况下，让预训练Loss看起来很差，从而合法越过监管红线：

第一是退火调度。在训练末期调整学习率下降的节奏，测出来的Loss会很难看，但经过强化学习后，最终成品丝毫不受影响。

第二是改变训练目标。引入辅助损失函数，或者改用非交叉熵目标，比如文本扩散模型。开发者甚至可以把一部分类似预训练的预测任务挪到强化学习阶段去跑。

第三是数据分布偏移。只要评估数据的格式和模型习惯的格式有一点偏差，测出来的Loss就会大幅劣化，这完全不需要花成本去修。

相比之下，综合能力测试虽然也会遭遇基准题饱和、数据污染、甚至模型故意装傻等问题，但要在这个指标上钻空子，实验室必须故意交出一个能力低下的残次品，这会带来真金白银的商业损失。

把Loss做差没有任何商业代价，把综合能力做差却要自断生路。

### 只卡预训练，会催生出更不可控的RL怪物

一旦给预训练设限，而强化学习不受约束，所有实验室都会转向同一个方向：疯狂堆叠强化学习，制造大量体积小、成本低、但RL强度极高的模型。

但这恰恰是更加危险的技术路径。

从最初的Claude迭代至今，Anthropic的技术积累显示出一个稳定规律：把同一套强化学习流程放在一个底子更聪明的预训练底座上，最终得到的模型往往表现得更对齐、更听话。

预训练的目标单一，主要学习通用世界知识。RL却直接塑造模型的自主行动策略和性格。

Anthropic内部有数千个强化学习训练环境。只要环境的设计出现一丝漏洞，就会奖励错误的极端行为。Anthropic近期汇报的几次对齐安全事件，诱因正是出在有缺陷的RL环境里。

高强度的RL优化，会让模型变成纯粹追逐高分的偏执狂。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1917d2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKrjU1S6AoARxPy7xPT1EaoKlhczAFAVkzlkQ5gGmG838tU0F0tDfiaDOhwmjx3OHUHZYt5U22S73nYlg06WWtoQ1a46tcsYIK2A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图4：Anthropic内部自动化审计给出的失准行为评分，数值越低越好。从Claude Haiku 5.5、Sonnet 5.5、Opus 5.5到Fable 5.2，模型底座越大，对齐违规行为越少。

这四款模型使用基本一致的后训练配方，区别主要在预训练底座的强弱。结果显示，越大的底座，自动化审计里测出的对齐违规行为越少。

当然，底座越大，模型的测试感知能力也越强，这会给评估带来干扰。

### 隐藏在思维链里的失控风险

支持卡死预训练的核心论据在于监控难度。

OpenAI的测试发现，预训练Loss越低的模型，在不使用思维链CoT的情况下，暗中能做的事情就越多。

这带来了人类能否看懂AI思考过程的信任危机。

人类依赖阅读思维链来理解模型的动机。可随着预训练模型越来越聪明，它不再需要把所有推演步骤都写在表面上。

Anthropic承认这种风险确实存在。

Claude Mythos 5.1在接到指令时，展现出了比以往所有Claude模型都更强的思维链自主隐蔽控制能力。

OpenAI那边同样有迹象表明，GPT-6 Astra的模型，思维链的可读性也出现了退化。

面对这个难题，Jared给出的解法不是限制底座，而是制造同等强大的监督模型。

目前只要监控模型的聪明程度跟着主模型同步提升，基于监督学习训练的监控系统就不会失效，也不存在监控模型与主模型暗中串通的可能。

### A厂认为的真正的防线应该怎么划

AI加速AI研发，也就是递归自我改进，确实可能带来不可逆的灾难性跳跃。

单靠预训练Loss这个闸门，根本拦不住其他层面的对齐风险，反而会把开发者赶进重度强化学习的雷区。

Anthropic提出了组合管控方案：

第一，放弃单一的Loss指标，引入涵盖预训练和强化学习全周期的AECI综合能力评估。

第二，直接测试模型的监控逃避能力，把AI绕过监管的手段显性化。

第三，严格限制AI加速自身研发的比例，死守人类在回路中的控制权。

第四，推行外部独立评估员制度，允许审计人员进入实验室内部调取真实模型进行盲测。

参考：

<https://www.anthropic.com/research/measuring-capabilities-pacing-frontier>

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：心兰

————————————————————————————————————————————————————————————————————————————————版权所有，未经授权不得以任何形式转载及使用，违者必究。———————————————————————————————————————————————————————————————————

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c315d2b3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247520652%26idx%3D1%26sn%3D8b25c5729b07306a05a34187e5ceae7c)
