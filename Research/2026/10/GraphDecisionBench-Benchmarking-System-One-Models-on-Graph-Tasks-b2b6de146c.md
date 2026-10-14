---
title: "GraphDecisionBench: Benchmarking System One Models on Graph Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06354"
tags: ["图任务基准", "System One", "结构正确性"]
---

# GraphDecisionBench: Benchmarking System One Models on Graph Tasks

提出模型无关的图任务基准GraphDecisionBench，发现准确识别邻接并不保证更广泛的结构正确性。

[阅读原文](https://arxiv.org/abs/2610.06354)

## 内容

arXiv:2610.06354v3 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly explored for graph understanding and decision-making, while System One models such as Jev select directly from supplied options. However, the capabilities of System One models on graph-related tasks remain unclear. We introduce GraphDecisionBench, a model-independent benchmark that combines structural task profiles, matched graph-text input contrasts and heuristic-proposal controls to diagnose graph decision performance. We evaluate Jev and related choice-based models alongside language-model baselines, covering fourteen model-interface configurations. Jev's results illustrate the benchmark's central distinctions: accurate adjacency recognition does not guarantee broader structural correctness, joint graph-text input does not consistently improve prediction, and feasible construction does not establish high solution quality. Its task contracts, candidate interfaces and scoring rules support comparison across native selectors and language-model adapters. Code and aggregate results are available at https://github.com/VictorYXL/GraphDecisionBench.
