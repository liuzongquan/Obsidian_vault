---
title: "What Factors Matter for Collection-Level Counting with Human-AI Collaboration?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14380"
tags: ["人机协同计数", "CLC-12", "估算"]
---

# What Factors Matter for Collection-Level Counting with Human-AI Collaboration?

在CLC-12上比较人机协同计数中的模型与估计器选择，野外调查仅需复核3.2%图像。

[阅读原文](https://arxiv.org/abs/2611.14380)

## 内容

arXiv:2611.14380v2 Announce Type: replace
Abstract: Many scientific and policy decisions require estimating the total number of target objects across a large image collection. Exhaustive human labeling is often infeasible, while raw model predictions can be biased, especially under domain shift. Recent human--AI estimation methods combine imperfect model predictions with limited human verification to obtain reliable collection-level estimates. However, existing work provides little guidance on how practitioners should choose among models, estimators, and adaptation strategies for a new deployment. We study these choices within a common human-in-the-loop counting framework on CLC-12, a benchmark of 12 tasks spanning biomedical microscopy, ground-level and aerial wildlife surveys, and overhead imagery of urban structures. Our results show that modern multimodal models provide a strong, training-free starting point for many tasks, while fine-tuned detectors become more advantageous at larger labeling budgets and across repeated deployments. Estimation efficiency improves further when model predictions are used to prioritize which units humans label, rather than sampling uniformly. We also find that each model's ranking quality can be estimated with a small pilot set, yielding practical guidance for selecting strategies on new counting tasks. In a field deployment on aerial pronghorn surveys, a task-specific adaptation of these methods meets the survey's $\pm$ 5% tolerance after reviewing a median of only 3.2% of collected images.
