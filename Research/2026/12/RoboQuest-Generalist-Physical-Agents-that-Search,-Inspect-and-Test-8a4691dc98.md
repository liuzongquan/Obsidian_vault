---
title: "RoboQuest: Generalist Physical Agents that Search, Inspect and Test"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.10388"
tags: ["RoboQuest", "具身探索", "成功率24%"]
---

# RoboQuest: Generalist Physical Agents that Search, Inspect and Test

发布RoboQuest具身探索基准含10个移动操作任务，六个前沿多模态智能体最佳成功率仅24%，主要瓶颈是过早停止探索。

[阅读原文](https://arxiv.org/abs/2610.10388)

## 内容

arXiv:2610.10388v2 Announce Type: replace-cross
Abstract: Recent advances in multimodal foundation models have made them capable generalist physical agents for a range of manipulation tasks. However, successful operation in an unfamiliar environment may require an agent to seek task-relevant information through interaction when it is absent from the observations: it may need to determine where a relevant object is, inspect an unobserved property, or discover the effect of an unfamiliar tool. We thus introduce RoboQuest, a benchmark for goal-directed embodied exploration, where agents must actively acquire task-relevant information through physical interaction, use the resulting evidence to adapt subsequent actions, and autonomously decide when to commit to task completion. RoboQuest comprises ten mobile manipulation tasks centered on three forms of uncertainty: search, manipulation-based inspection, and interactive testing. We evaluate six frontier multimodal agents and two smaller open models through a common visuomotor interface, as well as a $\pi\_{0.5}$ policy fine-tuned on the full-episode demonstrations we release. The best agent succeeds in only 24% of the episodes, and the fine-tuned policy almost never succeeds. Isolated tests of the execution skills the tasks are built from, with the hidden information supplied, show that the agents can carry out most of the required actions, and our failure analysis finds that execution is not the main bottleneck. Our failure analysis further finds that the agents often stop exploring too early as they make decisions before observing the required evidence for task completion. We also find that agents rarely prevent or repair the disturbances caused by their exploration. Moreover, learning by trial and error remains difficult for most models.
