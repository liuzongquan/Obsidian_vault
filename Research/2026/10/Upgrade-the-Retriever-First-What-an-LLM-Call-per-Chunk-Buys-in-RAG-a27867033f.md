---
title: "Upgrade the Retriever First: What an LLM Call per Chunk Buys in RAG"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.23533"
tags: ["RAG", "检索器优先", "分块策略"]
---

# Upgrade the Retriever First: What an LLM Call per Chunk Buys in RAG

实证表明RAG应优先升级检索器并按标题分块，7B富化仅对词法检索有有限增益。

[阅读原文](https://arxiv.org/abs/2603.23533)

## 内容

arXiv:2603.23533v4 Announce Type: replace-cross
Abstract: Many RAG pipelines pay one LLM call per chunk at indexing time to add titles, summaries, keywords and questions (enrichment) or document context (contextual retrieval, CR). We ask what that call buys over free structure and a better retriever. Our advice: upgrade the retriever first, chunk at headers, and enrich mainly for lexical retrieval. Under a plan made public before any index was built, 7B enrichment beats a free section-path prefix under a hybrid retriever by +5.5 recall points on Qasper; on FreshStack its gain (+2.7) does not survive Holm adjustment. It is equivalent to CR, which sends 5.8-8.7 times the input tokens, and Qasper answer F1 (7B reader) is equivalent for both contrasts. Header-led chunks beat 512-character windows; on FreshStack they lose to overlapping 256-token windows. Under qwen3-embedding and a reranker, the two strongest of eight retrievers (named as secondary before any outcome was computed), the CIs of 7B enrichment against the free prefix fall within the equivalence margins; under BM25 it gains +8.7. Exploratory analyses attribute the hybrid gain to document expansion and to repairing an untuned rank fusion; the free prefix under either strong retriever beats hybrid enrichment by +3.4 to +6.3 points, though the best 120B-indexed configuration leads the best free one by +2.5 on Qasper. Add-ons built on the call do no better than LLM-free controls, and late chunking lowers Qasper recall. We release the plan, harness and per-question results.
