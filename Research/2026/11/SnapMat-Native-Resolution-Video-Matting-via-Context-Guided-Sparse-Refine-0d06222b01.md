---
title: "SnapMat: Native-Resolution Video Matting via Context-Guided Sparse Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37667"
tags: ["SnapMat", "视频抠像", "稀疏细化"]
---

# SnapMat: Native-Resolution Video Matting via Context-Guided Sparse Refinement

提出SnapMat原生分辨率视频抠像框架，用上下文引导稀疏细化实现高分辨率实时推理。

[阅读原文](https://arxiv.org/abs/2611.37667)

## 内容

arXiv:2611.37667v1 Announce Type: new
Abstract: High-resolution video matting requires fine-detail recovery and temporal consistency, yet faces high computational costs and limited supervision. We propose Sparse Native-resolution Alpha Prediction, a sparse refinement framework that separates target propagation from detail recovery. Given a first-frame target mask, we adapt SAM2 with continuous alpha supervision for temporal propagation and coarse alpha prediction on the backbone grid. Dense Image-Context Encoding extracts low-resolution target and temporal context, which Sparse High-resolution Alpha Residual Prediction fuses with native-resolution RGB to predict alpha residuals in selected regions through two-dimensional sparse computation. Real-scene references guide coherent foreground-background generation, while generated RGBA layers provide foreground color and alpha. Compositing, review, and targeted correction yield the Reference-guided Alpha Layer Matting dataset, with 10,054 image samples and 1,007 four-frame clips. Our method achieves leading results across multiple evaluation settings on YouTubeMatte, VideoMatte240K, and HHM2K, with 4K inference at 21.76 FPS and 2.11 GB of peak allocated GPU memory on an NVIDIA RTX 5090. Ablations and equal-source-frame comparisons validate the refinement design and the training value of generated images and four-frame clips.
