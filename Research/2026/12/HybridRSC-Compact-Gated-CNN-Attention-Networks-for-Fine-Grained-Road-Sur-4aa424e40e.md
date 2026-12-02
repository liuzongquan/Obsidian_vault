---
title: "HybridRSC: Compact Gated CNN-Attention Networks for Fine-Grained Road Surface Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01231"
tags: ["HybridRSC", "路面分类", "门控CNN"]
---

# HybridRSC: Compact Gated CNN-Attention Networks for Fine-Grained Road Surface Classification

提出紧凑门控CNN-注意力网络HybridRSC做27类路面分类，HybridRSC-M达92.64%准确率并较RSPNet-L显著降低延迟。

[阅读原文](https://arxiv.org/abs/2612.01231)

## 内容

arXiv:2612.01231v1 Announce Type: new
Abstract: Camera-based road surface classification requires accurate fine-grained recognition of surface condition, material, and unevenness under tight onboard compute budgets. We present HybridRSC, a compact four-stage family (T, S, M, and L; 1.54-8.75 M parameters) for 27-class road-patch classification. HybridRSC pairs high-resolution convolutional stages with two-dimensional gated depthwise-convolutional mixing and low-resolution full-map self-attention to capture local texture and broader spatial context at compact model scales. Evaluated across 25 compact models from eight families on the 49,500-patch official RSCD test split under a unified three-view protocol, HybridRSC-M (3.906 M) achieves 92.64% accuracy and 90.42% Macro-F1, improving over released RSPNet-L by 0.59 and 0.69 percentage points while lowering shared-session FP32 eager GPU batch-1 latency by 66.1% and unified end-to-end median latency by 51.1% on an RTX 5090. HybridRSC-L (8.754 M) reaches 92.94% accuracy and 90.82% Macro-F1, demonstrating favorable accuracy-efficiency trade-offs across compact budgets. Project page: https://github.com/JinboLv/HybridRSC
