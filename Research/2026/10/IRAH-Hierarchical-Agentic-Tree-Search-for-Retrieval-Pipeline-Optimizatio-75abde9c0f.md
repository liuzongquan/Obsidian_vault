---
title: "IRAH: Hierarchical Agentic Tree Search for Retrieval Pipeline Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30167"
tags: ["IRAH", "检索流水线优化", "LATS"]
---

# IRAH: Hierarchical Agentic Tree Search for Retrieval Pipeline Optimization

提出IRAH用LATS-IR分层树搜索联合优化RAG检索结构组件与超参，热启动版本平均nDCG@10达0.4816。

[阅读原文](https://arxiv.org/abs/2610.30167)

## 内容

arXiv:2610.30167v1 Announce Type: cross
Abstract: Optimizing Information Retrieval (IR) pipelines for Retrieval-Augmented Generation (RAG) requires jointly selecting structural components and numerical hyperparameters under limited evaluation budgets. We introduce the Information Retrieval Agentic Harness (IRAH), which combines Language Agent Tree Search for IR (LATS-IR) with offline meta-learned initialization. LATS-IR performs UCT-guided hierarchical search, first exploring macro-structural pipeline choices and then refining numerical parameters, with natural-language reflections to guide subsequent mutations and provide inspectable search traces. We evaluate IRAH on three in-distribution benchmarks and one out of-distribution benchmark to assess generalization under distribution shift. Under the same meta-learned initialization, LATS-IR outperforms TPE on two of three in-distribution benchmarks, with gains of up to 6.4%, and remains competitive on the out-of-distribution benchmark. Across all four benchmarks, warm-started IRAH achieves the highest average held-out nDCG@10 (0.4816) and improves over its cold-start counterpart. These results establish IRAH as a competitive approach to retrieval pipeline optimization under constrained evaluation budgets.
