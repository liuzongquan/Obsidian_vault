---
title: "From Outcome to Representation: Tracing Reasoning Mechanisms through Integrated Policy Gradient"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.02313"
tags: ["IPG", "机制可解释性", "路径积分"]
---

# From Outcome to Representation: Tracing Reasoning Mechanisms through Integrated Policy Gradient

提出免训练框架IPG，通过路径积分将结果级信号回传到组件以定位推理相关神经元。

[阅读原文](https://arxiv.org/abs/2602.02313)

## 内容

arXiv:2602.02313v3 Announce Type: replace
Abstract: Large Language Models (LLMs) demonstrate remarkable reasoning capabilities, yet the internal mechanisms driving these multi-step processes remain opaque. Existing mechanistic interpretability approaches often rely on superficial text-pattern co-occurrences or capture only short-term effects, struggling to trace the long-horizon, outcome-driven influence of internal components such as neurons or sparse features in multi-step reasoning.In this paper, we introduce Integrated Policy Gradient (IPG), a novel, training-free framework that brings policy-based attribution into mechanistic interpretability for LLM reasoning. Grounded in \textit{outcome-oriented} and \textit{sequential-influence-aware} principles, it backpropagates outcome-level, non-differentiable behavioral signals (e.g., reasoning outcome correctness) through entire inference trajectories, utilizing path integration to isolate outcome-relevant mediators at component level for reliable attribution. This provides a linear approximation of Causal Mediation Analysis (CMA) in reasoning. Empirical evaluations demonstrate that \method achieves precise localization and reveals mechanistic insights by identifying sparse, concentrated subsets of internal components associated with specific reasoning behaviors. Our method also enables modulation of reasoning capabilities, offering a powerful and reliable framework for understanding LLM reasoning. The project page is at https://foundation-model-research.github.io/IPG .
