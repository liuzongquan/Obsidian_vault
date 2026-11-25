---
title: "Directly Maximizing On-policy Expected Accepted Length for Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31256"
tags: ["FreDraft", "投机解码", "接受长度"]
---

# Directly Maximizing On-policy Expected Accepted Length for Speculative Decoding

提出FreDraft在线策略训练方法，直接最大化草稿模型期望接受长度并做前缀感知信用分配，多个基准上提升接受长度与解码加速比。

[阅读原文](https://arxiv.org/abs/2611.31256)

## 内容

arXiv:2611.31256v1 Announce Type: cross
Abstract: Speculative decoding accelerates large language model inference by using a lightweight draft model to propose tokens for verification by a target model. Draft training commonly optimizes token-level distribution alignment, but this does not directly optimize the length of the accepted prefix: once a draft token is rejected, all subsequent draft tokens are discarded. We propose FreDraft, an on-policy training method that directly maximizes the expected accepted length of drafts sampled from the current draft model. This objective accounts for first-rejection truncation and induces prefix-aware credit assignment, weighting each token by its contribution to the acceptance of the current and subsequent tokens. To optimize the objective efficiently, we analytically marginalize token-level acceptance rate, using the target model's vocabulary distribution to reduce gradient variance. We further redistribute part of this distribution-level gradient into an explicit penalty for sampled tokens whose probabilities are overestimated by the draft model, while preserving the expected gradient. Experiments across multiple benchmarks and target models show that FreDraft improves accepted length and decoding speedup over strong baselines, achieving faster on-policy training convergence.
