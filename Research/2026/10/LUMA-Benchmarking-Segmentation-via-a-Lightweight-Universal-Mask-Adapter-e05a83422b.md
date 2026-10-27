---
title: "LUMA: Benchmarking Segmentation via a Lightweight Universal Mask Adapter"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.00687"
tags: ["LUMA", "图像分割", "骨干网络基准"]
---

# LUMA: Benchmarking Segmentation via a Lightweight Universal Mask Adapter

提出轻量通用掩码适配器LUMA，在统一设置下评测20种骨干并发现预训练目标主导分割质量。

[阅读原文](https://arxiv.org/abs/2607.00687)

## 内容

arXiv:2607.00687v2 Announce Type: replace
Abstract: Comparing transformer backbones for image segmentation is confounded: each is paired with a different decoder, recipe, and pretraining, so reported differences rarely reflect the backbone itself. We introduce the Lightweight Universal Mask Adapter (LUMA), a lightweight, backbone-agnostic mask-transformer head that treats any backbone as a black-box feature extractor, letting a set of queries read from its features through cheap cross-attention. LUMA matches the accuracy of EoMT, the state-of-the-art efficient ViT-segmenter, at cost parity, while attaching unchanged to hierarchical, convolutional, and mixture-of-experts backbones alike. Holding this head fixed, we benchmark 20 backbones, 11 pretraining schemes and a range of resolutions on ADE20K, COCO, and Cityscapes under one modern recipe. We find that ``efficient'' token mixers fail to deliver efficiency even at the high resolutions that motivate them, with plain ViT holding the throughput Pareto front at every resolution. Additionally, the pretraining objective, not the architecture, the lever the field has tuned hardest, governs segmentation quality.
Code: https://github.com/tobna/LUMA
