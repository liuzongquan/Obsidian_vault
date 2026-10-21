---
title: "从模型到Harness，港中文Agentic Robots全面综述"
source: "PaperAgent"
category: "综合"
score: 78
published: "2026-10-20T18:13:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512831&idx=2&sn=b34b41fa08f8cf466416fbdf9e8e412b"
tags: ["Agentic Robots", "港中文综述", "VLA"]
---

# 从模型到Harness，港中文Agentic Robots全面综述

港中文MMLab等发布Agentic Robots综述，从模型、数据、环境与Harness四方面梳理机器人智能体研究。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512831&idx=2&sn=b34b41fa08f8cf466416fbdf9e8e412b)

## 内容

PaperAgent 2026-10-20 18:13 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e66b5bcb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDAg6awLuqfypichjFdScChfAFeRPLMdbIRwl3NpFgcDK7o4PackcbmrBkyt9X038kTaCXAOmjOd4uk3RRibmzHg934dUibIF0HIE%2F0%3Fwx_fmt%3Djpeg)

让机器人打开抽屉、取出蓝色方块，再放到桌面上，看起来只需要三步。但抽屉可能**只拉开了一半**，方块可能被挡住，抓取也可能会失败。机器人是该继续、再看一眼，还是换一种做法？

这些判断，正是 **Agent** 参与任务执行的重要环节：结合观察选择动作或技能，检查结果，再决定下一步。除了执行任务，**Agent** 还可以辅助训练、整理数据和搭建仿真场景，参与机器人能力的开发。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ec0d4f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDU0zQnb2HQsaZiacNTvRTAfcR2PjQky3jhadicYkFic0GDekiaxB8tQibiakMBduibffhruNr12jSUpPSRibXkjfZ1tVxs4xu6qSaiaMD8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

围绕这些进展，**香港中文大学** MMLab、复旦大学等机构的团队撰写了综述 **《Towards Agentic Robots: Model, Data, Environment, and Harness》**。

论文梳理机器人策略到 Agentic Robots 的发展，围绕**模型、数据、环境和 Harness 四大领域、17 个功能类别**介绍已有方法，并讨论实际应用中的挑战。

```
https://arxiv.org/abs/2610.20442  
https://github.com/chonghanqin/Awesome-Agentic-Robots
```

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=293c95f4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwBKjcgdBgjcc736qFY4eGA2njM7e7uvKCDiaXEBltgrgCFgX9NePcS5cmNJiaydsibJia6w4FxDPPeCputxEv1DK1BdHDjgXBu90Hg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 从机器人策略到 Agentic Robots

![图 1　从动作学习、视觉语言理解、未来预测，到围绕任务组织和调用机器人能力](https://wechat2rss.bestblogs.dev/img-proxy/?k=b316fd68&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBIUEJqVbibW40HRcJibNSr3TLM35iaMDiaYjUWg8d6RIRDo1lTx4dE7MDrKY8lfBmwrgWBymG98zIFhIXMPH4UdoUmdA7ePyANblo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 1　从动作学习、视觉语言理解、未来预测，到围绕任务组织和调用机器人能力

传统策略通过示范或奖励信号学习动作；视觉语言动作模型（VLA）把视觉、语言知识融入动作生成；世界模型预测环境变化，为规划提供参考；世界动作模型则进一步结合未来预测与动作学习。

但有了这些能力还不够，还得解决何时调用、怎么组合、执行出错怎么调整的问题。比如取蓝块的任务，开抽屉的动作由对应技能执行，Agent 则负责检查抽屉状态、判断能否抓取，再决定继续还是重试。

**Agentic Robots 的核心，是围绕目标组织调度已有能力，并根据反馈动态调整执行策略。VLA、世界模型、机器人技能，都是这套体系的组成部分。**

## 四大领域，理解 Agent 在机器人系统中的作用

综述同时关注机器人怎样完成眼前的任务，以及所需能力怎样开发、迭代。模型支持学习与决策，数据提供可用经验，环境承载练习与测试，Harness 则组织协调模型、工具和技能之间的配合。

![图 2　模型、数据、环境与 Harness 相互配合，支持机器人能力开发和任务执行。](https://wechat2rss.bestblogs.dev/img-proxy/?k=db8fa9f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCtYfiaYsTaGZhpnpQ8N1ufUaHiaG1gBJ3AXdTSgtExYddXDVbjaBbyxTzV8kTUxjVenSyga913licxV1cn3IXPJBVJ5RGkThvQCY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 2　模型、数据、环境与 Harness 相互配合，支持机器人能力开发和任务执行。

## 模型：Agent 如何参与学习、决策与控制

模型领域分为训练、感知、规划、机器人控制和自适应五个方向。同样是取物失败，原因不同，Agent 需要介入的环节也不同。

![图 3　围绕同一项取物任务，Agent 可以参与训练、感知、规划、控制与基于经验的自适应调整。](https://wechat2rss.bestblogs.dev/img-proxy/?k=a99f8bb2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDC7jZKQIicdCN7RoWTjYBLatm7rQJicwVGDBWcy2C2CPh0tKNeKtpg8RUV5ZEZicUDcWGrxVt3eTjLMeFgQe1O58pjrWdta8zd8Y%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 3　围绕同一项取物任务，Agent 可以参与训练、感知、规划、控制与基于经验的自适应调整。

没看清把手，就要补充观察、理解空间关系；抽屉没开就开始抓取，就要调整任务顺序；抓取位置或角度不合适，就要修正执行指令。

改进还可以深入到学习层面：设计奖励、调整训练方案，或利用经验更新模型参数和决策所依据的信息。区分开这些环节，才能有针对性地分析失败、选择对应的优化方法。

## 数据：怎样让每次尝试留下可用经验？

任务没完成，不代表整段数据都没价值。机器人可能已经拉开了抽屉，或是在抓取失败后采取了有效的补救动作，只保留完整成功的记录，等于浪费了这些有价值的片段。

![图 4　从采集操作记录到补充标注、筛选片段，让交互经验成为可用的学习数据。](https://wechat2rss.bestblogs.dev/img-proxy/?k=2eec411e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA0tibZw1U9owAZD4TNbVULJ8ibe19LnlaLTicbW6gMzqY09Jx6icSS5s4MkzFkBQovR8CSOhWkwTfABUibYvl6libMZcK6uD1poweSQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 4　从采集操作记录到补充标注、筛选片段，让交互经验成为可用的学习数据。

数据领域围绕采集、标注与优化展开。Agent 可以安排不同任务和初始状态下的尝试，补充任务描述、动作阶段与结果标签，再筛选有效片段、修正错误标注。例如，把“打开抽屉”“抓取失败”“调整后重试”分开标注，更便于识别可用于学习的经验。

## 环境：在哪练、练什么、怎么测

机器人还需要供其练习、验证能力的环境。仿真抽屉只做到外观逼真还不够，把手位置、关节运动、物体摆放都会影响操作效果。

![图 5　构建可交互场景、定义任务与成功条件，再通过不同测试检验机器人能力。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d19e2bd2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBQpSSBghwTqc5FC8WrBcMQzqh0Q3O3veMp1KpwqNI9vvkicknqW3iaMMvichTzML2rSuzX4KxlLVXXwhLGF3beDIvF0F0uz0zEAI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 5　构建可交互场景、定义任务与成功条件，再通过不同测试检验机器人能力。

综述从环境重建、任务生成、评测构建三个方向展开：Agent 可以参与搭建可交互场景，设置目标、约束和成功条件，还能通过移动物体、增加障碍等方式设计测试场景，验证机器人能否适配新情况。

**Harness：各项能力如何配合完成任务？**

各个组件能单独正常工作，衔接处却依然容易出错：程序返回 “执行完成”，不代表抽屉真的拉开了；物体刚刚移动，决策系统可能还在沿用移动前的旧信息。

![图 6　Harness 连接观察、决策和执行，并通过记忆、监控与恢复支持任务持续推进。](https://wechat2rss.bestblogs.dev/img-proxy/?k=84843173&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA7w3fpJBH2fhzyW0PJ4PickyFM7Ziau1A4j3F8FbAZXHbNBVImADGeucXW9Wibru0qvQJMMNNF3hhucNe77a698icqA1LiaRQFYyz8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 6　Harness 连接观察、决策和执行，并通过记忆、监控与恢复支持任务持续推进。

Harness 负责统筹观测信息、系统状态和任务进度，协调模型、工具与技能的协同，并校验执行结果。比如取蓝块的任务，Harness 会先确认抽屉状态、抓取条件是否满足，再由 Agent 决定是继续执行、补充观察还是切换技能。规划、执行、底层控制也要按各自的运行节奏协同配合。

经验可以存入记忆库，验证有效的操作可以沉淀成可复用技能，执行代码也可以根据反馈优化，不一定需要重新训练模型。但这些改动是否真的带来了能力提升，仍需在新任务中验证，同时确保原有能力不会退化。

**写在最后**

从决定下一步动作，到准备数据、构建环境、组织技能协同，Agent 正在渗透到机器人能力开发、任务执行的各个环节。大家可以通过论文和配套文献仓库了解完整研究，也欢迎交流机器人如何更可靠地完成任务、如何利用经验迭代能力。

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=34999d89&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512831%26idx%3D2%26sn%3Db34b41fa08f8cf466416fbdf9e8e412b)
