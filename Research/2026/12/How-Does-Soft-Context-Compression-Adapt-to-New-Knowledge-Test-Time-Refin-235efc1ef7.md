---
title: "How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00825"
tags: ["上下文压缩", "测试时微调", "RAG"]
---

# How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training

评估软上下文压缩对新知识的表现，提出测试时细化，使PISCO等压缩器恢复17%-57%差距。

[阅读原文](https://arxiv.org/abs/2612.00825)

## 内容

arXiv:2612.00825v1 Announce Type: new
Abstract: Retrieval-augmented generation is particularly important when answering questions that require up-to-date or previously unseen information. Soft context compression represents each retrieved passage with a small set of vectors and can approach raw-passage performance on standard Wikipedia QA benchmarks. However, it remains unclear how well these compressors handle new information and unfamiliar sources. We evaluate compressors on three kinds of new information, namely knowledge updates, newly emerging real-world events, and unfamiliar web sources. Across these settings, compression loses the entities a correct answer needs, and the published PISCO trails its raw-passage reader by 22--28 percentage points, while xRAG shows gaps exceeding 50 points. We compare three approaches to closing this gap, namely additional training on familiar data, supervised training on labeled examples from new data, and test-time refinement. The latter performs a few gradient steps on each passage's stored vectors using the original generator's reconstruction loss, requiring neither labels nor updates to the generator. Increasing familiar-data training by four times improves new-data scores by 6--12 points. Supervised training on new data continues to improve with additional labels, up to 20k questions, while refinement adds a further 2.1--6.8 points at every training scale; training on 1k new-data questions and refining matches training on 5--10k. Wherever compression leaves a gap, refinement recovers about a fifth of it, on familiar and new data alike, and most of this gain traces to the answer's tokens, whose reconstruction gradient is aligned with the reader's QA gradient. Finally, applying refinement to the published PISCO, xRAG, and ICAE recovers 17--57% of the gap on every new-information test set. We release the four test sets we built and our code.
