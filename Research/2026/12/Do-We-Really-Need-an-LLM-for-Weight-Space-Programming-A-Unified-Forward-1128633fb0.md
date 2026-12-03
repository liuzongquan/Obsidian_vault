---
title: "Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34612"
tags: ["FWSP", "权重空间编程", "前向优化"]
---

# Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries

提出免LLM规划的前向权重空间编程编译层，在OpenWSP与WeightBench上超过前沿Agent基线。

[阅读原文](https://arxiv.org/abs/2611.34612)

## 内容

arXiv:2611.34612v3 Announce Type: replace
Abstract: Weight-Space Programming (WSP) edits weights without backpropagation via LLM-authored scripts, causing multi-turn retries and zero-score failures. How much of WSP requires an LLM, and how much reduces to linear algebra? We formalize Forward Weight-Space Programming (FWSP), a deterministic compilation layer mapping forward statistics into permanent, hook-free updates via four closed-form operators and optional retention-orthogonal subspace discovery. FWSP runs standalone on forward-observable edits and serves as a compiler backend for LLM planners. Under unmodified evaluators on November 2026 benchmarks, optimizer-LLM-free FWSP outperforms published frontier agents on matched subsets: 81.07 overall and 86.49 on W4/W5 (0/14 zero-score failures, 5/25 passes) on OpenWSP v8 public Edit (vs. GPT-6.1 Sol 75.73, trailing on W2), and 0.373 on WeightBench TR02-LOOP (vs. Claude Opus 5.5 0.284). Across those 15 OpenWSP tasks (2 agents x 3 arms, 90 episodes), FWSP's compiler beats scratch scripting and standard Ridge/SVD tools on Kimi-K3.1 (10.33 -> 29.88 -> 65.66) and DeepSeek-V4.1-Flash (0.37 -> 0.74 -> 39.56). The same operators scale across seven modalities and 33 models, while geometric bounds and forward predictors (87.5% cross-architecture accuracy for solver selection and protection gating) separate analytic compilation from gradient handoff.
