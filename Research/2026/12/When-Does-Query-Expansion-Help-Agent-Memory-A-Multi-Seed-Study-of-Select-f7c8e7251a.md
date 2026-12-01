---
title: "When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40323"
tags: ["查询扩展", "智能体记忆", "检索"]
---

# When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability

研究选择性查询扩展对智能体记忆检索的影响，Recall@5提升0.9点但增益不稳健。

[阅读原文](https://arxiv.org/abs/2611.40323)

## 内容

arXiv:2611.40323v1 Announce Type: cross
Abstract: Long-horizon software agents store execution traces and later retrieve them with natural-language questions, so the query and the memory are written in different "languages". LLM query expansion can bridge this gap, but it costs generation on every query. We study Selective Query-Side Expansion (SQE), which expands a query with hypothetical execution traces and paraphrases only when the top-1 dense retrieval score is low, then fuses all rankings with Reciprocal Rank Fusion. Across 8 resampled memory stores with rebuilt indices (4,000 queries over SWE-smith agent steps), SQE reaches 69.4% Recall@5 while expanding 48% of queries; in a token-measured rerun it uses 55% fewer LLM tokens than always-on expansion. The observed gain over dense retrieval is 0.9 Recall@5 points (95% CI [+0.1, +1.7], Holm-adjusted p=0.092). Recall@1 drops, and the fixed top-1 gate shows no reliable gain over random selection at a similar budget. In an oracle analysis, expansion helps only 5.3% of queries and hurts 4.2%, so a perfect gate for this policy gains at most 5.3 points. We release the memory stores, per-method summaries, and analysis scripts.
