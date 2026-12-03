---
title: "MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03783"
tags: ["MELD", "多曝光融合", "大模型蒸馏"]
---

# MELD: Efficient Semantic-Aware Multi-Exposure Fusion via Large-Model Distillation

MELD用大模型教师决定外观、局部仿射保持结构，单张3090上1024长边图像实时超100FPS融合。

[阅读原文](https://arxiv.org/abs/2612.03783)

## 内容

arXiv:2612.03783v1 Announce Type: new
Abstract: Existing multi-exposure image fusion (MEF) datasets derive their references from prior algorithms and manual processing, so their quality is bounded by the candidate algorithms and their scale is hard to expand. Meanwhile, current methods struggle to balance fusion quality and runtime efficiency. Large image-generation models produce appealing exposure, tone, and color, but they may hallucinate details and are expensive to run. We propose MELD, which decouples the appearance and content of fused images. A large-model teacher makes the appearance decisions, while local affine rendering helps preserve source structures and details. Specifically, Large-Model Teacher Projection projects the teacher reference onto a joint-exposure grid space and re-renders it at native resolution, yielding pixel-aligned supervision without per-scene manual selection or refinement. Joint-Exposure Grid Fusion predicts the grids from a thumbnail with a Semantic-Aware Grid Predictor, queries them with the luminance of both exposures, and applies local affine transforms at native resolution to fuse exposures while adjusting color and tone. The teacher is used only to build supervision. Experiments on three benchmarks show that MELD inherits the natural appearance of the large model without hallucinated details and ranks first on most perceptual, aesthetic, and fusion metrics. MELD also runs in real time at over 100 FPS for images with a long side of 1024 pixels on a single RTX 3090 GPU, substantially faster than all compared methods.
