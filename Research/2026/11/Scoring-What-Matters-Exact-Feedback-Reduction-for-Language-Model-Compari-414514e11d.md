---
title: "Scoring What Matters: Exact Feedback Reduction for Language Model Comparison"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31931"
tags: ["CAFA", "反馈采样", "模型评测"]
---

# Scoring What Matters: Exact Feedback Reduction for Language Model Comparison

提出CAFA按报告需求筛选评分反馈，在Qwen和SmolLM更新中减少55.8%和90.1%评分输入。

[阅读原文](https://arxiv.org/abs/2611.31931)

## 内容

arXiv:2611.31931v1 Announce Type: new
Abstract: Comparing language-model checkpoints requires estimating performance differences, yet evaluation pipelines can pay to score responses whose contributions cancel from those differences. We introduce Contrast-Aware Feedback Acquisition (CAFA), a sampler-agnostic method that identifies which scores a requested linear report needs before acquiring feedback. CAFA groups identical scoring inputs and aggregates their report coefficients, removing queries beyond ordinary caching while preserving the fully scored result. For a fixed response bank and an otherwise unrestricted scalar scorer, we characterize necessary and sufficient query sets for exact recovery of sample means, either alone or jointly with ordinary sample covariances. On controlled updates, CAFA removes 55.8% and 90.1% of the scoring inputs remaining after caching for Qwen2.5-1.5B-Instruct and SmolLM2-1.7B-Instruct, respectively, averaged over four generation repetitions. Across three online group relative policy optimization (GRPO) trajectories, Independent Star sampling with CAFA achieves 46.1-51.3% lower recorded generation-plus-feedback cost than independent autoregressive sampling with caching at a common empirical precision threshold (RMS MCSE $\leq 0.04$). This is a post hoc comparison of completed runs on a fixed budget grid. All 504 evaluated report cells reproduce the fully scored means and covariances to numerical precision. We provide a modular implementation supporting existing response banks, versioned caches and external scorers.
