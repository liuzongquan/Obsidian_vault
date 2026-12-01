---
title: "Adaptive Tversky Loss for Improved and Generalizable Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40871"
tags: ["自适应Tversky", "医学分割", "损失函数"]
---

# Adaptive Tversky Loss for Improved and Generalizable Medical Image Segmentation

提出自适应Tversky损失，由Dice系数动态确定FP/FN权重，并加入多尺度边界自适应。

[阅读原文](https://arxiv.org/abs/2611.40871)

## 内容

arXiv:2611.40871v1 Announce Type: new
Abstract: Medical image segmentation remains challenging due to class imbalance and ambiguous boundaries, which hinder region extraction. Dice-based losses address these issues by measuring the overlap between predictions and ground truth. However, Tversky Loss requires manually tuned weights for false positives and false negatives, making its performance dependent on datasets and model architectures. This dependency can reduce generalizability and reproducibility. We propose an adaptive Tversky Loss that dynamically determines these weights from the Dice coefficient, eliminating manual hyperparameter tuning and reducing dataset- and model-dependent bias. We further introduce a multi-scale boundary-adaptive mechanism that incorporates boundary information to encourage progressive learning from coarse regions to fine boundary details. Experiments on medical image datasets and segmentation models show that our method outperforms conventional Dice-based losses and Tversky Loss overall, while maintaining stable performance across datasets and architectures. These results demonstrate its potential as a bias-reduced, generalizable, and trustworthy loss function for medical image segmentation.
