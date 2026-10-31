---
title: "FreeTransformSR: Efficient Lightweight Image Super-Resolution via Free Low-Rank Learnable Transform"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.05912"
tags: ["FreeTransformSR", "图像超分", "低秩变换"]
---

# FreeTransformSR: Efficient Lightweight Image Super-Resolution via Free Low-Rank Learnable Transform

提出轻量超分网络FreeTransformSR，用通道低秩可学习变换，仅595K参数取得竞争性指标。

[阅读原文](https://arxiv.org/abs/2609.05912)

## 内容

arXiv:2609.05912v4 Announce Type: replace
Abstract: Single image super-resolution aims to reconstruct high-resolution images from low-resolution inputs. This paper proposes FreeTransformSR, a novel lightweight super-resolution network based on a channel-wise free low-rank learnable transform. The transform learns task-adaptive basis functions in a data-driven manner, enabling adaptive feature modulation with minimal parameter overhead. To further enhance high-frequency detail recovery, we introduce a local feature modulation branch that complements transform-domain processing with depthwise convolution. In addition, a soft complexity adaptive module dynamically fuses the outputs of local convolution and window self-attention branches through a lightweight gating network, adaptively adjusting the fusion ratio based on regional texture characteristics. An adaptive intensity modulation strategy is also incorporated to adjust transform-domain response strength at the sample level, enabling the network to dynamically adjust processing intensity according to input features. Extensive experiments on five benchmark datasets demonstrate that FreeTransformSR achieves competitive PSNR/SSIM performance with significantly fewer parameters and FLOPs. Specifically, FreeTransformSR achieves 32.41 dB on BSD100 x2 and 27.00 dB on Urban100 x4 with only 595K parameters, while delivering faster inference speed than competing methods, making it well-suited for deployment in resource-constrained scenarios. Source code is available at: https://github.com/HJiLi/FreeTransformSR.
