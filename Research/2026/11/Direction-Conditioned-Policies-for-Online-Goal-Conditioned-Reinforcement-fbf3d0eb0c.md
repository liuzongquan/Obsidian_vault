---
title: "Direction-Conditioned Policies for Online Goal-Conditioned Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05087"
tags: ["方向条件策略", "对比RL", "迷宫实验"]
---

# Direction-Conditioned Policies for Online Goal-Conditioned Reinforcement Learning

在对比强化学习中以表示空间的方向与距离条件化策略，九个任务中七个成功率更高。

[阅读原文](https://arxiv.org/abs/2610.05087)

## 内容

arXiv:2610.05087v2 Announce Type: replace-cross
Abstract: Contrastive Reinforcement Learning (CRL) learns representations that estimate goal reachability, yet its policy remains conditioned on raw goals and therefore does not directly exploit the geometry encoded by its critic. We introduce Direction-Conditioned Policies (DCP), a method built around a small modification to CRL: DCP selects previously visited states as waypoints during online training and conditions the policy on their direction and distance in representation space. At deployment, DCP applies the same interface directly to the final goal, requiring neither waypoint selection nor planning. Across nine navigation and manipulation tasks, DCP attains higher final success rates than CRL on seven tasks and spends more time near the goal on seven. Ablations show that most of the gains come from conditioning on direction and distance, while the waypoints let DCP learn on every task, including those where the goal is rarely reached early in training. Controlled maze experiments further show that DCP captures shortest-path geometry more accurately and that the supplied direction causally influences the actor's behavior. Finally, we show that learned candidate generation improves goal reaching in two controlled mazes.
