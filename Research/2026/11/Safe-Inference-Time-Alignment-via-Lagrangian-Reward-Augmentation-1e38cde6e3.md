---
title: "Safe Inference-Time Alignment via Lagrangian Reward Augmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.02781"
tags: ["LARA", "推理时对齐", "安全约束"]
---

# Safe Inference-Time Alignment via Lagrangian Reward Augmentation

提出LARA，用拉格朗日对偶把安全约束化为奖励增广，改善推理时对齐的有用性-无害性权衡。

[阅读原文](https://arxiv.org/abs/2607.02781)

## 内容

arXiv:2607.02781v3 Announce Type: replace-cross
Abstract: Inference-time alignment steers a frozen language model during decoding using auxiliary reward signals, avoiding the cost of repeated weight updates. However, existing inference-time alignment methods typically optimize a single scalar score, so explicit safety constraints must either be ignored or encoded through manually tuned penalties. We propose Lagrangian Reward Augmentation (LARA), a general inference-time alignment framework under safety constraints. Starting from a KL-regularized constrained objective with a reward model and a cost model, LARA dualizes the constraint and reduces the optimization problem to a one-dimensional convex problem over a nonnegative dual variable. Estimated on a small calibration set, this dual variable defines an augmented reward that can be used as a drop-in scoring signal within existing inference-time alignment methods. For sequence-level sampling methods, such as Best-of-N reranking, the calibrated dual variable corresponds to the solution of the expected-cost constrained problem. For token-level reward-guided decoding methods, the same construction yields a principled dual-calibrated heuristic rather than an exact constrained-policy guarantee. We evaluate LARA on both sequence-level and token-level inference-time alignment methods, and find that LARA improves the helpfulness-harmlessness tradeoff, with Best-of-N achieving the best performance among inference-time methods, approaching finetuning-based direct alignment baselines.
