---
title: "ETAMem: Decoupling and Aligning Heterogeneous Memory for Long-Term Conversational Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37443"
tags: ["ETAMem", "长期记忆", "情感时间视图"]
---

# ETAMem: Decoupling and Aligning Heterogeneous Memory for Long-Term Conversational Agents

提出多视图记忆框架ETAMem，将异构对话信息解耦为事件、情感、时间三视图，LoCoMo与LongMemEval-S准确率提升12.46%和7.96%。

[阅读原文](https://arxiv.org/abs/2610.37443)

## 内容

arXiv:2610.37443v1 Announce Type: new
Abstract: Long-term memory enables Large Language Models (LLMs) to maintain coherent and personalized interactions across extended conversations. However, existing memory systems face two key challenges: (1) Information Entanglement, where heterogeneous information is mixed within coarse-grained memory units; and (2) Organizational Mismatch, where memory structures based primarily on semantic similarity may overlook other associations. To address these challenges, we propose ETAMem, a multi-view memory framework that decouples heterogeneous conversational information and aligns memory representations and organization with its distinct characteristics. Specifically, heterogeneous information parsing extracts atomic memory units and identifies affective information. View-specific memory structuring then organizes these units into three complementary hierarchical views: Event, Affect, and Time. ETAMem incrementally maintains memory structures with adaptively calibrated thresholds. For retrieval, entropy-based retrieval allocates query-specific budgets across views and performs hierarchical search within each view. Experiments on LoCoMo and LongMemEval-S demonstrate that ETAMem outperforms state-of-the-art baselines, achieving relative accuracy improvements of 12.46% and 7.96%, respectively, while maintaining competitive token efficiency. Further analyses demonstrate the complementary benefits of different memory views.
