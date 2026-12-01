---
title: "Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40037"
tags: ["LoopAhead", "推测解码", "循环Transformer"]
---

# Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers

提出免训练解码框架LoopAhead，在六个模型五个基准上取得3.75-7.97倍加速。

[阅读原文](https://arxiv.org/abs/2611.40037)

## 内容

arXiv:2611.40037v1 Announce Type: new
Abstract: Looped transformers gain effective depth through repeated use of shared layers, but sequential recurrence makes autoregressive generation expensive. Existing self-speculative pipelines overlap shallow prediction with full-depth verification, while their lookahead remains token-wise. We propose \textbf{LoopAhead}, a training-free decoding framework that uses early bonus logits to sustain longer drafts and advance them through the pipeline as blocks. An online draft automaton incorporates first-stage top-$k$ predictions before final verification completes, supplying fresh contextual candidates for compact draft trees. Shallow verification selects token sequences whose computed states advance together through the remaining loops in a block wavefront pipeline, overlapping drafting with verification. Across six models and five benchmarks, our method achieves average speedups of $3.75$--$7.97\times$ over SGLang autoregressive decoding under greedy generation. Code: https://github.com/whucs21Mzy/loopahead.
