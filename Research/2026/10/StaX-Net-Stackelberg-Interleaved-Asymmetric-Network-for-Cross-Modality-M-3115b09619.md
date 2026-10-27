---
title: "StaX-Net: Stackelberg Interleaved Asymmetric Network for Cross-Modality Medical Image Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34214"
tags: ["StaX-Net", "医学图像转换", "非对称优化"]
---

# StaX-Net: Stackelberg Interleaved Asymmetric Network for Cross-Modality Medical Image Translation

提出Stackelberg交错非对称网络与FAST层做跨模态医学图像转换，通过共享参数冻结提升解剖一致性。

[阅读原文](https://arxiv.org/abs/2610.34214)

## 内容

arXiv:2610.34214v1 Announce Type: new
Abstract: Cross-modality medical image translation is challenged by anatomically inconsistent synthesis that can compromise clinical diagnosis. We propose StaX-Net, a Stackelberg interleaved asymmetric network that incorporates a partially coupled encoder-discriminator structure, and a 2D feature aggregation and spatial transformation (FAST) layer that distills target-supervised priors under the learning using privileged information paradigm. The shared blocks between the generator and discriminator enhance architectural feature alignment. To stabilize the leader-follower training, a Stackelberg-inspired asymmetric optimization scheme employs explicit shared-parameter freezing and asymmetric learning rates. The FAST layer distills target-domain priors during training and applies a source-only transform at inference. This constrains the synthesis process through target-informed feature representations relative to standard generative architectures. The code is available on GitHub for public use.
