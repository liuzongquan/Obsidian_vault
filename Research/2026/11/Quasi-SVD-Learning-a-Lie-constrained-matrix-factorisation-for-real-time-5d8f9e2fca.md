---
title: "Quasi-SVD: Learning a Lie-constrained matrix factorisation for real-time imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 60
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25967"
tags: ["Quasi-SVD", "Lie约束", "GPU加速"]
---

# Quasi-SVD: Learning a Lie-constrained matrix factorisation for real-time imaging

提出GPU并行矩阵分解框架Quasi-SVD，通过Lie参数化保证左奇异向量正交，比精确SVD快2.6-67倍。

[阅读原文](https://arxiv.org/abs/2607.25967)

## 内容

arXiv:2607.25967v3 Announce Type: replace
Abstract: Singular Value Decomposition (SVD) underlies matrix factorisation tasks across many fields, with imaging applications demanding cost-efficient processing. Yet SVD algorithms are inherently sequential, constraining GPU throughput and limiting online deployment in imaging pipelines. This study introduces a fully parallelized matrix factorization framework for GPUs by enforcing matrix orthogonality on left singular vectors via Lie-parametrised algebra and recovering the remaining components through soft constraints. This asymmetric constraint design enables an efficient parallel decomposition with an orthogonal left factor, achieves high reconstruction fidelity and substantially accelerates computation relative to the exact SVD, with high throughput exceeding standard video frame rates. Performance is evaluated on multiple imaging tasks spanning complementary computational regimes: (1) an MNIST denoising benchmark at an intermediate scale with known ground truth, (2) Mueller matrix polarimetry for neurosurgical tissue characterisation, requiring massive batch processing of small matrices, and (3) spatio-temporal background subtraction for ultrasound localisation microscopy, requiring high-dimensional matrix separation. Across regimes and instruments, the proposed framework demonstrates robust domain transfer at various matrix scales and 2.6--67$\times$ speed-ups over the exact GPU SVD, and, unlike randomised SVD, accelerates large batches of small full-rank matrices. By prioritising downstream reconstruction fidelity over exact spectral recovery, the proposed SVD framework enables GPU-friendly matrix factorisation.
