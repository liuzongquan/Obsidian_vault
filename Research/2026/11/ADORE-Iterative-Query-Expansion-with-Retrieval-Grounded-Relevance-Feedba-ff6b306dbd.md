---
title: "ADORE: Iterative Query Expansion with Retrieval-Grounded Relevance Feedback"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.13905"
tags: ["ADORE", "查询扩展", "检索反馈"]
---

# ADORE: Iterative Query Expansion with Retrieval-Grounded Relevance Feedback

提出ADORE迭代查询扩展，用检索结果与相关性反馈指导扩展，BEIR nDCG@10较BM25提升24.5%。

[阅读原文](https://arxiv.org/abs/2606.13905)

## 内容

arXiv:2606.13905v2 Announce Type: replace-cross
Abstract: LLM-based query expansion improves retrieval by enriching the query with additional context. Yet most methods remain generation-driven, producing plausible expansions without checking how the target corpus responds. This can introduce retrieval drift, amplify misleading vocabulary, or miss terms that distinguish relevant from non-relevant documents. We argue that effective query expansion requires retrieval-grounded feedback, not just single-pass generation or unverified iteration. We introduce ADORE (ADapt, Observe, Relevance Evaluate), an iterative framework that turns retrieval outcomes into feedback for subsequent query expansions. At each round, an LLM generates pseudo-passages, a retriever exposes the corpus response, and a relevance assessor evaluates retrieved documents against the original query. These judgments identify what to reinforce, what remains undercovered, and what to suppress. Across TREC Deep Learning, BEIR, and BRIGHT, ADORE consistently outperforms strong query expansion baselines with notable improvements across nearly all evaluation settings. It improves average nDCG@10 on BEIR by 24.5% over BM25 and by 3.6% over the strongest query expansion baseline. On the reasoning-intensive BRIGHT benchmark, it more than doubles BM25 performance from 0.170 to 0.379 and surpasses the best query expansion baseline by 9.2%. Our code and data are publicly available at: https://github.com/aminbigdeli/ADORE.
