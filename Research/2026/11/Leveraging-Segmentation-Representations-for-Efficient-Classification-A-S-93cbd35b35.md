---
title: "Leveraging Segmentation Representations for Efficient Classification: A Self-Configuring Framework Based on nnU-Net"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22380"
tags: ["nnU-Net", "医学分割分类", "FLARE 2026"]
---

# Leveraging Segmentation Representations for Efficient Classification: A Self-Configuring Framework Based on nnU-Net

将nnU-Net自配置流程扩展到3D医学图像分类，复用分割编码器特征与预测概率，在FLARE 2026 Task 2官方评测中总分第一。

[阅读原文](https://arxiv.org/abs/2611.22380)

## 内容

arXiv:2611.22380v1 Announce Type: cross
Abstract: We propose a self-configuring framework that extends the nnU-Net workflow to both segmentation and classification in 3D medical imaging. Building on nnU-Net's self-configuring method, the framework reuses representations learned by a segmentation model for image-level classification. Its encoder features and predicted segmentation probabilities are used by a lightweight classifier. Two information-sharing strategies are investigated. In the frozen-backbone branch, features are augmented with region-of-interest information, predicted foreground volume, and segmentation confidence. In the adaptation branch, the final encoder stage is partially fine-tuned for classification, with an auxiliary segmentation loss to preserve segmentation-related information. Additional five-fold experiments showed that more complex configurations did not consistently improve classification performance. On the public validation leaderboard, our selected framework achieved an Overall score of 0.8056. In the official FLARE 2026 Task 2 final evaluation, our framework ranked first overall, achieving the highest DSC, NSD, and AUROC across all four testing tasks, including two hidden testing tasks. Local inference measurements also remained below the challenge limits of $60 \mathrm{s}$ per case and $4 \mathrm{GB}$ GPU memory. These results demonstrate the practical value of reusing segmentation representations for classification while maintaining a simple and efficient framework.
