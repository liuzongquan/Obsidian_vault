---
title: "Lightweight No-Reference Video Quality Assessment for Consumer Devices With Dual Heterogeneously Pre-Trained CNNs and Trainable-Range Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03138"
tags: ["NR-VQA", "双CNN", "移动端"]
---

# Lightweight No-Reference Video Quality Assessment for Consumer Devices With Dual Heterogeneously Pre-Trained CNNs and Trainable-Range Control

提出双异构预训练CNN与可训练范围控制的轻量无参考视频质量评估，在多个数据集提升SROCC且推理成本低。

[阅读原文](https://arxiv.org/abs/2612.03138)

## 内容

arXiv:2612.03138v1 Announce Type: cross
Abstract: Estimating perceived video quality on the device lets smartphones and streaming devices manage the quality of experience (QoE) without uploading user video. Such no-reference video quality assessment (NR-VQA) must be accurate on in-the-wild content and still fit a consumer-device budget. Convolutional neural networks (CNNs) suit this budget, as they are generally lighter than vision transformers and benefit from active research on mobile architectures, but lightweight CNN-based NR-VQA models keep an ImageNet-pre-trained CNN frozen because rated video databases contain at most about a thousand videos, so their features describe content rather than distortion. We improve such models at the feature extraction stage alone and leave the temporal module unchanged. Two CNNs can be pre-trained on any two databases, in this paper ImageNet-1k for classification and KonIQ-10k for image quality regression, to extract complementary features, and a trainable-range control fine-tunes only the last layers of each CNN on video frames, separately from the temporal module, and adopts them only when they improve the validation performance. The adaptation thus adds no inference cost and falls back to the frozen CNNs when it does not help. On KoNViD-1k, CVD2014, LIVE-Qualcomm, and LIVE-VQC, the model raises the Spearman correlation of the VSFA baseline from 0.772, 0.860, 0.777, and 0.708 to 0.840, 0.881, 0.805, and 0.751, respectively. Built on MobileNetV3, the dual design raises the SROCC on KoNViD-1k from 0.781 to 0.818 while requiring 4.4 GMACs per 960 x 540 frame, about one-tenth of a single ResNet-50.
