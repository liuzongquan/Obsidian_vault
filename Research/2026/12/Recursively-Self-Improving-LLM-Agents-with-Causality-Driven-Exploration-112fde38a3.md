---
title: "Recursively Self-Improving LLM Agents with Causality-Driven Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39123"
tags: ["递归自改进", "因果探索", "LBR"]
---

# Recursively Self-Improving LLM Agents with Causality-Driven Exploration

提出Lock Before Reveal规则，修正递归自改进LLM Agent重复使用验证结果导致的置信区间失效，并用于因果探索。

[阅读原文](https://arxiv.org/abs/2611.39123)

## 内容

arXiv:2611.39123v1 Announce Type: cross
Abstract: Recursively self-improving LLM agents propose candidates, verify them against a reward, and build on what works. Existing agents assume this reward can be queried repeatedly without consequence. In this paper, we show that this assumption fails in randomized experiments, where the outcomes that verify an agent's proposals are also the evidence it reports: reusing them invalidates the reported confidence intervals, and false positives reach 11% where 5% is expected. To address this, we propose Lock Before Reveal (LBR), a simple rule that fixes the analysis of each batch before its outcomes are revealed. The treatment-effect estimate then provably stays unbiased under any search policy, and in our tests false positives return to the level of an analysis with no search. Building on LBR, we develop a self-improving agent that searches for programs that sharpen the estimate, with exploration driven by a causal reward. Across ten experiments built from real-world databases and twelve LLMs, it preserves valid coverage while using 100% of the observations, reducing confidence interval widths by up to 44% compared to unadjusted estimation.
