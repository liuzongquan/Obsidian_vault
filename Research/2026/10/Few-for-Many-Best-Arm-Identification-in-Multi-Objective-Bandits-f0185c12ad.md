---
title: "Few-for-Many Best-Arm Identification in Multi-Objective Bandits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16840"
tags: ["多目标老虎机", "最佳臂识别", "样本复杂度"]
---

# Few-for-Many Best-Arm Identification in Multi-Objective Bandits

提出少对多最佳臂识别问题及GFM-Elim/AFM-Elim算法，给出实例相关样本复杂度与下界。

[阅读原文](https://arxiv.org/abs/2610.16840)

## 内容

arXiv:2610.16840v1 Announce Type: cross
Abstract: Real-world systems often serve many objectives but can deploy only a few options, whose performance must be learned from noisy feedback. Modeling each option as an arm in a multi-objective bandit, we introduce \emph{few-for-many best-arm identification}, which seeks a small set of arms minimizing the worst weighted degradation from the objective-wise optima, rather than the best arm for every objective. We consider both known objective groups and latent groups specified only by a representative budget, and propose \textsc{GFM-Elim} and \textsc{AFM-Elim} with instance-dependent sample-complexity guarantees. For Gaussian rewards, we further derive a lower bound for the latent-group setting and show that it is asymptotically attainable with high probability by an oracle-based Track-and-Stop procedure. Our results show that sharing observations across objectives and ignoring irrelevant objective-wise distinctions can substantially reduce the sampling cost, as confirmed by experiments on synthetic and real-world tasks.
