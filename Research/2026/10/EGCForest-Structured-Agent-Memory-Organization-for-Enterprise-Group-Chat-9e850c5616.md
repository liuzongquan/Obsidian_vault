---
title: "EGCForest: Structured Agent Memory Organization for Enterprise Group Chats"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19836"
tags: ["EGCForest", "企业群聊记忆", "多视图检索"]
---

# EGCForest: Structured Agent Memory Organization for Enterprise Group Chats

提出EGCForest多视图分层记忆框架，将企业群聊组织为Channel、Actor与Artifact三片森林并以Placement Map与结构桥连接，在三个企业群聊基准上比MemOS最高提升20.85点准确率。

[阅读原文](https://arxiv.org/abs/2610.19836)

## 内容

arXiv:2610.19836v1 Announce Type: new
Abstract: Enterprise group chats record project progress, decisions, task ownership, and other organizational information valuable to enterprise agents. Reliable retrieval is challenging because evidence spans interleaved threads, channels, and time, with meaning and authority conditioned on the speaker. Neither RAG's independent chunk retrieval nor memory systems' summary-based consolidation can reliably recover such distributed evidence. We present EGCForest, a novel multi-view hierarchical memory framework for enterprise group chats. EGCForest organizes an immutable message log into three complementary forests: a Channel forest for temporal workflows, an Actor forest for speaker-conditioned context, and an Artifact forest for deliverable lifecycles. Cross-view connections are enabled by a Placement Map and sparse structural bridges. Built on this memory backbone, EGCForest retrieves and assembles evidence by jointly leveraging message-level relevance, hierarchical context from forest summaries, and cross-view links, recovering distributed evidence. Experiments on three enterprise-chat benchmarks show that EGCForest consistently outperforms RAG and memory-system baselines, improving answer accuracy by up to 20.85 points over MemOS while supporting efficient online retrieval.
