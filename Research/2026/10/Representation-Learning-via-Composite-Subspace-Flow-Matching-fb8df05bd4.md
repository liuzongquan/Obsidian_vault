---
title: "Representation Learning via Composite Subspace Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32256"
tags: ["CSFM", "表征学习", "流匹配"]
---

# Representation Learning via Composite Subspace Flow Matching

提出复合子空间流匹配CSFM，用确定性退化课程学习表征，CIFAR与STL-10上兼顾判别迁移与生成合成。

[阅读原文](https://arxiv.org/abs/2610.32256)

## 内容

arXiv:2610.32256v1 Announce Type: cross
Abstract: Distilling semantic meaning from raw image data remains a challenge in machine learning. Current self-supervised paradigms face a trade-off: joint-embedding architectures produce relevant features by aggressively discarding intra-class variance, irreversibly spatial and reconstruction. Conversely, generative models preserve spatial details but struggle to isolate semantics, as their optimization is dominated by pixel variations. To bridge this divide, we propose composite subspace flow matching (CSFM). Rather than corrupting data with unstructured isotropic noise, CSFM formulates representation learning as the variance-minimizing inversion of a deterministic degradation curriculum across spectral, color, and illumination subspaces. By bounding trajectory variance with hard temporal style truncation, a capacity-constrained encoder is driven to ignore transient style artifacts and encode persistent content. Empirical evaluations across CIFAR-10, CIFAR-100, and STL-10 show that CSFM yields competitive discriminative transferability while preserving generative synthesis across both convolutional and vision transformer architectures. By avoiding the collapse pathologies of non-generative methods, CSFM forms a smooth latent space that outperforms standard optimal transport flows on linear probing and few-shot classification, while enabling coherent synthesis and trajectory interpolation. These results confirm that steering the physical dynamics of generative flows offers a scalable paradigm for learning representations that are simultaneously linearly separable and generatively invertible.
