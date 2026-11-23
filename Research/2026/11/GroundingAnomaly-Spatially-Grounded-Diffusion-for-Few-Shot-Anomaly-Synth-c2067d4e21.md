---
title: "GroundingAnomaly: Spatially-Grounded Diffusion for Few-Shot Anomaly Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.08301"
tags: ["异常合成", "少样本", "扩散模型"]
---

# GroundingAnomaly: Spatially-Grounded Diffusion for Few-Shot Anomaly Synthesis

提出少样本异常图像生成框架GroundingAnomaly，用逐像素语义图空间条件与门控自注意力注入，在MVTec AD与VisA上达SOTA。

[阅读原文](https://arxiv.org/abs/2604.08301)

## 内容

arXiv:2604.08301v2 Announce Type: replace
Abstract: The performance of visual anomaly inspection in industrial quality control is often constrained by the scarcity of real anomalous samples. Consequently, anomaly synthesis techniques have been developed to enlarge training sets and enhance downstream inspection. However, existing methods either suffer from poor integration caused by inpainting or fail to provide accurate masks. To address these limitations, we propose GroundingAnomaly, a novel few-shot anomaly image generation framework. Our framework introduces a Spatial Conditioning Module that leverages per-pixel semantic maps to enable precise spatial control over the synthesized anomalies. Furthermore, a Gated Self-Attention Module is designed to inject conditioning tokens into a frozen U-Net via gated attention layers. This carefully preserves pretrained priors while ensuring stable few-shot adaptation. Extensive evaluations on the MVTec AD and VisA datasets demonstrate that GroundingAnomaly generates high-quality anomalies and achieves state-of-the-art performance across multiple downstream tasks, including anomaly detection, segmentation, and instance-level detection.
