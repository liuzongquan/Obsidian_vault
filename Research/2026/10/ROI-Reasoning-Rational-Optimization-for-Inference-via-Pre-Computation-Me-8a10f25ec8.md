---
title: "ROI-Reasoning: Rational Optimization for Inference via Pre-Computation Meta-Cognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.03822"
tags: ["ROI推理", "预算推理", "OS-MCKP"]
---

# ROI-Reasoning: Rational Optimization for Inference via Pre-Computation Meta-Cognition

将预算推理建模为OS-MCKP并提出ROI-Reasoning，提升紧预算下数学推理得分。

[阅读原文](https://arxiv.org/abs/2601.03822)

## 内容

arXiv:2601.03822v2 Announce Type: replace
Abstract: Large language models (LLMs) can achieve strong reasoning performance with sufficient computation, but they do not inherently know how much computation a task requires. We study budgeted inference-time reasoning for multiple problems under a strict global token constraint and formulate it as an Ordered Stochastic Multiple-Choice Knapsack Problem (OS-MCKP). This perspective highlights a meta-cognitive requirement---anticipating problem difficulty and allocating computation strategically. We propose ROI-Reasoning, a two-stage framework that endows LLMs with intrinsic, budget-aware rationality. First, Meta-Cognitive Fine-Tuning teaches models to predict reasoning cost levels and decide whether a problem is worth attempting before generation. Next, Rationality-Aware Reinforcement Learning optimizes sequential decision making under a hard token budget, allowing models to learn long-horizon allocation strategies. Experiments across mathematical reasoning, multiple-choice question answering, and code generation show that ROI-Reasoning improves scores and generally reduces reference-order regret under tight budgets, with up to a \textbf{417\%} relative score improvement over the strongest same-backbone baseline in mathematics.
