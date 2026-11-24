---
title: "Policy-intrinsic Demonstration Curation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30099"
tags: ["PICKER", "示范筛选", "机器人策略"]
---

# Policy-intrinsic Demonstration Curation

提出PICKER，用预训练策略前向传播估计候选示范影响并按错误一致性筛选，效果接近性能感知方法且更快。

[阅读原文](https://arxiv.org/abs/2611.30099)

## 内容

arXiv:2611.30099v1 Announce Type: cross
Abstract: Fine-tuning a robot policy for a new target task requires target demonstrations, but only a few are available. Demonstrations of other tasks can fill this gap, and demonstration curation selects the useful ones among these candidates. Retrieval-based curation selects the candidates that are most similar to the target demonstrations. Since it does not use the policy, any candidate that looks similar receives a high score. Performance-aware curation therefore estimates the effect of each candidate on the policy. However, this requires training on the candidates and takes a long time. We propose a third branch, policy-intrinsic curation, which uses the policy and still takes little time. It estimates this effect with forward passes of the pretrained policy and needs no training. We instantiate this branch with PICKER (Policy-Intrinsic Curation from Known Errors). It selects the candidates on which the policy makes errors that agree with those on the target demonstrations. PICKER reaches success rates comparable to those of performance-aware curation and takes about as long as retrieval-based curation. Its selection is also stable across seeds.
