---
title: "DEAL: Dense Multi-Modal Alignment of Frozen Unimodal Encoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03913"
tags: ["DEAL", "跨模态对齐", "DINOv3"]
---

# DEAL: Dense Multi-Modal Alignment of Frozen Unimodal Encoders

DEAL在冻结编码器间做稠密跨模态对齐，八个基准平均mIoU由49.5升至54.6并保留邻域纯度。

[阅读原文](https://arxiv.org/abs/2612.03913)

## 内容

arXiv:2612.03913v1 Announce Type: new
Abstract: Self-supervised learning on spatial modalities, such as images and 3D point clouds, produces token features that capture rich spatial structure. However, existing cross-modal alignment methods typically operate on whole inputs, discarding fine-grained spatial information. We propose DEAL, a framework for dense cross-modal alignment that preserves spatial structure while keeping pretrained encoders frozen. DEAL maps tokens from both encoders into a shared space and models their interactions with a transformer, explicitly accounting for the absence of semantic overlap. Trained with dense soft-segmentation supervision, it predicts the degree of overlap between each spatial token and the content described by the other modality. We evaluate DEAL across image, text, and 3D encoders on segmentation, 3D localization, and dense feature quality. Across eight benchmarks, DEAL improves average mIoU from 49.5 to 54.6 over the strongest prior method, while retaining DINOv3's neighborhood purity. Thus, DEAL allows for dense cross-modal alignment and improves localization while preserving spatial structure. Our project page is available at https://ipsitmantri.github.io/deal/
