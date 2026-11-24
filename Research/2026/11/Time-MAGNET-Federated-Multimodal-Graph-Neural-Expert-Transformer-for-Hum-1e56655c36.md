---
title: "Time-MAGNET: Federated Multimodal Graph Neural Expert Transformer for Human Activity Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.01701"
tags: ["Time-MAGNET", "联邦学习", "人体活动识别"]
---

# Time-MAGNET: Federated Multimodal Graph Neural Expert Transformer for Human Activity Recognition

提出Time-MAGNET多模态框架，用图注意力与MoE融合传感数据，并给出联邦聚合算法FedPAW。

[阅读原文](https://arxiv.org/abs/2508.01701)

## 内容

arXiv:2508.01701v2 Announce Type: replace-cross
Abstract: Human Activity Recognition plays a vital role in applications such as fitness tracking, smart homes, and healthcare monitoring. Single modality HAR systems rely on a single source of sensory information and can therefore be affected by sensor specific noise and signal degradation, which may limit their ability to distinguish between activities. To address these limitations, this work proposes Time-MAGNET, a novel multimodal learning framework that adaptively fuses heterogeneous sensing modalities to learn discriminative representations for HAR. It adaptively models interactions among heterogeneous modalities using graph attention and a Mixture-of-Experts architecture. To capture complex temporal dependencies, we employ a lightweight encoder-only T5 architecture customized for multimodal HAR and efficiently trained using Low-Rank Adaptation (LoRA).
In real world applications, multimodal HAR data are typically distributed across devices or users and cannot always be centrally collected due to privacy, data ownership, and communication constraints. However, the distributed nature of HAR introduces statistical and system heterogeneity across clients, which can challenge conventional federated aggregation methods. To address this issue, we propose Federated Proximal Adaptive Weighting (FedPAW), a novel federated aggregation algorithm for stable and effective model aggregation under heterogeneous client settings. Extensive experiments on the MEx dataset show that Time-MAGNET achieves accuracies of 0.9555 and 0.8997 in centralized and federated settings, respectively, outperforming the considered baseline methods. The results indicate that adaptive multimodal fusion and LoRA based temporal modeling improve centralized HAR performance, while FedPAW provides effective aggregation under heterogeneous federated clients.
