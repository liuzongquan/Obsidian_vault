---
title: "Max-pooling Network Revisited: Analyzing the Role of Semantic Probability in Multiple Instance Learning for Hallucination Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08863"
tags: ["幻觉检测", "Max-pooling", "HaMI"]
---

# Max-pooling Network Revisited: Analyzing the Role of Semantic Probability in Multiple Instance Learning for Hallucination Detection

提出免采样的max-pooling幻觉检测器，四个QA基准三个模型上AUC与HaMI相当，端到端时延仅增0.5%。

[阅读原文](https://arxiv.org/abs/2605.08863)

## 内容

arXiv:2605.08863v4 Announce Type: replace
Abstract: Hallucination detection is essential for reliable large language models (LLMs). Hybrid methods such as HaMI combine semantic consistency with internal states through multiple instance learning (MIL), but repeated sampling and semantic comparisons impose substantial computational overhead. We analyze HaMI's decision margins and identify conditions under which semantic-probability scaling enlarges the average logit margin. Motivated by this analysis, we revisit classical sentence classification from a local margin dynamics perspective: a shared MLP extracts token-level features, feature-wise max pooling aggregates them, and a linear head scores the response. The detector requires no additional sampling or semantic consistency computation. Across four QA benchmarks and three LLMs, it is competitive with semantically weighted HaMI in detection AUC while adding a median of 0.5% to end-to-end response time, whereas semantically weighted HaMI takes 7-34 times as long. On long-form answers with web-verified entity labels (LongFact++, two LLMs), its larger gains over fixed-position probes support aggregating evidence across token positions. Code is available at https://github.com/FUJI1229/Hallucination\_Detection.
