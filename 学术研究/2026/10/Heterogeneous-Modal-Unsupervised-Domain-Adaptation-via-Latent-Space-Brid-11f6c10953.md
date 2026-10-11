---
title: "Heterogeneous-Modal Unsupervised Domain Adaptation via Latent Space Bridging"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 79
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.15971"
tags: ["HMUDA", "潜在空间桥接", "异质模态"]
---

# Heterogeneous-Modal Unsupervised Domain Adaptation via Latent Space Bridging

提出异质模态无监督域适应设定HMUDA及LSB框架，通过无标注桥域实现2D与3D跨模态知识迁移。

[阅读原文](https://arxiv.org/abs/2506.15971)

## 内容

arXiv:2506.15971v2 Announce Type: replace-cross
Abstract: Unsupervised domain adaptation (UDA) effectively bridges the domain gap between a labeled source domain and an unlabeled target domain, but assumes that the two domains share the same modality. Heterogeneous domain adaptation (HDA) instead handles different feature spaces across domains, yet requires labeled target samples or paired data linking the source and target domains. Neither applies when a labeled source domain and a fully unlabeled target domain each hold an entirely distinct modality (e.g., 2D images and 3D point clouds). To address this limitation, we introduce a new setting termed Heterogeneous-Modal Unsupervised Domain Adaptation (HMUDA), which transfers knowledge across modalities via an unlabeled bridge domain containing paired observations from both modalities, whose distribution may deviate from those of the source and target domains. To learn under the HMUDA setting, we propose Latent Space Bridging (LSB), a dual-branch framework where a feature consistency loss on paired bridge samples closes the modality gap and a class-centroid alignment loss reduces the source-target discrepancy. Extensive experiments on eight benchmark settings covering both 2D-to-3D and 3D-to-2D transfer demonstrate that LSB achieves state-of-the-art performance.
