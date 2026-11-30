---
title: "Counterfactual Debugging the World Model Transfer Gap"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35226"
tags: ["世界模型", "迁移差距", "反事实调试"]
---

# Counterfactual Debugging the World Model Transfer Gap

提出反事实调试归因世界模型迁移差距，定位造成性能下降的关键转移或奖励错误。

[阅读原文](https://arxiv.org/abs/2611.35226)

## 内容

arXiv:2611.35226v1 Announce Type: cross
Abstract: Policies achieving strong performance in simulators or learned world models can fail when deployed into the real environment. While there must be environmental differences that account for these failures, not all differences are equally responsible. A benign error of irrelevant visual details may co-exist with a failure to predict a single critical transition causing an inevitable catastrophic failure. In this paper, we introduce counterfactual debugging as an approach for world model transfer gap attribution to identify the time steps whose transition or reward errors are causally responsible for a performance degradation exhibited in a real trajectory, rather than only visually or statistically different. We develop a scalable algorithm for computing these attributions that exploits the sparsity of causal errors by recursively divide-and-conquer, significantly reducing computational costs, achieving an exponential speedup while maintaining a high attribution quality. Experiments across distinct environments with various common world model failures (observation corruption, reward misprediction, and physics violations) demonstrate that counterfactual debugging correctly identifies the errors that cause the transfer gap, providing principled, actionable insights for continual learning in world models.
Project Page: mingxuan.me/debugwm.html
