---
title: "Dynamic Video Generation: Shaping Video Generation Across Time and Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.21042"
tags: ["DVG", "视频生成加速", "时空分配"]
---

# Dynamic Video Generation: Shaping Video Generation Across Time and Space

提出DVG动态视频生成框架，联合时空分配计算，HunyuanVideo最高7倍加速且近无损。

[阅读原文](https://arxiv.org/abs/2605.21042)

## 内容

arXiv:2605.21042v2 Announce Type: replace
Abstract: Diffusion models have achieved impressive performance in video generation, but their iterative denoising process remains computationally expensive due to the large number of tokens processed at each timestep. Recently, progressive resolution sampling has emerged as a promising acceleration approach by reducing latent resolution in early stages. However, scaling this idea to video generation remains challenging, as the additional temporal dimension introduces diverse spatio-temporal demands across different videos, and compressing only a single dimension often leads to limited acceleration or degraded quality. Therefore, we propose DVG, a Dynamic Video Generation framework that jointly allocates computation across time and space, automatically selecting content-aware acceleration strategies without manual tuning or retraining. DVG achieves near-lossless acceleration across models and tasks, reaching up to 7 times speedup on HunyuanVideo and HunyuanVideo-1.5, and 18 times when combined with distillation, demonstrating its potential as a key component in today's large-scale efficient video generation systems. Our code is available at https://github.com/DarrenZheng303/DVG .
