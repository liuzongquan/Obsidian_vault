---
title: "ACID: Action Consistency via Inverse Dynamics for Planning with World Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 79
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.02403"
tags: ["ACID", "世界模型规划", "逆动力学"]
---

# ACID: Action Consistency via Inverse Dynamics for Planning with World Models

提出ACID决策时规划框架，用逆动力学残差检验动作一致性并折入规划代价，在四个世界模型八个任务上稳定提升。

[阅读原文](https://arxiv.org/abs/2607.02403)

## 内容

arXiv:2607.02403v2 Announce Type: replace-cross
Abstract: Decision-time planning with action-conditioned world models has become a popular paradigm for embodied control. However, the standard planning cost judges a candidate solely by how close its predicted terminal state lies to the goal, leaving the realizability of the intermediate transitions unchecked--a predicted trajectory can look convincing while the environment rollout drifts away from it. In this paper, we propose ACID, a decision-time planning framework that introduces cycle action consistency: the action inferred backward from a predicted transition by an inverse dynamics model should recover the one that was conditioned on. We fold this per-step residual into the planning cost via a scale-invariant adaptive weight. Across four action-conditioned world models and eight tasks encompassing object manipulation and articulated control in simulation, visual navigation, and real-robot manipulation, ACID consistently improves planning and matches the baseline's accuracy with substantially less planning compute.
