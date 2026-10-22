---
title: "The Answer Lies Within: Self-Derived Rewards Enable Explainable Relation Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.06198"
tags: ["COGRE", "关系抽取", "自生成奖励"]
---

# The Answer Lies Within: Self-Derived Rewards Enable Explainable Relation Extraction

提出COGRE推理框架与HIT@DICT中间奖励，在One-shot NYT29上F1达24.65%并经RL再提升23.46个百分点。

[阅读原文](https://arxiv.org/abs/2510.06198)

## 内容

arXiv:2510.06198v4 Announce Type: replace
Abstract: Despite the remarkable reasoning capabilities of large language models, they still struggle with one-shot relation extraction without predefined relation labels. We identify two pitfalls: models are often misled by irrelevant tokens instead of relation-conveying semantics, and they often fail to align with the abstraction level human annotators expect. We introduce a novel framework that closes this gap with two components: (1) COGRE, a cognitively-inspired reasoning framework that structures RE into a series of processes mimicking human text-processing; and (2) HIT@DICT, a reinforcement learning intermediate reward strategy that encourages reasoning to align with relational labels by rewarding relation-relevant phrases in reasoning. The reward is derived on a credit dictionary automatically extracted from correct predictions. Our experiments show that our framework improves both accuracy and explanation quality by addressing these two pitfalls. For example, COGRE with Qwen2.5-14B-Instruct on One-shot NYT29 achieves 24.65% F1, surpassing prior reasoning-based designs. Optimizing this approach with RL using HIT@DICT further improves performance by +23.46% points. Finally, human evaluation shows that our best model generates relational phrases closely aligned with gold labels, increasing human explanation quality ratings by 54% (relative).
