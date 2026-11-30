---
title: "Revisiting Observation Reduction for Web Agents: Comprehensive Evaluation with a Lightweight Framework"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.29397"
tags: ["Web Agent", "HTML压缩", "最小失败集"]
---

# Revisiting Observation Reduction for Web Agents: Comprehensive Evaluation with a Lightweight Framework

提出基于最小失败集MFS的轻量评测框架，剪枝后WorkArena L1每步延迟快2.2倍、保留84%成功率。

[阅读原文](https://arxiv.org/abs/2605.29397)

## 内容

arXiv:2605.29397v2 Announce Type: replace
Abstract: HTML observations in LLM-based web agents are extremely long, and while many reduction methods have been proposed, it remains unclear which methods reduce overall agent latency while maintaining performance. The main obstacle is the high cost of end-to-end evaluation: in our experiments, evaluating 11 methods across 32 configurations on 33 tasks of WorkArena L1 required 232.4 cumulative hours. To address this, we propose a lightweight evaluation framework based on the Minimal Failure Set (MFS), the minimal set of HTML elements whose removal causes task failure. We define coverage as the fraction of instances in which a reduction method fully retains the MFS, which serves as a proxy metric that requires neither web access nor LLM inference. We validate that coverage strongly correlates with end-to-end success rate, with over 100$\times$ speedup in cumulative evaluation time on both benchmarks. Using this framework, we find that extractive HTML reduction methods require either high computation cost or domain-specific optimization to reduce agent latency while maintaining performance. Building on this, we optimize a pruning program on MFS training data, achieving 2.2$\times$ faster per-step latency on WorkArena L1 while retaining 84% of the original success rate, and 3.1$\times$ faster on WebLinx while retaining 89%.
