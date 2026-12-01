---
title: "Mixed-Sample Data Augmentation Based on a Low-Dimensional Semantic Manifold for Tumor Classification in Medical Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39570"
tags: ["MSDA-LDSM", "肿瘤分类", "语义流形"]
---

# Mixed-Sample Data Augmentation Based on a Low-Dimensional Semantic Manifold for Tumor Classification in Medical Images

提出基于低维语义流形的混合样本增强MSDA-LDSM，约束源区域放置并保留目标语义，三个数据集平均准确率提升7.81点。

[阅读原文](https://arxiv.org/abs/2611.39570)

## 内容

arXiv:2611.39570v1 Announce Type: new
Abstract: Tumor classification in medical images is limited by costly annotation and scarce high-quality data. Local mixing effectively transfers discriminative regions without dense annotations. However, under image-level supervision, source-region selection is sensitive to response variations, and unconstrained placement can discard target evidence. To address these issues, we propose a mixed-sample data augmentation method based on a low-dimensional semantic manifold (MSDA-LDSM). To extract repeatable source evidence, a stable semantic anchor is constructed by integrating class-response intensity and variability under dropout-based stochastic subnetworks. To preserve target semantics, the source region is fixed, which reduces the placement search to a constrained two-dimensional space on the manifold. Candidate placements are filtered by target-response retention and ranked using semantic, structural, and spatial scores within a fixed budget. The mixed label is computed from the retained class-response fractions of both images. Experiments on three datasets demonstrate an average accuracy gain of 7.81 percentage points over the baseline and a mean accuracy rank of 1.33 among state-of-the-art methods. Ablation studies confirm that variability-aware anchor construction effectively extracts repeatable local evidence, while the constrained placement procedure preserves target semantics under a limited computational budget, thereby limiting redundant exploration.
