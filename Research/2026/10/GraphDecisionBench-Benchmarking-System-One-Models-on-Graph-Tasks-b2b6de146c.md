---
title: "GraphDecisionBench: Benchmarking System One Models on Graph Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06354"
tags: ["GraphDecide", "System One模型", "图任务"]
---

# GraphDecisionBench: Benchmarking System One Models on Graph Tasks

提出GraphDecide基准，检验Jev等直选式模型在图任务上的决策能力与结构正确性。

[阅读原文](https://arxiv.org/abs/2610.06354)

## 内容

arXiv:2610.06354v2 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly explored for graph understanding and decision-making, while System One models such as Jev select directly from supplied options. However, the capabilities of System One models on graph-related tasks remain unclear. We introduce GraphDecide, a model-independent benchmark that combines structural task profiles, matched graph-text input contrasts and heuristic-proposal controls to diagnose graph decision performance. We evaluate Jev and related choice-based models alongside language-model baselines, covering fourteen model-interface configurations. Jev's results illustrate the benchmark's central distinctions: accurate adjacency recognition does not guarantee broader structural correctness, joint graph-text input does not consistently improve prediction, and feasible construction does not establish high solution quality. Its task contracts, candidate interfaces and scoring rules support comparison across native selectors and language-model adapters. Code and aggregate results are available at https://github.com/VictorYXL/JevGraphBench.
