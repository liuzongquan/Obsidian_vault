---
title: "Chain on Demand: Deferred Evidence Organization for Long-Term Conversational Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02480"
tags: ["Chain on Demand", "长期记忆", "LoCoMo"]
---

# Chain on Demand: Deferred Evidence Organization for Long-Term Conversational Memory

提出查询时证据组织框架CoD，在LoCoMo和LongMemEval-S上分别达82.2%和86.6%准确率。

[阅读原文](https://arxiv.org/abs/2611.02480)

## 内容

arXiv:2611.02480v1 Announce Type: cross
Abstract: Long-term conversational memory faces a timing mismatch: write-time summaries and graphs organize history before a future query is known, while independent retrieval can allocate a limited evidence budget to redundant or fragmented turns. We introduce Chain on Demand (CoD), a query-time evidence organization framework over an unchanged turn-level memory. Given a broad candidate pool, CoD constructs a temporary evidence chain by allocating a fixed anchor budget according to query relevance, lexical diversity relative to selected anchors, and newly covered query terms, followed by deterministic restoration of each selected anchor's same-session neighborhood. The resulting chain is used only for the current query, while the underlying conversational memory remains unchanged. In a paired comparison over all 1,986 LoCoMo questions, CoD achieves 82.2% accuracy on 1,540 non-adversarial questions and 76.3% on all 1,986 questions. On LongMemEval-S, one fixed configuration that indexes both user and assistant turns obtains 86.6% across all 500 questions. These results show that long-term memory can preserve the original conversation while deferring evidence organization until the information need is known.
