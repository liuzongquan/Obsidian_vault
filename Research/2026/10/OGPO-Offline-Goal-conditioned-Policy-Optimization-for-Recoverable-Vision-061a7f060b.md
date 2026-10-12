---
title: "OGPO: Offline Goal-conditioned Policy Optimization for Recoverable Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12914"
tags: ["OGPO", "VLA后训练", "LIBERO"]
---

# OGPO: Offline Goal-conditioned Policy Optimization for Recoverable Vision-Language-Action Models

提出离线目标条件策略优化OGPO，用语义关键状态重标注轨迹并构建过程奖励，将VLA后训练从动作模仿转为关键状态可达学习，在LIBERO与MetaWorld上稳定提升。

[阅读原文](https://arxiv.org/abs/2610.12914)

## 内容

arXiv:2610.12914v1 Announce Type: new
Abstract: Vision-language-action (VLA) models have shown strong promise in robotic manipulation, yet their post-training still predominantly relies on trajectory-level supervised imitation over robot demonstrations. While effective for learning feasible actions, this paradigm supervises policies to reproduce expert actions at each step, biasing them toward demonstration-specific action paths and providing limited guidance for recovering toward task-progress states once execution deviates from demonstrated trajectories. To address this limitation, we propose OGPO, an Offline Goal-conditioned Policy Optimization framework for recoverable VLA post-training. Instead of treating offline demonstrations merely as step-wise action labels, OGPO adaptively relabels trajectories with semantic key states and constructs goal-conditioned process rewards to optimize the policy for reaching these task-progress states. In this way, OGPO shifts VLA post-training from trajectory-level action imitation to key-state reachability learning, enabling policies to acquire a more robust ability to complete goal states from feasible off-demonstration states without requiring additional online interaction. Experiments on LIBERO and MetaWorld show that OGPO consistently improves VLA policy performance over standard supervised fine-tuning. Moreover, evaluations on LIBERO-Plus and our proposed LIBERO-ReAct, a mid-execution perturbation benchmark, further demonstrate that OGPO achieves stronger robustness and goal-directed recoverability under distribution shifts and recoverable off-demonstration states.
