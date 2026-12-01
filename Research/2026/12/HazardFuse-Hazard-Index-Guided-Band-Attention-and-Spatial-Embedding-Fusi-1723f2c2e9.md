---
title: "HazardFuse: Hazard-Index-Guided Band Attention and Spatial Embedding Fusion Network for Leached-Metal-Associated Hazard Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39368"
tags: ["HazardFuse", "危害制图", "遥感"]
---

# HazardFuse: Hazard-Index-Guided Band Attention and Spatial Embedding Fusion Network for Leached-Metal-Associated Hazard Mapping

提出HazardFuse波段注意力与空间嵌入融合网络，用Sentinel-2和监测井数据绘制浸出金属危害图，测试准确率达0.973。

[阅读原文](https://arxiv.org/abs/2611.39368)

## 内容

arXiv:2611.39368v1 Announce Type: new
Abstract: Coal combustion residual (CCR) landfills and impoundments can leach toxic metals into groundwater, but monitoring wells provide information only at discrete locations. This study introduces HazardFuse, a hazard-index-guided band attention and spatial embedding fusion network for mapping leached-metal-associated hazards. A composite Hazard Index (HI) derived from 19 monitoring wells was interpolated using ordinary kriging and classified into lower- and higher-HI categories for supervision. Predictors comprised 63 channels of Sentinel-2 reflectance, vegetation indices, biophysical parameters, spatiotemporal metrics, and environmental variables. HazardFuse applies band attention to pixel-level features, encodes 21 x 21-pixel neighborhoods, and combines both representations through a learned fusion gate. At the former Glen Lyn Power Station, Virginia, USA, the model was compared with ten machine learning and deep learning benchmarks using buffered spatial block validation. Across three runs, HazardFuse achieved a mean test accuracy of 0.973 +/- 0.002 and Cohen's kappa of 0.929 +/- 0.005. Precision, recall, and F1-score were 0.951, 0.943, and 0.947 for the lower-HI class and 0.980, 0.983, and 0.982 for the higher-HI class. HazardFuse ranked first in all runs, reducing classification errors by 22-39% relative to the strongest benchmark in each run. Ablation experiments identified neighborhood context and band attention as major contributors, while soil, Sentinel-2, vegetation indices, and temporal change features were the most informative predictor groups. The framework supports spatial hazard screening and targeted groundwater sampling near CCR facilities, although predictions represent interpolated groundwater hazard patterns rather than direct measurements of dissolved metals.
