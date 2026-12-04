---
title: "RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05990"
tags: ["RADIANT", "X光表征", "跨模态预训练"]
---

# RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning

提出RADIANT跨模态预训练框架，用无配对3D MRI监督2D X光编码器，在95,428张X光与43,924例MRI体上预训练，七个下游任务平均性能提升。

[阅读原文](https://arxiv.org/abs/2612.05990)

## 内容

arXiv:2612.05990v1 Announce Type: new
Abstract: X-rays compress three-dimensional anatomy into two-dimensional projections, limiting available structural information. We investigate whether unpaired 3D MRI can supervise a 2D X-ray encoder despite appearance and dimensionality differences. We introduce RADIANT, a cross-modal pretraining framework with a projection bridge that learns multiple depth-attended 2D feature projections from MRI volumes and aligns them with X-rays using anatomy-conditioned prototype banks, multiple-instance contrastive learning, and prototype centroid alignment. After pretraining, only the X-ray encoder is retained. We pretrain on 95,428 musculoskeletal X-rays and 43,924 MRI volumes and evaluate frozen representations on seven downstream tasks across four datasets. Trained from scratch, RADIANT achieves higher mean performance than X-ray-only self-supervised baselines on all seven tasks. With DINOv3 initialization, it achieves the highest mean performance on every task, significantly outperforming the best off-the-shelf foundation model on four. With fixed X-ray data, more MRI improves classification, regression, and segmentation performance. Ablations highlight anatomy conditioning and show that global pooling, removal of multiple-instance alignment, and slice-based MRI alternatives degrade performance. These results demonstrate that structurally complementary, unpaired 3D data can improve 2D representations by bridging the dimensional gap before alignment.
