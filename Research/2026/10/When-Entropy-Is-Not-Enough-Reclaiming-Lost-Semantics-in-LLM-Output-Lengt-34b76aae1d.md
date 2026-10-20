---
title: "When Entropy Is Not Enough: Reclaiming Lost Semantics in LLM Output Length Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.15592"
tags: ["ESTP", "输出长度预测", "LLM调度"]
---

# When Entropy Is Not Enough: Reclaiming Lost Semantics in LLM Output Length Prediction

提出ESTP融合熵表示与注意力语义表示预测输出长度，在ForeLen基准上预测更准，接入长度感知调度后提升吞吐并降低填充比例。

[阅读原文](https://arxiv.org/abs/2608.15592)

## 内容

arXiv:2608.15592v3 Announce Type: replace
Abstract: Efficient LLM serving is often bottlenecked by the need to pad sequences to a fixed maximum length, and this wastes compute and degrades throughput. Output length prediction enables length-aware scheduling and reduces overhead. Existing methods, including entropy-guided token pooling, rely on token-level entropy but overlook semantic differences between tokens, causing them to underweight important tokens and overemphasize less informative tokens. We introduce ESTP(Entropy-and-Semantic Token Pooling), a lightweight framework that combines entropy representations with attention-based semantic representations. By deriving both representations directly during prefill, ESTP captures uncertainty and semantic importance while incurring negligible additional inference latency and memory overhead compared with methods using external auxiliary models. On the ForeLen benchmark, ESTP outperforms baseline methods, achieves better prediction accuracy and lower prediction errors across most scenarios. When integrated with a length-aware scheduler in end-to-end system tests, it further improves overall throughput and reduces the padding ratio.
