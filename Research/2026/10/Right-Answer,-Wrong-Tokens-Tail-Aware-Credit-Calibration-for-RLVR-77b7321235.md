---
title: "Right Answer, Wrong Tokens: Tail-Aware Credit Calibration for RLVR"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.07976"
tags: ["TACO", "信用分配", "RLVR"]
---

# Right Answer, Wrong Tokens: Tail-Aware Credit Calibration for RLVR

提出尾部感知信用校准，用策略自身稀有度打分软性削减高尾部风险token的正向信用，四个模型八个基准稳定提升。

[阅读原文](https://arxiv.org/abs/2607.07976)

## 内容

arXiv:2607.07976v2 Announce Type: replace-cross
Abstract: Although reinforcement learning (RL) improves the reasoning capabilities of large language models (LLMs), GRPO-style methods can suffer from a positive-credit contamination failure mode. Specifically, uniform credit assignment can reinforce locally erroneous tail tokens alongside useful tokens within successful trajectories. To address this problem, we propose Tail-Aware Credit calibratiOn (TACO), which calibrates the positive credit assigned to such tokens without token-level error labels. To this end, TACO lets the policy serve as its own reference, assessing each sampled token's rarity relative to the policy's local expectations to compute a tail-risk score. Using this score as a proxy for potential local errors, TACO softly reduces positive credit for high tail-risk tokens while retaining nonzero weights, limiting their reinforcement without eliminating opportunities to learn useful rare patterns. Experiments across four LLMs and eight reasoning benchmarks show that TACO consistently improves over GRPO-style baselines. Notably, TACO also improves training stability, supporting sustained performance gains in long-horizon RL. The source code is available at: https://github.com/xiuyilou/TACO.
