---
title: "RScale: Routing-Aware Token-Adaptive Output Correction for Dynamic Expert Skipping in Mixture-of-Experts LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36514"
tags: ["MoE", "专家跳过", "路由校正"]
---

# RScale: Routing-Aware Token-Adaptive Output Correction for Dynamic Expert Skipping in Mixture-of-Experts LLMs

提出RScale，按token用路由器门控调制LDA缩放以校正动态专家跳过后的输出偏差，五个MoE模型九个基准上均优于LDA，Qwen3.6-35B-A3B提升3.73分。

[阅读原文](https://arxiv.org/abs/2611.36514)

## 内容

arXiv:2611.36514v1 Announce Type: new
Abstract: Dynamic expert skipping reduces the inference cost of Mixture-of-Experts (MoE) LLMs by executing only a token-dependent subset of the top-$k$ routed experts. Renormalizing the router weights over the surviving experts keeps the mixture convex, but it changes the statistics of the MoE output: the output energy changes by a factor that depends on how much routing mass each token loses. A recent remedy, layer-wise distribution alignment (LDA), matches the per-dimension mean and variance of the pruned output to those of the full top-$k$ output with a single affine map per layer. We show that this global map only corrects the average change, while the actual change varies from token to token. Building on this observation, we propose \ours{}, which modulates the LDA scale with a per-token scalar computed from the router gates, namely the log-ratio of the second moments of the renormalized and original gates. \ours{} is agnostic to the skipping rule and adds only $O(d)$ element-wise work per token. Across five MoE models, five skipping rules, and nine benchmarks covering math, knowledge, code and instruction following, \ours{} improves the average performance over LDA on every model, by up to 3.73 points on Qwen3.6-35B-A3B.
