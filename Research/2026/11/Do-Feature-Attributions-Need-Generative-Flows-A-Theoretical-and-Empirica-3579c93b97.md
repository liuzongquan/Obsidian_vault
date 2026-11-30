---
title: "Do Feature Attributions Need Generative Flows? A Theoretical and Empirical Reality Check"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36030"
tags: ["Integrated Gradients", "特征归因", "高斯基线"]
---

# Do Feature Attributions Need Generative Flows? A Theoretical and Empirical Reality Check

通过基线-路径分解与受控实验指出生成式弯曲路径并未改善IG归因，简单高斯基线匹配或更优。

[阅读原文](https://arxiv.org/abs/2611.36030)

## 内容

arXiv:2611.36030v1 Announce Type: cross
Abstract: Integrated Gradients (IG) rests on a principled axiomatic foundation, yet its standard black-baseline straight-line formulation suffers from baseline blindness and out-of-distribution artifacts. Recent work replaces simple IG with curved trajectories from diffusion and flow-matching models, reporting strong gains while altering multiple design factors at once. Through a baseline--path decomposition, a systematic analysis of recent methods, and controlled experiments, we debunk the claim that generative paths benefit IG. Our framework separates baseline selection from path geometry, showing that exact Euclidean quadratic optimal-transport flows collapse to straight lines and that recent generative explainers confound baseline shifts with curved trajectories. Across vision benchmarks, architectures, and generative backends, neither curved generative paths nor input-specific baseline pairings (couplings) consistently improve attribution quality; instead, a simple generator-free Gaussian baseline matches or outperforms heavy generative flows at zero generator cost, and averaging straight lines over independent Gaussian baselines (Expected Gaussian IG) achieves the strongest performance overall. Our results demonstrate that generative attribution pipelines must be ablated sequentially, separating baseline distribution, input-specific pairing, and trajectory curvature, against straight-line and random-baseline controls before attributing gains to learned manifolds or flows. Our code is available at https://github.com/yakamoz5/expected-gaussian-ig.
