---
title: "Qwen-Image-HD: Autoregressive Diffusion for High Definition Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32736"
tags: ["QwenImageHD", "4K生成", "自回归扩散"]
---

# Qwen-Image-HD: Autoregressive Diffusion for High Definition Image Generation

提出Qwen-Image-HD局部训练与分块自回归扩散，实现4K图像生成并降低训练推理成本。

[阅读原文](https://arxiv.org/abs/2611.32736)

## 内容

arXiv:2611.32736v1 Announce Type: new
Abstract: Fine-tuning a generator on a complete high-resolution canvas requires long image sequences and substantial computation, yet local regions can still exhibit unnatural repetitive stripes when training resources are limited. We introduce Qwen-Image-HD, which adapts Qwen-Image 2.0 to high-resolution synthesis through local training and blockwise autoregressive generation. Each prediction covers a target tile at 1K scale, conditioned on high-resolution upper and left neighbors and a compressed historical thumbnail. These conditions provide adjacent fine-scale structures and an overview of the scene generated so far. To integrate these complementary cues, we map both forms of history and the target to a shared canvas coordinate system to express their spatial relationships and scale differences. On Qwen-Image-Bench at 4K, Qwen-Image-HD achieves stronger overall evaluation performance than direct 4K generation with FLUX-3-Image-Klein. Compared with full-image 4K supervised fine-tuning of the same backbone, it achieves better generation quality with lower training compute and higher inference efficiency, while exhibiting fewer unnatural repetitive stripes in original-resolution comparisons. We further introduce a Wavefront-AutoRegressive inference schedule that generates tiles on the same anti-diagonal concurrently across GPUs to reduce single-image latency.
