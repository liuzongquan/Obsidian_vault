---
title: "Equilibrium Forcing: Adaptive Video Generation Without Noise Conditioning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.14706"
tags: ["Equilibrium", "视频生成", "无噪声条件"]
---

# Equilibrium Forcing: Adaptive Video Generation Without Noise Conditioning

论文提出Equilibrium Forcing，去除噪声水平条件并解耦去噪学习与采样，通过闭环推理提升自回归视频生成质量与一致性。

[阅读原文](https://arxiv.org/abs/2608.14706)

## 内容

arXiv:2608.14706v2 Announce Type: replace
Abstract: Standard autoregressive video generation algorithms based on Diffusion and Flow Matching rely on rigid training objectives and static sampling schedules, limiting inference procedures from adapting to the data. We introduce Equilibrium Forcing (EqF), a simplified framework for video denoising generative models without noise level conditioning. EqF pioneers modular training- and inference-time designs for noise-unconditional generation that decouple learning the denoising field from sampling. This flexibility allows for inference-time algorithms that operate in a closed loop by adapting to feedback from the sample, improving video quality and consistency on challenging autoregressive video generation benchmarks. Extensive analysis elucidates exactly how removing the noise level conditioning enables EqF's data-dependent inference properties to surpass the performance of standard noise level-conditional denoising video methods.
