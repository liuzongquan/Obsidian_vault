---
title: "The First Token Knows: Single-Decode Confidence for Hallucination Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05166"
tags: ["phi_first", "幻觉检测", "首token熵"]
---

# The First Token Knows: Single-Decode Confidence for Hallucination Detection

发现单次贪心解码首个内容token的分布熵即可估计幻觉，效果持平自一致性但只需一次解码。

[阅读原文](https://arxiv.org/abs/2605.05166)

## 内容

arXiv:2605.05166v2 Announce Type: replace
Abstract: Sampling-based uncertainty methods detect hallucinations by generating multiple answers and measuring agreement, often with additional semantic clustering. We study whether uncertainty is already visible in the first content-bearing answer token of a single greedy decode. We define first-token confidence, phi\_first, as one minus the normalized entropy of the top-K first-token distribution. Across PopQA and TriviaQA with three 7-8B instruction-tuned models, phi\_first matches or modestly exceeds semantic self-consistency while requiring only one decode instead of one greedy decode plus ten sampled generations and NLI clustering. A subsumption analysis shows that phi\_first is moderately to strongly correlated with semantic agreement, and combining both signals yields only small additional AUROC gains. We position phi\_first as a cheap deployment-oriented baseline for factual QA uncertainty estimation, while noting its limits for high-confidence falsehoods and long-form generation.
