---
title: "RankAlign: Vision-Language Representation Alignment via Rank Transformation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31145"
tags: ["RankAlign", "视觉语言对齐", "秩变换"]
---

# RankAlign: Vision-Language Representation Alignment via Rank Transformation

提出秩归一化策略，在无跨模态监督下恢复类别级视觉语言对应。

[阅读原文](https://arxiv.org/abs/2610.31145)

## 内容

arXiv:2610.31145v1 Announce Type: new
Abstract: While the Platonic Representation Hypothesis posits that vision and language models converge toward compatible latent geometries, recovering class-level correspondences between unpaired modalities without cross-modal supervision remains challenging. Existing relational matching methods compare within-modality similarity kernels directly, although the same semantic structure may be represented through different numerical parameterizations across modalities. We propose RankAlign, a rank-based normalization strategy for class-level unpaired vision-language matching. RankAlign transforms each within-modality similarity kernel into an ordinal relational representation before permutation matching, while leaving the correspondence space and matching solver unchanged. The resulting representation is invariant to strictly increasing reparameterizations of similarity values while preserving the ordinal structure used for matching. We provide exact-recovery and stability guarantees that characterize correspondence recovery under both exact and partial ordinal agreement. Experiments across diverse frozen vision and language encoders and multiple datasets demonstrate improved and more stable class-level correspondence recovery, including under label corruption and domain shift.
