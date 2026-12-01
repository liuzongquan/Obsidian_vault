---
title: "Sparsely-Supervised Data Assimilation via Physics-Informed Schr\\\"odinger Bridge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.22319"
tags: ["PICSB", "数据同化", "物理约束"]
---

# Sparsely-Supervised Data Assimilation via Physics-Informed Schr\"odinger Bridge

提出PICSB物理知情薛定谔桥，在稀疏高保真监督下快速重建PDE时空场。

[阅读原文](https://arxiv.org/abs/2603.22319)

## 内容

arXiv:2603.22319v2 Announce Type: replace-cross
Abstract: Data assimilation (DA) for systems governed by partial differential equations (PDE) aims to reconstruct full spatiotemporal fields from sparse high-fidelity (HF) observations while respecting physical constraints. While full-grid low-fidelity (LF) simulations provide informative priors in multi-fidelity settings, recovering an HF field consistent with both sparse observations and the governing PDE typically requires per-instance test-time optimization, which becomes a major bottleneck in time-critical applications. To alleviate this, amortized reconstruction using generative models has recently been proposed; however, such approaches rely on full-field HF supervision during training, which is often impractical in real-world settings. From a more realistic perspective, we propose the Physics-Informed Conditional Schr\"odinger Bridge (PICSB), which transports an informative LF prior toward an auxiliary-energy-defined, observation-conditioned HF endpoint law without any additional inference-time guidance. To enable learning without HF endpoints, PICSB employs an iterative surrogate-endpoint refresh scheme, and directly incorporates PDE residuals into the training objective while enforcing observations via hard conditioning throughout sampling. Experiments on fluid PDE benchmarks demonstrate that PICSB enables extremely fast spatiotemporal field reconstruction while achieving strong accuracy under sparse HF supervision.
