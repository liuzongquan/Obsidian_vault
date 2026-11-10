---
title: "Boosting Inference with Guided Reasoning: Stochastic Exploration for Recursive Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25230"
tags: ["引导推理", "随机探索", "数独98.0%"]
---

# Boosting Inference with Guided Reasoning: Stochastic Exploration for Recursive Models

把递归模型推理视为潜轨迹近似推断，提出引导推理的随机扰动与早停头重加权，数独极难集由85.9%升至98.0%。

[阅读原文](https://arxiv.org/abs/2605.25230)

## 内容

arXiv:2605.25230v3 Announce Type: replace
Abstract: Recent work on recursive architectures has shown that tiny neural networks can be surprisingly powerful on structured reasoning tasks. The trick is to model reasoning trajectories with a latent dynamical system. We argue that the inference-time behaviour of these architectures is best understood as approximate inference over latent reasoning trajectories, with deterministic recursion as the one-particle, zero-noise limit. We make this view operational through guided reasoning: stochastic perturbations of the reasoning dynamics propose neighbouring trajectories, and the model's existing early-stopping head reweights them online. The framework yields three diagnostics computable from inference traces: local stability, guide alignment, with a label-free necessary condition, and cloud-token entropy. These predict whether the procedure will help and which of its outputs to trust. On Sudoku-Extreme it lifts exact-solve accuracy from $85.9\%$ to $98.0\%$ without retraining, and on PPBench, a four-type pencil-puzzle benchmark, from $62.5\%$ to $77.9\%$ with no tuning; on Maze-Hard the diagnostics flag a misaligned guide, as validation performance later confirms. The same machinery thus characterises both when recursive reasoning has room to improve at the trajectory level and when the model's internal guide can recover said improvements. Code is available at `https://github.com/digiLab-ai/bigr`.
