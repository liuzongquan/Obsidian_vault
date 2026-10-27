---
title: "FMC-DETR: Frequency-Decoupled Multi-Domain Coordination for Aerial-View Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.23056"
tags: ["FMC-DETR", "小目标检测", "小波变换"]
---

# FMC-DETR: Frequency-Decoupled Multi-Domain Coordination for Aerial-View Object Detection

用级联小波变换骨干与多域特征协调模块提升航拍小目标检测性能。

[阅读原文](https://arxiv.org/abs/2509.23056)

## 内容

arXiv:2509.23056v3 Announce Type: replace
Abstract: Remote sensing object detection is a critical technology for real-world applications such as natural resource monitoring, traffic management, and UAV-based rescue. Detecting tiny objects in high-resolution aerial imagery remains challenging due to weak visual cues and insufficient global context modeling in complex scenes. Existing methods often suffer from delayed contextual interaction and limited nonlinear reasoning, which restrict their ability to effectively refine shallow representations and ultimately lead to suboptimal performance. To address these challenges, we propose FMC-DETR, a frequency-decoupled fusion framework for aerial-view object detection. First, we propose the Wavelet Kolmogorov-Arnold Transformer (WeKat) backbone, which employs cascaded wavelet transforms to enhance global low-frequency structure perception in shallow features while preserving fine-grained details, and further leverages Kolmogorov-Arnold networks for adaptive nonlinear modeling of multi-scale dependencies. Second, we introduce the Multi-Domain Feature Coordination (MDFC) module, which refines cross-scale fused representations through partial-channel spatial, spectral, and structural coordination, thereby strengthening small-object-related feature responses in cluttered scenes. Finally, we design the Compact Partial Fusion (CPF) module, which performs compact multi-branch aggregation with progressive partial refinement to improve feature diversity and multi-scale interaction while preserving stable information flow and reducing redundant perturbation. Extensive experiments across multiple remote sensing benchmarks demonstrate that FMC-DETR achieves state-of-the-art performance and significantly outperforming the baseline detector. Code is available at https://github.com/bloomingvision/FMC-DETR.
