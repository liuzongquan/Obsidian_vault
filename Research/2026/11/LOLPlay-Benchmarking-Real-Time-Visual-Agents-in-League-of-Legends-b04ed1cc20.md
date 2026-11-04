---
title: "LOLPlay: Benchmarking Real-Time Visual Agents in League of Legends"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03685"
tags: ["LOLPlay", "视觉智能体", "英雄联盟"]
---

# LOLPlay: Benchmarking Real-Time Visual Agents in League of Legends

提出LOLPlay英雄联盟实时视觉智能体基准，36个任务，GPT-6 Astra最高成功率25%。

[阅读原文](https://arxiv.org/abs/2611.03685)

## 内容

arXiv:2611.03685v1 Announce Type: new
Abstract: Visual agents need to coordinate reasoning and action while their environment evolves during inference. We introduce LOLPlay, a benchmark in native \emph{League of Legends} with 36 champion-specific tasks spanning resource management, combat, cooperation, and objectives. Agents interact through screenshots and mouse--keyboard actions; automated initialization and 82 executable subgoal checks distinguish partial progress from completion. Across 324 task evaluations of three models at three reasoning-effort settings, GPT-6 Astra achieves the highest task success rate of 25.0\% at low and medium effort, and the highest subgoal success rate of 40.3\% at medium effort. However, high effort improves neither metric over low effort for any model. For Astra, longer requests leave fewer interaction rounds, suggesting a cost to additional reasoning in real-time control. Trajectories reveal incomplete subgoal composition and actions executing after the observed scene changes, motivating agents that combine visual reasoning with timely action.
