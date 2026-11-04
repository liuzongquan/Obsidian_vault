---
title: "Full Collapse Is Suboptimal: Controlled Partial Neural Collapse for Long-Tailed Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36460"
tags: ["部分神经坍缩", "长尾识别", "ETF"]
---

# Full Collapse Is Suboptimal: Controlled Partial Neural Collapse for Long-Tailed Recognition

提出受控部分神经坍缩，用CASA分类器与ETF自适应边距让头类坍缩而尾类保留多样性，多个长尾基准最优。

[阅读原文](https://arxiv.org/abs/2610.36460)

## 内容

arXiv:2610.36460v2 Announce Type: replace-cross
Abstract: Recent long-tailed recognition (LTR) methods incorporate neural collapse (NC) and align features to a fixed Equiangular Tight Frame (ETF) as a uniform target for all classes. However, forcing tail classes to fully collapse over-contracts their samples and weakens generalization. To address this, we propose a controlled partial neural collapse, realized through two coordinated controls on a backbone: the Class-Adaptive Sparse Activation (CASA) classifier and the ETF-constrained adaptive margin (ETF-AM) loss. Rather than forcing a uniform full collapse, this regime allows head classes to collapse along the ETF while tail classes retain within-class diversity. This prevents the tail from being forced into full collapse, which is suboptimal under imbalance. To set the dimensionality of collapse, CASA induces class-related node specialization through feature-conditioned gating so that tail classes occupy their own feature directions. For the clearance axis, ETF-AM applies a frequency-adaptive margin, with smaller margins for head classes and larger for tail classes. On CIFAR100-LT, ImageNet-LT, Places-LT, and iNaturalist-2018, our method achieves the best overall accuracy over prior methods. In the empirical analysis, within-class spread increases monotonically from head to tail classes, consistent with tail classes retaining variability rather than fully collapsing.
