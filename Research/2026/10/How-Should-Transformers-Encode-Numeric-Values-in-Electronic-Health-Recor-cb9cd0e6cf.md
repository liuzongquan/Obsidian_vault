---
title: "How Should Transformers Encode Numeric Values in Electronic Health Records?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.01391"
tags: ["EHR数值编码", "Transformer", "分箱"]
---

# How Should Transformers Encode Numeric Values in Electronic Health Records?

系统比较EHR中离散、连续与混合数值编码，发现混合分箱token方法更稳健，最优分箱数随数据量呈幂律。

[阅读原文](https://arxiv.org/abs/2607.01391)

## 内容

arXiv:2607.01391v2 Announce Type: replace-cross
Abstract: How do we encode numeric values in transformer-based sequence processing, particularly in electronic health record (EHR) data? We systematically compare discrete, continuous, and hybrid value encoding strategies using synthetic arithmetic tasks embedded within real-world EHR data, as well as real-world clinical prediction tasks. Our study reveals trade-offs between numeric precision, optimisation stability, and architectural flexibility. We find that approaches that explicitly model value-concept interactions perform best on precision-sensitive arithmetic tasks when architectural constraints permit. Hybrid token-based approaches that retain numeric values but apply binning prior to projection provide a more robust and broadly applicable alternative, with the optimal number of bins following a simple empirically derived power-law in dataset size. Across tasks, models consistently exhibit reliable "good enough" numeric computation rather than exact arithmetic, while clinical gains from incorporating laboratory values are task-dependent. This suggests that robustness and deployability often outweigh maximal numeric precision in practice, motivating hybrid token-based approaches as a practical default.
