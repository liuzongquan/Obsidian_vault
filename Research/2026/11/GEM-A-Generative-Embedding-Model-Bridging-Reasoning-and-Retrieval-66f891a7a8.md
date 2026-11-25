---
title: "GEM: A Generative Embedding Model Bridging Reasoning and Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.13200"
tags: ["GEM", "生成式嵌入", "检索推理"]
---

# GEM: A Generative Embedding Model Bridging Reasoning and Retrieval

提出生成式嵌入模型GEM，先推理用户意图再生成嵌入，BRIGHT上nDCG@10相对提升约35%。

[阅读原文](https://arxiv.org/abs/2608.13200)

## 内容

arXiv:2608.13200v3 Announce Type: replace-cross
Abstract: Modern LLMs excel at reasoning and instruction following, enabling users to express increasingly complex information needs. However, existing retrievers largely rely on matching surface-level relevance, creating a growing gap between the evolving nature of user queries and how the queries are interpreted by retrievers. In this paper, we present GEM, a generative embedding model that augments retrieval by leveraging its internal knowledge to reason about user intent and relevance criteria prior to embedding. GEM unifies generation and embedding in a sequential manner, where encoding can be conceptually viewed as processing only one additional token during autoregressive generation. Unlike conventional query expansion, GEM learns to produce embeddings aligned with its reasoning, moving beyond surface-level matching. Furthermore, the generative nature allows GEM to be prompted like standard instruction-tuned LLMs and enables test-time compute scaling for retrieval. Compared with a non-reasoning variant of the same backbone, GEM achieves approximately 35% relative improvement in nDCG@10 on BRIGHT, a benchmark of challenging queries requiring reasoning, and 70% in p-MRR on FollowIR, a benchmark evaluating retrievers' ability to understand and follow user instructions. Our results demonstrate the effectiveness of activating an embedding model's internal reasoning capabilities to improve retrieval. Our code and model are publicly available at https://github.com/ZhlSh17/GEM and https://huggingface.co/gem-search/GEM-4B, respectively.
