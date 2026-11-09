---
title: "Probability-Conserving Flow Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20079"
tags: ["AdaMaG", "概率守恒", "扩散引导"]
---

# Probability-Conserving Flow Guidance

提出AdaMaG，基于连续性方程修正CFG偏差项与分数平行项，提升图像生成真实感并减少伪影。

[阅读原文](https://arxiv.org/abs/2605.20079)

## 内容

arXiv:2605.20079v2 Announce Type: replace-cross
Abstract: Diffusion and flow-based generative models dominate visual synthesis, with guidance aligning samples to user input and improving perceptual quality. However, Classifier-Free Guidance (CFG) and extrapolation-based methods are heuristic linear combinations of velocities/scores that ignore the generative manifold geometry, breaking probability conservation and driving samples off the learned manifold under strong guidance. We analyse guidance through the continuity equation and show its effect decomposes into a divergence term and a score-parallel term defined invariantly across parameterizations. We prove the divergence term blows up structurally as sampling approaches the data manifold, motivating a time-dependent schedule alongside score-parallel attenuation. The resulting plug-and-play rule, Adaptive Manifold Guidance (AdaMaG), targets both terms at no additional inference cost. Finally, we show that several existing saturation and manifold preserving heuristics can be read as acting on one of these two terms. On image generation benchmarks, AdaMaG improves realism, reduces visible artefacts, and induces controlled desaturation under strong guidance.
