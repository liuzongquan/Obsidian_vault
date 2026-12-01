---
title: "Towards Scalable Image Guidance: Multimodal AI for Real-Time Motion Estimation Combining X-Ray and Physiological Signals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38112"
tags: ["SPAR-Net", "多模态", "运动估计"]
---

# Towards Scalable Image Guidance: Multimodal AI for Real-Time Motion Estimation Combining X-Ray and Physiological Signals

融合X光图像与心电呼吸信号做实时运动估计，心脏、肺、肝分割HD95分别降低40%、10%、6%。

[阅读原文](https://arxiv.org/abs/2611.38112)

## 内容

arXiv:2611.38112v1 Announce Type: cross
Abstract: Real-time image-guided radiotherapy using specialized MRI-Linac systems has demonstrated approximately 50% reductions in treatment-related toxicity. However, high costs limit adoption, despite 70% of radiotherapy centers wanting real-time image guidance. We propose a scalable and resource-efficient solution integrating multimodal signals from standard X-ray-based radiotherapy and interventional imaging equipment, enabling real-time image guidance without specialized hardware. We developed the Spatial and Physiological Adaptive Relevance Network (SPAR-Net), which combines a pretrained RAD-DINO encoder for extracting anatomical features from X-ray images with a Mamba-based encoder for modeling temporal dependencies in physiological signals, including ECG and respiratory signals. To enable motion-aware fusion, we introduce a Masked Physiology-Guided Spatial Relevance Unit (MPSRU) and a Channel Relevance Unit (CRU). The MPSRU combines training-only random image feature masking with cross-attention to identify regions associated with physiological motion, while the CRU regulates physiological contributions across feature channels. Together, these units enable selective physiological guidance while preserving image-derived anatomical information under imaging distribution shifts. The framework is evaluated on cardiac, lung and liver tumor segmentation tasks involving complex motion patterns and imaging conditions. SPAR-Net demonstrated competitive performance across segmentation metrics, with the greatest improvements in HD95. Mean HD95 values were 8.7, 2.7 and 3.2 mm for the three sites, representing reductions of 40%, 10% and 6%, respectively, compared with the strongest competing methods. These results demonstrate that by leveraging routinely available imaging and physiological data, SPAR-Net offers a promising approach toward accessible, resource-efficient real-time image guidance.
