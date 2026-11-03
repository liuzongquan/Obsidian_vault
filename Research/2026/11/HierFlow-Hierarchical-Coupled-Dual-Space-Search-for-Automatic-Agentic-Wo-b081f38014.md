---
title: "HierFlow: Hierarchical Coupled Dual-Space Search for Automatic Agentic Workflow Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.21609"
tags: ["HierFlow", "工作流生成", "MCTS搜索"]
---

# HierFlow: Hierarchical Coupled Dual-Space Search for Automatic Agentic Workflow Generation

提出免训练的分层耦合双空间搜索HierFlow，将拓扑调整与MCTS式子工作流搜索结合并加门控触发，在问答、数学与代码生成上优于基线。

[阅读原文](https://arxiv.org/abs/2607.21609)

## 内容

arXiv:2607.21609v2 Announce Type: replace
Abstract: Although structured workflows empower Large Language Models (LLMs) to tackle complex problems, automating their creation is severely hindered by a vast combinatorial search space, frequently resulting in inflexible and resource-heavy offline training dependencies. To address this, we conceptualize workflow generation as an intertwined topology-and-execution search paradigm, where the broader topological layer dictates subtask boundaries and lower-level execution outcomes actively reshape the topology itself. Building on this foundation, we introduce HierFlow, a training-free, test-time hierarchical search architecture that automates agentic workflow design by merging feedback-guided topology adjustments with a fast, MCTS-inspired tree search for sub-workflow optimization. HierFlow maximizes efficiency through an intelligent gating module that selectively triggers execution-level searches based on contextual necessity, a mechanism we further support with an in-depth analysis detailing how varying degrees of cross-task coupling impact the effectiveness of hierarchical splitting. Comprehensive testing across question answering, mathematical reasoning, and code generation benchmarks confirms that HierFlow consistently outperforms strong baselines, delivering an optimal balance of high-quality results and computational efficiency without any additional training overhead.
