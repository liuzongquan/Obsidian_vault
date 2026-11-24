---
title: "Uncovering the Tells: Efficient Black-Box Audits for LLM Data Contamination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30639"
tags: ["数据污染审计", "黑盒审计", "记忆化"]
---

# Uncovering the Tells: Efficient Black-Box Audits for LLM Data Contamination

提出黑盒生成式框架审计LLM训练数据污染，查询量减少约3倍。

[阅读原文](https://arxiv.org/abs/2611.30639)

## 内容

arXiv:2611.30639v1 Announce Type: cross
Abstract: Existing methods for assessing training data contamination in Large Language Models achieve high accuracy, but fundamentally rely on gray-box access, rendering them inapplicable to fully black-box environments. This limitation forces auditors to rely on full-sequence sampling or rigid heuristics, both of which incur prohibitive inference costs and struggle to isolate the underlying memorization signal. To overcome this, we propose a generation-based black-box framework that infers context-induced information gain from targeted token discrepancies. We introduce a budget-constrained auditing regime, building on the empirical observation that the membership signal is highly sparse and concentrated in a few highly informative tokens. We formalize this sparsity, showing why uniform sampling needs many more samples than a policy that targets informative positions. Empirically, our approach achieves state-of-the-art black-box separation accuracy while needing about 3x fewer queries than uniform position sampling. Finally, we apply this methodology to closed frontier models, exploring its capacity and limits in surfacing potential training data overlaps on commercial APIs.
