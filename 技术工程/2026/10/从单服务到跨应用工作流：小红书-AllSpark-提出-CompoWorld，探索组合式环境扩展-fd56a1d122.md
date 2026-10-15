---
title: "从单服务到跨应用工作流：小红书 AllSpark 提出 CompoWorld，探索组合式环境扩展"
source: "小红书技术REDtech"
category: "技术工程"
score: 84
published: "2026-10-15T18:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496655&idx=1&sn=3463687dc709bc15539816a09b9b9dbe"
tags: ["CompoWorld", "Agent基准", "小红书AllSpark"]
---

# 从单服务到跨应用工作流：小红书 AllSpark 提出 CompoWorld，探索组合式环境扩展

小红书AllSpark提出CompoWorld，用448个服务组合训练环境，AutomationBench成功率从10.33%提升至32.33%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496655&idx=1&sn=3463687dc709bc15539816a09b9b9dbe)

## 内容

小红书技术REDtech 2026-10-15 18:05 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=698f5195&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FP9Hs04VFGRl4g9icxKfyM5e83QYJGEBLGHxI6g2DvicEyLZ97X1siaKqsNS0W11L0hC9exniaFY9CDASYRHHXibYnEqqrqU9UMD5zExD9cOgFGBQ%2F0%3Fwx_fmt%3Djpeg)

从数据库检索信息，到阅读文档、更新记录和发送通知，Agent 如何学会完成跨应用业务流程任务？小红书 AllSpark 提出 CompoWorld，在组合层面扩展环境，将 448 个可复用服务组合成训练环境，在八项 Agent 基准上较基座模型平均提升 9.17 分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=96b06115&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FP9Hs04VFGRlbYZwiau6M9sHqQxBZJRvlJRGOLXmreH8nibHcZicCOSUerI90fly1IZhLRibAWicDUjxSFrHN4uDnwywqANF4WN4OhuocjpbwAoZ4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

一项看似简单的工作，往往需要在多个应用之间来回切换。

例如，处理一批逾期工单，需要先从数据库找出待处理记录，再查阅操作手册确定处理规则，最后通知对应的负责人和客户。每一步都有工具可以调用，但要把整件事办好，Agent 必须将前一步得到的信息，准确地带到后续操作中。

查询对象是否正确，处理方式是否符合规则，通知是否发给了对应的人，任何一个环节出错，都可能让整个任务失败。

这样的能力应该如何训练？能否自动生成单个应用的交互环境并进一步把这些环境组合起来，持续产生具有真实信息依赖、可以执行、能够验证的跨应用任务？

**导读**

小红书AllSpark团队提出**CompoWorld（Compositional Environment Scaling）**，通过组合可复用服务，扩展通用 Agent 的训练环境与任务空间。团队构建了**448 个服务、10,130 个工具**，并使用 **3K 条监督微调轨迹和 1K 个强化学习任务**训练 Qwen3.6-35B-A3B。在八项 Agent 基准上，训练后模型均优于基座，平均提升 **9.17 分**；在测试跨应用业务流程的 AutomationBench 上，任务成功率从 **10.33% 提升至 32.33%**，达到基座的三倍以上，超过了一众同规模的通用agent后训练模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b835fb9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnZmgibEicnkqcrgibLH1LCnYaANovKGuShPMWCGV6N7OcSBic7OW5UbqXD4hAuuS795qekukyic5PgD9TibhQqU0zD46yMH4rpyUArc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**01**

**跨应用任务，需要怎样的训练环境？**

Agent 的动作会改变外部世界。发送一封邮件、修改一条工单或者创建一个日程，都意味着环境状态发生变化，后续决策需要建立在这些变化之上。因此，训练 Agent 需要可交互、可反馈、可验证的环境。

已有工作通过自动构建工具环境和任务，扩大训练数据的覆盖范围。CompoWorld 进一步关注服务之间的依赖，即在一项任务中，数据库返回的记录可能决定要查阅哪份文档，文档中的规则又决定后续应当执行什么操作。

如果训练只覆盖各个应用内部的独立任务，模型获得的跨应用协作经验就会受到限制。把更多工具放进同一个列表，也不足以保证任务中存在有意义的信息流。

CompoWorld 将每个服务设计为可以独立运行、反复使用的组件，再根据任务需要连接这些组件。邮件、日历、数据库等服务可以参与不同组合，承担不同环节的工作。**服务之间如何传递信息、如何相互约束，由此成为训练环境可以扩展的一个新的维度。**

**02**

**如何构造可复用的环境组件？**

组合的前提，是每个服务本身能够可靠运行，并且具有兼容的接口。

CompoWorld 从公开的 MCP 工具规范出发，收集工具名称、功能描述和参数类型，再由 Coding Agent 构建对应的模拟服务。一个服务包含自己的状态、工具集合，以及工具调用引起的状态变化。例如，邮件服务需要维护邮件记录，日历服务需要维护事件及其相关字段。

团队使用统一的 Python 类型模型约束服务状态，使工具调用后的更新可以被检查。各个服务采用一致的执行约定和 JSON 返回格式，便于组合后共同运行。

生成之后，还需要验证。 Coding Agent 在隔离环境中编写实现与测试，运行测试并修复问题；随后，独立的 Agent 会话直接依据工具规范构造额外测试，检查边界条件等情况。未通过检查的工具不会被当作已验证的确定性实现使用。

对于依赖外部系统、难以可靠地用本地代码实现的工具，CompoWorld选择性地使用语言模型模拟返回结果和必要的状态更新。模拟产生的更新仍然要经过同一套类型校验，并进入服务状态，供后续工具使用。最终，7.1%的工具依赖世界模型模拟，约10%的样本调用了至少一个这样的工具。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da190c42&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRktyXp3NzEicz5RE8TXQBfCEibd2yrcB3evRagySVfKibARmfezgIg8uUhXMj6Fm914IvMtn3Iia2kd87fxVH6T62iapo8b7whUchFA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

通过这套流程，团队构建了 **448 个可复用服务，覆盖 10,130 个工具**，涵盖广泛的领域，为后续的任务组合提供执行基础。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b8c6bb1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRlt8CXDwTo4QJtuv5MGX3r4xnJv4E9QHKSTOOUoicrxfNictDp0WSRicC3XohnHPxO5cHSicrEKE8YyYQXKcEATsnjNATvHjUPYkPw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**03**

**怎样让多个服务构成一项完整任务？**

多个服务可以共同运行，只解决了“工具是否可用”的问题。任务生成还要回答，为什么完成这件事必须同时使用这些服务？

CompoWorld 采用随机游走过程选择和连接服务，形成**服务级依赖图**。图中的节点表示服务，连接表示信息依赖：后一个服务正确执行所需要的信息，要从前一个服务的返回结果中获得。

任务还可以要求 Agent 再次访问某个服务。例如，中间操作改变了相关状态，先前读到的信息已经过时，Agent 就需要重新查询。这样，任务能够覆盖多次访问、状态更新和信息同步等交互结构。Agent还需要通过list\_services、list\_tools、describe\_tool和call\_tool等元工具逐步发现服务、查看实际工具、获取参数定义并执行操作。

依赖图用于组织任务，但不指定唯一的工具调用顺序。Agent 可以自行规划执行路径，只要最终满足任务要求。

任务生成随后经历四个阶段：

* **探索服务。**实际调用工具，了解接口和状态结构。
* **设计任务。**根据服务依赖构造初始状态、用户指令和验收条件。
* **执行验证。**通过真实工具调用尝试完成任务，确认目标可达，并检查验收程序能否接受参考结果。
* **提交任务。**保留通过验证的指令、环境状态与评估材料。

这种设计让同一批服务能够支持大量不同的任务。以 448 个服务为例，每次选择 5 个服务，就有约**1.47 × 10¹¹**种候选组合。当然，候选组合并不等于有效任务；哪些组合具有实际意义、能够完成，仍要通过任务生成和执行验证来确定。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f526bf0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRk7ROibF2XOxxGwr4KYxP544IOiakonq7QCeomCGwedYsRmY5Wew2Uiapz3V5qiblhNwy6sRBqknQmbJrRTNRmpk2hibXlzVIJxZYBk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**04**

**让强化学习关注尚未完成的要求**

有了可执行、可验证的任务，CompoWorld 先使用成功轨迹进行监督微调，再在组合环境中进行强化学习。

跨应用任务往往包含多个必须同时满足的条件。模型可能已经找对记录、完成修改，却漏发了一条关键通知。此时，大部分步骤已经完成，用户的目标仍未达成。

只用“全部成功或全部失败”的二元奖励，很难体现部分进展。将验收条件逐项评分，可以提供更细的结果反馈；但如果每项条件始终等权，已经很容易完成的要求又会占据较大比例，使剩余难点不够突出。

为此，团队提出 Completion-Focused Rubric Reward，即面向完整任务完成的评分项奖励。它根据同一组采样轨迹的表现，为通过率较低的验收条件分配更高权重。例如，一组轨迹大多能够正确更新记录，却只有少数成功发送通知，那么“通知是否完成”就会获得更高权重。模型依然能因部分完成获得奖励，同时会受到更强的激励，去满足当前尚未稳定完成的要求。这一奖励与 GRPO 配合使用，权重随新的采样组重新计算。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5c547f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRlTDs7XxKfUYL7ZDAbr2rCRqdkkp8lSKl4g5jxENQHPqAzO4XRDibS7husghCzGpCstm1fJGQSdI9icUFiaqx5M5YV5DFV0tBu78A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**05**

**CompoWorld带来了怎样的提升？**

团队以**Qwen3.6-35B-A3B**为基座，使用 **3K 条 SFT 轨迹和 1K 个 RL 任务**，在覆盖业务流程、规划、工具使用和长程任务的八项基准上进行评估。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d0d7152&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FP9Hs04VFGRlX1oN9Oy3xs9T3TCCUh3MiaqpVtDYMDkPibFWeconRibKXJ3EWS17lT0upDI0s1Qabr681R5Fkdupa3Zj5IZspgkzVxEKNO5fqD4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

在 **AutomationBench**上，CompoWorld 的成功率达到 **32.33%**，较基座提升**22.00 个百分点。**在论文报告的比较中，这一结果高于 GPT-5.4 的 27.67% 和 Claude Opus 4.6 的 25.50%，也领先所比较的六个同为 35B-A3B 规模的 Agent 专用模型。其中，相比该组表现最好的 Occamy-1.0，提升**4.73 个百分点。**

**相同数据预算下，组合训练是否更有效？**

为了考察组合环境本身的作用，团队在相同 SFT 流程、相同环境数量和 1K 条训练轨迹的预算下，比较单环境训练与组合环境训练。

在四项已完成的比较中，组合环境训练均取得更好结果。其中，AutomationBench 从单环境训练的 12.83% 提升至组合环境训练的 33.33%，增加 20.50 个百分点；τ³-Banking 从 9.62 提升至 17.53，增加 7.91 分。这说明，训练数据中的跨服务依赖和交互结构能够带来额外收益，也支持将“服务如何组合”作为环境扩展的重要方向。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bda59200&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRlsibxnkVHl6hG6vUppyhs0ewUqWkHCxqyRMib2Rb7zd7Pr0ms6HeADazMNyibOGpXBn8sCb56lNicEIKibGgtBCOGeiaPMOtr41HZfw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**更多组合环境，是否总能带来更高分数？**

在仅进行 SFT 的规模实验中，团队比较了 100、500、1,000 和 3,000 条训练样本（环境），每条样本对应不同的组合环境。四项基准在仅使用 100 条样本时就均优于基座，但后续增长并非在所有基准上都单调上升。这也提示，扩大组合数量需要与服务质量、任务选择和验证相配合。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=91730012&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRmian5OvWEUVLP9fqttIJ0Hksss4KLmHC9D3Rz4xrHAQpibdia10wramVwZFafeUFD0MsKho40Rzr484AhEEGAgWa1IWSMSwQNlSI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**06**

**总结和展望**

对于通用 Agent，现实任务中的难点经常出现在应用交互之间：把一处查到的事实用于另一处操作，在状态变化后重新确认信息，并将多个局部结果汇成完整的任务成果。CompoWorld 为这些能力提供了一条可扩展的训练路径：将服务构建为可复用的交互组件，通过依赖关系生成任务，再用执行验证和面向任务完成的奖励支持学习。随着服务库扩展，同一个服务可以进入更多任务组合，已有组件也能被持续复用。如何选择更有价值的组合、验证更复杂的信息依赖，是这一方向接下来值得推进的问题。

**论文题目：**

CompoWorld: Compositional Environment Scaling for General Agents

**研究团队：**

小红书 AllSpark

**项目地址：**

<https://github.com/AllSpark-Research/AgentEnv>

**论文地址：**

<https://arxiv.org/pdf/2609.33665>

///

**作者介绍**

* **杨骁文**，AllSpark Pevek 组算法实习生，南京大学人工智能学院在读博士生
* **徐惟奕**，AllSpark Pevek 组算法实习生，复旦大学统计学专业在读硕士生
* **沐川**，AllSpark Pevek 组负责人

欢迎投递：

【基础模型算法实习生】小红书招聘

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff113cc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnjmrnFqeicFRQxnJhyp85MRVGn9jR2vMZ0Bqtrx1BNw7yIake73GYS8kibp2kQxglNWQw2Il2A7obibHhFNicpIVJs4122jIXE7C8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9ac6bb3a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4OTc2MzczNg%3D%3D%26mid%3D2247496655%26idx%3D1%26sn%3D3463687dc709bc15539816a09b9b9dbe)
