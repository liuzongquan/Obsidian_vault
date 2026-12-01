---
title: "Dynamic Soft Embodiment Grouping for Cross-Embodiment Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40344"
tags: ["跨具身离线RL", "动态分组", "机器人"]
---

# Dynamic Soft Embodiment Grouping for Cross-Embodiment Offline Reinforcement Learning

提出动态具身分组方法，按形态与梯度刷新分组，70%次优数据集上回报高出4.51点。

[阅读原文](https://arxiv.org/abs/2611.40344)

## 内容

arXiv:2611.40344v1 Announce Type: cross
Abstract: Cross-embodiment offline reinforcement learning offers a potential way to address the limited availability of robot interaction data. It aims to learn a shared policy from datasets collected across robots with different physical configurations. However, these differences can lead to conflicting updates during shared actor training. Existing Embodiment Grouping (EG) uses fixed groups based on robot morphology and does not update their assignments as actor gradients change. We introduce Dynamic Embodiment Grouping (DEG), which periodically combines morphology and current actor-gradient information to refresh groups and compute soft robot contributions to sequential group updates. Across 16 simulated robots, we compare 31 experimental configurations that vary grouping, gradient processing, and policy architecture under a common evaluation protocol. In the evaluated grouping comparisons, soft assignments yield higher mean returns than hard assignments when morphology and gradients are combined; this ordering reverses for gradient-only grouping. Across five seeds on the evaluated 70% Suboptimal Forward dataset, DEG achieves a mean return of 52.79, 4.51 points higher than static EG (48.28), and a standard deviation of 2.13, compared with 5.88 for static EG. However, this improvement is not consistently observed on expert and replay datasets, suggesting that DEG's effectiveness depends on the data regime being evaluated.
