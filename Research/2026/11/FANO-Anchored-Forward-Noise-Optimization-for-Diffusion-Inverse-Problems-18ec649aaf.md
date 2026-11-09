---
title: "FANO: Anchored Forward-Noise Optimization for Diffusion Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08923"
tags: ["FANO", "扩散逆问题", "前向噪声"]
---

# FANO: Anchored Forward-Noise Optimization for Diffusion Inverse Problems

FANO在退火层固定上一估计为锚、只优化已知分布的前向噪声，缓解径向漂移改善非线性逆问题。

[阅读原文](https://arxiv.org/abs/2611.08923)

## 内容

arXiv:2611.08923v1 Announce Type: new
Abstract: Pre-trained diffusion models have become a widely adopted zero-shot prior for image inverse problems, among which annealed decoupling methods achieve leading reconstruction performance on nonlinear tasks. We find, however, that annealed methods that directly optimize the denoiser input $x\_t$ exhibit radial drift in later layers: within-layer optimization drives the noise-component norm of $x\_t$ away from its typical value, pushing the denoiser out of its high-performance regime and degrading reconstruction quality. To address this, we propose FANO (Anchored Forward-Noise Optimization). At each annealing layer, FANO fixes the previous denoiser estimate as an anchor and optimizes only the forward noise $e$, whose distribution is known, instead of $x\_t$, thereby preserving the forward-diffusion structure of the denoiser input. The standard Gaussian prior on $e$ concentrates its norm near the typical value, and deviations degrade denoiser performance. We accordingly decompose $e$ in polar coordinates into a direction and a radial magnitude, and apply a soft potential to regulate the radius, keeping $x\_t$ in the high-density region of the forward distribution. On multiple linear and nonlinear inverse problems, FANO matches the strongest current baselines on linear tasks and achieves consistent improvements on nonlinear tasks.
