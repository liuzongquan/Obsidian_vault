---
title: "Learning What Actions Change: Action Effect Matching for Dynamics-Faithful World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25980"
tags: ["AFFECT", "世界模型", "动作效果"]
---

# Learning What Actions Change: Action Effect Matching for Dynamics-Faithful World Models

提出AFFECT训练目标让世界模型对动作扰动敏感，DROID上策略成功率相关性从0.47升至0.79。

[阅读原文](https://arxiv.org/abs/2611.25980)

## 内容

arXiv:2611.25980v1 Announce Type: cross
Abstract: World models aim to predict environment dynamics under actions, enabling the prediction of action consequences without executing them in the real world. Yet despite producing increasingly realistic videos, current world models often fail to capture how small action changes affect future observations. This limits their use in tasks such as robotic policy evaluation and model-based planning, where nearly identical actions can lead to qualitatively different outcomes. To address this, we propose AFFECT, an auxiliary training objective for learning the distribution of visual changes induced by action perturbations. Specifically, we inject temporally correlated noise into the actions of a policy trained on task-agnostic human teleoperation. We then train the world model so that its generated videos respond to this noise as the recorded videos do, without requiring repeated executions from the same initial state. Across OGBench simulation and real-world DROID and ALOHA-2 setups, AFFECT makes world-model rollouts more faithful to real outcomes. On DROID, the Pearson correlation between policy success rates in the world model and on the real robot rises from 0.47 to 0.79, alongside up to 23% lower FVD. These gains carry over to planning, where selecting actions with AFFECT-trained world models improves task success by up to 8.3%.
