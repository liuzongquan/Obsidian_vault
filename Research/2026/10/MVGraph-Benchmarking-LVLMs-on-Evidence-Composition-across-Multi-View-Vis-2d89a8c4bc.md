---
title: "MVGraph: Benchmarking LVLMs on Evidence Composition across Multi-View Visual Graph"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12961"
tags: ["MVGraph", "多视图推理", "LVLM基准"]
---

# MVGraph: Benchmarking LVLMs on Evidence Composition across Multi-View Visual Graph

发布MVGraph基准，评估LVLM在多视图视觉图上的证据组合，指出跨视图边对齐与关系组合为主要瓶颈。

[阅读原文](https://arxiv.org/abs/2610.12961)

## 内容

arXiv:2610.12961v1 Announce Type: cross
Abstract: We introduce MVGraph, a benchmark for evaluating large vision-language models (LVLMs) on multi-graph reasoning where the evidence required by a query is distributed across multiple interrelated visual graph views. Although such evidence commonly resides in source-specific graphs, temporal snapshots, or local observations, existing graph reasoning benchmarks remain confined to a single self-contained structure, assessing only graph perception and reasoning while leaving the alignment and composition of evidence across views underexplored. MVGraph comprises 8k instances spanning 8 \textit{graph-theoretic} tasks, abstracted from two multi-graph scenarios (partial and temporal graph views). Each problem is programmatically constructed and verified to be unsolvable from a single view. Beyond end-to-end evaluation, we decompose multi-graph reasoning into four complementary capabilities---Perception, Alignment, Composition, and Reasoning---and design 29 diagnostic tasks with 64k instances to probe each one, along with golden intermediate representations for evaluating the intermediate process. Across 15 LVLMs, we reveal the difficulty of multi-graph reasoning and identify cross-view edge alignment and relation-level composition as prominent bottlenecks through stage-oriented diagnostics. Meanwhile, temporal constraints and increasing view counts expose further capability boundaries. Code and data are available at https://github.com/AAAndy-Zhu/MVGraph.
