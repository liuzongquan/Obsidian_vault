---
title: "CoverMem: Coverage-Constrained Visual Memory for Budgeted Embodied Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32119"
tags: ["CoverMem", "视觉记忆", "EQA"]
---

# CoverMem: Coverage-Constrained Visual Memory for Budgeted Embodied Question Answering

CoverMem用覆盖约束构建预算内视觉记忆，在三个EQA基准上提升问答表现。

[阅读原文](https://arxiv.org/abs/2611.32119)

## 内容

arXiv:2611.32119v1 Announce Type: new
Abstract: Episodic-memory embodied question answering enables agents to answer questions based on previously recorded visual observations of the surrounding scenes. However, growing observation histories, varying observation quality across viewpoints, and limited computational resources make it challenging to construct and maintain compact visual memories while retrieving sufficient evidence for question answering. To address these challenges, we introduce CoverMem, which incorporates three key components: (1) a coverage-constrained memory construction method that selects a compact set of informative full frames satisfying object-quality and representative-scene coverage requirements; (2) a coverage-preserving incremental maintenance strategy that locally reselects only the affected frames to satisfy updated coverage requirements as observations arrive; and (3) a budgeted complementary frame selection method that balances question relevance, additional support for question requirements, and redundancy with selected frames within a fixed budget. Experimental results on three benchmarks covering diverse environments and question types demonstrate that CoverMem improves question-answering performance under limited visual budgets.
