---
title: "Calibrating Attention-Based Token Pruning for Efficient Multi-Image Synthesis in UMMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39467"
tags: ["CATP", "Token剪枝", "多图合成"]
---

# Calibrating Attention-Based Token Pruning for Efficient Multi-Image Synthesis in UMMs

提出CATP免训练token剪枝，校准注意力压缩以加速多图合成。

[阅读原文](https://arxiv.org/abs/2610.39467)

## 内容

arXiv:2610.39467v1 Announce Type: new
Abstract: Unified Multimodal Models (UMMs) enable powerful multi-image synthesis but incur substantial computation from long visual contexts. While token pruning offers a direct route to accelerating inference, existing methods are primarily adapted from understanding tasks, suffering from insufficient reference image exploration, confused conditional guidance, and pooling-induced ambiguity that degrades generation quality. To address these issues, we propose CATP, the first training-free context-compression method tailored to UMM generation, which \textbf{C}alibrates the discrepancies of general \textbf{A}ttention-based \textbf{T}oken \textbf{P}runing for better quality-efficiency trade-off. Concretely, building on independent layer-wise pruning during denoising, we introduce Guidance-Consistent Pruning (GCP) to synchronize pruning decisions across conditioning branches, and a Taylor-Calibrated Attention Metric (TCAM) that derives a theoretically grounded second-order correction for pooling-induced bias. In addition, a Fast Scoring Operator (FSO) fuses the calibration into tiled online Softmax to reduce pruning cost. Extensive experiments across representative UMMs and benchmarks demonstrate that CATP consistently outperforms state-of-the-art token-reduction methods, achieving up to 2.09$\times$ attention-core speedup.
