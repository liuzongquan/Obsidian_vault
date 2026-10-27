---
title: "Content-Aware Adaptive Token Pruning for Video-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.03112"
tags: ["视频语言模型", "自适应Token剪枝", "推理加速"]
---

# Content-Aware Adaptive Token Pruning for Video-Language Models

提出内容自适应视频token剪枝，10%保留率下字幕准确率提升7%且计算量降低95%。

[阅读原文](https://arxiv.org/abs/2608.03112)

## 内容

arXiv:2608.03112v2 Announce Type: replace
Abstract: Vision-language models excel at image and video understanding but suffer from high inference latency due to the need to process thousands of tokens per image, limiting their deployment on resource-constrained edge devices and in real-time surveillance applications. This challenge is further amplified in video processing, where multiple frames must be analyzed simultaneously. Existing token reduction techniques generally rely on a fixed, uniform pruning ratio applied across all inputs, which is suboptimal because the degree of redundancy can vary significantly between different videos, necessitating content-dependent pruning levels to preserve critical information. To address these limitations, we propose an adaptive token pruning strategy specifically designed for video processing. Crucially, the pruning ratio is determined adaptively based on the content of each video. This is achieved by analyzing the correlation structure of token embeddings to quantify redundancy, enabling dynamic token allocation that retains more tokens for dynamic scenes while aggressively pruning repetitive or static content. Importantly, our method is entirely post-hoc and requires no additional training or fine-tuning, while achieving strong empirical gains; notably, it improves accuracy by +7\% on a video captioning benchmark at 10\% token retention, while reducing computation TFLOPs by 95\%.
