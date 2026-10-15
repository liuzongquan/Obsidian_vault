---
title: "Learning Dynamic Evidence Routes for Vision Transformer Probing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.00915"
tags: ["SSMProbe", "ViT探针", "Sinkhorn路由"]
---

# Learning Dynamic Evidence Routes for Vision Transformer Probing

论文提出SSMProbe，用Sinkhorn patch路由与对角S4解码器探测冻结ViT，在MAE/ImageNet上比固定扫描提升5.55个百分点。

[阅读原文](https://arxiv.org/abs/2605.00915)

## 内容

arXiv:2605.00915v3 Announce Type: replace
Abstract: Probing frozen vision transformers typically uses permutation-invariant aggregation (GAP or $\texttt{[CLS]}$), treating patch tokens as an unstructured set. Content-dependent probes such as self-attention are useful accuracy controls, but they do not expose a fixed token schedule or fixed position weights for auditing. We introduce SSMProbe, a probe of frozen vision transformers that learns a Sinkhorn patch route and reads it with a diagonal S4 decoder. The decoder's causal linear time-invariant (LTI) recurrence yields fixed position coefficients, exposing how patch arrangement interacts with sequential weighting. Held-out spatial predictability measures route organization beyond a location-bias null. On CUB and Cars, MAE, BEiT, DINOv2, and supervised ViT yield spatially organized routes with distinct readout profiles: DINOv2 is $\texttt{[CLS]}$-dominant, while MAE benefits from learned routing over fixed scans. On MAE/ImageNet, Sinkhorn reaches 70.33% accuracy, 5.55 percentage points above the strongest fixed scan.
