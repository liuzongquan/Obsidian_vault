---
title: "Reconstruction Alignment Improves Unified Multimodal Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.07295"
tags: ["RecA", "统一多模态模型", "重建对齐"]
---

# Reconstruction Alignment Improves Unified Multimodal Models

提出RecA用视觉理解编码器嵌入作密集提示做重建对齐，仅27 GPU小时将GenEval从0.73提升到0.90。

[阅读原文](https://arxiv.org/abs/2509.07295)

## 内容

arXiv:2509.07295v5 Announce Type: replace-cross
Abstract: We discover a simple but effective way for visual understanding to help visual generation in a unified model. Unified multimodal models (UMMs) unify visual understanding and generation within a single architecture. However, conventional training relies on image-text pairs (or sequences) whose captions are typically sparse and miss fine-grained visual details, even when they use hundreds of words to describe a simple image. We introduce Reconstruction Alignment (RecA), a resource-efficient post-training method that leverages visual understanding encoder embeddings as dense "text prompts," providing rich supervision without captions. Concretely, RecA conditions a UMM on its own visual understanding embeddings and optimizes it to reconstruct the input image with a self-supervised reconstruction loss, thereby using visual understanding to improve image generation. Despite its simplicity, RecA is broadly applicable: across autoregressive, masked-autoregressive, and diffusion-based UMMs, it consistently improves generation and editing fidelity. With only 27 GPU hours, post-training with RecA substantially improves image generation performance on GenEval (0.73 $\rightarrow$ 0.90) and DPGBench (80.93 $\rightarrow$ 88.15), while also boosting editing benchmarks (ImgEdit 3.38 $\rightarrow$ 3.75, GEdit 6.94 $\rightarrow$ 7.27). Notably, RecA surpasses much larger open-source models and applies broadly across diverse UMM architectures, establishing it as an efficient and general post-training alignment strategy for UMMs.
