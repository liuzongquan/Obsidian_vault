---
title: "Where Did the Evidence Go? Diagnosing Proof-Set Loss in Long-Term Conversational Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10170"
tags: ["EviCover", "长期对话记忆", "证据召回"]
---

# Where Did the Evidence Go? Diagnosing Proof-Set Loss in Long-Term Conversational Memory

提出EviCover按证据需求联合选择对话轮次，多跳问答支持轮召回由0.526升至0.575但未带来正确率增益。

[阅读原文](https://arxiv.org/abs/2611.10170)

## 内容

arXiv:2611.10170v1 Announce Type: cross
Abstract: Long-term conversational question answering can require several separated dialogue turns that support an answer only together. We introduce EviCover, a retrieval approach designed to retain this complementary evidence. It converts questions into observable evidence requirements, checks requirement coverage using retrieved source identifiers, and selects turns jointly. We track annotated support sets - the benchmark-labeled dialogue turns associated with each question - through retrieval, reranking, and final answer-generation context. We evaluate the baseline memory pipeline on generated, human-verified LoCoMo conversations and human-written REALTALK conversations, and examine EviCover on REALTALK's 108 multi-hop questions. Compared with the hybrid lexical/dense baseline, support-turn recall among 60 candidate turns rises from 0.526 to 0.575, and recall in the final ten-turn context rises from 0.349 to 0.379. The evidence funnel identifies separate discovery and selection failures, while paired answer evaluation shows that greater evidence recall does not yet establish a correctness gain. This analysis locates where complementary evidence is lost and distinguishes evidence retrieval from its use in answer generation.
