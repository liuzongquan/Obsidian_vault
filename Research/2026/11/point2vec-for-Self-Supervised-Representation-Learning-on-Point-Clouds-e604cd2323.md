---
title: "point2vec for Self-Supervised Representation Learning on Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2303.16570"
tags: ["point2vec", "点云", "掩码预测"]
---

# point2vec for Self-Supervised Representation Learning on Point Clouds

提出point2vec通过仅编码可见块并预测教师特征，避免位置泄漏，在点云分类与少样本任务优于基线。

[阅读原文](https://arxiv.org/abs/2303.16570)

## 内容

arXiv:2303.16570v3 Announce Type: replace
Abstract: We present point2vec, a self-supervised method for learning point cloud representations through masked prediction of a teacher network's latent features. Building on data2vec, we investigate a limitation of applying this approach to point clouds: positional information associated with masked patches reveals the overall object shape to the student, weakening the learning task even under heavy masking. point2vec addresses this issue by passing only visible patches to the student encoder and introducing a shallow decoder to predict representations for masked patches. The teacher processes the complete point cloud to provide contextualized training targets. These targets capture global context through the teacher's self-attention, providing supervision beyond the local geometry of individual patches. This design conceals masked-patch positions from the student and reduces its computational cost during pre-training. Our ablations show that the decoder alone provides only part of the improvement; concealing positional information is key. After pre-training on ShapeNet, point2vec outperforms the evaluated self-supervised baselines on shape classification on ModelNet40 and ScanObjectNN and few-shot classification on ModelNet40, while achieving competitive part segmentation results on ShapeNetPart.
