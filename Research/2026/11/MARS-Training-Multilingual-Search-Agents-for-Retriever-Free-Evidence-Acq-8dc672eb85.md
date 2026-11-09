---
title: "MARS: Training Multilingual Search Agents for Retriever-Free Evidence Acquisition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09090"
tags: ["MARS", "多语言搜索", "DCI"]
---

# MARS: Training Multilingual Search Agents for Retriever-Free Evidence Acquisition

提出MARS无检索器多语言搜索智能体，在直接语料交互中用实体锚定与冗余感知奖励提升跨语言证据获取。

[阅读原文](https://arxiv.org/abs/2611.09090)

## 内容

arXiv:2611.09090v1 Announce Type: new
Abstract: Existing multilingual retrieval-augmented generation relies heavily on learned retrievers and similarity-based ranking from multilingual collections, which are vulnerable to cross-lingual retrieval errors and indexing overhead. In this paper, we explore retriever-free multilingual search, where the model directly interacts with raw corpora through executable shell commands. This paradigm shifts the bottleneck to multilingual search action generation, where exact search is sensitive to entity surface forms and outcome-only supervision provides limited guidance for multi-turn search. To address these challenges, we propose MARS, a multilingual search agent in direct corpus interaction (DCI) with reinforcement learning (RL). MARS introduces corpus-native entity grounding to recover reliable lexical anchors from corpus evidence, mitigating failure to retrieve evidence. Meanwhile, we present a redundancy-aware search reward to encourage concise and effective search trajectories, addressing training collapse in RL of multilingual scenarios. Experiments show that \ours~consistently outperforms strong retrieval-based and DCI baselines, while demonstrating robust cross-lingual generalization and substantially reducing redundant corpus interactions.
