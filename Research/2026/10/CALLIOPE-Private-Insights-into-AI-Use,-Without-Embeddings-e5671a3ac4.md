---
title: "CALLIOPE: Private Insights into AI Use, Without Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28797"
tags: ["CALLIOPE", "差分隐私", "LLM话题层级"]
---

# CALLIOPE: Private Insights into AI Use, Without Embeddings

提出CALLIOPE框架，直接用LLM在差分隐私下发现大规模语料的话题层级，无需向量嵌入，高隐私场景效果优于嵌入方法。

[阅读原文](https://arxiv.org/abs/2610.28797)

## 内容

arXiv:2610.28797v1 Announce Type: cross
Abstract: We introduce CALLIOPE, a top-down framework for discovering topic hierarchies in large corpora of unstructured data (e.g., LLM conversations), while supporting differential privacy (DP). Unlike traditional and even recent LLM-augmented approaches that ultimately rely on clustering vector embeddings, our framework leverages LLM capabilities directly for the entire pipeline. Experiments demonstrate that this approach provides better utility over existing (embedding-based) methods in the DP setting, especially in the high privacy regime. We evaluate the quality of CALLIOPE outputs using a variety of traditionally studied clustering metrics, as well as some novel utility metrics that we introduce.
