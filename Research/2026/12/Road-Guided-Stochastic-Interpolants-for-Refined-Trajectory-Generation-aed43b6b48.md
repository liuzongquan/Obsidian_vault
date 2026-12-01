---
title: "Road-Guided Stochastic Interpolants for Refined Trajectory Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39667"
tags: ["RoadSI", "轨迹生成", "路网引导"]
---

# Road-Guided Stochastic Interpolants for Refined Trajectory Generation

提出路网引导随机插值框架生成GPS轨迹，9.79M参数下生成速度快1.3-2.9倍。

[阅读原文](https://arxiv.org/abs/2611.39667)

## 内容

arXiv:2611.39667v1 Announce Type: new
Abstract: Trajectory generation provides a practical alternative when real-world GPS trajectories are difficult to access due to collection costs and privacy concerns. However, existing GPS trajectory generation models typically map Gaussian noise directly to trajectories, often producing low-quality samples or requiring large denoising models with extensive sampling steps. Moreover, road network information is commonly incorporated through post-processing or conditional embeddings, providing limited fine-grained geometric guidance. Existing methods also lack route-dependent temporal modeling, making it difficult to generate trajectories with both realistic spatial geometry and plausible temporal patterns. To address these limitations, we propose RoadSI, an efficient road-guided stochastic interpolant framework for GPS trajectory generation. RoadSI constructs a learned spatial reference distribution and bridges it to the real spatial distribution with a stochastic interpolant. It improves the reference-real coupling through trajectory re-matching, injects explicit road guidance via a road score, and recovers timestamps through route-conditioned temporal refinement. Experiments on three datasets demonstrate that RoadSI outperforms state-of-the-art baselines in spatial generation metrics and downstream utility, while closely reproducing real temporal distributions. With only 9.79M parameters, RoadSI achieves 1.3--2.9$\times$ faster generation than competing diffusion-based and flow-matching-based methods. Our code is available at https://github.com/chwang0721/RoadSI.
