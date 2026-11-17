---
title: "The Granularity Axis: A Micro-to-Macro Latent Direction for Social Roles in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06196"
tags: ["粒度轴", "社会角色", "表征几何"]
---

# The Granularity Axis: A Micro-to-Macro Latent Direction for Social Roles in Language Models

发现角色隐含状态中宏观-微观粒度方向与主成分对齐，且可通过激活引导因果操控。

[阅读原文](https://arxiv.org/abs/2605.06196)

## 内容

arXiv:2605.06196v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are prompted to adopt social roles from individuals to institutions, but whether their representations encode this difference in social granularity remains unclear. We discover a contrast-based Granularity Axis, the difference between mean macro- and micro-role hidden states, that aligns with the dominant geometry of role space: in Qwen3-8B, its cosine with PC1 is $0.972$, and PC1 explains $52.6\%$ of the variance. Across 75 roles at five levels, with 90,000 role-conditioned and 1,200 default responses per model, projections increase monotonically and remain stable across layers, prompts, and response-quality filters. The structure transfers to Llama-3.1-8B-Instruct and scales to Qwen3-32B and Llama-3.1-70B-Instruct, whose PC1 shares are $45.99\%$ and $31.23\%$. Independent five-rater validation ($\alpha=0.961$) preserves the ordering; identical continuations and affect/formality controls confirm scale-related variation beyond generated wording. The axis is also behaviorally causal: positive steering moves Llama from $2.00$ to $3.17$ on a five-point macro scale for prompts admitting local responses. Steering strength and stability depend on the model's default operating regime. Together, these findings establish social granularity as a representational primitive: a continuous, ordered, causally manipulable direction organizing role-conditioned generation across model families.
