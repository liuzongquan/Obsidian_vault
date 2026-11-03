---
title: "Low-Dimensional Adaptation of Rectified Flow: A Diffusion and Stochastic Localization Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.15500"
tags: ["RF采样", "低维自适应", "内在维度"]
---

# Low-Dimensional Adaptation of Rectified Flow: A Diffusion and Stochastic Localization Perspective

证明端点自适应离散下Rectified Flow采样复杂度随数据内在维度k线性增长，并建立DDPM与随机局部化的等价联系。

[阅读原文](https://arxiv.org/abs/2601.15500)

## 内容

arXiv:2601.15500v4 Announce Type: replace-cross
Abstract: In recent years, Rectified flow (RF) has gained considerable popularity largely due to its generation efficiency and state-of-the-art performance. In this paper, we investigate how well RF automatically adapts to the intrinsic low dimensionality of the support of the target distribution to accelerate sampling. We show that, using a carefully designed \blue{end-point adapted} time-discretization scheme and with sufficiently accurate drift estimates, the RF sampler enjoys an iteration complexity of order $O(k/\varepsilon)$ (up to log factors), where $\varepsilon$ is the precision in total variation distance and $k$ is the intrinsic dimension of
the target distribution. In addition, we show that the denoising diffusion probabilistic model (DDPM) procedure is equivalent to a stochastic version of RF by establishing a novel connection between these processes and stochastic localization. Building on this connection, we further design a stochastic RF sampler that also adapts to the low-dimensionality of the target distribution under mild requirements on the accuracy of the drift estimates, and also with a specific time schedule. We illustrate the efficacy of newly designed time-discretization schedules with simulations on the synthetic data and text-to-image (T2I) data experiments.
