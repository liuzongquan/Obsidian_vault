---
title: "Accelerating Spatio-Temporal Attention for Video Diffusion on TPUs"
source: "Google Developers Blog"
category: "技术工程"
score: 82
published: ""
link: "https://developers.googleblog.com/accelerating-spatio-temporal-attention-for-video-diffusion-on-tpus/"
tags: ["Sparse VideoGen", "TPU", "1.69x加速"]
---

# Accelerating Spatio-Temporal Attention for Video Diffusion on TPUs

团队将Sparse VideoGen稀疏注意力与TPU Splash Attention内核对齐，为1440p视频生成带来最多1.69倍端到端加速。

[阅读原文](https://developers.googleblog.com/accelerating-spatio-temporal-attention-for-video-diffusion-on-tpus/)

## 内容

To address the quadratic latency bottleneck of self-attention in high-resolution video diffusion models, developers implemented Sparse VideoGen (SVG) to dynamically route attention heads to highly structured spatial or temporal sparse masks. Translating this algorithmic sparsity into physical hardware speedups on TPUs required optimizing the Splash Attention kernel by bypassing empty memory tiles, restricting exact coordinate masking strictly to boundary tiles, and permuting token memory layouts into temporal-major order for contiguous access. By aligning these sparse masks with actual hardware tile execution, the combined optimizations significantly reduced wasted matrix operations and achieved up to a 1.69x end-to-end inference speedup for 1440p video generation.
