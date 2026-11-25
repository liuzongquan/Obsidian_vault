---
title: "On the Role of Rotation Equivariance in Monocular 2D-to-3D Human Pose Lifting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.13913"
tags: ["旋转等变", "3D人体姿态", "数据增强"]
---

# On the Role of Rotation Equivariance in Monocular 2D-to-3D Human Pose Lifting

系统研究单目3D姿态提升模型的SO(2)等变性，输入输出联合旋转增强使旋转姿态误差最多降72%。

[阅读原文](https://arxiv.org/abs/2601.13913)

## 内容

arXiv:2601.13913v4 Announce Type: replace
Abstract: We consider monocular 3D human pose estimation (HPE), focusing on lifting detected 2D keypoints to 3D skeletal joints. Despite their success, we find that commonly used lifting models, including a state-of-the-art probabilistic method, exhibit substantial performance degradation under in-plane rotations. We systematically study SO(2) rotation equivariance and robustness across lifting models, comparing approaches that learn approximate equivariance via data augmentation with those that enforce exact equivariance via architectural constraints or pose canonicalisation. We investigate their effects on prediction accuracy, rotational robustness, cross-dataset generalisation, and computational efficiency. Using established HPE benchmarks, we show that rotation-based augmentation applied jointly to input and output poses substantially improves accuracy on rotated poses, reducing error by up to 72\% with little loss of original-pose accuracy. These improvements also extend to probabilistic lifting and real-world sequences containing natural full-body rotations. While augmented models can outperform specialised equivariant architectures at considerably lower inference cost, comparisons using canonicalisation-based versions of the same lifting models demonstrate that exact equivariance need not compromise prediction accuracy. Direct equivariance diagnostics further show that rotational robustness does not imply exact equivariance. Overall, the relative benefits of learning or enforcing equivariance depend on the lifting backbone and the mechanism used to achieve it.
