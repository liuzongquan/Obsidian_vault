---
title: "D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01976"
tags: ["D-ACR", "对话记忆", "KadaneDial"]
---

# D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory

提出D-ACR按查询动态识别对话相关片段，用KadaneDial最大子数组变体检索；在四个对话记忆基准上以更少轮次取得最高命中与召回。

[阅读原文](https://arxiv.org/abs/2612.01976)

## 内容

arXiv:2612.01976v1 Announce Type: new
Abstract: AI assistants now accumulate conversation history spanning days, months, or years, making retrieval of past context essential for grounded responses. Users may seek specific details from prior interactions, either explicitly through history search or implicitly during ongoing conversations. Unlike typical document retrieval in RAG settings, dialogue history forms a coherent sequential discourse in which the meaning of an utterance depends on its surrounding context. Existing approaches construct dialogue retrieval units through segmentation, summarization, or hybrid memory construction, but these units are constructed offline and therefore cannot adapt to the information needs expressed by the current query. We propose D-ACR (Dialogue-Aware Context Retrieval), which dynamically identifies relevant segments at query time via KadaneDial, our adaptation of Kadane's maximum-subarray algorithm to the dialogue domain. Across four conversational memory benchmarks and four backbone LLMs, D-ACR achieves the highest retrieval hit and recall while retrieving fewer turns than other strong methods, and maintains stable performance regardless of the backbone LLM.
