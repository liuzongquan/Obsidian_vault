---
title: "RCEM: Robust Conversational Search EMbedder in Distributional Shift"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.01697"
tags: ["RCEM", "对话检索", "分布偏移"]
---

# RCEM: Robust Conversational Search EMbedder in Distributional Shift

提出RCEM，将对话对齐到LLM改写查询并保留原嵌入空间，提升分布偏移下对话检索。

[阅读原文](https://arxiv.org/abs/2606.01697)

## 内容

arXiv:2606.01697v3 Announce Type: replace
Abstract: We propose RCEM, a Robust Conversational search EMbedder that is additionally equipped with LLM's query reformulation capability without losing base model's generalization. Unlike prior conversational dense retrieval approaches that learn direct conversation-to-passage matching, RCEM aligns conversations, prepended by special token, to LLM-rewritten queries, while preserving the original embedding space. The unchanged embedding space automatically maps the rewritten-query to the relevant passages. As a result, RCEM (1) reduces overfitting by simplifying the alignment task from long passages to shorter rewritten queries, (2) eliminates the need for conversation-to-passage relevance labels for training, and (3) maintains its original embedding space that allows conversational queries against indexes built by original embedder without rebuilding them. Extensive experiments show that RCEM consistently outperforms prior approaches, achieving up to 30% improvement under distributional shift.
