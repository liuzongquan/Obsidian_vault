---
title: "ParaLin++: Accelerating Parallel Diffusion Integrator via Intrinsic Partially Linear Structure"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30704"
tags: ["ParaLin++", "扩散采样", "并行加速"]
---

# ParaLin++: Accelerating Parallel Diffusion Integrator via Intrinsic Partially Linear Structure

提出保持全步离散化的并行采样器，在SD-v2等模型上获2.6至4.8倍加速。

[阅读原文](https://arxiv.org/abs/2610.30704)

## 内容

arXiv:2610.30704v1 Announce Type: new
Abstract: Training-free few-step samplers are often described as nearly quality-lossless under conventional FID/CLIP-style evaluation. It remains unclear whether that conclusion transfers to more realistic and complex generation-quality benchmarks. We first systematize the quality metrics used to evaluate training-free sampling acceleration for diffusion and flow-matching models.
We find that representative training-free step-shortening methods often remain nearly lossless under FID/CLIP-class metrics, yet can suffer substantial quality degradation when evaluated with semantic-composition, dense-instruction, and long-text-rendering benchmarks such as GenEval, DPG-Bench, and LongTextBench. Parallel sampling is a notable exception: by retaining the full-step discretization and removing only the solver's temporal dependency, it can preserve near-lossless quality while accelerating sampling. Building on this observation, we propose \textit{ParaLin++}, a step-parity parallel sampler that preserves the full-step discretization while accelerating the solver iterations. Experiments across Stable Diffusion-v2, LSUN Church, FLUX.1-dev, and Ming-Flash-Omni 2.0 show that ParaLin++ preserves the full-step Euler quality profile at $2.6\times$--$4.8\times$, $1.68\times$ on FLUX, and $1.21\times$ on Ming. Project page: https://paralinplus.github.io/.
