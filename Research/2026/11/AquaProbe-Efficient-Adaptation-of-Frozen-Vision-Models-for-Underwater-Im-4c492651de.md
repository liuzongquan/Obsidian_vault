---
title: "AquaProbe: Efficient Adaptation of Frozen Vision Models for Underwater Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40900"
tags: ["AquaProbe", "水下视觉", "LoRA分配"]
---

# AquaProbe: Efficient Adaptation of Frozen Vision Models for Underwater Images

提出按测量的域差距剖面分配LoRA秩以适应水下图像，同等参数下比均匀分配提升1.9 mIoU。

[阅读原文](https://arxiv.org/abs/2610.40900)

## 内容

arXiv:2610.40900v1 Announce Type: new
Abstract: Reliable visual perception is essential for safe autonomous underwater exploration. Yet vision models pretrained on terrestrial images become less reliable underwater, where turbidity, backscatter, and wavelength-dependent attenuation alter scene appearance. Existing adaptation methods either spread adapters equally across the encoder depth or select layers using the divergence between two fixed domains. In this paper, we introduce AquaProbe for measuring how the location of the domain gap changes with water type and imaging range. AquaProbe separates newly introduced divergence from that accumulated through a frozen vision encoder using paired clean and physically rendered images and allocates a fixed LoRA budget according to the measured profile. The segmentation mean Intersection-over-Union (mIoU) for the proportional LoRA rank allocation, based on the measured profile, is 70.1; this is a better result than uniform LoRA rank allocation by 1.9 mIoU points while having the same parameter budget of 0.59 million adapter parameters. The three-way router, conditioned on estimated condition clusters, achieves 70.6 mIoU on the standard SUIM split and 63.4 AUDRC under held-out degradation.
