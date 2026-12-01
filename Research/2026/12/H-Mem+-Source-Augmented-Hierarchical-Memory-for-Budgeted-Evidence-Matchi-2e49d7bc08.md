---
title: "H-Mem+: Source-Augmented Hierarchical Memory for Budgeted Evidence Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40299"
tags: ["H-Mem+", "层级记忆", "证据匹配"]
---

# H-Mem+: Source-Augmented Hierarchical Memory for Budgeted Evidence Matching

提出源增强层级记忆H-Mem+，在LoCoMo10回答全部1986题，检索与回答token减少95%。

[阅读原文](https://arxiv.org/abs/2611.40299)

## 内容

arXiv:2611.40299v1 Announce Type: new
Abstract: Long-term dialogue question answering requires matching a query to source records that may be distributed across sessions. Finding the highest-scoring record can still leave out evidence needed for the answer. H-Mem+ uses source-augmented hierarchical memory to combine candidates from episode summaries and original dialogue windows. It reranks them with a local cross-encoder, and packs the linked source turns within a fixed evidence budget of 2,048 BERT wordpieces. We derive conditional bounds on ancestor-index retention and hierarchical routing scores, and distinguish missing candidates from evidence omitted during ranking and packing. On LoCoMo10, H-Mem+ answers all 1,986 questions, achieving factual F1 of 0.5995 on 1,540 non-adversarial questions and 75.11% correct refusal on 446 adversarial questions. On a retrospective paired sample of 50 questions from one development conversation, H-Mem+ uses 95.04% fewer retrieval-plus-answer API tokens than our HiGMem integration, with factual F1 of 0.4695 versus 0.3911 on the 40 factual questions in the sample. The token comparison covers online retrieval and answering and excludes memory construction and local computation. Source code of this paper can be found at https://github.com/UESTC-HZ/H-Mem.
