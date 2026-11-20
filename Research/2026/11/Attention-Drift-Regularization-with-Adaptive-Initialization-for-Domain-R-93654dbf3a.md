---
title: "Attention Drift Regularization with Adaptive Initialization for Domain-Robust Visual Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26234"
tags: ["注意力漂移", "无源域适应", "DGASS"]
---

# Attention Drift Regularization with Adaptive Initialization for Domain-Robust Visual Recognition

针对无源域适应中的注意力漂移与域差初始化问题，提出DGA-CAFC方法提升域鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.26234)

## 内容

arXiv:2611.26234v1 Announce Type: new
Abstract: Source-free domain adaptation (SFDA) adapts a pretrained source model to unlabeled target domains without source data access, yet two critical failure modes remain unaddressed. First, attention drift: source-learned attention maps shift toward spurious or background features under distribution shift, destabilizing feature representations. Second, domain-gap-agnostic initialization: applying a single fixed source model uniformly across all target domains ignores domain gap severity, causing premature overfitting to noisy pseudo-labels under large shifts. We propose DGA-CAFC to address both failures. The Counterfactual Attention-based Feature Consistency (CAFC) module enforces feature stability by minimizing the discrepancy between representations computed under learned attention and those under counterfactual-inspired normalized perturbations, thereby promoting domain-robust features independent of spurious attention shifts. The Domain-Gap Aware Source Model Selection (DGASS) module estimates domain gap severity via target prediction entropy and selects the source model variant whose confidence level best matches the estimated gap, reducing negative transfer and stabilizing pseudo-label quality. Crucially, CAFC transfers beyond SFDA: applied as a lightweight regularizer to standard domain generalization objectives without target data. Extensive experiments across SFDA and DG benchmarks demonstrate that our method consistently improves over recent baselines, demonstrating the effectiveness and generality of the proposed framework. Project page is available at https://visdomlab.github.io/DGA\_CAFC
