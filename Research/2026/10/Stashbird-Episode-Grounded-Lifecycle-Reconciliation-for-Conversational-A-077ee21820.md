---
title: "Stashbird: Episode-Grounded Lifecycle Reconciliation for Conversational Agent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.34242"
tags: ["Stashbird", "智能体记忆", "生命周期对账"]
---

# Stashbird: Episode-Grounded Lifecycle Reconciliation for Conversational Agent Memory

提出Stashbird基于来源溯源的会话记忆生命周期对账机制，在20个更新序列与263次删除干预中保持状态一致并大幅降低token消耗。

[阅读原文](https://arxiv.org/abs/2609.34242)

## 内容

arXiv:2609.34242v2 Announce Type: replace
Abstract: AI agents require memory that remains consistent as conversational evidence changes. We present Stashbird, an episode-grounded memory system that uses provenance to reconcile derived graph and retrieval state during updates and deletion. Repeated evidence extends support, corrections supersede prior active relations, and deletion removes unsupported state while preserving relations with remaining support. Under fixed semantic decisions, reconciliation produces correct final states in all 20 update sequences, compared with eight without reconciliation, and satisfies the defined checks across 263 deletion interventions. Across four long-term memory benchmarks, Stashbird achieves competitive question-answering accuracy and strong model efficiency. On LoCoMo, it uses 76.4x fewer ingestion prompt tokens than Graphiti and 8.1x fewer retrieval prompt tokens than reproduced Hindsight
