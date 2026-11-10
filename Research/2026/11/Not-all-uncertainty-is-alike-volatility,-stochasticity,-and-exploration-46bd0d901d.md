---
title: "Not all uncertainty is alike: volatility, stochasticity, and exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.19215"
tags: ["波动性", "随机性", "Gittins指数"]
---

# Not all uncertainty is alike: volatility, stochasticity, and exploration

把Gittins指数扩展到高斯状态空间bandit，证明波动性促进、随机性抑制探索，并推导CAUSE闭式探索奖励。

[阅读原文](https://arxiv.org/abs/2605.19215)

## 内容

arXiv:2605.19215v2 Announce Type: replace
Abstract: Adaptive decision-making in biological and artificial intelligence requires balancing the exploitation of known outcomes with the exploration of uncertain alternatives. Although prior work suggests that uncertainty generally promotes exploration, it has typically treated distinct sources of environmental uncertainty as equivalent. We consider environments with latent reward states that drift over time (volatility) and are observed through noisy outcomes (stochasticity). Both of them increase posterior uncertainty, yet we show they drive optimal exploration in opposite directions: volatility enhances it, stochasticity suppresses it. We establish this asymmetry formally by extending the Gittins index framework to Gaussian state-space bandits with latent dynamics. We further derive Cause-Aware Uncertainty-Sensitive Exploration (CAUSE), a closed-form exploration bonus obtained via control-as-inference that inherits the same monotonicities. CAUSE matches or exceeds both standard exploration strategies and numerically computed index policies in environments with heterogeneous noise structure. Learning and exploration are governed by the same noise-inference asymmetry, and the framework predicts that pathological noise inference misallocates exploration in an axis-specific way, with implications for computational accounts of psychiatric conditions.
