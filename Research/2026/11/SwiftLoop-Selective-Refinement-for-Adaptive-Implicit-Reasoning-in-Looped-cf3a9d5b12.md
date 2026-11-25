---
title: "SwiftLoop: Selective Refinement for Adaptive Implicit Reasoning in Looped Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31481"
tags: ["SwiftLoop", "循环Transformer", "隐式推理"]
---

# SwiftLoop: Selective Refinement for Adaptive Implicit Reasoning in Looped Transformers

提出SwiftLoop按位置冻结循环Transformer的潜在更新，改善隐式推理精度与计算权衡。

[阅读原文](https://arxiv.org/abs/2611.31481)

## 内容

arXiv:2611.31481v1 Announce Type: cross
Abstract: Looped Transformers advance implicit chain-of-thought reasoning through recurrent latent refinement. However, existing looped reasoners typically employ fixed-depth recurrence, updating all latent positions at every iteration and incurring redundancy when further refinement is unnecessary. We introduce \textsc{SwiftLoop}, an inference-time framework for selective recurrent refinement through position-wise freezing, enabling adaptive computation allocation across both recurrent depth and active width. SwiftLoop learns lightweight freezing policies through hindsight-guided supervision derived from two complementary criteria: K/V reusability at the internal representation level and functional impact at the output level. At inference time, these policies guide adaptive freezing based on observed hidden states. Extensive experiments demonstrate that SwiftLoop achieves favorable accuracy--computation trade-offs over fixed-loop inference and adaptive baselines, with measured inference acceleration. Beyond implicit reasoning, we further demonstrate its applicability to recurrent prompt prefilling in general looped models.
