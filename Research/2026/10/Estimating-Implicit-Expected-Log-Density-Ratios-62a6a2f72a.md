---
title: "Estimating Implicit Expected Log Density Ratios"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38151"
tags: ["ELDR", "密度比估计", "有限样本"]
---

# Estimating Implicit Expected Log Density Ratios

提出期望对数密度比估计问题，证明有限样本下的根本限制并给出对现有密度比方法的简单改进。

[阅读原文](https://arxiv.org/abs/2610.38151)

## 内容

arXiv:2610.38151v1 Announce Type: cross
Abstract: When exact probabilities cannot be computed, \emph{density ratio estimation (DRE)} is a key subroutine in the wide range of applications where density ratios appear, from experimental design to generative modelling and reinforcement learning. In this paper, we introduce the concept of an \emph{expected log density ratio (ELDR)}: log density ratios that are integrated under some third, possibly distinct measure. We show many problems with implicit densities where DRE is na\"ively used are actually ELDR estimation tasks, and prove fundamental limitations on finite-sample ELDR estimation. Based on these results, we argue that the typical DRE-based approaches are unsuitable for ELDR estimation, and provide some foundational motivation towards bespoke ELDR estimators. To demonstrate, we propose a simple modification to some DRE methods that allows samples convergent to the integral distribution to appear in training data. We show through benchmarks that this can improve ELDR estimation error.
