---
title: "Fixed-Point Smoothing for Group-Wise Quantization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05140"
tags: ["量化平滑", "定点迭代", "扩散Transformer"]
---

# Fixed-Point Smoothing for Group-Wise Quantization

将分组量化下的平滑尺度求解表述为定点问题并做免训练迭代联合优化，降低输出量化误差并提升生成质量。

[阅读原文](https://arxiv.org/abs/2612.05140)

## 内容

arXiv:2612.05140v1 Announce Type: new
Abstract: Smoothing enables low-bit quantization of diffusion transformers by scaling down each input activation channel while scaling up its corresponding weights. Existing methods determine the smoothing scale of each channel independently, using only that channel's statistics. Under group-wise quantization, however, multiple channels share a quantization scale, so rescaling one channel can change the quantization error of others in the same group. To account for this dependency, we formulate the minimization of the expected squared output quantization error as a fixed-point problem over the smoothing scales of all channels within each group. We then develop a training-free iterative algorithm that refines these scales jointly. The resulting scales consistently reduce output quantization error relative to existing heuristics across layers with different functions and at different block depths. This also translates to improved generation quality over existing methods across multiple model architectures and benchmarks for both image and video generation.
