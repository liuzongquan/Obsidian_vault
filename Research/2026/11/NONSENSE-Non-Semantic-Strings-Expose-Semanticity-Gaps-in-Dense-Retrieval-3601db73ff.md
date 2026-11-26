---
title: "NONSENSE: Non-Semantic Strings Expose Semanticity Gaps in Dense Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22353"
tags: ["稠密检索", "语义鸿沟", "对抗字符串"]
---

# NONSENSE: Non-Semantic Strings Expose Semanticity Gaps in Dense Retrieval

提出NONSENSE黑盒优化框架生成无语义字符串，在七个数据集与五个稠密检索器上常排第一，揭示相似度与语义证据的鸿沟。

[阅读原文](https://arxiv.org/abs/2611.22353)

## 内容

arXiv:2611.22353v2 Announce Type: replace-cross
Abstract: Dense retrieval is central to modern search, question answering, and retrieval-augmented generation, where high similarity is often treated as evidence of semantic relevance. We stress-test this assumption with NONSENSE, a black-box optimization framework that constructs visibly non-semantic strings by optimizing only their dense similarity to the query. Across seven retrieval datasets and five single-vector retrievers, these strings frequently outscore the retriever's own best judged query-relevant passage (QRP) and often rank first in the full corpus. The result indicates a semanticity gap in the evaluated dense retrievers: strings with no coherent passage-level semantic content can lie closer to the query in embedding space than genuine relevant evidence. These findings highlight the importance of evaluating dense retrievers not only by whether they retrieve relevant documents, but also by whether their similarity scores reliably reflect semantic evidence.
