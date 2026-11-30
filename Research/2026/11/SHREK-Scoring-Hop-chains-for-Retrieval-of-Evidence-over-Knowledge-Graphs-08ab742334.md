---
title: "SHREK: Scoring Hop-chains for Retrieval of Evidence over Knowledge Graphs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35414"
tags: ["SHREK", "知识图谱检索", "多跳问答"]
---

# SHREK: Scoring Hop-chains for Retrieval of Evidence over Knowledge Graphs

提出免训练检索器SHREK，从问题实体出发在局部OpenIE图上遍历并用交叉编码器联合打分段落链，无需检索内LLM调用和稠密回退。

[阅读原文](https://arxiv.org/abs/2611.35414)

## 内容

arXiv:2611.35414v1 Announce Type: new
Abstract: Knowledge-graph retrieval can improve multi-hop question answering in RAG systems. However, systems such as HippoRAG 2 walk the whole graph before they rank passages, and add retrieval-time LLM filtering and a dense-retrieval fallback. We ask how far a retriever gets if it stays local and walks out from the entities the question names. We introduce Scoring Hop-chains for Retrieval of Evidence over Knowledge graphs (SHREK), a training-free retriever that traverses a locally bounded, relation-labeled OpenIE graph and uses a pretrained cross-encoder to score passage chains jointly. On the task of question answering, we compare SHREK with Dijkstra and Prize-Collecting Steiner Tree-based retrieval, as well as six past works, across seven datasets from the HippoRAG 2 benchmark suite. SHREK performs within 1.1 Token F1 points of HippoRAG 2 on average, surpasses it on PopQA by 6.6 points and HotpotQA by 1.9 points, and scores above our dense retrieval baseline on all four multi-hop datasets. SHREK achieves this without any LLM call inside the retrieval loop, without a dense fallback, and without corpus-wide graph traversal. The failure analysis of SHREK identifies two main limitations: passage-chain scoring deteriorates beyond two hops, and missing seed entities can produce empty retrievals.
