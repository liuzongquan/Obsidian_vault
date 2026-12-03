---
title: "Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03240"
tags: ["KV缓存", "视频生成", "掩码策略"]
---

# Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation

提出Policy Forcing学习KV缓存掩码策略，提升自回归视频生成长时一致性。

[阅读原文](https://arxiv.org/abs/2612.03240)

## 内容

arXiv:2612.03240v1 Announce Type: cross
Abstract: Existing forcing strategies mitigate drift in autoregressive video diffusion models by retaining selected historical key-value (KV) cache entries. However, such rule-based retention can restrict dynamic scene evolution, introduce visual artifacts, and propagate errors under prompt changes. These limitations arise from failing to distinguish useful from conflicting history and account for its varying utility across denoising steps and prompt changes. To address these limitations, here we present a framework, Policy Forcing, which learns a lightweight policy that selectively masks cached frames from a frozen generator's attention at each denoising step. Since each cache entry's utility depends on which others remain, a single video-level reward provides insufficient supervision for individual masking decisions. We thus formulate cache masking as a Markov decision process (MDP) that sequentially drops cached frames using counterfactual comparisons under shared conditions. We show that our policy improves temporal consistency and visual quality in minute-long videos, transfers to other generators without retraining, and composes with a separate task-specific policy for multi-prompt generation.
