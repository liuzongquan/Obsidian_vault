---
title: "From Matching to Generation: Learning Hierarchical Semantic Motion IDs for Generative Text-to-Motion Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36827"
tags: ["HiMoID", "文本到动作检索", "语义ID"]
---

# From Matching to Generation: Learning Hierarchical Semantic Motion IDs for Generative Text-to-Motion Retrieval

HiMoID用分层语义动作量化与检索导向ID生成，将文本到动作检索转为生成式候选选择。

[阅读原文](https://arxiv.org/abs/2611.36827)

## 内容

arXiv:2611.36827v1 Announce Type: new
Abstract: Text-to-motion retrieval aims to identify human motion sequences that match a natural language description. Existing methods primarily rely on cross-modal similarity matching in a shared embedding space, which limits deep cross-modal interaction during matching and hinders precise alignment of semantic details across modalities. Generative retrieval offers an alternative way to model relevance by enabling dynamic interaction between queries and candidate identifiers during generation, progressively refining candidate selection. However, adapting this paradigm to human motion poses two challenges: learning hierarchical semantic IDs that organize related motions while preserving fine-grained differences, and aligning ID generation with retrieval ranking. To address these challenges, we propose HiMoID, a generative framework for text-to-motion retrieval. The first stage, hierarchical semantic motion quantization, combines full-motion reconstruction with semantic prefix organization to preserve motion details and encourage semantically related motions to share prefixes. Building on this hierarchy, the second stage, retrieval-oriented semantic ID generation, uses query-conditioned branch targets and tree-structured distribution supervision to guide the generator's allocation of probability across candidate branches according to their relevance to the query. Extensive experiments on HumanML3D and KIT-ML demonstrate that HiMoID achieves state-of-the-art performance in text-to-motion retrieval.
