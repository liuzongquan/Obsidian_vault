---
title: "Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39337"
tags: ["LBLP", "VLA策略", "贝尔曼线性规划"]
---

# Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies

将动作块上的贝尔曼方程写成线性规划得到VLA评论家，在RoboCasa365上将π0.5成功率从49.7%提至59.2%。

[阅读原文](https://arxiv.org/abs/2611.39337)

## 内容

arXiv:2611.39337v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models are trained by imitation learning, so they are limited by the quality of their demonstrations and cannot use the experience that they gather after deployment. A critic learned from this experience can score the action chunks that a frozen VLA samples at test time, but existing critics are trained by temporal-difference (TD) learning and rely on target networks and ensembles to keep it stable. We instead obtain the critic from a linear program. We formulate the Lifted Bellman Linear Program (LBLP) on the macro MDP whose actions are $h$-step action chunks, prove that its unique solution is the optimal $Q$ and $V$ over the chunks in the data, and solve it with the method of multipliers (CAL-LBLP): a single $Q$ and $V$ on one vision-language backbone, with no target network, no $Q$ ensemble, and no call to any policy during training. Since a critic tends to overestimate chunks that it did not see in training, we use fence selection, which removes the candidates above the upper Tukey fence of their values before taking the maximum. On the 18 Atomic-Seen tasks of RoboCasa365, one critic trained on $\pi\_{0.5}$ rollouts raises the success rate of $\pi\_{0.5}$ from 49.7% to 59.2%, against 50.8% for the TD critic DEAS with the same architecture, data, and selection. Because the critic is not tied to a policy, it also scores the pooled chunks of $\pi\_{0.5}$ and GR00T N1.5, a policy ensemble with a single $Q$, which reaches 75.8%, against 71.1% for the better policy alone.
