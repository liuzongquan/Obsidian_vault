---
title: "TurboEvolve: Towards Fast and Robust LLM-Driven Program Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.18607"
tags: ["TurboEvolve", "程序进化", "Verbalized Sampling"]
---

# TurboEvolve: Towards Fast and Robust LLM-Driven Program Evolution

提出多岛进化框架TurboEvolve，用Verbalized Sampling一次调用生成多样候选并在线调度，在数学发现和GPU内核优化中改善成本-质量权衡与稳定性。

[阅读原文](https://arxiv.org/abs/2604.18607)

## 内容

arXiv:2604.18607v2 Announce Type: replace-cross
Abstract: LLM-driven program evolution can discover high-quality programs, but high API cost and run-to-run variance hinder reliable progress. We propose TurboEvolve, a multi-island evolutionary framework that improves sample efficiency and stability under matched API-cost budgets. Inspired by multiple-offspring strategies in evolutionary algorithms, TurboEvolve introduces Verbalized Sampling, which elicits K diverse candidates in one LLM call while using self-assigned probabilities only as generation signals, together with an online scheduler that adapts K to expand exploration under stagnation and reduce redundant generation during steady progress. To exploit existing solution pools, TurboEvolve further introduces island-aware initialization, which clusters seed programs into mode-specific subpopulations and applies controlled cross-cluster mixing with elitist preservation to balance diversity, sharing, and refinement. We also curate a reusable cross-task solution-pool dataset to support warm-start initialization studies and matched-resource comparisons. Across mathematical discovery and GPU-kernel optimization tasks, TurboEvolve achieves stronger cost-quality trade-offs and more stable performance than controlled baselines, while reaching competitive reported scores.
