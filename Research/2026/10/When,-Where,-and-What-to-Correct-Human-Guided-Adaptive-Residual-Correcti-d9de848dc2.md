---
title: "When, Where, and What to Correct: Human-Guided Adaptive Residual Correction for Robot Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37547"
tags: ["ARC", "残差校正", "机械臂精度"]
---

# When, Where, and What to Correct: Human-Guided Adaptive Residual Correction for Robot Policies

提出ARC后训练模块，用稀疏人类纠正引导强化学习残差修正，真机任务成功率由33.3%升至75.0%。

[阅读原文](https://arxiv.org/abs/2610.37547)

## 内容

arXiv:2610.37547v1 Announce Type: cross
Abstract: Imitation policies that reliably execute most of a manipulation trajectory can still fail in localized regions requiring last-mile precision. Updating the full policy or exploring residual actions everywhere treats this local failure as a global learning problem. We introduce Adaptive Residual Correction (ARC), a lightweight post-training module that uses reinforcement learning (RL) to learn a residual correction on top of a frozen policy while using sparse human corrections to structure autonomous exploration. Rather than treating human corrections as imitation targets, ARC uses pre-intervention states to determine 'when' residual control should become active and correction geometry to determine 'where' in residual action space autonomous refinement should explore; task reward determines 'what' residual is ultimately executed. Across three precision-manipulation tasks on a real robot, ARC improves average task success from 33.3% to 75.0%. The human corrections define task-dependent 2-3 dimensional subspaces of the seven-joint residual space that retain 96.0-97.7% of squared correction magnitude. Together, these results show that sparse human corrections can localize and constrain autonomous post-training without requiring the observed correction itself to serve as the final action target.
