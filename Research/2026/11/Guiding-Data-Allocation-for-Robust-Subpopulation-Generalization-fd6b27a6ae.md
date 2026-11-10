---
title: "Guiding Data Allocation for Robust Subpopulation Generalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12884"
tags: ["子群体泛化", "数据分配", "鲁棒性"]
---

# Guiding Data Allocation for Robust Subpopulation Generalization

扩展高斯特征模型分析子群体分布对鲁棒泛化的影响，发现非平衡配置可媲美平衡数据并给出调整方向。

[阅读原文](https://arxiv.org/abs/2611.12884)

## 内容

arXiv:2611.12884v1 Announce Type: cross
Abstract: Machine learning models often achieve high average accuracy in the training data while performing poorly on test data due to subpopulation shift. A common data-centric solution is to enforce balanced subgroup proportions, but full balance can be costly, infeasible, and not always necessary. In this work, we study whether balanced training data is the unique optimal configuration for robust subpopulation generalization. We extend a Gaussian feature-model framework to theoretically characterize the performance landscape across general training subgroup distributions. We show that multiple configurations, including substantially imbalanced ones, can perform comparably to the balanced one. We further derive gradient-based directions for adjusting subgroup proportions to improve adjusted accuracy and worst-group accuracy more efficiently. These findings suggest that strategically allocating data offers a more flexible and principled path to robust performance than simple balancing. The code is available at https://github.com/zhaoyingpan/subpop-data-allocation.
