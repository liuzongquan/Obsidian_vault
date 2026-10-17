---
title: "Private Retrieval Augmented Generation via Random Projection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22297"
tags: ["RAG隐私", "随机投影", "数据抽取攻击"]
---

# Private Retrieval Augmented Generation via Random Projection

对库与查询嵌入施加同一随机投影，在保持检索效果的同时缓解RAG数据抽取攻击。

[阅读原文](https://arxiv.org/abs/2610.22297)

## 内容

arXiv:2610.22297v1 Announce Type: new
Abstract: Retrieval-Augmented Generation (RAG) enhances the capabilities of large language models (LLMs) by querying external structured knowledge. However, it can also introduce privacy risks by leaking sensitive information from the retrieval datastore. We propose a simple method to preserve datastore privacy in RAG systems via random projection. By applying the same projection to both datastore embeddings and query embeddings, our method provably preserves semantic similarity between queries and retrieved items while substantially mitigating data extraction attacks. Across multiple RAG architectures and datasets, we show that this lightweight approach achieves superior retrieval and generation performance compared to prior methods which leverage formal differential privacy (DP) guarantees, while exhibiting comparable empirical privacy under strong attack models. Our results for the first time suggest that random projection can serve as a competitive and practical baseline for privacy-preserving RAG systems.
