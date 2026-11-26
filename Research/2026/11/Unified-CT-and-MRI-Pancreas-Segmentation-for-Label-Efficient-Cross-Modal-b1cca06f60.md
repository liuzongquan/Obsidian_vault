---
title: "Unified CT and MRI Pancreas Segmentation for Label-Efficient Cross-Modality Subregion Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.13043"
tags: ["胰腺分割", "跨模态", "域对抗"]
---

# Unified CT and MRI Pancreas Segmentation for Label-Efficient Cross-Modality Subregion Transfer

用域对抗训练统一CT与MRI胰腺分割，全局Dice达87.31%，并可少标注迁移到亚区分割。

[阅读原文](https://arxiv.org/abs/2609.13043)

## 内容

arXiv:2609.13043v2 Announce Type: replace-cross
Abstract: Robust medical image segmentation across imaging modalities is challenging because of large differences in appearance and intensity distributions. Models trained on a single modality often show substantial performance drops when applied to unseen domains. In this work, we develop a unified 3D pancreas segmentation framework that applies domain-adversarial learning to 4,604 heterogeneous CT and MRI scans to learn anatomical representations. A shared nnU-Net encoder-decoder is trained for whole-pancreas segmentation, with a latent domain discriminator encouraging CT-MRI feature alignment. The learned encoder is subsequently transferred to pancreatic head-body-tail segmentation using limited MRI-only subregion annotations. An average Dice score of 87.31% on the in-distribution test set and Dice scores ranging from 84.20% to 88.09% across external OOD datasets were achieved in whole pancreas segmentation. Dice scores of 80.53% on MRI and 83.05% on CT were achieved for downstream subregion segmentation, without using CT subregion annotations. These results demonstrate that a unified anatomical representation can support both cross-modality pancreas segmentation and label-efficient downstream transfer.
