---
title: "Rank-1 Weight-Corrected Trainable Weight Averaging for Out-of-Distribution Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33909"
tags: ["OOD检测", "权重平均", "秩一修正"]
---

# Rank-1 Weight-Corrected Trainable Weight Averaging for Out-of-Distribution Detection

在可训练权重平均上引入SVD秩一权重分量作为可学习修正方向，提升ResNet50上的OOD检测表现。

[阅读原文](https://arxiv.org/abs/2610.33909)

## 内容

arXiv:2610.33909v1 Announce Type: new
Abstract: Out-of-distribution (OOD) detection identifies inputs outside the training distribution. Rank-based analyses such as RankFeat and RankWeight suggest that OOD overconfidence is closely related to dominant low-rank components in feature and weight spaces. Since weight averaging operates directly in parameter space and improves model generalization, we consider it for OOD detection from a dominant-component perspective. Trainable Weight Averaging (TWA) assigns a single coefficient to each checkpoint, limiting independent control of dominant weight components. We extend TWA with leading rank-one weight components extracted by Singular Value Decomposition as correction directions, whose contributions are learned through the in-distribution classification objective. On ResNet50, our method improves over fine-tuning and standard TWA across the evaluated datasets with MSP and RankWeight, both with and without Outlier Exposure. Mahalanobis-based evaluation yields mixed results, indicating that the benefit depends on the OOD scoring protocol. Target-layer analyses with MSP and Energy favor correction near the classifier.
