---
title: "Padding Picks a Corner: Understanding and Mitigating the Corner Sink in Hierarchical Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05489"
tags: ["Corner Sink", "HViT", "DPR"]
---

# Padding Picks a Corner: Understanding and Mitigating the Corner Sink in Hierarchical Vision Transformers

发现层级ViT填充下采样产生左上角高范数Corner Sink，提出DPR与IVR免训练干预。

[阅读原文](https://arxiv.org/abs/2612.05489)

## 内容

arXiv:2612.05489v1 Announce Type: new
Abstract: High-norm outliers and attention sinks in plain ViTs have been well studied and motivated register-based approaches. Hierarchical ViTs (HViTs) improve efficiency through progressive spatial reduction and convolutional operators, but how these architectural choices shape sink behavior remains less understood. In this paper, we uncover a distinct phenomenon, the Corner Sink: HViTs with padded downsampling consistently develop a high-norm token at the top-left corner across inputs and architectures. To understand this behavior, we conduct a controlled study of PVTv2 and trace its lifecycle from corner-feature formation to attention-sink selection. We find that asymmetric padding exposure induces padding-sensitive convolutional responses that progressively form and amplify a shared corner component. A learned query bias then selects this component as a persistent attention sink. We further show that corner-feature formation and sink selection are distinct but connected. Based on this insight, we introduce two complementary training-free interventions. Dual-Padding Register (DPR) separates the sink from spatial features, while Informative Value Readout (IVR) makes its readout image-dependent. DPR suppresses corner dominance across diverse HViTs and yields cleaner spatial representations. Combined with IVR, it improves frozen-backbone segmentation and depth estimation while largely preserving classification accuracy.
