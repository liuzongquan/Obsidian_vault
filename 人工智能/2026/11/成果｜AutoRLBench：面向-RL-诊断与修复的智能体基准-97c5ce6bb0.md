---
title: "成果｜AutoRLBench：面向 RL 诊断与修复的智能体基准"
source: "大模型智能"
category: "人工智能"
score: 82
published: "2026-11-21T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557792&idx=1&sn=0bbfe05f18ffd1a7d19e795d8b1f907b"
tags: ["AutoRLBench", "RL训练诊断", "智能体基准"]
---

# 成果｜AutoRLBench：面向 RL 诊断与修复的智能体基准

清华THUNLP发布AutoRLBench基准，含34个诊断与17个修复任务，覆盖六类RL故障。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557792&idx=1&sn=0bbfe05f18ffd1a7d19e795d8b1f907b)

## 内容

THUNLP 2026-11-21 00:00 吉林

以下文章来源于：TsinghuaNLP

**TsinghuaNLP**

清华大学自然语言处理与社会人文计算实验室，是中国中文信息学会计算语言专业委员会和中国人工智能学会不确定性专业委员会的挂靠单位。负责人为清华大学计算机科学与技术系孙茂松教授，核心骨干为刘洋教授，刘知远教授。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=418b2e4e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTxbkJnRoEWUPL7qnTcTsNjpmMuDIdtxsCtISHKQ2ib5IK5Mc6QVIt1bhywG1icPAcv0p1icWtydag0sCt0vBvGcQoWb0hhvwsmFc8%2F0%3Fwx_fmt%3Djpeg)

把真实的 RL 训练事故整理成一套智能体基准

《韩非子·喻老》中有言：千里之堤，溃于蚁穴。我组研究团队的 AutoRLBench 把真实的 RL 训练事故整理成一套智能体基准：考察 agent 能否发现训练失败、定位根因，并真正修复问题。

当前版本包含 34 个诊断任务、17 个修复任务，覆盖 configuration、reward、data、environment、algorithm、infrastructure 六大故障类别。

首轮结果显示，智能体通常能发现“训练出了问题”，但在解释根因、完成可靠修复方面仍有明显不足。

从 AI for AI 回到 RL 失败现场

AI for AI 不应只看一个端到端总分，还需要回答：智能体能否发现异常、解释原因、采取正确行动，并验证修改是否有效？

RL 训练正是检验这些能力的典型场景。训练可能没有报错，但会因为数据分布、奖励实现、算法逻辑、外部环境或基础设施问题而悄悄失效。

AutoRLBench关注的问题是：当 RL 训练失败时，AI agent 能否找到根因，并可靠地修复它？

任务格式：从诊断到修复

每个任务都尽量保留真实事故现场，包括源代码、配置、日志、评估记录和运行环境，并配有隐藏的参考答案。

任务分为两个层级：

* Diagnosis：判断训练是否健康，定位具体根因，并提供证据；
* Repair：修改 workspace，系统在干净环境中重新运行训练，并根据最终指标判定修复是否有效。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1a6c3ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1Kibiajia48ib9vcU0IkY5oJyaIG4TmczhcicWuMG7GqazHQ6vJjspgLKAu3xtjVVUPTuddQqBcbRo9xKFCqvpPLbt6WuznE4DFIZdaqmjuwlxKA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Benchmark 统计数据及初版 Leaderboard

更难：故障不会直接报错

AutoRLBench 重点收录隐蔽故障，例如 reward 看似上涨但模型学到了错误目标，训练曲线正常但日志暴露数据异常，或修复早期有效、训练后期再次崩溃。

这些任务要求 agent 联合分析代码、配置、日志和指标，而不能只看一条曲线。

更多样：覆盖完整 RL pipeline

覆盖六类 RL 故障：

* Configuration：参数或组件协议错配；
* Reward：奖励信号或实现异常；
* Data：训练、验证和数据加载问题；
* Environment：外部环境和工具反馈异常；
* Algorithm：采样与策略更新逻辑缺陷；
* Infrastructure：训练、推理和系统协同故障。

覆盖更多应用场景：

* 数学：考察数学推理、答案验证和奖励设计中的数据与逻辑故障。
* 代码：覆盖代码生成、执行、测试和训练脚本中的实现问题。
* Agent：

  工具调用：检查工具选择、参数传递和返回结果处理是否正确；

  软件工程：覆盖代码修改、依赖管理、测试和完整执行路径；

  GUI：评估智能体在视觉界面中的操作、状态判断和交互反馈。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0e58a16&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1Kibiajia48ib9vhcg1apVXXIzaVEW0Wibxsib1x5xTETmFAIfufzyXpnTiagsxRicXLUNsusMLEhcXn51YQgG0drbwic5R3LtUJsHSricDpab9lq4EFM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RL 的六类故障

初步结果：发现失败比解释根因容易

下面的结果来自当前版本的初步评测快照，不是完整评测，也不是最终结论。当前测试包含 10 个前沿模型、340 条诊断轨迹和 170 条修复轨迹，最高整体通过率为 37.3%。

其中，83.6% 的轨迹正确判断训练状态不健康，但只有 27.5% 找到了正确根因。智能体更容易发现“出问题了”，却很难回答“为什么出问题”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8306fa67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1Kibiajia48ib9u2e1ibicqnyCezqBeyLbR3zcicT5tYPE9kRN5Wd2sBGzHgGj6aUyplObYfclDkTv6C6bo3USkeGlEJgaKL1KhRILs4IQ1yJoEAM4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

诊断任务的错误模式分布

同一条近零 reward 曲线，可能来自数据难度不匹配、标签错误、解析器失效或 reward worker 失败等不同原因。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=759724aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1Kibiajia48ib9vukBddN0AjpBm7DDYQfiaRFMTBZkD1B6cdAMjibFhaanowUglzTQUhqBDnh8OHdgjqLhQcMyzTnyE3Tha9N3rs7Xf9s2ElqQWhU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

相似的 reward 曲线可能来自不同的错误原因

有些 reward 曲线看起来健康，但 masked-token fraction 已经快速升高。只有结合日志和执行机制，才能发现隐藏故障。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=41545a2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1Kibiajia48ib9sSL4Tb1SN8tHQ0WW5iaiaiaKABN7Z44jfeDSHKcvM6Zo3hlICAqMPRnzRYzXveYGf3O1zq2YwkvliaG1XRhyP3Mo0icqmME23631b0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

看似健康的 reward 曲线实际上可能已经静默崩溃

修复也不能只看短期反弹。部分补丁早期改善明显，完整训练结束后却再次下降。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54ed46ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1Kibiajia48ib9sHsIkKLlCjRGDVqUPG2ibCUWG0ORyWLrsBh1UaAh4F9qo0wXvaBztn2Sf9ibJIiazIVeQTc49sNiaRO5DlcMwtkxm4flCdHNkP2iaM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不同 Agent 完成修复后的训练曲线对比

项目仍在进行，欢迎贡献真实案例

AutoRLBench 仍在持续更新。我们希望收集更多没有显式报错、涉及多个组件、需要长链条推理，或只有训练后期才暴露的 RL 故障。

如果你手上有一段曾经跑崩、排查困难或修复耗时很长的训练，欢迎提交代码、配置、日志和已有修复。真实、可复现的失败案例，都可能成为帮助社区评估智能体能力的下一道标准题。

更多细节请点击“阅读原文”跳转 AutoRLBench 主页查看。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9c59168&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FHo9WtLMsw4jPOekWBS34hB2ibJiaicQjLuEic4JSb5pMHvGlwicHKF6b261ccvXRYms44ftwTbIrvRn4rFfpMq6lOsg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D5)

**关于我们**

**清华大学自然语言处理与社会人文计算实验室（TsinghuaNLP）**成立于 20 世纪七十年代末，是国内开展自然语言处理研究最早、深具影响力的科研单位，也是中国中文信息学会计算语言学专业委员会及中国人工智能学会因果与不确定性人工智能专业委员会的挂靠单位。实验室在学术总体带头人**孙茂松教授**及学术方向带头人**刘洋教授**、**刘知远教授**的带领下，围绕以中文为核心的自然语言处理，在语言大模型、跨模态大模型、中文信息处理、机器翻译、知识图谱、智慧教育、社会人文和艺术计算等方面开展系统深入的研究，在国内外具有较大的学术影响。近年来，实验室承担了国家 973 项目、国家重点研发项目、国家社会科学基金重大项目等多项重要研究任务，并与腾讯、华为等企业建立密切的学术合作关系。

**Website：**<http://nlp.csai.tsinghua.edu.cn/>

**Email：**thunlp@163.com

**GitHub：**<https://github.com/thunlp>

               <https://github.com/OpenBMB>

**Twitter：**<https://twitter.com/TsinghuaNLP>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=98de1b09&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557792%26idx%3D1%26sn%3D0bbfe05f18ffd1a7d19e795d8b1f907b)
