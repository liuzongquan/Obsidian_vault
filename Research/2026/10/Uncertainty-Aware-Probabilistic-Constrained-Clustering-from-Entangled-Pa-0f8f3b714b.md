---
title: "Uncertainty-Aware Probabilistic Constrained Clustering from Entangled Pairwise Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.12027"
tags: ["ECI-PP", "概率约束聚类", "软标签"]
---

# Uncertainty-Aware Probabilistic Constrained Clustering from Entangled Pairwise Supervision

形式化不确定性感知概率约束聚类，提出角度成对目标ProbPair与估计-校正-整合框架ECI-PP，在软监督下优于现有方法。

[阅读原文](https://arxiv.org/abs/2608.12027)

## 内容

arXiv:2608.12027v2 Announce Type: replace-cross
Abstract: Pairwise constrained clustering typically relies on hard must-link/cannot-link labels, whereas realistic pairwise supervision may be real-valued and entangle intrinsic ambiguity, expert judgment, and stochastic corruption. Existing deep constrained clustering (DCC) methods mainly target hard, expert-agnostic constraints, treating soft labels mostly numerically rather than semantically. We formalize this setting as uncertainty-aware probabilistic constrained clustering (UPCC), defining a canonical aleatoric relation through a heterogeneous observation process and analyzing its conditional identifiability. We introduce ProbPair, an angular pairwise objective for probabilistic relations, and build ECI-PP, an estimator--corrector--integrator framework that refines imperfect supervision via belief estimation, correction, and reliability-aware integration. Across challenging probabilistic supervision settings, experiments on diverse benchmarks show that ECI-PP outperforms state-of-the-art DCC methods and remains robust with a shared default configuration.
