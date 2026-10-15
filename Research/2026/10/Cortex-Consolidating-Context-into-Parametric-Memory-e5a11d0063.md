---
title: "Cortex: Consolidating Context into Parametric Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20399"
tags: ["Cortex", "记忆巩固", "参数化记忆"]
---

# Cortex: Consolidating Context into Parametric Memory

提出Cortex通过低秩或结构化FFN更新将上下文增益固化进参数，50次序列编辑后恢复88.9%增益并保留99.8%非目标性能。

[阅读原文](https://arxiv.org/abs/2610.20399)

## 内容

arXiv:2610.20399v1 Announce Type: new
Abstract: Context can improve large language model performance, but these gains may be lost after context removal. Inspired by biological systems consolidation, we formulate Memory Consolidation (MC) as internalizing these gains while preserving non-target capabilities, connecting context-specified editing, skill learning, and behavioral steering under a common objective. We introduce a five-task-family testbed measuring consolidation and retention under single, batch, and sequential updates. We propose Cortex, which generates prospective queries to anticipate uses of context and distills context-conditioned outputs into mergeable low-rank or structural feed-forward network updates. Across 4B--120B dense and mixture-of-experts backbones, including both text-only and multimodal models, Cortex lies on the empirical consolidation--retention Pareto frontier in most evaluated settings. After 50 sequential factual edits on a 14B model, Cortex-Structural recovers 88.9% of the context-induced gain while retaining 99.8% of original non-target performance.
