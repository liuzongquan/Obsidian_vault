---
title: "5000词需求文档，Claude也只能交付14%！实测28种Agent组合"
source: "新智元"
category: "人工智能"
score: 80
published: "2026-11-04T18:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652740261&idx=3&sn=909eccd24098bcb2c52a24856fcd1ece"
tags: ["LoLBench", "Code Agent", "长程任务"]
---

# 5000词需求文档，Claude也只能交付14%！实测28种Agent组合

复旦等机构提出LoLBench，在约240万行代码系统中评测Agent需求落地能力，实验显示交付仍有明显差距。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652740261&idx=3&sn=909eccd24098bcb2c52a24856fcd1ece)

## 内容

新智元 2026-11-04 18:03 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b041fc11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYWFAbhDJEEnNAa5zcLgmGuSGKyrSb9bakOibLkDpicrCnYA54YWu43qKPjqJtQjXs8ksnFHicY3jBVScAgWZoIrO5nqqvFYKFwKeQ%2F0%3Fwx_fmt%3Djpeg)

### 

### **新智元报道**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9821b506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWGxcbmnyYvqrSqhntcbPdelKBG0JLug4pEX8icjBSe5eib6PekswOSvrq8ybatQJRDr9Vib5WOKaUuibKfLb5qH3J4kEIYmC4NQJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如今Agent已经能熟练调用工具、修改文件、运行测试，但面对一个长期演进的大型软件系统，它能否从一份新需求出发，交付完整功能？

产品经理提出新需求，开发者拿到的往往不是文件清单或函数签名。需要先理解约束，追踪模块依赖，再判断改哪里、怎么改、怎样证明改对了。这些分析影响后续交付。

复旦大学、香港城市大学、香港中文大学等机构提出LoLBench，把Agent放进平均约240万行源代码的软件系统，评估从功能提案到模块交付的完整过程，检验**把需求落到系统中的感知能力，以及完成跨模块修改的实现能力**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=024cebbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYU6D5JqwjOH4YFdD9k35byfLiaULKzvmr9926Ej9znLekGHgwGqzxFoHt2nyMyRajZ5qk3Vjur97nF2RHPOiaicZu6ffRpica5gdAM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

论文链接：<https://arxiv.org/abs/2609.37143>

数据集：<https://huggingface.co/datasets/lolbench26/LoLBench>

实验暴露出关键断点：Agent可能改对局部，却漏掉其他模块中必须同步的改动。即使补充实现指引，多数任务仍未解决，**从理解需求到完成交付仍有很长距离**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**重新定义长程代码任务**

什么样的长程代码任务，才有实际工程价值？

「长程」不能只看耗时、轮数或Token消耗。例如让Agent每分钟输出一个数字，从1数到1000，虽然耗时很久，却只需简单循环。SWE-bench类局部Bug修复的任务，也不能覆盖从需求分析到模块交付的挑战。

LoLBench关注的长程代码任务，是**面向复杂系统的模块开发**。接到新需求后，开发者会反复分析：哪些行为必须实现？已有架构能否支持？哪些依赖会受影响？怎样验证？LoLBench把这部分藏在开发者脑子里的分析也纳入评估，让Agent自行完成从用户意图到实现方案的推导。

这类任务同时具有**感知复杂性**和**实现复杂性**：前者是读懂提案、识别隐含约束和跨模块依赖、推导修改范围与实现规范（specification）的难度；后者是将规范转成正确的跨文件修改，并通过测试和修复避免已有功能被破坏的难度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=caffce63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUmnAyhQ4DptUfQ6AFVrwIpUibg70RYHSX4WBnp3vRPytL3gK5eSVOZ7ibDdcTMnvHogWpVUiajjJQSnUFbXBBFO6YqqpOuIUZaw4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图1 感知复杂性与实现复杂性的比较。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**LoLBench如何同时评估两类复杂性**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**从功能提案推导实现规范**

LoLBench从社区功能提案（Enhancement Proposal）及对应的已合并PR中选取100项任务，覆盖29个系统、8种语言和5个领域。

Agent仅获提案与实现前代码仓，提案平均约5000个英文单词。评测在断网的Docker环境中开展，防止Agent检索上游实现。

例如，PEP 617［1］提议用PEG替换CPython的LL(1)解析器，实现时需贯通语法定义、解析器生成、抽象语法树与错误报告。Agent必须识别整条实现链路。

**感知复杂性方面**，LoLBench参考实现的目标类名在提案中的平均提及率仅7.3%，不到SWE-bench Verified（15.9%）的一半，也不到FeatureBench（38.7%）的五分之一。Agent须自行推测需求与代码的联系。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**把规范落实为工程交付**

**实现复杂性方面**，LoLBench仓库平均约240万行源代码，约为SWE-bench Verified的9.4倍、FeatureBench的4.9倍；实现平均改动5499行，后两者分别为38行和2050行。每项任务平均改动64.9个文件、40.1个类和195.9个函数；文件数分别为两者的25倍和4.2倍。**跨模块协同与验证更难。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=65c21354&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUoJOE0ZY3nzFrbibwrfRqBC1lchXibPV5bjtnicx0IDiacJD3YicCyp2GLbibaRadYq4sOBHyvcTujmc9FwibC5hS0F3ibZfsRvmtEkBQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表1 LoLBench与现有代码任务评测集的对比。

LoLBench通过两类测试验证交付正确性：新增功能测试（F2P）要求实现前失败、实现后通过，**F2P通过公开接口检验行为，允许不同内部实现。**回归测试（P2P）要求前后均通过。

在项目原有的测试基础上，研究团队构造遗漏功能、篡改需求等错误实现作为变异体，补充测试用例识别漏检错误，并提高参考补丁的测试覆盖率。

增强后，1688个变异体的检出率从约61%升至96%，F2P按任务平均的行覆盖率从约60%升至79%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**28种Agent组合的表现与瓶颈**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**换模型或脚手架，Agent最高解决率仅14%**

研究团队评估6个前沿模型与5个脚手架的28个可用组合，单任务限时6小时。Opus 5搭配Claude Code或mini-SWE-agent均以14%的解决率并列最高，全部组合的中位数仅2%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dbcc4350&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWUa45aeunxnhibByxXlvJJ8BVJ4Xe5azNOCBe3oDJaXZzK2pUa16qVOxYpQLHpiczsugHJGpEfG5Im7esPanUMKfkMvNThrEzIY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表2 论文中的主要实验结果

同用Opus 5，mini-SWE-agent与Claude Code解决率相同，前者耗时为后者的3.2倍、生成Token为5倍，更多消耗未换来更高解决率。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**大量交互与Token花在代码定位上**

从Token消耗来看，按Agent平均，定位阶段占非缓存输入Token的**52.4%**、生成Token的**45.4%**。从Agent交互轮数来看，定位阶段的交互轮数也显著多于其他阶段。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b99c30e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWE4tOVltNwRrOFYqM54myTMUELQkEAeY0YOpalpib7ichUvyh4Fho2DWib9ZWEHU22Mlvjk7pQFR2ictGANYMt1bTBFibdGib8fia7Pc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图2 各阶段的平均交互轮数。

对照参考实现修改的既有文件和函数，全部28组Agent的文件修改精确率为38.0%至80.4%，召回率为30.3%至65.0%；函数修改精确率为54.2%至65.6%，召回率为20.8%至53.4%。代码**定位准确率低，覆盖仍不完整。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**补充修改指引后，Agent仍难以完整交付**

研究团队保留原功能提案，额外提供参考实现导出的修改文件树与API实现规范，帮助Agent确定修改范围。Opus 5+Claude Code的解决率从14%升至34%，GPT-5.6 Sol+Codex从3%升至25%，DeepSeek V4 Flash+OpenCode从1%升至17%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5446b3f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWJOa9Ue2bdKfic18S28hRtaIjLvqxemibj7A62icichLGpdYbrQKCZWcKISL9HrqkvwT3WSNdqB0ycdNObun2JlUxR6nLUPIVAqyk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表3 补充修改文件树与API实现规范后的实验结果

补充修改指引能缓解感知负担，但最佳组合仍有**66%的任务未解决**。Agent仍需协调模块、实现接口并通过验证，这提示大型系统的实现复杂性同样很高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**从代码生成走向大型软件系统演进**

这些结果为Agent研发提供了可检验的方向：仓库检索能否覆盖关键依赖，编码前的实现规范是否完整，验证能否及时发现跨模块遗漏。

软件工程的价值，在于用户需求能否被可靠兑现。Agent需要理解变更为何发生、如何影响系统，并把变化完整实现。LoLBench希望推动Agent能力评估从生成代码走向支持软件持续演进，**让交付结果成为检验Agent能力的尺度**。

参考资料：

PEP 617：<https://peps.python.org/pep-0617/>

编辑：LRST

**秒追ASI**

**⭐****点赞、转发、在看一键三连****⭐**

**点亮星标，锁定新智元极速推送！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f15ce8a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUicQ7HgWiaUb1y6B5OM79TFzpkceWtUkI6LEwv0uYicSoM5Q3I3kDNJhxWdL3tQvbOpU3Ty7icBqnDDNd4CCu4ibiaHw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03e043a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUiag41JLcZic8QmZtJCLqgXAdlyvCN41ViaEc8T3C9HRkFBib7FhelNT3C0CrxeuyXKGDc4v31rV1smYK8mRTicyyGUSC8RfK0hLOs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9854d582&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI3MTA0MTk1MA%3D%3D%26mid%3D2652740261%26idx%3D3%26sn%3D909eccd24098bcb2c52a24856fcd1ece)
