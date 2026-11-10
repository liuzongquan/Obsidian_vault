---
title: "Towards Reliable LLM Evaluation: Correcting the Winner's Curse in Adaptive Benchmarking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05973"
tags: ["基准评估", "赢家诅咒", "SIREN"]
---

# Towards Reliable LLM Evaluation: Correcting the Winner's Curse in Adaptive Benchmarking

提出SIREN重复切分报告协议，校正自适应基准搜索导致的赢家诅咒与乐观偏差。

[阅读原文](https://arxiv.org/abs/2605.05973)

## 内容

arXiv:2605.05973v2 Announce Type: replace-cross
Abstract: Adaptive prompt and program search makes LLM evaluation selection-sensitive. Once benchmark items are reused inside tuning, the observed winner's score need not estimate the fresh-data performance of the full tune-then-deploy procedure. We study inference for this procedure-level target under explicit tuning budgets. We propose SIREN, a selection-aware repeated-split reporting protocol that freezes the post-search shortlist, separates splitwise selection from held-out evaluation, and uses an item-level Gaussian multiplier bootstrap for uncertainty quantification. In a fixed-shortlist regime with smooth stabilized selection, the estimator admits a first-order item-level representation, and the bootstrap yields valid simultaneous inference on a finite budget grid. This supports confidence intervals for procedure-performance curves and pre-specified equal-budget and cross-budget comparisons. Controlled simulations and MMLU-Pro tuning experiments show that winner-based reporting can be optimistic and can change deployment conclusions, while SIREN remains close to the finite-sample reporting target.
