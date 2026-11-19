---
title: "FedS2R: One-Shot Federated Domain Generalization for Synthetic-to-Real Semantic Segmentation in Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.19881"
tags: ["FedS2R", "联邦域泛化", "语义分割"]
---

# FedS2R: One-Shot Federated Domain Generalization for Synthetic-to-Real Semantic Segmentation in Autonomous Driving

提出FedS2R一次性联邦域泛化框架，用不一致驱动增强与多客户端蒸馏做合成到真实驾驶分割，仅落后全数据2 mIoU。

[阅读原文](https://arxiv.org/abs/2507.19881)

## 内容

arXiv:2507.19881v4 Announce Type: replace-cross
Abstract: Federated domain generalization has shown promising progress in image classification by enabling collaborative training across multiple clients without sharing raw data. However, its potential in the semantic segmentation of autonomous driving remains underexplored. In this paper, we propose FedS2R, the first one-shot federated domain generalization framework for synthetic-to-real semantic segmentation in autonomous driving. FedS2R comprises two components: an inconsistency-driven data augmentation strategy that generates images for unstable classes, and a multi-client knowledge distillation scheme with feature fusion that distills a global model from multiple client models. Experiments on five real-world datasets, Cityscapes, BDD100K, Mapillary, IDD, and ACDC, show that the global model significantly outperforms individual client models and is only 2 mIoU points behind the model trained with simultaneous access to all client data. These results demonstrate the effectiveness of FedS2R in synthetic-to-real semantic segmentation for autonomous driving under federated learning
