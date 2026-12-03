---
title: "Generalized Dirichlet Flow Matching. A Generative Model for Discrete Data Applied to Biology and Chemistry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03943"
tags: ["Dirichlet流匹配", "离散生成", "采样器"]
---

# Generalized Dirichlet Flow Matching. A Generative Model for Discrete Data Applied to Biology and Chemistry

证明Dirichlet流匹配精确条件流可化为Beta分位数映射，并提出含校正器的无训练采样器族。

[阅读原文](https://arxiv.org/abs/2612.03943)

## 内容

arXiv:2612.03943v1 Announce Type: new
Abstract: Dirichlet Flow Matching generates discrete data through integrating a vector field on the probability simplex. At finite step size, this incurs two approximations: an Euler discretization of the conditional flow and averaging conditional vector fields over the posterior. We show that neither is necessary. The exact conditional flow reduces to a Beta quantile map, which is faster to evaluate than the vector field and remains stable where the vector field collapses. Sampling an endpoint from the posterior and transporting toward it yields a sampler that preserves the per-position path marginals for any step size under the true posterior. This sampler belongs to a two-parameter design space of training-free samplers that also contains the deterministic transport map and the independent resampling. It also includes a corrector sampler on the simplex that contracts per-position errors. On DNA sequence design and molecular graph generation, a light corrector improves or matches DFM on all benchmarks, with large gains on molecular graphs.
