---
title: "STEP: Soft Trajectory Estimation of Prediction Correctness via Per-Step Probability Scoring"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34537"
tags: ["STEP", "推理步置信", "AUROC"]
---

# STEP: Soft Trajectory Estimation of Prediction Correctness via Per-Step Probability Scoring

提出无需训练的STEP框架，用每步前向概率分布构建软轨迹特征来估计LLM预测正确性，AUROC显著优于输出级基线。

[阅读原文](https://arxiv.org/abs/2610.34537)

## 内容

arXiv:2610.34537v1 Announce Type: new
Abstract: Estimating the correctness of large language model (LLM) predictions without access to ground truth is critical for reliable deployment in high-stakes settings. Existing approaches, such as entropy and perplexity, operate solely on final output statistics, discarding the rich information encoded in intermediate reasoning steps. To address this limitation, we propose STEP (Soft Trajectory Estimation of Prediction correctness), a training-free framework that scores each reasoning step via lightweight forward passes to obtain a soft probability distribution qi over candidate answers, from which we derive a set of soft trajectory features capturing per-step confidence and its progression toward the final answer. Extensive experiments on various benchmarks demonstrate consistent and substantial improvements, particularly in AUROC, over output-based baselines and hard-indicator trajectory methods. Notably, Temporally-Weighted Consistency, which assigns higher importance to later reasoning steps where answer distributions have stabilized, contributes the largest gains, highlighting the importance of temporal structure in reasoning trajectories. These results further validate the advantage of preserving continuous probability signals over binary discretization.
