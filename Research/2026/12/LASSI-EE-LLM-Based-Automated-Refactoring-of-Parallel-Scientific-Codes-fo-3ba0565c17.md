---
title: "LASSI-EE: LLM-Based Automated Refactoring of Parallel Scientific Codes for Energy Efficiency"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.02184"
tags: ["LASSI-EE", "能耗优化", "代码重构"]
---

# LASSI-EE: LLM-Based Automated Refactoring of Parallel Scientific Codes for Energy Efficiency

提出LLM自动重构框架LASSI-EE，在A100与MI100上22个科学基准平均节能29%至48%。

[阅读原文](https://arxiv.org/abs/2505.02184)

## 内容

arXiv:2505.02184v4 Announce Type: replace
Abstract: Energy efficiency is a critical objective for high-performance computing, yet optimizing scientific applications for energy has traditionally required deep expertise and substantial manual effort. This paper investigates whether large language models (LLMs) can generate energy-efficient parallel codes when guided by empirical execution feedback, and whether their optimizations adapt to the target application and architecture. We propose LASSI-EE, an automated refactoring framework integrating runtime power profiling, energy-aware prompting, self-correcting feedback loops, and an LLM-as-a-Judge for screening generated code. To quantify expected savings under LLM non-determinism, we introduce energy-reduction@k, a metric that accounts for all generation attempts, including failures. Across twenty-two scientific benchmarks and applications on NVIDIA A100 and AMD MI100 GPUs, compiled at full optimization, LASSI-EE achieves expected energy savings of 29% for a single attempt and 48% when selecting the best of three. Average reductions reach 34%-36% among passing energy-reducing refactorings, largely preserving or improving runtime without precision-reducing transformations.
