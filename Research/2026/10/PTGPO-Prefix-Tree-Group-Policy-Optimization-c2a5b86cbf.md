---
title: "PTGPO: Prefix Tree Group Policy Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14737"
tags: ["PTGPO", "前缀树", "信用分配"]
---

# PTGPO: Prefix Tree Group Policy Optimization

提出Prefix Tree Group Policy Optimization，在锚状态组内构建轨迹后缀前缀树，以子父经验回报差分配每条边的信用，无需评论家或额外rollout，在ALFWorld、WebShop、Sokoban上持续超越RL基线。

[阅读原文](https://arxiv.org/abs/2610.14737)

## 内容

arXiv:2610.14737v1 Announce Type: cross
Abstract: Training language agents on long-horizon interactive tasks is challenging because sparse terminal rewards provide weak credit signals for intermediate actions. Existing group-based methods either assign a shared trajectory-level advantage or estimate step-level advantages from state groups, which may conflate the current action with subsequent decisions. We propose Prefix Tree Group Policy Optimization (PTGPO), a critic-free method that constructs prefix trees over trajectory suffixes within anchor-state groups. PTGPO assigns each tree edge a credit given by the difference between its child and parent empirical mean returns, capturing the conditional return change revealed by each additional action. These prefix-tree credits provide fine-grained learning signals without requiring a critic or additional rollouts. Experiments on interactive benchmarks ALFWorld, WebShop and Sokoban show that PTGPO consistently improves over RL baselines, demonstrating its effectiveness.
