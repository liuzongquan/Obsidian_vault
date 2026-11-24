---
title: "SLGNet: Unifying Structural and Language Guidance for Multimodal Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.02249"
tags: ["SLGNet", "RGB-红外检测", "参数高效"]
---

# SLGNet: Unifying Structural and Language Guidance for Multimodal Object Detection

提出结构引导融合与语言调制模块，仅12.1M可训练参数在LLVIP达66.1 mAP。

[阅读原文](https://arxiv.org/abs/2601.02249)

## 内容

arXiv:2601.02249v2 Announce Type: replace
Abstract: RGB--infrared object detection combines complementary appearance and thermal cues to improve detection under challenging imaging conditions. However, adapting a pretrained backbone does not by itself ensure that useful geometry is preserved during fusion or that the resulting features are effectively used across scenes. Without explicit geometric guidance, weakened boundaries can make object regions harder to separate and compromise localization. Even when useful geometry is retained, changes in scene context may leave target responses weak or spatially incomplete, limiting the use of available evidence. We propose SLGNet, a parameter-efficient adaptation architecture that addresses both feature construction and use through structure-guided fusion and scene-conditioned recalibration. The Structure-Aware Adapter uses a complementary edge reference to weight multi-scale RGB--infrared fusion and injects the resulting features into a frozen vision transformer. Language-Guided Modulation converts structured scene descriptions from a pretrained vision-language model into channel-wise affine parameters that rescale and shift the final structure-enriched backbone features according to scene context. We evaluate SLGNet on LLVIP, FLIR, KAIST, and DroneVehicle. With 12.1M trainable parameters, SLGNet achieves 66.1 mAP on LLVIP and 45.1 mAP on FLIR, the highest mAP scores among the compared methods on both benchmarks. These results improve over the reported UniRGB-IR scores by 2.9 and 1.0 points, respectively. On FLIR, SLGNet also outperforms our full fine-tuning baseline by 1.5 mAP while using approximately 87\% fewer trainable parameters.
