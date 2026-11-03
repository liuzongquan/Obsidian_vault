---
title: "[Re] Pure Noise to the Rescue of Insufficient Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 62
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01295"
tags: ["纯噪声增广", "不平衡数据", "复现"]
---

# [Re] Pure Noise to the Rescue of Insufficient Data

论文复现Zada等人2021年纯噪声增广与独立批归一化提升少数类准确率的结论，并补充消融分析。

[阅读原文](https://arxiv.org/abs/2611.01295)

## 内容

arXiv:2611.01295v1 Announce Type: new
Abstract: We examine the main claims of Zada, Benou, and Irani (2021), which states that in an image classification task with imbalanced training data, (i) using pure noise to augment minority-class images encourages generalization by improving minority-class accuracy. This method is paired with (ii) a new batch normalization layer that normalizes noise images using affine parameters learned from natural images, which improves the model's performance. Moreover, (iii) this improvement is robust to varying levels of data augmentation. Finally, the authors propose that (iv) adding pure noise images can improve classification even on balanced training data. We implemented the training pipeline from the description of the paper using PyTorch and integrated authors' code snippets for sampling pure noise images and batch normalizing noise and natural images separately. We reproduced the main claims that (i) oversampling with pure noise improves generalization by improving the minority-class accuracy, (ii) the proposed batch normalization (BN) method outperforms baselines, (iii) and this improvement is robust across data augmentations. Our results also support that (iv) adding pure noise images can improve classification on balanced training data. However, additional experiments suggest that the performance improvement from OPeN may be more orthogonal to the improvement caused by a bigger network or more complex data augmentation.
