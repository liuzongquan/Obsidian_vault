---
title: "Shaping Latent Mixture-of-Experts: From Expert Geometry to Layerwise Capacity Allocation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14644"
tags: ["LatentMoE", "专家形状", "层间容量分配"]
---

# Shaping Latent Mixture-of-Experts: From Expert Geometry to Layerwise Capacity Allocation

论文研究潜在混合专家的专家形状与层间容量分配，证明近方形专家最大化秩上界，ID引导分配优于层同质基线。

[阅读原文](https://arxiv.org/abs/2610.14644)

## 内容

arXiv:2610.14644v1 Announce Type: new
Abstract: Fine-grained mixture-of-experts (MoE) models commonly increase expert count by narrowing each expert, treating expert shape as a by-product of routing granularity. LatentMoE moves expert computation into a lower-dimensional space, exposing the input dimension and intermediate width of each expert as explicit design choices. We show that an expert's local Jacobian rank is jointly bounded by these two dimensions, and that balancing them maximizes the rank ceiling at fixed per-expert parameters. Controlled shape sweeps across model scales and routing granularities consistently favor near-square experts. We further use layerwise intrinsic dimension (ID) to guide capacity allocation across depth, co-varying the number and shape of experts while keeping per-layer parameter count, activated FLOPs, and communication volume constant. Compared with layer-homogeneous baselines, our ID-guided allocation achieves lower validation loss and stronger downstream performance. These results establish expert shape and layerwise allocation as practical design axes for MoEs.
